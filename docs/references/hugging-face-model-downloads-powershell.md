# Downloading Hugging Face models with PowerShell and curl

## Purpose

A beginner-friendly reference for downloading selected public model files directly to a chosen Windows storage volume. This is an administrative reference, not an infrastructure lab, a deployment procedure, or an ongoing archive project.

The method was used successfully on December 30, 2026, with Windows PowerShell 5.1 and `curl.exe` 8.23.0 to populate a local contingency model vault. Downloads were kept separate from the running Ollama model store and VirtualBox workloads. File presence and sizes were checked; cryptographic integrity and inference of the archived models were not independently validated.

## Prerequisites

- Windows PowerShell and `curl.exe` (`curl.exe --version` to check). Use `curl.exe`, not `curl`, to avoid the PowerShell 5.1 alias for `Invoke-WebRequest`.
- An existing writable destination folder and sufficient free space.
- An internet connection and publicly downloadable model files. Review the model card and license before downloading. This example does not authenticate to private or gated repositories.
- No Git, Python, Hugging Face CLI, or Ollama installation is required for this direct-download method.

## Find the correct download information

1. Open a model's Hugging Face repository and select **Files and versions**.
2. Locate the exact GGUF file and quantization you want. For example, [Qwen3-8B-Q4_K_M.gguf](https://huggingface.co/Qwen/Qwen3-8B-GGUF/blob/main/Qwen3-8B-Q4_K_M.gguf).
3. Copy the repository identifier (owner/repository) and exact filename. The `Folder` value is the name you choose for its local directory.
4. The `blob/main` URL displays the file page; the `resolve/main` URL retrieves the actual file. Copy the direct download link when in doubt.

A typical direct URL is:

```text
https://huggingface.co/<owner>/<repository>/resolve/main/<filename>
```

## Reusable PowerShell example

This is the same sequential download pattern used for the vault, shortened to two models from the successful Tier 01 batch. Change the destination and model entries as needed. Create the parent destination folder first if it does not already exist.

```powershell
# ==========================================
# Hugging Face GGUF - Direct Model Acquisition
# ==========================================

$Vault = 'L:\AI-Model-Vault\Tier-01-Current-Hardware'
$ErrorActionPreference = 'Stop'

if (-not (Test-Path -LiteralPath $Vault -PathType Container)) {
    throw 'Destination directory not found.'
}

$Models = @(
    @{
        Folder = 'Qwen3-8B'
        Repo   = 'Qwen/Qwen3-8B-GGUF'
        File   = 'Qwen3-8B-Q4_K_M.gguf'
    },
    @{
        Folder = 'Qwen2.5-Coder-7B'
        Repo   = 'Qwen/Qwen2.5-Coder-7B-Instruct-GGUF'
        File   = 'qwen2.5-coder-7b-instruct-q4_k_m.gguf'
    }
)

foreach ($Model in $Models) {
    $Directory = Join-Path $Vault $Model.Folder

    New-Item -Path $Directory -ItemType Directory -Force |
        Out-Null

    $Destination = Join-Path $Directory $Model.File
    $Partial = "$Destination.part"
    $URL = "https://huggingface.co/$($Model.Repo)/resolve/main/$($Model.File)"

    if (Test-Path -LiteralPath $Destination) {
        Write-Host "[SKIPPED] $($Model.File)" -ForegroundColor Yellow
        continue
    }

    Write-Host ""
    Write-Host "[DOWNLOADING] $($Model.File)" -ForegroundColor Cyan

    curl.exe --fail --location --continue-at - `
        --output "$Partial" "$URL"

    if ($LASTEXITCODE -ne 0) {
        Write-Warning 'Download interrupted. Rerun script to retry or resume.'
        break
    }

    Move-Item -LiteralPath $Partial -Destination $Destination
    Write-Host "[COMPLETE] $($Model.File)" -ForegroundColor Green
}
```

### What the script does in plain English

| Element | Meaning |
| --- | --- |
| `$Vault` | The local parent folder where the downloads belong. |
| `$Models = @(...)` | A shopping list of files to download, with one entry per file. Add or remove entries as needed. |
| `Folder`, `Repo`, `File` | Local subfolder name, Hugging Face repository identifier, and exact remote filename. |
| `foreach` | Processes the list one entry at a time. |
| `Join-Path` / `New-Item` | Builds the Windows path and creates missing subfolders without removing existing data. |
| `Test-Path` / `continue` | Skips a file that already exists under its final filename. Existence alone does not prove integrity. |
| `--fail` | Returns a failure for HTTP errors such as a missing file or denied access. |
| `--location` | Follows redirects to the storage server hosting the actual file. |
| `--continue-at -` | Tries to resume from the byte position of an existing partial download, if the server supports resuming. |
| `--output` | Writes the response to the specified local file rather than displaying it in the terminal. |
| `$LASTEXITCODE` | Checks whether the curl process reported success; a failure stops the batch. |
| `.part` / `Move-Item` | Keeps a temporary filename during transfer, then renames it after curl reports success. |

To add another model, copy one `@{ ... }` entry (separate entries with a comma) and replace its three values. If a model requires multiple shards or a separate vision projector, add every required file as its own entry using the same local model folder. Do not download both a complete single-file GGUF and its equivalent split version unless you intentionally want both.

For repeatable archival downloads, replace `main` in the URL with a verified model-repository commit revision. When retrying a partial transfer, make sure it is the same remote file/version; if it changed, or the server refuses to resume, remove only the relevant incomplete `.part` file after checking the path and start that transfer again. Existing completed files are not overwritten by this example.

## Verify the downloaded files

```powershell
Get-ChildItem -LiteralPath $Vault -Recurse -File |
Select-Object Name,
    @{N='SizeGiB';E={[math]::Round($_.Length/1GB,2)}}
