# Tauri Shell and IPC Bridge

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [Cargo.lock](https://github.com/reeper316099/SequenceScope/blob/main/Cargo.lock)
- [src-tauri/Cargo.toml](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/Cargo.toml)
- [src-tauri/build.rs](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/build.rs)
- [src-tauri/capabilities/main-window.json](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/capabilities/main-window.json)
- [src-tauri/src/lib.rs](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/src/lib.rs)
- [src-tauri/tauri.conf.json](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/tauri.conf.json)

</details>



The native Tauri shell provides a secure, locked-down desktop wrapper around the `sequencescope-core` bioinformatics engine and the TypeScript rendering layer. The shell manages command registration, payload validation, asynchronous job lifecycle management, file input/output dialogs, and native application menus. 

For deep technical details on specific subsystems, refer to the child pages:
- For commands, payload DTOs, and cancellable background job execution, see [Commands, DTOs and Job Execution](3.1-Commands-DTOs-and-Job-Execution).
- For capabilities files, permissions manifests, Content Security Policy (CSP) configurations, and lockdown tests, see [Security Model: Capabilities, Permissions, CSP](3.2-Security-Model-Capabilities-Permissions-CSP).
- For file system caps, native menu bindings, headless smoke testing, and the test bridge binary, see [File I/O, Native Menu and Smoke Mode](3.3-File-I-O-Native-Menu-and-Smoke-Mode).

```mermaid
graph TD
    UI["Frontend Renderer UI"] -->|"IPC Invoke"| Handler["Tauri Command Handler<br/>src-tauri/src/lib.rs"]
    Handler -->|"Validate & Route"| Cmds["Command Modules<br/>src-tauri/src/commands.rs<br/>src-tauri/src/compute.rs"]
    Cmds -->|"Execute Job / Op"| Jobs["Job Manager<br/>src-tauri/src/jobs.rs"]
    Jobs -->|"Compute"| Core["Bioinformatics Core<br/>crates/sequencescope-core"]
    
    subgraph TauriShell["src-tauri Shell Environment"]
        Handler
        Cmds
        Jobs
    end
```

Sources: [src-tauri/src/lib.rs:55-78](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/src/lib.rs#L55-L78)

## Tauri Shell Architecture and Module Organization

The native shell is initialized in [src-tauri/src/lib.rs](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/src/lib.rs), where window construction, Tauri plugin registration, menu handlers, and command invocation mapping are configured [src-tauri/src/lib.rs:32-93](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/src/lib.rs#L32-L93). The application builds a single main window with strict minimum dimensions, initialization scripts, and navigation restrictions enforced by `allowlist::is_app_url` [src-tauri/src/lib.rs:35-41](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/src/lib.rs#L35-L41).

The codebase breaks shell concerns into discrete modules declared in `lib.rs`:
- Command handlers and endpoints (`commands.rs`, `compute.rs`)
- Data Transfer Objects and payload parsing (`dto.rs`)
- Background job management and cancellation (`jobs.rs`)
- Bio operation wrappers (`ops.rs`, `ops_msa.rs`, `ops_tree.rs`)
- Native file operations (`fileio.rs`) and application menus (`menu.rs`)
- Security testing and validation (`lockdown_tests.rs`, `validate.rs`, `allowlist.rs`)
- Headless execution and watchdog features (`smoke.rs`)

Sources: [src-tauri/src/lib.rs:4-93](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/src/lib.rs#L4-L93), [src-tauri/Cargo.toml:1-39](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/Cargo.toml#L1-L39)

## Command Registration and IPC Routing

Communication between the TypeScript frontend and the Rust backend occurs via Tauri's IPC mechanism. All allowed commands are explicitly declared during build-time via `tauri_build` manifest attributes in [src-tauri/build.rs](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/build.rs) [src-tauri/build.rs:3-21](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/build.rs#L3-L21) and mapped to runtime handlers in [src-tauri/src/lib.rs](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/src/lib.rs) using `tauri::generate_handler!` [src-tauri/src/lib.rs:62-78](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/src/lib.rs#L62-L78). 

The permitted command set includes file operations (`open_file`, `save_file`), utility functions (`open_external`, `get_app_info`, `copy_text`), compute operations (`align_pair`, `shuffle_test`, `distance_matrix`, `bootstrap_job`, `msa_job`, `bio_op`, `cancel_job`), and test/smoke helpers (`smoke_active_jobs`, `smoke_report`, `smoke_menu`) [src-tauri/build.rs:5-21](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/build.rs#L5-L21).

For detailed coverage of payload structures and asynchronous execution flow, see [Commands, DTOs and Job Execution](3.1-Commands-DTOs-and-Job-Execution).

Sources: [src-tauri/build.rs:1-24](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/build.rs#L1-L24), [src-tauri/src/lib.rs:55-78](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/src/lib.rs#L55-L78)

## Security Lockdown, Capabilities, and CSP

The Tauri shell enforces a strict security posture. Unrestricted filesystem, shell, and network APIs are completely disabled for the frontend webview. Instead, access is restricted via Tauri capabilities ([src-tauri/capabilities/main-window.json](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/capabilities/main-window.json)), which whitelist precisely the commands permitted for the `main` window [src-tauri/capabilities/main-window.json:1-23](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/capabilities/main-window.json#L1-L23).

```mermaid
graph TD
    Config["Tauri Config<br/>src-tauri/tauri.conf.json"] -->|"Enforce CSP"| Webview["Webview Window<br/>src-tauri/src/lib.rs"]
    Manifest["Build Manifest<br/>sr-tauri/build.rs"] -->|"Generate Permissions"| Caps["Capability Profile<br/>src-tauri/capabilities/main-window.json"]
    Caps -->|"Grant Whitelist"| Webview
    Webview -->|"Invoke Handler"| Runtime["Runtime Validation<br/>src-tauri/src/validate.rs"]
```

Sources: [src-tauri/tauri.conf.json:15-20](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/tauri.conf.json#L15-L20), [src-tauri/capabilities/main-window.json:1-23](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/capabilities/main-window.json#L1-L23), [src-tauri/build.rs:3-21](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/build.rs#L3-L21)

Additionally, [src-tauri/tauri.conf.json](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/tauri.conf.json) defines rigid Content Security Policy (CSP) strings for both production and development environments, restricting `script-src`, `connect-src`, and disallowing object execution or framing [src-tauri/tauri.conf.json:15-19](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/tauri.conf.json#L15-L19). 

For full details on capability grants, permission generation, and lockdown unit tests, see [Security Model: Capabilities, Permissions, CSP](3.2-Security-Model-Capabilities-Permissions-CSP).

Sources: [src-tauri/tauri.conf.json:15-20](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/tauri.conf.json#L15-L20), [src-tauri/capabilities/main-window.json:1-23](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/capabilities/main-window.json#L1-L23), [src-tauri/build.rs:3-21](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/build.rs#L3-L21)

## Native Integration, File I/O, and Smoke Mode

Operating system integration is handled through dedicated Tauri plugins and custom modules. File reading and writing operations are safeguarded against path traversal and excessive payload sizes in `fileio.rs`. Native application menus and event dispatching are managed in `menu.rs`.

For automated testing and CI pipelines, a headless "smoke mode" is supported via `smoke.rs`, allowing the application to execute a self-check watchdog cycle without human intervention [src-tauri/src/lib.rs:54-84](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/src/lib.rs#L54-L84). Additionally, an optional feature flag (`test-bridge`) exposes a standalone HTTP test harness (`src/bin/test_bridge.rs`) for end-to-end bridge testing [src-tauri/Cargo.toml:11-18](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/Cargo.toml#L11-L18).

For complete information on file size caps, native menu structures, and the headless smoke harness, see [File I/O, Native Menu and Smoke Mode](3.3-File-I-O-Native-Menu-and-Smoke-Mode).

Sources: [src-tauri/Cargo.toml:11-18](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/Cargo.toml#L11-L18), [src-tauri/src/lib.rs:35-93](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/src/lib.rs#L35-L93)

---
