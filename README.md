# Unsloth Studio inference registry

## ⚙️ Configure Studio

Set `UNSLOTH_ENGINE_REGISTRY` to the absolute path of this checkout’s `engines.yaml` before starting Studio. Run the command for your shell from this checkout.

```bash
export UNSLOTH_ENGINE_REGISTRY="$PWD/engines.yaml"
```

```powershell
$env:UNSLOTH_ENGINE_REGISTRY = (Resolve-Path .\engines.yaml).Path
```

In Studio, open **Settings → System → Inference engines** to install an available engine. Select it when loading a compatible model in chat. Restart Studio after updating the file.

## 🧩 Engine recipes

| Engine | Managed installation | Model formats |
| --- | --- | --- |
| FreeToken | Isolated Python environment on Linux x86-64 with NVIDIA driver R580 or newer | Compatible Safetensors checkpoints |
| Seppia | Verified release archives on Linux or Windows x86-64 with NVIDIA compute capability 8.6, 8.9, or 12.0 and driver R570 or newer | Compatible Safetensors, EXL3, and GGUF checkpoints |

Both recipes use a single GPU. Studio checks the registry’s version and recipe fields before exposing entries. Each engine has a unique ID and a pinned upstream version. Seppia uses CUDA 13.4 archives on R580 or newer and CUDA 12.8 archives on earlier supported drivers.

See the upstream model and platform requirements. [FreeToken install guide](https://github.com/FlashML-org/FreeToken/blob/main/docs/install.md) · [Seppia v0.8.0 release](https://github.com/sfumato-ai/seppia/releases/tag/v0.8.0)
