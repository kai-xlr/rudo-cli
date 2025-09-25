# rudo-cli

A fast and intuitive command-line to-do application built with Rust.

## Features

- Add, edit, and remove tasks
- Mark tasks as complete/incomplete
- List tasks with filtering options
- Persistent storage
- Simple and clean CLI interface

## Installation

```bash
# Build from source
cargo build --release

# The binary will be available at target/release/rudo-cli
```

## Usage

```bash
# Add a new task
rudo-cli add "Buy groceries"

# List all tasks
rudo-cli list

# Mark a task as complete
rudo-cli complete <task-id>

# Remove a task
rudo-cli remove <task-id>
```

## Development

See [WARP.md](WARP.md) for development guidelines and commands.
