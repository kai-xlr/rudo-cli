# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

**rudo-cli** is a fast and intuitive command-line to-do application built with Rust. The project is in early development stage, uses Rust 2024 edition, and follows standard Cargo project structure.

### Core Features
- Add, edit, and remove tasks
- Mark tasks as complete/incomplete  
- List and filter tasks
- Persistent data storage
- Clean CLI interface

## Development Commands

### Building and Running
```bash
# Check code without building
cargo check

# Build the project
cargo build

# Build optimized release version
cargo build --release

# Run the application
cargo run

# Run with arguments
cargo run -- [args]
```

### Testing
```bash
# Run all tests
cargo test

# Run tests with output
cargo test -- --nocapture

# Run specific test
cargo test test_name

# Run tests in a specific file/module
cargo test module_name
```

### Code Quality
```bash
# Format code
cargo fmt

# Check formatting without changing files
cargo fmt -- --check

# Run clippy linter
cargo clippy

# Run clippy with all targets
cargo clippy --all-targets --all-features
```

### Documentation
```bash
# Generate and open documentation
cargo doc --open

# Generate docs for dependencies too
cargo doc --document-private-items --open
```

## Architecture Notes

- **Entry Point**: `src/main.rs` contains the main function (currently just a `todo!()` placeholder)
- **Edition**: Uses Rust 2024 edition, requiring nightly toolchain
- **Dependencies**: No external dependencies currently defined
- **Project Structure**: Standard Cargo binary crate layout

### Planned Architecture
- **CLI Interface**: Command parsing and user interaction
- **Task Management**: Core logic for CRUD operations on tasks
- **Storage Layer**: Persistent data storage (likely JSON or SQLite)
- **Configuration**: User preferences and app settings

## Development Environment

- **Rust Version**: Requires nightly toolchain due to 2024 edition
- **Toolchain**: The project is set up to use `rustc 1.92.0-nightly` or later

## CLI Development Patterns

When implementing CLI functionality, consider these common Rust CLI patterns:
- Use `clap` for argument parsing and subcommands (add, list, complete, etc.)
- Use `anyhow` or `thiserror` for error handling
- Use `serde` for JSON serialization/deserialization of tasks
- Consider `rusqlite` or `sled` for database storage
- Use `chrono` for date/time handling in tasks
- Follow the `src/main.rs` → `src/lib.rs` → modules pattern as the project grows

### Suggested Module Structure
- `src/cli.rs`: Command-line interface and argument parsing
- `src/task.rs`: Task data structure and operations
- `src/storage.rs`: Data persistence layer
- `src/config.rs`: Configuration management
