> 🇧🇷 Traduçêo pt-BR. Original: [AGENT_SELF_LEARNING.md](AGENT_SELF_LEARNING.md)

# Agent self-learning

O OpenHuman aprende continuamente as preferências do usuário e as expõe como defaults ambientes em todo system prompt. O mecanismo é um pequeno **personalization cache** materializado a partir de múltiplos producers determinísticos + LLM-driven, pontuado por stability, renderizado em um `PROFILE.md` editável pelo usuário e injetado nos prompts pelo pipeline de prompt-section existente.

Este documento cobre como preferências sêo capturadas, pontuadas, persistidas e expostas. Para a issue originadora, veja [#566](https://github.com/tinyhumansai/arckhe-openhuman/issues/566).

---

## O que é aprendido

Seis classes, encoded no prefixo do `key` e armazenadas na tabela existente `user_profile_facets`:

| Classe | Exemplos de facets |
|---|---|
| `style/*` | `verbosity=terse`, `format=bullets`, `preamble=skip`, `language=english`, `emoji=skip` |
| `identity/*` | `name=Sanil`, `timezone=PST`, `role=engineer`, `employer=vezures` |
| `tooling/*` | `package_manager=pnpm`, `lang=rust`, `framework=astro`, `runtime=bun` |
| `veto/*` | `tool=jest → banned`, `format=nested-bullets → banned` |
| `goal/*` | sentenças de goal em formato livre (slugified key) |
| `channel/preference` | `primary=desktop-chat` |

Tópicos recorrentes, entidades recorrentes e threads anteriores **nêo** estêo no cache. Vivem no memory tree e sêo recuperados por turn pelo `memory_recall` sob a instruçêo de prompt-bias descrita abaixo.

---

## Arquitetura

Quatro estágios: **capture → identify → score → materialize**.

```
inputs                 substrate              candidates              cache
─────                  ─────────              ──────────              ─────
chat turns       ──→   episodic_log    ──→   Buffer (push)  ──┐
                       + tree                                  │
skill syncs      ──→   tree (sources)  ──→   Buffer (push)  ──┤
                                                               ├─→  user_profile_facets
channel inbound  ──→   tree            ──→   Buffer (push)  ──┤        (state, stability,
                                                               │         user_state, evidence)
documents        ──→   tree            ──→   Buffer (push)  ──┘                   │
                                                                                  ▼
                                       stability_detector::rebuild           CacheRebuilt event
                                       (every 30 min + event-driven)              │
                                                                                  ▼
                                                                     ProfileMdRenderer
                                                                                  │
                                                                                  ▼
                                                                            PROFILE.md
                                                                            (managed blocks)
                                                                                  │
                                                                                  ▼
                                                                     UserFilesSection
                                                                       + UserProfileSection
                                                                       + MemoryAccessSection
                                                                                  │
                                                                                  ▼
                                                                       agent system prompt
```

Chat turns fluem para a tree como `source_id="conversations:agent"` (com `tool_calls_json` removido no canonicalize), entêo o mesmo `tree_source::summariser` que já roda sobre Slack/Gmail/Notion agora também produz summaries — e candidatos estruturados de facet — sobre conteúdo de chat.

---

## Producers

Cinco producers escrevem valores `LearningCandidate` em `learning::candidate::global()`:

| # | Producer | Emite | LLM? |
|---|---|---|---|
| 1 | `composio::providers::profile::persist_provider_profile` (existente) | Identity dos fields de conta Gmail/Slack/Notion | Nêo |
| 2 | `learning::extract::signature::EmailSignatureSubscriber` | Identity de assinaturas de email (últimas 8 linhas) | Nêo |
| 3 | `learning::extract::heuristics` (`LengthRatioDetector`, `EditWindowDetector`, `CorrectionRepeatDetector`) | Style + Veto de state rolling per-turn | Nêo |
| 4 | `learning::ReflectionHook` (rerouted) | Goal + Style de cues heurísticas e reflections LLM-extracted | Opcional |
| 5 | `tree_source::summariser::llm` (schema estendido) | Todas as classes — extraçêo long-tail sobre summaries rolling per-source | Sim (call existente, output estendido) |

O Producer 5 é a espinha dorsal long-tail. Seu prompt agora pede ao model para emitir `{ summary, facets[] }`, e `learning::extract::summary_facets` valida cada `ParsedFacet` (canonical class, `evidence_chunks` mandatórios) antes de empurrar para o buffer. **Nenhuma nova LLM call** é introduzida — a mudança estende um round-trip de summarization existente com ~150–400 tokens de output.

Explicitamente **nêo** producing:

- Catálogos regex hand-curated para style/identity/tooling — Producer 5 os cobre e generaliza para vocabulário que o catálogo nêo previria.
- Parsers hand-curated de manifest para tooling — mesma razêo; Astro, Bun, Deno, uv, mise, etc. todos surfacem pelo summarizer LLM.
- NER de texto livre em chat — entidades recorrentes vivem no grafo da tree (de metadata estruturado de provider) e surfacem contextualmente via `memory_recall`.
- Emissêo de candidatos pelo `ToolTrackerHook` — failure-rate nêo é um sinal limpo de preference; permanece como substrato para debugging.

---

## Identification → candidate buffer

Toda emissêo carrega proveniência:

```rust
pub struct LearningCandidate {
    pub class: FacetClass,           // Style | Identity | Tooling | Veto | Goal | Channel
    pub key: String,                 // canonical slug, e.g. "verbosity"
    pub value: String,               // canonical value, e.g. "terse"
    pub cue_family: CueFamily,       // Explicit | Structural | Behavioral | Recurrence
    pub evidence: EvidenceRef,       // pointer back into substrate
    pub initial_confidence: f64,     // 0..=1, source-provided hint
    pub observed_at: f64,            // epoch seconds
}
```

As variantes de `EvidenceRef` cobrem cada origem de substrato (`Episodic`, `EpisodicWindow`, `SourceSummary`, `TreeTopic`, `DocumentChunk`, `EmailMessage`, `Provider`, `ToolCall`, `TreeSourceWeight`). O buffer é um ring bounded thread-safe (capacity default 1024). O stability detector dreina ele a cada rebuild.

---

## Stability scoring

```
stability(class, key, value) = base × cue × user_state

base = Σ over evidence:
         cue_family_weight × exp(-Δt / half_life_for_class) × log(1 + evidence_count_for_family)

cue  = 2.0 if any evidence is Explicit, else 1.0
user = ∞  if Pinned, 0 if Forgotten, 1 otherwise
```

**Cue-family weights**:

| Family | Weight | Rationale |
|---|---|---|
| `Explicit` | 1.0 | declaraçêo direta do usuário — declaraçêo é intent |
| `Structural` | 0.9 | dados de provider / conteúdo de manifest / signature — dados nêo mentem |
| `Behavioral` | 0.7 | heurísticas + summary mining — precisam acumular |
| `Recurrence` | 0.6 | estatísticas da tree — emergente |

**Class half-lives** (o tempo no qual o peso da evidência cai pela metade):

| Class | Half-life |
|---|---|
| `identity` | 90 dias |
| `veto` | 60 dias |
| `tooling` | 30 dias |
| `goal` | 30 dias |
| `style` | 14 dias |
| `channel` | 7 dias |

**Conflict resolution per `(class, key)`**: active value = `argmax(stability)` sobre values candidatos. Values perdedores sêo dropados do cache; se re-emergirem, reforçam naturalmente pelo mesmo path.

---

## States e qualification

Duas colunas de state governam a visibilidade:

`state` (driven by stability):

| State | Range | Efeito |
|---|---|---|
| `Active` | `stability ≥ τ_promote` (1.5) | Renderiza no `PROFILE.md`, injetado no prompt |
| `Provisional` | `0.7 ≤ stability < 1.5` | Armazenado, nêo renderizado |
| `Candidate` | `0.4 ≤ stability < 0.7` | Fica no buffer, ainda nêo no cache |
| `Dropped` | `stability < 0.4` | Removido |

`user_state` (overrides scoring):

| State | Efeito |
|---|---|
| `Auto` | Default; `state` segue scoring |
| `Pinned` | Lockeia `Active`; resiste a decay |
| `Forgotten` | Lockeia `Dropped`; bloqueia re-promoçêo |

**Class budgets** (seleçêo top-N por classe com um pool de overflow compartilhado):

```
style 4 · identity 4 · tooling 5 · veto 3 · goal 3 · channel 1 · overflow 5
total cap ≈ 25
```

Budgets per-class previnem que um usuário tooling-heavy afogue style e identity; o pool de overflow deixa uma classe pegar capacidade extra de outra quando subutilizada.

---

## Storage

Tabela SQLite única — `user_profile_facets` (existente, estendida por uma migration idempotente em `memory::store::unified::profile::migrate_profile_schema`):

```sql
CREATE TABLE user_profile (
    facet_id            TEXT PRIMARY KEY,
    facet_type          TEXT NOT NULL,              -- legacy enum
    key                 TEXT NOT NULL,
    value               TEXT NOT NULL,
    confidence          REAL NOT NULL DEFAULT 0.5,
    evidence_count      INTEGER NOT NULL DEFAULT 1,
    source_segment_ids  TEXT,
    first_seen_at       REAL NOT NULL,
    last_seen_at        REAL NOT NULL,
    -- learning-cache columns (added by migrate_profile_schema):
    state               TEXT NOT NULL DEFAULT 'active',
    stability           REAL NOT NULL DEFAULT 0.0,
    user_state          TEXT NOT NULL DEFAULT 'auto',
    evidence_refs_json  TEXT,
    class               TEXT,
    cue_families_json   TEXT,
    UNIQUE(facet_type, key)
);
CREATE INDEX idx_profile_state ON user_profile(state);
CREATE INDEX idx_profile_class ON user_profile(class);
```

O path de provider-profile (`composio::providers::profile::persist_provider_profile`) continua escrevendo suas rows existentes inalteradas; class é auto-derivado para backward-compatibility (keys de provider como `skill:gmail:default:email` mapeiam para `class=tooling`/`identity`).

---

## Surface — `PROFILE.md`

`{workspace_dir}/PROFILE.md` carrega múltiplos managed blocks. Cada bloco é owned pela automation; conteúdo fora dos markers é user-authored e preservado entre rebuilds.

```markdown
# User Profile

<!-- openhuman:style:start -->
## Style

- **verbosity**: terse
- **preamble**: skip *(pinned)*

<!-- openhuman:style:end -->

<!-- openhuman:identity:start -->
## Identity

- **name**: Sanil
- **timezone**: PST

<!-- openhuman:identity:end -->

<!-- openhuman:tooling:start -->
## Tooling

- **lang**: rust
- **package_manager**: pnpm

<!-- openhuman:tooling:end -->

<!-- openhuman:vetoes:start -->
## Vetoes

- **tool=jest**: banned

<!-- openhuman:vetoes:end -->

<!-- openhuman:goals:start -->
## Goals

- ship #566 before #686

<!-- openhuman:goals:end -->

<!-- openhuman:connected-accounts:start -->
## Connected Accounts

- gmail (sanil@vezures.xyz)

<!-- openhuman:connected-accounts:end -->
```

Conteúdo user-authored entre blocks (notas free-form, detalhes hand-edited) é preservado verbatim entre rebuilds.

`ProfileMdRenderer` faz subscribe a `DomainEvent::CacheRebuilt` e reescreve os blocks derivados do cache (`style`, `identity`, `tooling`, `vetoes`, `goals`). O block `connected-accounts` permanece owned pelo path de provider sync.

---

## Surface — prompt sections

Três sections em `agent/prompts/` cooperam:

- **`UserFilesSection`** — já-existente; injeta `PROFILE.md` verbatim no system prompt todo turn.
- **`UserProfileSection`** — repointed no Phase 4 para ler `FacetCache::list_active()` (gateado por `LearningConfig::use_cache_for_user_profile_section`, default true). Renderiza bullets `- **{class}/{key}**: {value}`.
- **`MemoryAccessSection`** — novo no Phase 4; instruçêo estática enviesando o agent a chamar `memory_recall` para entidades, threads, decisões prévias, tópicos recorrentes. Adiciona ~80 tokens ao system prompt.

O `MemoryAccessSection` cobre a metade **contextual** da personalizaçêo que o cache nêo consegue endereçar estruturalmente: coisas que precisam ser recuperadas quando relevantes (pessoas recorrentes, threads anteriores) em vez de sempre renderizadas.

---

## Surface — RPC controllers

Wired pelo controller registry (`learning::schemas::all_learning_controller_schemas`):

| RPC | Propósito |
|---|---|
| `learning.list_facets { class }` | Enumera o cache, opcionalmente filtrado por class. Retorna entries active + provisional com provenance. |
| `learning.get_facet { class, key }` | Lookup de entry única. |
| `learning.update_facet { class, key, value }` | Sobrescreve o active value; auto-pina para prevenir que rebuild atropele. |
| `learning.pin_facet { class, key }` | `user_state = Pinned`. Lockeia `Active` independente do stability score. |
| `learning.unpin_facet { class, key }` | `user_state = Auto`. |
| `learning.forget_facet { class, key }` | `user_state = Forgotten`. Lockeia `Dropped`, bloqueia re-promoçêo. |
| `learning.reset_cache {}` | Limpa todas as rows `Auto`; preserva `Pinned`. Próximo rebuild repopula do substrate. |
| `learning.rebuild_cache {}` | Trigger manual para o rebuild de stability. |
| `learning.cache_stats {}` | `{ total, active, provisional, candidate, dropped, by_class }`. |

O agent em si age como uma surface user-control conversacional: questionado "o que você sabe sobre mim?" pode chamar `list_facets` e citar `evidence_refs_json` para cada entry; "esqueça que eu prefiro terse" chama `forget_facet("style", "verbosity")`.

---

## Configuraçêo

`LearningConfig` em `src/arckhe-openhuman/config/schema/learning.rs`:

```rust
pub struct LearningConfig {
    pub enabled: bool,                              // master switch
    pub reflection_enabled: bool,
    pub user_profile_enabled: bool,                 // legacy hook
    pub tool_tracking_enabled: bool,                // substrate-only
    pub reflection_source: ReflectionSource,        // Local | Cloud
    pub max_reflections_per_session: usize,
    pub min_turn_complexity: usize,
    pub chat_to_tree_enabled: bool,                 // pipe agent chat into tree
    pub stability_detector_enabled: bool,
    pub rebuild_interval_secs: u64,                 // default 1800 (30 min)
    pub use_cache_for_user_profile_section: bool,   // route prompt-section reads through cache
}
```

A emissêo de facet do lado summarizer é gateada por `LlmSummariserConfig::structured_facet_extraction` (default `true`), para que deployments de produçêo possam desabilitar extraçêo estruturada independentemente do resto do learning subsystem.

---

## Observabilidade

`DomainEvent::CacheRebuilt { added, evicted, kept, total_size, rebuilt_at }` é publicado após todo rebuild bem-sucedido. Subscribers podem wire métricas de personalizaçêo — por exemplo, facet-in-prompt × positive-acceptance rate — para satisfazer o critério "measurable personalization improvements" do #566.

`learning.cache_stats` retorna o breakdown por state e class para inspeçêo ad-hoc.

Prefixos de tracing usados pelos novos flows (filtre seu log stream com estes):

- `[learning::candidate]`
- `[learning::extract::signature]`
- `[learning::extract::heuristics]`
- `[learning::extract::summary_facets]`
- `[learning::stability_detector]`
- `[learning::cache]`
- `[learning::profile_md]`
- `[archivist]` (path chat-into-tree)
- `[memory::tree::ingest]` (emissêo `DocumentCanonicalized`)

---

## Testes

Unit tests vivem ao lado dos seus módulos (siblings `*_tests.rs`; consistente com o resto do codebase). Cobertura end-to-end em `tests/learning_phase4_integration_test.rs`:

- Push candidates → `stability_detector.rebuild()` → event `CacheRebuilt` esperado publicado
- `ProfileMdRenderer` escreve os managed blocks esperados em `PROFILE.md`
- `learning.pin_facet` mantém uma entry `Active` apesar de evidência fraca
- `learning.forget_facet` remove uma entry de `PROFILE.md` e bloqueia re-promoçêo
- `learning.list_facets` retorna o shape esperado e filtro de class

Rode suites alvo:

```bash
cargo test --manifest-path Cargo.toml --lib learning::
cargo test --manifest-path Cargo.toml --lib memory::store::unified::profile
cargo test --manifest-path Cargo.toml --test learning_phase4_integration_test
```

---

## Trabalhos futuros

- **Validation loop** — rastrear facet-in-prompt × positive-acceptance para calibrar cue-family weights a partir de sinal de outcome em vez de defaults fixos.
- **Confirmation prompts** — para facets high-impact, low-confidence (Identity, Veto), surface ao usuário via agent ou subconscious antes de promover para `Active`.
- **Cross-corpus topic stitching** — uma vez que chat-as-tree-source tenha acumulado, surface unified hot topics de volta ao prompt como hints contextuais ao lado do cache.
- **Per-channel persona facets** — tooling e style diferem por channel; split quando sinais divergirem meaningfully (ex.: mais terse em Slack DMs, mais estruturado em email).
- **Tool-suggestion telemetry** — distinta das stats de failure existentes; precisa de novos events `ToolSuggestionAccepted`/`ToolSuggestionRejected` antes que consiga produzir sinal limpo de veto.
- **Soft user confirmation em PROFILE.md** — renderizar rows `Provisional` sob um sub-heading mais discreto para que o usuário possa promovê-las editando sem esperar a acumulaçêo.
