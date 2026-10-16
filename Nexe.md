# Nexe Project Documentation

---

## 1. Project Overview, Problem Solved, & Current Status

### What Nexe Does

**Nexe** is a high-performance, cross-platform hybrid build system designed with a "KISS" (Keep It Simple, Stupid) philosophy. It features a dual-mode architecture:

* **Local Mode:** Uses a lightning-fast C++ and Go core that handles dependency tracking via a Directed Acyclic Graph (DAG), content-based file hashing, and quick local execution with zero cloud or container overhead.
* **Enterprise Mode:** Seamlessly scales into a distributed pipeline leveraging Apache BuildStream, gRPC Remote Execution APIs (REAPI), and Apache OpenDAL for cloud storage when projects grow beyond a single machine's capacity.

### The Problem It Solves

Traditional build systems force a painful tradeoff:

1. *Minimalist tools* (like basic Makefiles or shell scripts) are fast and easy to start with, but become unmaintainable spaghetti code as a project grows.
2. *Enterprise build engines* (like Bazel or complex CI/CD platforms) offer incredible sandboxing and remote caching, but require massive configuration overhead, heavyweight containers, and steep learning curves that crush small-project velocity.

Nexe solves this by introducing **SBL (Simple Build Language)**—a clean, human-readable domain-specific language that feels as simple as a script for small projects, but automatically transpiles into enterprise-grade configurations (`.bst` / `.conf` via Jinja2) when scale demands it.

### Current Status

* **Core Engine:** The core C++ performance engine handles Kahn’s algorithm for topological sorting and content-based file hashing.
* **DSL Parser:** Powered by low-level C tools (`Flex` and `Bison`) to tokenize and parse custom `.sbl` configuration files into an Abstract Syntax Tree.
* **Orchestration & CLI:** Initial Go-based CLI structures and Python integration bridges are established to link local execution with future enterprise backends.
* **Active Codebase:** ~350 lines of active, clean source code (excluding build and binary artifacts).

---

## 2. Roadmap

To help contributors see where they can fit in and contribute, Nexe's development is divided into three distinct phases:

### Phase 1: Local Performance & Core Engine (✅ Finished / In Progress)

* [x] **C++ Performance Core:** Topological sort (DAG) and Kahn's algorithm implementation.
* [x] **Content Hashing:** File-reading logic and caching keys.
* [x] **Custom DSL Parser:** Bison and Flex grammar rules for parsing `.sbl` configurations.
* [ ] **Go CLI & Concurrency:** Finalizing the command-line argument parser and concurrent local task dispatcher.

### Phase 2: Orchestration & Transpilation (🚧 Currently Being Built)

* [ ] **Python Orchestration Bridge:** Translating parsed SBL nodes into Jinja2 templates.
* [ ] **Enterprise Transpilation:** Automated generation of Apache BuildStream configuration files (`.bst`) when a project crosses defined file-count or complexity thresholds.
* [ ] **Integration Tests:** End-to-end testing scripts ensuring seamless data handoff between the Go CLI, C parser, and C++ execution engine.

### Phase 3: Distributed Execution & Cloud Scaling (🔮 Planned for the Future)

* [ ] **REAPI & gRPC Integration:** Standardized Protobuf messaging to communicate with remote execution worker grids (like BuildFarm or BuildBarn).
* [ ] **Rust Storage Layer:** Integrating Apache OpenDAL bindings for cloud-native artifact caching across AWS S3, GCS, and local filesystems.
* [ ] **Sandboxing:** Lightweight local isolation via Bubblewrap (`bwrap`) and FUSE for reproducible builds.

---

## 3. Architecture & Setup Instructions

### Tech Stack Matrix

* **Go:** CLI interface and lightweight concurrent task dispatcher.
* **C++17:** Performance-critical DAG dependency engine and content hashing core.
* **C (Flex & Bison):** High-speed lexical analysis and parsing for `.sbl` build files.
* **Python:** Orchestration layer, Jinja2 template engine, and Apache BuildStream integration bridge.
* **Rust (Future):** Apache OpenDAL cloud storage bindings.
* **Shell Scripts:** Bootstrap environment checks and automation shortcuts.

### Folder Structure Overview

```text
nexe/
├── CMakeLists.txt                 # Builds the C++ core engine
├── Makefile                       # Top-level automation for polyglot compilation
├── go.mod / go.sum                # Go CLI and concurrency manager dependencies
├── Cargo.toml                     # Rust OpenDAL storage module (Future)
├── pyproject.toml                 # Python orchestration & BuildStream glue
├── proto/                         # Shared REAPI Protocol Buffer definitions
│   └── remote_execution.proto
├── dsl/                           # Bison & Flex Parser (C)
│   ├── lexer.l                    # Flex token rules
│   ├── parser.y                   # Bison grammar for .sbl files
│   └── ast.h                      # Abstract Syntax Tree definitions
├── core_cpp/                      # Your C++ Performance Core
│   ├── include/engine.hpp         # DAG and Hashing declarations
│   ├── src/dag.cpp                # Kahn's algorithm implementation
│   └── src/hasher.cpp             # Content hashing logic
├── cli_go/                        # Go CLI & Concurrency Dispatcher
│   ├── main.go                    # Entry point for user commands
│   └── dispatcher.go              # Concurrent task runner
├── storage_rust/                  # OpenDAL Cloud Storage Bridge (Rust)
│   └── lib.rs                     # S3/GCS operations
├── orchestrator_py/               # Python BuildStream & Jinja2 Engine
│   ├── bridge.py                  # Translates parsed SBL to .bst (BuildStream)
│   └── templates/                 # Jinja2 templates for large-scale configs
├── scripts/                       # Automation & Bootstrap Scripts (.sh)
│   ├── bootstrap.sh               # Environment and dependency check
│   ├── install.sh                 # Local compilation setup
│   └── run-build.sh               # Execution shortcut
└── tests/
    └── integration_test.go        # End-to-end polyglot checks

```

### Setup & Getting Started Instructions

To set up your development environment and build the C++ performance core locally, follow these steps:

1. **Clone the Repository:**
```bash
git clone https://github.com/GBP-Chirag/Nexe.git
cd Nexe

```


2. **Run the Bootstrap Script:**
Verify your system dependencies (CMake, C++ compiler, Python, Go, and Flex/Bison):
```bash
chmod +x scripts/bootstrap.sh
./scripts/bootstrap.sh

```


3. **Compile the Core & Install:**
Run the installation script to configure CMake, compile the C++ performance engine, and set up local tooling:
```bash
chmod +x scripts/install.sh
./scripts/install.sh

```


4. **Run a Test Build:**
```bash
chmod +x scripts/run-build.sh
./scripts/run-build.sh

```