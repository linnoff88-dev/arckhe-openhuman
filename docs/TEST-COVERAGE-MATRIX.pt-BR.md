> 🇧🇷 Traduçêo pt-BR. Original: [TEST-COVERAGE-MATRIX.md](TEST-COVERAGE-MATRIX.md)

# Test Coverage Matrix

Mapeamento canônico de toda feature de produto às suas test source(s). Drives PRs de gap-fill (#967, #968, #969, #970, #971) sob o épico #773.

**Legenda de status**

| Símbolo | Significado                                                                 |
| ------ | ----------------------------------------------------------------------- |
| ✅     | Coberto — pelo menos um teste asserta o comportamento                       |
| 🟡     | Parcial — tocado por um spec mais amplo, sem assertion dedicada             |
| ❌     | Faltando — sem teste hoje                                                 |
| 🚫     | Nêo driver-automatable — manual smoke (release-cut checklist, veja #971) |

**Abreviações de camada**

| Code | Camada                                                                                |
| ---- | ------------------------------------------------------------------------------------ |
| `RU` | Rust unit (`#[cfg(test)]` dentro de `src/`)                                             |
| `RI` | Rust integration (`tests/*.rs`)                                                      |
| `VU` | Vitest unit (`app/src/**/*.test.ts(x)`)                                              |
| `WD` | WDIO E2E (`app/test/e2e/specs/*.spec.ts`) — Linux `tauri-driver` + macOS Appium Mac2 |
| `MS` | Manual smoke (release-cut checklist)                                                 |

**Update contract** — quando um PR adiciona, remove ou altera uma feature leaf, a row da matrix deve ser atualizada no mesmo PR. Tracking guard: veja #965.

---

## 0. Application Lifecycle

### 0.1 Application Download

| ID    | Feature                      | Camada | Test path(s)                    | Status | Notas                                 |
| ----- | ---------------------------- | ----- | ------------------------------- | ------ | ------------------------------------- |
| 0.1.1 | Direct Download Access       | MS    | release-manual-smoke (veja #971) | 🚫     | DMG hosting + version landing page    |
| 0.1.2 | Version Compatibility Check  | MS    | release-manual-smoke            | 🚫     | Driver nêo consegue assertar OS-version gates |
| 0.1.3 | Corrupted Installer Handling | MS    | release-manual-smoke            | 🚫     | DMG mutado validation; manual repro  |

### 0.2 Installation & Launch

| ID    | Feature                         | Camada | Test path(s)         | Status | Notas                                    |
| ----- | ------------------------------- | ----- | -------------------- | ------ | ---------------------------------------- |
| 0.2.1 | DMG Installation Flow           | MS    | release-manual-smoke | 🚫     | OS-level Finder drag                     |
| 0.2.2 | Gatekeeper Validation           | MS    | release-manual-smoke | 🚫     | OS-level signature check                 |
| 0.2.3 | Code Signing Verification       | MS    | release-manual-smoke | 🚫     | `codesign --verify` capture no checklist |
| 0.2.4 | First Launch Permissions Prompt | MS    | release-manual-smoke | 🚫     | TCC prompts nêo driver-automatable       |

### 0.3 Updates & Reinstallation

| ID    | Feature                       | Camada | Test path(s)                                       | Status | Notas                                 |
| ----- | ----------------------------- | ----- | -------------------------------------------------- | ------ | ------------------------------------- |
| 0.3.1 | Auto Update Check             | RU+RI+MS | `src/arckhe-openhuman/update/` (Rust unit), `tests/json_rpc_e2e.rs`, release smoke | 🟡     | Core check/update policy coberto; desktop prompt + release upgrade ainda manual |
| 0.3.2 | Forced Update Handling        | MS    | release-manual-smoke                               | 🚫     | End-to-end gating verificado no release |
| 0.3.3 | Reinstall with Existing State | MS    | release-manual-smoke                               | 🚫     | Persistence de workspace em reinstall    |
| 0.3.4 | Clean Uninstall               | MS    | release-manual-smoke                               | 🚫     | OS removal paths                      |

---

## 1. Authentication & Identity

### 1.1 Multi-Provider Authentication

| ID    | Feature           | Camada | Test path(s)                            | Status | Notas                                           |
| ----- | ----------------- | ----- | --------------------------------------- | ------ | ----------------------------------------------- |
| 1.1.1 | Google Login      | WD    | `app/test/e2e/specs/login-flow.spec.ts` | ✅     | Branch deep-link coberta                        |
| 1.1.2 | GitHub Login      | WD    | `login-flow.spec.ts`                    | ✅     | Branch deep-link coberta                        |
| 1.1.3 | Twitter (X) Login | WD    | `login-flow.spec.ts`                    | 🟡     | OAuth path genérico; assertar provider tag em #968 |
| 1.1.4 | Discord Login     | WD    | `login-flow.spec.ts`                    | 🟡     | Mesmo — discord branch sem assertion                |

### 1.2 Account Management

| ID    | Feature                    | Camada | Test path(s)                                  | Status | Notas                                        |
| ----- | -------------------------- | ----- | --------------------------------------------- | ------ | -------------------------------------------- |
| 1.2.1 | Account Creation & Mapping | WD+RI | `login-flow.spec.ts`, `tests/json_rpc_e2e.rs` | ✅     |                                              |
| 1.2.2 | Multi-Provider Linking     | WD    | _missing_ — tracked #968                      | ❌     | Precisa spec linkando 4 providers a uma account |
| 1.2.3 | Duplicate Account Handling | WD    | _missing_ — tracked #968                      | ❌     | UX path de colisêo                            |

### 1.3 Session Management

| ID    | Feature                | Camada | Test path(s)                            | Status | Notas                     |
| ----- | ---------------------- | ----- | --------------------------------------- | ------ | ------------------------- |
| 1.3.1 | Token Issuance         | WD+RI | `login-flow.spec.ts`, `json_rpc_e2e.rs` | ✅     |                           |
| 1.3.2 | Session Persistence    | WD    | `logout-relogin-onboarding.spec.ts`     | ✅     |                           |
| 1.3.3 | Refresh Token Rotation | VU    | _missing_ — tracked #968                | ❌     | Lógica de refresh slice-level |

### 1.4 Logout & Revocation

| ID    | Feature            | Camada | Test path(s)                        | Status | Notas                              |
| ----- | ------------------ | ----- | ----------------------------------- | ------ | ---------------------------------- |
| 1.4.1 | Session Logout     | WD    | `logout-relogin-onboarding.spec.ts` | ✅     |                                    |
| 1.4.2 | Global Logout      | WD    | _missing_ — tracked #968            | ❌     | Invalidaçêo multi-session         |
| 1.4.3 | Token Invalidation | WD    | _missing_ — tracked #968            | ❌     | Propagaçêo de revocation server-side |

---

## 2. Permissions & System Access

### 2.1 macOS Permissions

| ID    | Feature                     | Camada | Test path(s)         | Status | Notas               |
| ----- | --------------------------- | ----- | -------------------- | ------ | ------------------- |
| 2.1.1 | Accessibility Permission    | MS    | release-manual-smoke | 🚫     | TCC OS-level prompt |
| 2.1.2 | Input Monitoring Permission | MS    | release-manual-smoke | 🚫     | TCC OS-level prompt |
| 2.1.3 | Screen Recording Permission | MS    | release-manual-smoke | 🚫     | TCC OS-level prompt |
| 2.1.4 | Microphone Permission       | MS    | release-manual-smoke | 🚫     | TCC OS-level prompt |

### 2.2 Permission Lifecycle

| ID    | Feature                           | Camada | Test path(s)                   | Status | Notas                          |
| ----- | --------------------------------- | ----- | ------------------------------ | ------ | ------------------------------ |
| 2.2.1 | Permission Grant Flow             | RU    | `src/arckhe-openhuman/accessibility/` | 🟡     | Branch core coberta; UX manual |
| 2.2.2 | Permission Denial Handling        | RU    | `src/arckhe-openhuman/accessibility/` | 🟡     | Mesmo                           |
| 2.2.3 | Permission Re-Sync / Refresh      | WD    | _missing_ — tracked #968       | ❌     | Re-sync de app-restart            |
| 2.2.4 | Partial Permission State Handling | WD    | _missing_ — tracked #968       | ❌     | Spec macOS-only                |

---

## 3. Local AI Runtime (Ollama + LM Studio)

### 3.1 Model Management

| ID    | Feature                       | Camada | Test path(s)                                             | Status | Notas |
| ----- | ----------------------------- | ----- | -------------------------------------------------------- | ------ | ----- |
| 3.1.1 | Model Detection               | RU+WD | `src/arckhe-openhuman/local_ai/`, `local-model-runtime.spec.ts` | ✅     |       |
| 3.1.2 | Model Download & Installation | WD    | `local-model-runtime.spec.ts`                            | ✅     |       |
| 3.1.3 | Model Version Handling        | RU    | `src/arckhe-openhuman/local_ai/model_ids.rs`                    | ✅     |       |
| 3.1.4 | LM Studio Model Discovery     | RU+RI | `src/arckhe-openhuman/local_ai/service/ollama_admin_tests.rs`, `tests/json_rpc_e2e.rs` | ✅ | Usa o surface OpenAI-compatible `/v1/models` do LM Studio |
| 3.1.5 | Model Context-Window Requirement Gate | RU+VU | `src/arckhe-openhuman/inference/local/model_requirements.rs`, `src/arckhe-openhuman/inference/local/ollama.rs`, `src/arckhe-openhuman/inference/local/service/ollama_admin_tests.rs`, `app/src/components/settings/panels/local-model/ModelStatusSection.test.tsx` | ✅ | Rejeita Ollama models cuja native context window está abaixo do mínimo da memory-layer (`local_ai.model_context_check`) |

### 3.2 Runtime Execution

| ID    | Feature                            | Camada | Test path(s)                       | Status | Notas                                     |
| ----- | ---------------------------------- | ----- | ---------------------------------- | ------ | ----------------------------------------- |
| 3.2.1 | Local Inference Execution          | WD    | `local-model-runtime.spec.ts`      | ✅     |                                           |
| 3.2.2 | Resource Handling (CPU/GPU/Memory) | RU    | `src/arckhe-openhuman/local_ai/device.rs` | 🟡     | Detection unit; runtime constraint manual |
| 3.2.3 | Runtime Failure Handling           | RU+WD | `local-model-runtime.spec.ts`      | ✅     |                                           |
| 3.2.4 | LM Studio Chat Completions         | RU+RI | `src/arckhe-openhuman/local_ai/service/public_infer_tests.rs`, `tests/json_rpc_e2e.rs` | ✅ | Cobre success de prompt/chat e erros de status non-success |

### 3.3 Runtime Configuration

#### 3.3.1 RAM Allocation Control

| ID      | Feature                    | Camada | Test path(s)                                 | Status | Notas                               |
| ------- | -------------------------- | ----- | -------------------------------------------- | ------ | ----------------------------------- |
| 3.3.1.1 | RAM Limit Selection        | VU    | `app/src/components/settings/` (panel-level) | 🟡     | UI presente; assertion shallow       |
| 3.3.1.2 | RAM Availability Detection | RU    | `src/arckhe-openhuman/local_ai/device.rs`           | ✅     |                                     |
| 3.3.1.3 | Over-Allocation Prevention | RU    | `src/arckhe-openhuman/local_ai/ops.rs`              | 🟡     | Guard existe; teste explícito pendente |
| 3.3.1.4 | Under-Allocation Handling  | RU    | `src/arckhe-openhuman/local_ai/ops.rs`              | 🟡     | Mesmo                                |

#### 3.3.2 Dynamic Resource Adjustment

| ID      | Feature                         | Camada | Test path(s) | Status | Notas              |
| ------- | ------------------------------- | ----- | ------------ | ------ | ------------------ |
| 3.3.2.1 | Runtime Scaling Based on Load   | RU    | _missing_    | ❌     | Track em follow-up |
| 3.3.2.2 | Model Switching Based on Memory | RU    | _missing_    | ❌     | Track em follow-up |

#### 3.3.3 Configuration Persistence

| ID      | Feature           | Camada | Test path(s)                  | Status | Notas                 |
| ------- | ----------------- | ----- | ----------------------------- | ------ | --------------------- |
| 3.3.3.1 | Save RAM Settings | VU    | _missing_                     | ❌     | Settings slice        |
| 3.3.3.2 | Apply on Restart  | WD    | `local-model-runtime.spec.ts` | 🟡     | Restart nêo exercitado |
| 3.3.3.3 | Reset to Default  | VU    | _missing_                     | ❌     |                       |
| 3.3.3.4 | Provider Selection Persistence | RU+RI+VU | `src/arckhe-openhuman/config/ops_tests.rs`, `tests/json_rpc_e2e.rs`, `app/src/utils/tauriCommands/config.test.ts` | ✅ | Cobre normalizaçêo `lm_studio` e round-trip de config |

---

## 4. Chat Interface (Core Interaction)

### 4.1 Chat Sessions

| ID    | Feature                | Camada | Test path(s)                                                     | Status | Notas                                 |
| ----- | ---------------------- | ----- | ---------------------------------------------------------------- | ------ | ------------------------------------- |
| 4.1.1 | Session Creation       | WD    | `conversations-web-channel-flow.spec.ts`                         | ✅     |                                       |
| 4.1.2 | Session Persistence    | WD    | `conversations-web-channel-flow.spec.ts`                         | ✅     |                                       |
| 4.1.3 | Multi-Session Handling | WD    | `agent-review.spec.ts`, `conversations-web-channel-flow.spec.ts` | 🟡     | Sem teste dedicado de multi-thread switch |

### 4.2 Messaging

| ID    | Feature                | Camada | Test path(s)                                                      | Status | Notas                       |
| ----- | ---------------------- | ----- | ----------------------------------------------------------------- | ------ | --------------------------- |
| 4.2.1 | User Message Handling  | WD+RI | `conversations-web-channel-flow.spec.ts`, `tests/json_rpc_e2e.rs` | ✅     |                             |
| 4.2.2 | AI Response Generation | WD    | `agent-review.spec.ts`                                            | ✅     | Mock LLM                    |
| 4.2.3 | Streaming Responses    | RI    | `tests/json_rpc_e2e.rs`                                           | 🟡     | UI streaming assertion thin |

### 4.3 Tool Invocation

| ID    | Feature                    | Camada | Test path(s)                                                | Status | Notas |
| ----- | -------------------------- | ----- | ----------------------------------------------------------- | ------ | ----- |
| 4.3.1 | Tool Trigger via Chat      | WD    | `skill-execution-flow.spec.ts`, `skill-multi-round.spec.ts` | ✅     |       |
| 4.3.2 | Permission-Based Execution | RU+WD | `src/arckhe-openhuman/tools/`, `skill-execution-flow.spec.ts`      | ✅     |       |
| 4.3.3 | Tool Failure Handling      | WD    | `skill-execution-flow.spec.ts`                              | ✅     |       |
| 4.3.4 | Subagent Mascot Visualization | VU | `app/src/features/human/SubMascotLayer.test.tsx`, `app/src/features/human/HumanPage.test.tsx` | ✅ | Renderiza spawned/completed/failed rows do timeline de subagent como mascots companheiros coloridos com bubbles de activity |

---

## 5. Built-in Intelligence Skills

### 5.1 Screen Intelligence

| ID    | Feature            | Camada | Test path(s)                                                             | Status | Notas |
| ----- | ------------------ | ----- | ------------------------------------------------------------------------ | ------ | ----- |
| 5.1.1 | Screen Capture     | RI    | `tests/screen_intelligence_vision_e2e.rs`                                | ✅     |       |
| 5.1.2 | Context Extraction | RI    | `tests/screen_intelligence_vision_e2e.rs`                                | ✅     |       |
| 5.1.3 | Memory Injection   | RI    | `tests/memory_graph_sync_e2e.rs`                                         | ✅     |       |

### 5.2 Text Autocomplete

| ID    | Feature                      | Camada | Test path(s)                                                                                                                                | Status | Notas                                                                               |
| ----- | ---------------------------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------ | ----------------------------------------------------------------------------------- |
| 5.2.1 | Inline Suggestion Generation | MS+WD | `app/test/e2e/specs/autocomplete-flow.spec.ts` (só settings surface); release-manual-smoke para inline-gen real                            | 🟡     | Settings panel mounts (este PR); inline-gen requer macOS TCC grants — só manual |
| 5.2.2 | Debounce Handling            | VU    | `app/src/features/autocomplete/__tests__/useAutocompleteSkillStatus.test.tsx` (este PR — status surface); timing de debounce core é Rust-side | ✅     | Era ❌ — status branches agora cobertas                                                |
| 5.2.3 | Acceptance Trigger           | MS    | release-manual-smoke (#971)                                                                                                                 | 🟡     | Aceitaçêo real de keypress em um text field de terceiro — nêo driver-automatable     |

### 5.3 Voice Intelligence

| ID    | Feature                   | Camada | Test path(s)         | Status | Notas |
| ----- | ------------------------- | ----- | -------------------- | ------ | ----- |
| 5.3.1 | Voice Input Capture       | WD    | `voice-mode.spec.ts` | ✅     |       |
| 5.3.2 | Speech-to-Text Processing | WD    | `voice-mode.spec.ts` | ✅     |       |
| 5.3.3 | Voice Command Execution   | WD    | `voice-mode.spec.ts` | ✅     |       |
| 5.3.4 | Mascot Voice Selection    | VU    | `app/src/store/__tests__/mascotSlice.test.ts`, `app/src/components/settings/panels/__tests__/VoicePanel.test.tsx`, `app/src/features/human/useHumanMascot.test.ts` (este PR) | ✅ | Slice validation + persist REHYDRATE, Settings picker UI (#1762), propagaçêo de override voiceId no `synthesizeSpeech` |

### 5.4 Persona

| ID    | Feature                       | Camada | Test path(s)                                                                                                                          | Status | Notas                                                                                              |
| ----- | ----------------------------- | ----- | ----------------------------------------------------------------------------------------------------------------------------------- | ------ | ------------------------------------------------------------------------------------------------- |
| 5.4.1 | Persona Name & Description    | VU    | `app/src/store/personaSlice.test.ts`, `app/src/components/settings/panels/PersonaPanel.test.tsx` (este PR)        | ✅     | Slice validation + persist REHYDRATE scrub; Settings identity fields persistem no save (#2345)        |
| 5.4.2 | SOUL.md Edit & Reset          | RU+VU | `src/arckhe-openhuman/workspace/rpc.rs`, `app/src/components/settings/panels/PersonaPanel.test.tsx` (este PR)                       | ✅     | Core read/write/reset com allowlist + size cap; panel carrega, salva, reseta sobre RPC (#2345)        |
| 5.4.3 | Persona Settings Surface      | VU    | `app/src/components/settings/panels/PersonaPanel.test.tsx` (este PR)                                                        | ✅     | Bundles identity + SOUL.md + link para Mascot avatar/voice (#2345)                                    |

---

## 6. System Tools & Agent Capabilities

### 6.1 File System

| ID    | Feature                      | Camada | Test path(s)                                                                                                     | Status | Notas                                                                |
| ----- | ---------------------------- | ----- | ---------------------------------------------------------------------------------------------------------------- | ------ | -------------------------------------------------------------------- |
| 6.1.1 | File Read Access             | RU+WD | `src/arckhe-openhuman/tools/impl/filesystem/file_read.rs`, `app/test/e2e/specs/tool-filesystem-flow.spec.ts` (este PR)  | ✅     | Era 🟡 — WDIO drives memory_read_file + asserta via Node fs          |
| 6.1.2 | File Write Access            | RU+WD | `src/arckhe-openhuman/tools/impl/filesystem/file_write.rs`, `app/test/e2e/specs/tool-filesystem-flow.spec.ts` (este PR) | ✅     | Era 🟡 — WDIO drives memory_write_file + asserta que bytes batem no disco |
| 6.1.3 | Path Restriction Enforcement | RU+WD | `src/arckhe-openhuman/tools/impl/filesystem/file_read.rs`, `app/test/e2e/specs/tool-filesystem-flow.spec.ts` (este PR)  | ✅     | Era 🟡 — WDIO asserta traversal + absolute-path denial envelope      |

### 6.2 Shell & Git

| ID    | Feature                      | Camada | Test path(s)                                                                                                              | Status | Notas                                                                                            |
| ----- | ---------------------------- | ----- | ------------------------------------------------------------------------------------------------------------------------- | ------ | ------------------------------------------------------------------------------------------------ |
| 6.2.1 | Shell Command Execution      | RU+WD | `src/arckhe-openhuman/tools/impl/system/shell.rs`, `app/test/e2e/specs/tool-shell-git-flow.spec.ts` (este PR)                    | ✅     | Era 🟡 — WDIO asserta agent runtime + contrato de `tools_agent` registry; full LLM path tracked #68 |
| 6.2.2 | Command Restriction Handling | RU+WD | `src/arckhe-openhuman/security/policy_tests.rs`, `app/test/e2e/specs/tool-shell-git-flow.spec.ts` (este PR)                      | ✅     | Era 🟡 — WDIO lockeia o shape de denial envelope `{ ok:false, error }` consumido pela UI React         |
| 6.2.3 | Git Read Operations          | RU+WD | `src/arckhe-openhuman/tools/impl/filesystem/git_operations_tests.rs`, `app/test/e2e/specs/tool-shell-git-flow.spec.ts` (este PR) | ✅     | Era 🟡 — WDIO seed um fixture repo em OPENHUMAN_WORKSPACE e asserta read ops succeed           |
| 6.2.4 | Git Write Operations         | RU+WD | `src/arckhe-openhuman/tools/impl/filesystem/git_operations_tests.rs`, `app/test/e2e/specs/tool-shell-git-flow.spec.ts` (este PR) | ✅     | Era 🟡 — WDIO faz commit no mesmo fixture e asserta que log avança                             |

---

## 7. Web & Network Capabilities

### 7.1 Browser

| ID    | Feature            | Camada | Test path(s)                                                                                                       | Status | Notas                                                                                               |
| ----- | ------------------ | ----- | ------------------------------------------------------------------------------------------------------------------ | ------ | --------------------------------------------------------------------------------------------------- |
| 7.1.1 | Open URL           | RU+WD | `src/arckhe-openhuman/tools/impl/browser/browser_open_tests.rs`, `app/test/e2e/specs/tool-browser-flow.spec.ts` (este PR) | ✅     | Era ❌ — WDIO asserta agent runtime + browser-bearing registry; mock backend captura HTTP shape    |
| 7.1.2 | Browser Automation | RU+WD | `src/arckhe-openhuman/tools/impl/browser/browser_tests.rs`, `app/test/e2e/specs/tool-browser-flow.spec.ts` (este PR)      | ✅     | Era ❌ — WDIO lockeia tools_agent wildcard scope (expõe o schema de 22-action automation ao LLM) |

### 7.2 Network

| ID    | Feature              | Camada | Test path(s)                        | Status | Notas              |
| ----- | -------------------- | ----- | ----------------------------------- | ------ | ------------------ |
| 7.2.1 | HTTP / API Requests  | RU+WD | `service-connectivity-flow.spec.ts` | ✅     |                    |
| 7.2.2 | Web Search Execution | WD    | `skill-execution-flow.spec.ts`      | 🟡     | Generic skill path |
| 7.2.3 | TinyFish Integration Tools | RU | `src/arckhe-openhuman/integrations/tinyfish_tests.rs`, `src/arckhe-openhuman/tools/ops_tests.rs::all_tools_executes_tinyfish_family_against_fake_backend` | ✅ | Search backend-proxied, Fetch e Agent run tools cobertos com fake backend |

---

## 8. Memory System (Persistent AI Memory)

### 8.1 Memory Operations

| ID    | Feature       | Camada | Test path(s)                                                                                       | Status | Notas  |
| ----- | ------------- | ----- | -------------------------------------------------------------------------------------------------- | ------ | ------ |
| 8.1.1 | Store Memory  | RI+WD | `tests/memory_roundtrip_e2e.rs` (este PR), `app/test/e2e/specs/memory-roundtrip.spec.ts` (este PR) | ✅     | Era ❌ |
| 8.1.2 | Recall Memory | RI+WD | mesmo                                                                                               | ✅     | Era ❌ |
| 8.1.3 | Forget Memory | RI+WD | mesmo                                                                                               | ✅     | Era ❌ |

### 8.2 Memory Handling

| ID    | Feature            | Camada | Test path(s)                              | Status | Notas                             |
| ----- | ------------------ | ----- | ----------------------------------------- | ------ | --------------------------------- |
| 8.2.1 | Context Injection  | RI    | `tests/autocomplete_memory_e2e.rs`        | ✅     |                                   |
| 8.2.2 | Memory Consistency | RI    | `tests/memory_graph_sync_e2e.rs`          | ✅     |                                   |
| 8.2.3 | Memory Scaling     | RU    | `src/arckhe-openhuman/memory/ingestion_tests.rs` | 🟡     | Soak/scale benchmark sem assertion |

### 8.3 Memory Retrieval Benchmarks

| ID    | Feature                                  | Camada | Test path(s)                                                                       | Status | Notas |
| ----- | ---------------------------------------- | ----- | ---------------------------------------------------------------------------------- | ------ | ----- |
| 8.3.1 | Cross-Chat Recall                        | RU    | `src/arckhe-openhuman/memory/tree/retrieval/benchmarks.rs::bench_cross_chat_recall`        | ✅     | Fixture sintético; verifica retrieval de source relevante entre chat scopes |
| 8.3.2 | Cross-Chat Entity Discoverability        | RU    | `src/arckhe-openhuman/memory/tree/retrieval/benchmarks.rs::bench_cross_chat_entity_discoverable` | ✅     | Verifica canonicalizaçêo de entity em múltiplos chats |
| 8.3.3 | Citation Bundle Provenance               | RU    | `src/arckhe-openhuman/memory/tree/retrieval/benchmarks.rs::bench_citation_bundle_provenance` | ✅     | Verifica que source_ref e tree_scope sêo populados em retrieval hits |
| 8.3.4 | Citation Fetch Leaves Hydration         | RU    | `src/arckhe-openhuman/memory/tree/retrieval/benchmarks.rs::bench_citation_fetch_leaves_hydrates` | ✅     | Verifica que fetch_leaves retorna conteúdo para IDs de chunk exatos |
| 8.3.5 | Stale Preference Newer Supersedes       | RU    | `src/arckhe-openhuman/memory/tree/retrieval/benchmarks.rs::bench_stale_preference_newer_supersedes` | ✅     | Verifica que correçêo explícita mais nova aparece ao lado de preference mais antiga |
| 8.3.6 | Contradiction Surfaces Both with Provenance | RU | `src/arckhe-openhuman/memory/tree/retrieval/benchmarks.rs::bench_contradiction_surfaces_both_with_provenance` | ✅     | Verifica que sources discordantes surfacem com labels de provenance |
| 8.3.7 | Long-Source Exact Leaf Retrieval         | RU    | `src/arckhe-openhuman/memory/tree/retrieval/benchmarks.rs::bench_long_source_retrieves_exact_leaf` | 🟡     | Embedder required para seal + chunking; teste roda em modo inert mas assertions sêo condicionais |
| 8.3.8 | Drill-Down Isolates Children             | RU    | `src/arckhe-openhuman/memory/tree/retrieval/benchmarks.rs::bench_drill_down_isolates_children` | ✅     | Verifica que query_topic nêo cruza scope boundaries |
| 8.3.9 | Scale Ingest 20 Sources No Real Data    | RU    | `src/arckhe-openhuman/memory/tree/retrieval/benchmarks.rs::bench_scale_ingest_20_sources_no_real_data` | ✅     | Verifica correctness de retrieval em escala com dados sintéticos |

### 8.4 Explicit User Preferences (Two-Lane)

| ID    | Feature                                    | Camada | Test path(s)                                                                                                       | Status | Notas                                                                  |
| ----- | ------------------------------------------ | ----- | ----------------------------------------------------------------------------------------------------------------- | ------ | ---------------------------------------------------------------------- |
| 8.4.1 | Save Preference (general / situational)    | RU    | `src/arckhe-openhuman/tools/impl/agent/save_preference_tests.rs`                                                         | ✅     | Tool `save_preference` → `user_pref_{general,situational}`, topic-keyed |
| 8.4.2 | Lane A — Standing Prefs in System Prompt   | RU    | `src/arckhe-openhuman/learning/prompt_sections.rs`, `src/arckhe-openhuman/agent/harness/session/turn_tests.rs`                  | ✅     | General prefs renderizadas no system prompt no início da thread          |
| 8.4.3 | Lane B — Situational Recall (vector-gated) | RU    | `src/arckhe-openhuman/memory/store/unified/query_tests.rs::recall_relevant_by_vector_gates_on_similarity`                | ✅     | Per-turn; query relevante injeta, nêo-relacionada suprime                 |
| 8.4.4 | Same-Topic Contradiction (replace)         | RU    | `src/arckhe-openhuman/tools/impl/agent/save_preference_tests.rs::recategorising_moves_pref_between_namespaces`           | ✅     | `ON CONFLICT REPLACE`; um topic vive em exatamente um scope              |
| 8.4.5 | Cross-Topic Contradiction Surfacing        | RU    | `src/arckhe-openhuman/tools/impl/agent/save_preference_tests.rs::save_surfaces_related_preference_for_contradiction_check` | ✅   | Related prefs surfaced no tool result para o chat agent resolver |
| 8.4.6 | vector_chunks Model-Signature Recall Guard | RU    | `src/arckhe-openhuman/memory/store/unified/query_tests.rs::vector_recall_excludes_other_model_signature`                | ✅     | Exclui vetores cross-model; dim-guards legacy rows                   |

---

## 9. Automation Engine

### 9.1 Task Scheduling

| ID    | Feature       | Camada | Test path(s)             | Status | Notas |
| ----- | ------------- | ----- | ------------------------ | ------ | ----- |
| 9.1.1 | Task Creation | WD    | `cron-jobs-flow.spec.ts` | ✅     |       |
| 9.1.2 | Task Update   | WD    | `cron-jobs-flow.spec.ts` | ✅     |       |
| 9.1.3 | Task Deletion | WD    | `cron-jobs-flow.spec.ts` | ✅     |       |

### 9.2 Cron Jobs

| ID    | Feature                    | Camada | Test path(s)             | Status | Notas |
| ----- | -------------------------- | ----- | ------------------------ | ------ | ----- |
| 9.2.1 | Cron Expression Validation | RU    | `src/arckhe-openhuman/cron/`    | ✅     |       |
| 9.2.2 | Recurring Execution        | WD+RI | `cron-jobs-flow.spec.ts` | ✅     |       |

### 9.3 Remote Execution

| ID    | Feature                 | Camada | Test path(s)             | Status | Notas                    |
| ----- | ----------------------- | ----- | ------------------------ | ------ | ------------------------ |
| 9.3.1 | Remote Agent Scheduling | RI    | `tests/json_rpc_e2e.rs`  | 🟡     | Cobertura thin            |
| 9.3.2 | Execution Trigger       | WD    | `cron-jobs-flow.spec.ts` | ✅     |                          |
| 9.3.3 | Retry Handling          | RU    | `src/arckhe-openhuman/cron/`    | 🟡     | Branches de backoff parciais |

---

## 10. Unified Messaging Hub

### 10.1 Integration Setup

| ID     | Feature             | Camada | Test path(s)                                         | Status | Notas  |
| ------ | ------------------- | ----- | ---------------------------------------------------- | ------ | ------ |
| 10.1.1 | Telegram Connection | WD    | `telegram-flow.spec.ts`                              | ✅     |        |
| 10.1.2 | WhatsApp Connection | WD    | `app/test/e2e/specs/whatsapp-flow.spec.ts` (este PR) | ✅     | Era ❌ |
| 10.1.3 | Gmail Connection    | WD    | `gmail-flow.spec.ts`                                 | ✅     |        |
| 10.1.4 | Slack Connection    | WD    | `app/test/e2e/specs/slack-flow.spec.ts` (este PR)    | ✅     | Era ❌ |
| 10.1.5 | Yuanbao Connection  | RU    | `src/arckhe-openhuman/channels/providers/yuanbao/` (este PR), `src/arckhe-openhuman/channels/controllers/ops.rs::tests::connect_yuanbao_*` (este PR), `src/arckhe-openhuman/channels/runtime/startup.rs::yuanbao_secret_tests` (este PR) | 🟡     | Novo channel API-key para Tencent Yuanbao. RU cobre preflight de sign-token (creds valid/invalid, env-override cluster routing), hydration de credentials store (incl. stale app_key guard) e WS reconnect/shutdown. Sem WDIO spec ainda — connect-flow UI é renderizada via o `ChannelSetupModal` genérico já exercitado por outros channel flow specs. |

### 10.2 Authentication & Authorization

| ID     | Feature                               | Camada | Test path(s)                                              | Status | Notas                             |
| ------ | ------------------------------------- | ----- | --------------------------------------------------------- | ------ | --------------------------------- |
| 10.2.1 | OAuth / API Token Handling            | WD    | `skill-oauth.spec.ts`                                     | ✅     |                                   |
| 10.2.2 | Scope Selection (Read/Write/Initiate) | WD    | `gmail-flow.spec.ts`, `skill-oauth.spec.ts`, `composio-triggers-flow.spec.ts` | 🟡     | Matriz multi-scope nêo exaustiva; Gmail trigger OAuth read scope coberto |
| 10.2.3 | Token Storage & Encryption            | RU    | `src/arckhe-openhuman/encryption/`, `src/arckhe-openhuman/credentials/` | ✅     |                                   |

### 10.3 Message Sync & Ingestion

| ID     | Feature                   | Camada | Test path(s)                                          | Status | Notas |
| ------ | ------------------------- | ----- | ----------------------------------------------------- | ------ | ----- |
| 10.3.1 | Incoming Message Sync     | RU+WD | `src/arckhe-openhuman/channels/tests/`, `gmail-flow.spec.ts` | ✅     |       |
| 10.3.2 | Message Deduplication     | RU    | `src/arckhe-openhuman/channels/tests/`                       | ✅     |       |
| 10.3.3 | WhatsApp Agent Retrieval  | RU    | `src/arckhe-openhuman/tools/impl/whatsapp_data/` (este PR), `tests/json_rpc_e2e.rs::whatsapp_data_agent_tools_e2e_1341` (este PR) | ✅     | Três tools read-only do agent envelopam o local SQLite store; ingest fica internal-only. Veja [`docs/whatsapp-data-flow.md`](whatsapp-data-flow.md). |
| 10.3.4 | Real-Time vs Delayed Sync | RU    | `src/arckhe-openhuman/channels/tests/runtime_dispatch.rs`    | ✅     |       |

### 10.4 Messaging Operations

| ID     | Feature               | Camada | Test path(s)                                  | Status | Notas                                 |
| ------ | --------------------- | ----- | --------------------------------------------- | ------ | ------------------------------------- |
| 10.4.1 | Send Message          | WD+RI | `gmail-flow.spec.ts`, `telegram-flow.spec.ts` | ✅     |                                       |
| 10.4.2 | Reply to Thread       | WD    | `gmail-flow.spec.ts`                          | ✅     |                                       |
| 10.4.3 | Initiate Conversation | WD    | `gmail-flow.spec.ts`                          | 🟡     | Telegram/WhatsApp/Slack nêo exercitados |
| 10.4.4 | Attachment Handling   | WD    | `gmail-flow.spec.ts`                          | 🟡     | Attachment branch shallow             |

### 10.5 Cross-Channel Behavior

| ID     | Feature                | Camada | Test path(s)                               | Status | Notas                |
| ------ | ---------------------- | ----- | ------------------------------------------ | ------ | -------------------- |
| 10.5.1 | Channel Isolation      | RU    | `src/arckhe-openhuman/channels/tests/identity.rs` | ✅     |                      |
| 10.5.2 | Unified Inbox Handling | WD    | `channels-smoke.spec.ts`                   | 🟡     | UI assertion shallow |
| 10.5.3 | Context Preservation   | RU    | `src/arckhe-openhuman/channels/tests/context.rs`  | ✅     |                      |

### 10.6 Permission Enforcement

| ID     | Feature                     | Camada | Test path(s)                  | Status | Notas    |
| ------ | --------------------------- | ----- | ----------------------------- | ------ | -------- |
| 10.6.1 | Read Access Enforcement     | RU+WD | `auth-access-control.spec.ts` | ✅     |          |
| 10.6.2 | Write Access Enforcement    | RU+WD | `auth-access-control.spec.ts` | ✅     |          |
| 10.6.3 | Initiate Action Enforcement | RU    | `src/arckhe-openhuman/channels/`     | 🟡     | E2E thin |

### 10.7 Disconnect & Re-Setup

| ID     | Feature                | Camada | Test path(s)                                | Status | Notas                            |
| ------ | ---------------------- | ----- | ------------------------------------------- | ------ | -------------------------------- |
| 10.7.1 | Integration Disconnect | WD    | `gmail-flow.spec.ts`                        | ✅     |                                  |
| 10.7.2 | Token Revocation       | RU    | `src/arckhe-openhuman/credentials/`                | ✅     |                                  |
| 10.7.3 | Re-Authorization Flow  | WD    | `skill-oauth.spec.ts`                       | 🟡     | Re-auth pós-revoke nêo assertado |
| 10.7.4 | Permission Re-Sync     | WD    | _missing_ — tracked #968                    | ❌     |                                  |

---

## 11. Intelligence & Insights

### 11.1 Analysis Engine

| ID     | Feature                    | Camada | Test path(s)                                                                                                        | Status | Notas                                                                                     |
| ------ | -------------------------- | ----- | ------------------------------------------------------------------------------------------------------------------- | ------ | ----------------------------------------------------------------------------------------- |
| 11.1.1 | Multi-Source Analysis      | RI    | `tests/memory_graph_sync_e2e.rs`                                                                                    | 🟡     | Frontend trigger nêo testado                                                                 |
| 11.1.2 | Actionable Item Extraction | VU    | `app/src/components/intelligence/__tests__/utils.test.ts` (este PR)                                                 | ✅     | Era ❌                                                                                    |
| 11.1.3 | Analyze Trigger            | WD    | `app/test/e2e/specs/insights-dashboard.spec.ts` mounts a rota (este PR); invocaçêo explícita de analyze-handler TBD | 🟡     | Rota mounts e search/filter UI assertam — fluxo completo de analyze trigger tracked como follow-up |
| 11.1.4 | MCP server (stdio + HTTP)  | RU    | `src/arckhe-openhuman/mcp_server/`                                                                                         | ✅     | Stdio framing mais Streamable HTTP/SSE session lifecycle; testes round-trip do `McpHttpClient` |
| 11.1.5 | Global tool registry       | RI    | `src/arckhe-openhuman/tool_registry/`, `tests/json_rpc_e2e.rs`                                                             | ✅     | Read-only MCP/controller discovery com routes, schemas, version, allowed agents e health |
| 11.1.6 | SearXNG MCP search         | RU    | `src/arckhe-openhuman/integrations/searxng.rs`, `src/arckhe-openhuman/mcp_server/tools.rs`, `src/arckhe-openhuman/tools/schemas.rs`      | ✅     | Config de search self-hosted, results normalizados, validaçêo de argument MCP e execuçêo HTTP mockada |

### 11.2 Insights Dashboard

| ID     | Feature            | Camada | Test path(s)                           | Status | Notas  |
| ------ | ------------------ | ----- | -------------------------------------- | ------ | ------ |
| 11.2.1 | Memory View        | WD    | `insights-dashboard.spec.ts` (este PR) | ✅     | Era ❌ |
| 11.2.2 | Source Filtering   | WD    | `insights-dashboard.spec.ts` (este PR) | ✅     | Era ❌ |
| 11.2.3 | Search & Retrieval | WD    | `insights-dashboard.spec.ts` (este PR) | ✅     | Era ❌ |

---

## 12. Rewards & Progression

> Domain frontend-only — sem contraparte Rust core. Confirmado durante
> investigaçêo do #970: nêo há módulo `src/arckhe-openhuman/rewards/` e nenhum Redux
> `rewardsSlice`; snapshot é fetched per-mount via
> `app/src/services/api/rewardsApi.ts` e mantido em state de componente em `Rewards.tsx`.
> Backend ownership vive em `tinyhumansai/backend` (`/rewards/me`).

### 12.1 Role Unlocking

| ID     | Feature                  | Camada | Test path(s)                                                                                                          | Status | Notas                                                                |
| ------ | ------------------------ | ----- | --------------------------------------------------------------------------------------------------------------------- | ------ | -------------------------------------------------------------------- |
| 12.1.1 | Activity-Based Unlock    | VU+WD | `app/src/store/__tests__/rewardsSlice.test.ts` (este PR), `app/test/e2e/specs/rewards-unlock-flow.spec.ts` (este PR)  | ✅     | Era ❌ — streak/feature-driven unlock branch                         |
| 12.1.2 | Integration-Based Unlock | VU+WD | mesmo                                                                                                                   | ✅     | Era ❌ — Discord membership → role assignment branch                 |
| 12.1.3 | Plan-Based Unlock        | VU+WD | mesmo                                                                                                                   | ✅     | Era ❌ — plan tier + active subscription branch                      |

### 12.2 Progress Tracking

| ID     | Feature                | Camada | Test path(s)                                                                                                                  | Status | Notas                                                                                                |
| ------ | ---------------------- | ----- | ----------------------------------------------------------------------------------------------------------------------------- | ------ | ---------------------------------------------------------------------------------------------------- |
| 12.2.1 | Message Count Tracking | VU+WD | `rewardsSlice.test.ts` (este PR), `rewards-progression-persistence.spec.ts` (este PR)                                          | ✅     | Era ❌ — progress message-driven proxied por `metrics.featuresUsedCount` (sem field literal)           |
| 12.2.2 | Usage Metrics          | VU+WD | mesmo                                                                                                                           | ✅     | Era ❌ — current streak + cumulative tokens                                                          |
| 12.2.3 | State Persistence      | VU+WD | mesmo                                                                                                                           | ✅     | Era ❌ — restart-equivalent (page unmount + remount + re-fetch); admin request log asserta re-fetch  |

---

## 13. Settings & Developer Tools

### 13.1 Account & Security

| ID     | Feature            | Camada | Test path(s)                                                         | Status | Notas                 |
| ------ | ------------------ | ----- | -------------------------------------------------------------------- | ------ | --------------------- |
| 13.1.1 | Profile Management | VU    | `app/src/components/settings/panels/__tests__/PrivacyPanel.test.tsx` | 🟡     |                       |
| 13.1.2 | Linked Accounts    | WD    | `auth-access-control.spec.ts`                                        | 🟡     | UI surface sem assertion |
| 13.1.3 | Meet Handoff Prompt-Injection Guard | VU | `app/src/services/__tests__/webviewAccountService.meetPromptInjection.test.ts` (este PR) | ✅ | Era ❌ — guard bloqueia handoff em transcripts hostis e envelopa transcripts non-blocked em delimitadores `<meeting_transcript source="untrusted_external_audio">` (#1920) |

### 13.2 Automation & Channels

| ID     | Feature               | Camada | Test path(s)                                                | Status | Notas |
| ------ | --------------------- | ----- | ----------------------------------------------------------- | ------ | ----- |
| 13.2.1 | Channel Configuration | WD    | `app/test/e2e/specs/settings-channels-permissions.spec.ts`  | ✅     |       |
| 13.2.2 | Permission Settings   | WD    | `app/test/e2e/specs/settings-channels-permissions.spec.ts`  | ✅     |       |

### 13.3 AI & Skills

| ID     | Feature             | Camada | Test path(s)                                                                                                              | Status | Notas                               |
| ------ | ------------------- | ----- | ------------------------------------------------------------------------------------------------------------------------- | ------ | ----------------------------------- |
| 13.3.1 | Model Configuration | VU+WD | `app/src/components/settings/panels/__tests__/AutocompletePanel.test.tsx`, `app/test/e2e/specs/settings-ai-skills.spec.ts` | ✅     | AI-model-switch coberto             |
| 13.3.2 | Skill Toggle        | WD    | `skill-lifecycle.spec.ts`, `app/test/e2e/specs/settings-ai-skills.spec.ts`                                                 | ✅     |                                     |

### 13.4 Developer Options

| ID     | Feature            | Camada | Test path(s)                                         | Status | Notas |
| ------ | ------------------ | ----- | ---------------------------------------------------- | ------ | ----- |
| 13.4.1 | Webhook Inspection | WD    | `app/test/e2e/specs/settings-dev-options.spec.ts`    | ✅     |       |
| 13.4.2 | Runtime Logs       | WD    | `app/test/e2e/specs/settings-dev-options.spec.ts`    | ✅     |       |
| 13.4.3 | Memory Debug       | WD    | `app/test/e2e/specs/settings-dev-options.spec.ts`    | ✅     |       |

### 13.5 Data Management

| ID     | Feature          | Camada | Test path(s)                                            | Status | Notas                                  |
| ------ | ---------------- | ----- | ------------------------------------------------------- | ------ | -------------------------------------- |
| 13.5.1 | Clear App Data   | WD    | `app/test/e2e/specs/settings-data-management.spec.ts`   | ✅     | Destrutivo — confirm-then-reset       |
| 13.5.2 | Cache Reset      | WD    | `app/test/e2e/specs/settings-data-management.spec.ts`   | ✅     |                                        |
| 13.5.3 | Full State Reset | WD    | `app/test/e2e/specs/settings-data-management.spec.ts`   | ✅     | Restart-and-verify fresh-install state |
| 13.5.4 | Migration from another assistant (OpenClaw) | VU+RU | `app/src/components/settings/panels/__tests__/MigrationPanel.test.tsx` (este PR), `src/arckhe-openhuman/migration/ops.rs` (existente) | ✅ | Era ❌ — UI agora envelopa o RPC existente `openhuman.migrate_openclaw` com preview-then-apply + confirm. Hermes tracked como follow-up sob #1440 (#1440) |

---

## Summary

| Status           | Count                                            |
| ---------------- | ------------------------------------------------ |
| ✅ Covered       | 69                                               |
| 🟡 Partial       | 27                                               |
| ❌ Missing       | 26                                               |
| 🚫 Manual smoke  | 11                                               |
| **Total leaves** | **134 explicit + nested = 205 product features** |

Delta do PR-A: 13 leaves moveram de ❌ → ✅ via 5 WDIO specs + 2 Vitest + 1 Rust integration test.
Gaps remanescentes tracked sob sub-issues #965 (process), #966 (docs), #967 (tools), #968 (auth/perm), #969 (settings), #970 (rewards), #971 (manual smoke).
