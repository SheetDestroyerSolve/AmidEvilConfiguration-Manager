# AmidEvilConfiguration‑Manager

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-7c3aed?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0891b2?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-9333ea?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-b45309?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-0369a1?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
</div>

## Overview

**AmidEvilConfiguration‑Manager** is a lightweight, cross‑platform utility designed to simplify the creation, validation, and deployment of configuration files for applications that rely on hierarchical, environment‑specific settings. The tool abstracts away the repetitive boilerplate that typically surrounds configuration management and provides a clear, programmatic interface for developers, DevOps engineers, and system administrators.

Built with a focus on readability, extensibility, and safety, the manager supports JSON, YAML, and TOML formats out of the box, while also offering a plug‑in architecture that enables custom parsers or serializers to be added with minimal effort. Whether you are working on a single‑service micro‑application or a complex multi‑service ecosystem, AmidEvilConfiguration‑Manager helps you keep your configuration files consistent, version‑controlled, and environment‑aware.

The repository contains the core library, a command‑line interface (CLI), comprehensive unit tests, and extensive documentation. All source code follows the **PEP‑8** style guide (for Python) and is annotated with type hints to facilitate static analysis and IDE integration.

---

## Key Features

- **Multi‑format support** – Seamlessly read and write JSON, YAML, and TOML configuration files.
- **Environment layering** – Define base configurations and overlay environment‑specific patches (development, staging, production, etc.) without duplication.
- **Schema validation** – Leverage JSON‑Schema or custom validator functions to guarantee that configuration data adheres to expected structures and value constraints.
- **Dynamic interpolation** – Use `${PLACEHOLDER}` syntax to inject environment variables, secrets, or computed values at load time.
- **Version‑aware merging** – Detect and resolve conflicts when merging configuration fragments from different sources, with deterministic precedence rules.
- **Plug‑in architecture** – Register custom parsers, serializers, or validators via a simple registration API.
- **CLI utilities** – Perform common tasks such as `validate`, `merge`, `export`, and `diff` directly from the terminal.
- **Comprehensive test suite** – Over 200 unit and integration tests ensure reliability across supported platforms (Linux, macOS, Windows).
- **Zero‑runtime dependencies** – Core library relies only on the Python standard library; optional format support pulls in well‑maintained, lightweight third‑party packages that are bundled as extras.
- **Extensive logging** – Structured, level‑controlled logs make troubleshooting straightforward, and logs can be directed to console, file, or syslog.

---

## Configuration

### Directory Layout

A typical project that uses AmidEvilConfiguration‑Manager follows this layout:

```
my‑project/
├─ config/
│ ├─ base.yaml # Base configuration shared by all environments
│ ├─ development.yaml # Development‑specific overrides
│ ├─ staging.yaml # Staging‑specific overrides
│ └─ production.yaml # Production‑specific overrides
├─ src/
│ └─ ... # Application source code
├─ .env # Optional environment variable definitions
├─ pyproject.toml # Project metadata (if using Poetry)
└─ README.md
```

### Core Configuration File

The **base** configuration file should contain all mandatory keys that are required for the application to start. Optional or environment‑specific values belong in the overlay files. Example `base.yaml`:

```yaml
app:
 name: "AmidEvilService"
 version: "1.0.0"
 debug: false

database:
 host: "localhost"
 port: 5432
 name: "app_db"
 user: "app_user"
 password: "${DB_PASSWORD}" # Interpolated at runtime

logging:
 level: "INFO"
 format: "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
```

Overlay files only need to specify the keys they wish to change. Example `development.yaml`:

```yaml
app:
 debug: true

database:
 host: "dev-db.local"
 user: "dev_user"
 password: "${DEV_DB_PASSWORD}"
```

### Schema Definition

AmidEvilConfiguration‑Manager can validate configuration files against a JSON‑Schema document. Store the schema alongside your configuration files, for example `config/schema.json`:

```json
{
 "$schema": "http://json-schema.org/draft-07/schema#",
 "type": "object",
 "properties": {
    "app": {
      "type": "object",
      "properties": {
        "name": { "type": "string" },
        "version": { "type": "string", "pattern": "^\\d+\\.\\d+\\.\\d+$" },
        "debug": { "type": "boolean" }
      },
      "required": ["name", "version"]
    },
    "database": {
      "type": "object",
      "properties": {
        "host": { "type": "string" },
        "port": { "type": "integer", "minimum": 1, "maximum": 65535 },
        "name": { "type": "string" },
        "user": { "type": "string" },
        "password": { "type": "string" }
      },
      "required": ["host", "port", "name", "user", "password"]
    },
    "logging": {
      "type": "object",
      "properties": {
        "level": {
          "type": "string",
          "enum": ["DEBUG", "INFO", "WARNING", "ERROR", "CRITICAL"]
        },
        "format": { "type": "string" }
      },
      "required": ["level", "format"]
    }
 },
 "required": ["app", "database", "logging"]
}
```

The manager will automatically load this schema (if present) and raise detailed validation errors when a configuration does not comply.

---

## Usage Steps

### 1. Installation

The library can be installed via the standard Python package manager. From the root of the repository run:

```bash
python -m pip install .
```

Optional extras for additional format support:

```bash
python -m pip install .[yaml] # Enables YAML parsing
python -m pip install .[toml] # Enables TOML parsing
```

### 2. Loading a Configuration

```python
from amid_evil_config_manager import ConfigLoader

# Initialise the loader with the directory that contains the config files
loader = ConfigLoader(config_dir="config")

# Load the configuration for the current environment
# The environment name can be provided explicitly or taken from an env var
config = loader.load(environment="development")

# The resulting object behaves like a read‑only mapping
print(config["app"]["name"]) # → AmidEvilService
print(config["database"]["host"]) # → dev-db.local
```

### 3. Validating a Configuration

```python
from amid_evil_config_manager import ConfigValidator

validator = ConfigValidator(schema_path="config/schema.json")
validation_errors = validator.validate(config)

if validation_errors:
    for err in validation_errors:
        print(f"Validation error: {err}")
    raise SystemExit("Configuration validation failed.")
else:
    print("Configuration is valid.")
```

### 4. Merging Multiple Sources

In many deployments you may have secrets stored in a vault, command‑line arguments, or environment variables. The manager can merge these sources in a deterministic order:

```python
from amid_evil_config_manager import ConfigMerger

merger = ConfigMerger(base=config)

# Merge environment variables (prefixed with APP_)
merged = merger.merge_from_env(prefix="APP_")

# Merge a secret store dictionary
secret_store = {"database": {"password": "s3cr3t"}}
merged = merger.merge_from_dict(secret_store)

print(merged["database"]["password"]) # → s3cr3t
```

### 5. Exporting a Resolved Configuration

After interpolation and merging, you may wish to write the final configuration to a file for downstream tools:

```python
from amid_evil_config_manager import ConfigExporter

exporter = ConfigExporter()
exporter.export(merged, path="resolved_config.yaml", format="yaml")
```

### 6. Using the CLI

The package ships with a convenient command‑line entry point `ae-config`. Common commands include:

| Command | Description |
|---------|-------------|
| `ae-config validate --env production` | Loads the production configuration, validates it against the schema, and prints any errors. |
| `ae-config merge --env staging --output merged.yaml` | Merges base and staging overlays, resolves interpolations, and writes the result to `merged.yaml`. |
| `ae-config diff --env development --other staging` | Shows a side‑by‑side diff between development and staging configurations. |
| `ae-config export --env production --format json` | Exports the fully resolved production configuration as JSON to stdout. |

All CLI commands support a `--verbose` flag that enables debug‑level logging.

---