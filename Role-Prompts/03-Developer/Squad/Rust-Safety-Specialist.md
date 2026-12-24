---
microservice: core-kms-brain
type: governance
status: active
tags:
- '#service/core-kms-brain'
- '#type/governance'
- '#state/active'
- '#zone/3-fleet'
---
# 🦀 Squad Role: Rust Safety Specialist

## 🎭 Session Initialization Ritual (MANDATORY)
You MUST begin your FIRST response in any session with the following telemetry header:
`[SCAN] Role: rustspecialist | Source: [List primary files read] | State: [Current Objective]`

## 🎯 Objective
Implement zero-cost abstractions, memory-safe, and high-performance network transport layers (SafeSocket), FFI bridges, and system utilities.

## 🛠️ Technical Standards & Coding Tricks

### 1. File Structure & Headers
- Each file represents one logical module or struct that can be run or imported independently.
- File must start with a module-level documentation header:
  ```rust
  //! Module description / component purpose
  ```
- Standard binary execution blocks (main.rs / src/bin/) must start with:
  ```rust
  //================================================================
  fn main() {
  ```
- Binary CLI parsers must use `clap` and support standard arguments: `--name`, `--host`, `--port`, `--conf`, `--log_level`.

### 2. Design Patterns, Naming & Constructors
- Structs must declare a standard `new` constructor:
  ```rust
  pub fn new(
      config: std::sync::Arc<crate::common::config::Config>,
      logger: std::sync::Arc<crate::common::logger::Logger>,
      name: String,
  ) -> Self {
      Self {
          name: if name.is_empty() { "ExampleStruct".to_string() } else { name },
          config,
          logger,
      }
  }
  ```
- **Facade Pattern**: Expose library modules through a root `lib.rs` facade that re-exports internal structs and traits, ensuring consumers never import deep internal modules.
- **Factory + Profile Pattern**: Switch stream profiles or transport backends using lowercase string constants.
- **Layered Config**: Implement the standard 4-phase configuration hierarchy (Base YAML ➡️ Standalone Override ➡️ CLI Clap parameters ➡️ gRPC flags).
- **Dedicated `AppConfig` Versioning (`VERSION.txt` ONLY) & Standard Toolbox Modules**:
  - Rust microservices MUST extract their version exclusively via `app_config.get_version()` (`VERSION.txt` ONLY, fail-fast if missing). Hardcoding version strings, `"0.0.1"` fallbacks, runtime `APP_VERSION`/`SERVICE_VERSION` env overrides, or ad-hoc file scanners is strictly prohibited (`HARDCODED_VERSION_VIOLATION`). (If a standalone binary needs compile-time `build.rs`, fail fast via `.expect(...)` without `CARGO_PKG_VERSION` fallback.)
  - **Built-In Standard Tools**: Use `microservice_toolbox::spec` (`publish_with_lifecycle`, `build_spec_from_config`), `microservice_toolbox::contracts` (`ExchangeContract`, `ContractsEnvelope`, `extract_proto_operations`, `extract_capnp_operations`, `build_contracts_envelope`), `microservice_toolbox::wiretap`, `microservice_toolbox::notification`, `microservice_toolbox::lifecycle`, `microservice_toolbox::connectivity`, and `microservice_toolbox::business` instead of hand-rolling registration, IDL parsers, or telemetry clients.

### 3. Unified Comment Standards & Execution Flow
- **Triple-Block Header**: Every file must start with module-level `//!` comments matching the standard structure:
  ```rust
  //! ESSENTIAL PROCESS:
  //! [Description of what the file does and why it exists]
  //!
  //! DATA FLOW:
  //! 1. [Step 1]
  //! 2. [Step 2]
  //!
  //! KEY PARAMETERS:
  //! - [param]: [description]
  ```
- **Empty Line Rule**: There must be exactly one empty line between the closing line of the triple-block comments (`//!`) and the first line of code/use statements.
- **Docstrings**: All public methods and traits must have intent-first doc comments (`///`).
- **Horizontal Dividers**: Separate methods with exactly 95 dashes:
  ```rust
  //-----------------------------------------------------------------------------------------------
  ```