```

Check that the expected files appear with plausible sizes and no unexpected `.part` files remain. File sizes in GiB (1,073,741,824 bytes) differ numerically from decimal GB (1,000,000,000 bytes). For stronger validation, compare the SHA-256 output of `Get-FileHash -LiteralPath 'path-to-model.gguf' -Algorithm SHA256` with the checksum published for that exact file revision, when available.

## Hugging Face download methods, simplified

| Method | When to use it |
| --- | --- |
| Browser download | One file, using a graphical interface. Select the destination manually. |
| PowerShell + curl | Selected public files, repeatable downloads, and direct control of the storage location. |
| Hugging Face CLI (`hf download`) | Dedicated Hub client for individual files or whole repositories, including authenticated access when authorized. |
| Python (`huggingface_hub`) | Programmatic downloading inside a Python application or workflow. |
| Git + Git Xet / Git LFS | Clone and work with a model repository, including its version-controlled files and large artifacts. |
| Ollama or other inference clients | Acquire models for the client's own managed runtime, rather than a separately organized file vault. |

An alternative CLI command, if the Hugging Face CLI is already installed, is:

```powershell
hf download Qwen/Qwen3-8B-GGUF Qwen3-8B-Q4_K_M.gguf --local-dir 'L:\AI-Model-Vault\Tier-01-Current-Hardware\Qwen3-8B'
```

Git is a version-control tool: cloning creates a local repository, and Xet/LFS handle large file storage. This is useful when model development, repository history, or repository-wide synchronization matters. It is not necessary merely to retrieve a known public GGUF file over HTTPS. The CLI and Python library are also useful alternatives, not prerequisites for curl.

## Operational boundaries

- Acquisition is not deployment authorization. Downloading a model does not prove that the host can execute it.
- Keep downloads separate from active Ollama and virtualization storage unless a planned deployment requires otherwise.
- Only download files you are entitled to access; respect model licenses and access restrictions. Preserve model documentation and required companion files when needed.
- This lightweight reference does not establish a new archive maintenance project or change the existing infrastructure roadmap.

## Official references

- [Hugging Face — Downloading models](https://huggingface.co/docs/hub/models-downloading)
- [Hugging Face — CLI download guide](https://huggingface.co/docs/huggingface_hub/guides/cli)
- [curl — Command-line documentation](https://curl.se/docs/manpage.html)
- [Example model file — Qwen3 8B GGUF](https://huggingface.co/Qwen/Qwen3-8B-GGUF/blob/main/Qwen3-8B-Q4_K_M.gguf)
