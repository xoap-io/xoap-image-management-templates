# XOAP Image Management Templates - AI Coding Assistant Instructions

## Project Overview

This repository contains building blocks for automated VM images: unattended installation files, provisioning scripts and complete example sets. It covers Windows Server, Windows 11 and Linux (Ubuntu, RHEL, SUSE) on hypervisors and in the cloud.

The scripts and answer files work with Packer and with alpaka, the XOAP image builder. The repository itself no longer contains Packer or OpenTofu configurations. See `docs/ALPAKA_TRANSITION.md`.

## Directory Structure

- **`autounattend/{version}/{hypervisor}/`** - Unattended installation files, for example `autounattend/2022/vsphere/Autounattend-Datacenter.xml`
  - Versions: `2019`, `2022`, `2025`, `W11`
  - Hypervisors: `vsphere`, `nutanix`, `xenserver`, `hyperv` (Gen1, BIOS), `hyperv-gen2` (UEFI)
- **`scripts/windows_server/`** - Windows Server scripts, with one subfolder per platform (`aws`, `azure`, `google`, `hyperv`, `nutanix`, `proxmox`, `vmware`, `xenserver`)
- **`scripts/w11/`** - Windows 11 scripts
- **`scripts/applications/`** - Application installers (`chocolatey`, `winget`)
- **`scripts/ubuntu/`, `scripts/rhel/`, `scripts/suse/`** - Linux shell scripts
- **`examples/`** - Example sets, each with an alpaka template, tests and a README
- **`drivers/`** - VirtIO drivers by component and Windows version
- **`helper/`** - Image names and IDs per Windows version, and KMS client keys
- **`tests/`** - Pester tests for the PowerShell scripts, see `tests/TESTING.md`

## Provisioning Scripts

Follow `docs/SCRIPT_CONTRACT.md` for every script under `scripts/`. The main points:

- **Exit codes**: `0` for success, `3010` for success with a required restart, any other code for failure
- **Native commands**: check `$LASTEXITCODE` after tools such as `winget`, `dism` or `sysprep`
- **Logging**: `Write-Host` in the format `[yyyy-MM-dd HH:mm:ss] [LEVEL] [Component] message`, ASCII only
- **Log file**: a transcript in `C:\xoap-logs`
- **Timeouts**: set them in the image builder, not in the script

Windows scripts are named `windows-server-<Verb>_<Subject>.ps1` or `windows11-<Verb>_<Subject>.ps1`.

## Answer Files

- The account for the image build is `xoap-admin`
- Nutanix files load VirtIO drivers from a second CD-ROM drive (`E:`)
- `/IMAGE/NAME` values must match the image names listed in `helper/`

## Example Sets

Scripts exist only once, under `scripts/`. Do not commit copies in `examples/<set>/alpaka/scripts/`, that folder is ignored by git. Fill it before a build:

```bash
pwsh examples/sync-demo-scripts.ps1 -Set <set>
```

## Before You Open a Pull Request

1. Run the Pester tests: `Invoke-Pester -Path ./tests`
2. Run PSScriptAnalyzer with `PSScriptAnalyzerSettings.psd1`
3. Use Conventional Commits for commit messages
4. Never commit credentials or product keys other than the public KMS client keys