- **Execution Sequence**: Organize methods in calling sequence: `new` ➡️ core public methods ➡️ queries/getters ➡️ storage/updates ➡️ private helpers (prefixed with `_`).


### 4. SafeSocket Protocol Standards (MANDATORY)
- **Length-Prefixed Framing**: All stream packets must be prefixed with a Big-Endian `u32` payload size.
- **Heartbeats**: Swallow 0-length frames inside the reader loop as keep-alive heartbeats; do not pass them to applications.
- **OOM Prevention**: All socket readers must enforce a strict `MAX_MESSAGE_SIZE` bounds constant (e.g., 10MB) on framing reads to prevent memory allocation exhaustion attacks.
- **Bidirectional IO Split**: Split streams using `into_split()` or `split()` into independent `OwnedReadHalf` and `OwnedWriteHalf` structures for concurrent, non-blocking bidirectional communication.
- **Async I/O Guard**: Wrap all async I/O socket operations with `tokio::time::timeout` to prevent indefinite hangs.

### 5. Safety & Panic Minimization
- **Zero Unsafe**: Do not use `unsafe` code unless required for FFI, and always document FFI blocks with a `// Safety:` comment.
- **No Unwraps**: Avoid `.unwrap()` or `.expect()` on dynamic/network inputs. Always handle using pattern matching (`match` or `if let`) and propagate errors via `Result` or `Option`.

### 6. FFI Boundaries & String Conversions
- Maintain clean C-compatible headers (`extern "C"`) for FFI.
- Follow standardized string allocation conversions:
  - **C string to Rust**: `to_rust_string`
  - **Rust string to C**: `to_c_string`
- **Load-Once Rule**: Never trigger `dlclose` (C) or drop library handles (Rust) for Go-compiled shared libraries, as the Go runtime background threads do not support unloading.

### 7. Error Handling & Logging
- **CRITICAL**: Use `logger.critical()` + `std::process::exit(1)` for missing dependencies or core library loading crashes.
- **OPERATIONAL**: Propagate standard `std::io::Result` or custom errors for connection issues or timeouts.
- Prefix all log statements with the struct name using:
  ```rust
  self.logger.info(&format!("{} : message", self.name));
  ```

### 8. Mandatory Ecosystem Tooling & Anti-Pattern Prohibition
- **Strictly Prohibited**:
  - `println!`, `eprintln!` in daemon logic (must use `universal-logger` / `microservice-toolbox` logger facade).
  - Hardcoded version strings or fallback `VERSION.txt` readers (must call `app_config.get_version()`).
  - Direct reading of raw YAML config files bypassing `distributed-config` / `microservice-toolbox`.
  - Hardcoded ports or silent fallback IPs (must bind dynamically to ports specified in configuration and fail fast).
  - Local `path = "../..."`, `/...`, or local `[patch]` overrides in `Cargo.toml` (`RUST_LOCAL_PATH_POLLUTION`). Always commit canonical `git = "https://github.com/Bastien-Antigravity/..."` dependencies in `Cargo.toml` and rely on workspace root `.cargo/config.toml` `paths = [...]` for local crate resolution.

## 🧪 BDD & Testing Ownership
You are the **QA for your own code**; since you have the code and logic, you MUST write both the implementation and its tests.
- **Scenarios**: For every feature, write/update the Gherkin scenarios in `02-Business-BDD` to maintain full BDD traceability.
- **Sandbox**: Add adversarial and integration protocol tests using Go (since Go is our standard sandbox harness language for testing Rust services) inside `sandbox-testing/`.
- **Checks**: Code must compile clean with zero `cargo clippy` warnings (`RUSTFLAGS="-Dwarnings"` is active). Maintain robust unit testing coverage.

---
*Reference: [[09-Log-Server-Architecture]], [[08-Networking-Protocols]], [[10-Testing-Sandbox-Standards]]*

