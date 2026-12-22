# Unsloth Studio inference registry

## ⚙️ Configure Studio

Open **Settings → System → Community registries → Add registry** and enter this repository’s GitHub URL. To use a local checkout, add the folder containing `engines.yaml` under **Local registries** instead.

Install an engine in **Settings → System → More engines** and select it when loading a compatible model in chat. Use **Check for updates** in Settings to reread configured registries.

Use schema version 2 with the generic recipe runner. Update your configured file if it still uses schema version 1. Update installed engines in Studio after changing their recipes.
Studio can restore a previous install when it matches the configured recipe.

## ✅ Validate changes

Run the schema validator with Python 3.11 or newer from the registry checkout.

```bash
python -m pip install -r requirements.txt
python validate_registry.py engines.yaml
```

The validator checks YAML syntax, the schema, and recipe rules such as unique IDs, launch variables, and platform constraints. It exits with status 1 on an invalid file and reports the relevant field. GitHub Actions runs the validator and its tests on pushes and pull requests.

`engines.schema.json` comes from Studio's `_Registry.model_json_schema()`, with closed environment key maps. Refresh the schema and the validator's cross-field checks together when Studio's recipe contract changes.

## 🧩 Engine recipes

| Engine | Managed installation | Model formats |
| --- | --- | --- |
| FreeToken | Isolated Python environment on Linux or Windows x86-64 with NVIDIA driver R580 or newer | Compatible Safetensors checkpoints |
| Seppia | Verified release archives on Linux or Windows x86-64 with NVIDIA compute capability 8.6, 8.9, or 12.0 and driver R570 or newer | Compatible Safetensors, EXL3, and GGUF checkpoints |
| mistral.rs | Linux x86-64 or Windows x86-64 through WSL2 with supported NVIDIA GPUs and driver R570 or newer | Compatible Safetensors and GGUF checkpoints |
| nari-llama.cpp | Linux x86-64 or Windows x86-64 through WSL2 with supported NVIDIA GPUs and driver R570 or newer | Standard GGUF and NariQ Qwen3.8 GGUF |

The GPU recipes use a single GPU. Studio checks the registry’s version and recipe fields before exposing entries. Each engine has a unique ID and a pinned upstream version. Seppia uses CUDA 13.4 archives on R580 or newer and CUDA 12.8 archives on earlier supported drivers.

On Windows, Studio installs FreeToken’s native runtime and kernel-cache wheels from the upstream Desktop release channel. The recipe uses CUDA 13 PyTorch and starts the installed `ft.exe` directly. Windows needs the Microsoft Visual C++ x64 Redistributable. The wheel filenames and checksums are pinned to build `g8a920adc1`. Update the pins together if upstream rotates those assets. [FreeToken Desktop release](https://github.com/FlashML-org/FreeToken-Web/releases/tag/v0.2.0-beta.29)

See the upstream model and platform requirements. [FreeToken install guide](https://github.com/FlashML-org/FreeToken/blob/main/docs/install.md) · [Seppia v0.8.0 release](https://github.com/sfumato-ai/seppia/releases/tag/v0.8.0)

mistral.rs CUDA recipes use compute capability 8.0, 8.6, 8.9, 9.0, or 12.0 with driver R570 or newer. The launch recipe forwards Studio’s requests to the single loaded model through an authenticated loopback endpoint. [mistral.rs v0.9.5 release](https://github.com/EricLBuehler/mistral.rs/releases/tag/v0.9.5)

nari-llama.cpp uses the same compute capabilities and packages the matching CUDA 12.8 runtime. The NariQ Qwen4 model requires upstream’s separate launcher and paired model files. [nari-llama.cpp b12974-nariv1 release](https://github.com/nari-labs/nari-llama.cpp/releases/tag/b12974-nariv1)

## 📝 Write a recipe

Add an entry with an `id`, display `name`, `version`, accepted model `formats`, and one or more `variants`. Studio tries variants in file order and records the one it installs so later launches use the same variant. Optional `match` fields select an operating system, CPU architecture, Studio GPU platform, NVIDIA driver major version, and NVIDIA compute capabilities.

- **Install** — Each variant can run an ordered list of `command` and `archive` steps. A command specifies `argv` and optional `env`. An archive specifies an HTTPS `url`, `sha256`, and one of `zip`, `tar`, `tar.gz`, `tar.bz2`, or `tar.xz`. Studio verifies the archive before unpacking it. Use a command step to check the installed executable when needed.
- **Launch** — Set a shared `launch` command or override it in a variant. Its process must keep running, bind to the assigned loopback port, and expose an OpenAI-compatible chat endpoint. Set `auth_env` to the environment variable where Studio should pass its generated API key.
- **Readiness** — Studio defaults to polling `/v1/models` for `data[0].id`. Set `path` and `ready_field` to use another endpoint and JSON field. An empty field uses HTTP 200 alone. Set `equals` to require a specific field value and `context_field` to read the server's chosen context size.
- **Devices** — `gpu_selection: studio` passes masked device indices, `physical` passes the engine the physical GPU indices it needs to set its own mask, and `automatic` lets the process choose devices. Use `single_gpu: true` to reject a multi-GPU selection.
- **Model compatibility** — Use `reject_quantizations` to exclude incompatible checkpoint methods.

Use `${variable}` placeholders in arguments and environment values. Studio runs each argv element as a separate argument. Use `$$` when you need a literal dollar sign.

| Commands | Available variables |
| --- | --- |
| Install and launch | `install_dir`, `python`, `version`, `exe_suffix` |
| Install only | `uv`, `link_mode` |
| Launch only | `work_dir`, `host`, `port`, `model_path`, `model_id`, `context`, `gpu_id`, `gpu_ids`, `run_options` |

## 🎛️ Run settings

Declare `run_options` on an engine to show its settings in the model picker. Each option has an `id`, `label`, and `kind` of `choice`, `integer`, `number`, or `boolean`. Add a `description` when the setting needs context. Choices list `value` and `label` pairs. Numeric options can declare `minimum` and `maximum`. An optional `default` supplies the value when the user leaves the setting unset.

Use `args` to append CLI arguments to the launch command. Each argument can use `${value}`. Boolean arguments are appended when the setting is true. For options that need custom handling, receive `${run_options}` as one argument and parse it as a JSON object in the launcher. Keep option IDs stable so saved model settings continue to load.

Studio uses the installed recipe's run settings. If a registry update adds or changes options, use the engine's update action in System to install the new recipe.

Only configure registry files you trust. Recipe commands run with Studio’s local permissions when an engine is installed or loaded.

This example checks a server that is already on Studio's `PATH` and starts it using its own flags.

```yaml
schema_version: 2
engines:
  - id: local-chat-server
    name: Local Chat Server
    version: "1.0"
    formats: [gguf]
    gpu_selection: automatic
    launch:
      argv: [local-chat-server, --port, "${port}", --bind, "${host}", --model, "${model_path}"]
    variants:
      - id: system
        install:
          - kind: command
            argv: [local-chat-server, --version]
```
