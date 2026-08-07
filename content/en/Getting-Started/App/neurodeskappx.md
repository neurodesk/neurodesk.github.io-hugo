---
title: "NeurodeskAppX"
linkTitle: "NeurodeskAppX"
weight: 5
aliases:
- /getting-started/neurodesktop/portable/
- /getting-started/neurodesktop/portable
- /docs/getting-started/neurodesktop/portable/
- /docs/getting-started/neurodesktop/portable
description: >
  Run Neurodesktop without admin access, Docker, or Podman
---

NeurodeskAppX runs Neurodesktop without Docker, Podman, or administrator privileges. Run it from any writable folder or keep it entirely within your user profile.

It uses [vmsh and TinyRange](https://github.com/tinyrange/vmsh) internally; you do not need to install or configure them separately.

{{% alert color="info" %}}
If you have admin/root access and can install a container engine, use the [standard Neurodesk App](../neurodeskapp/) instead.
{{% /alert %}}

## System requirements

| Operating system | Supported hardware | Virtualization requirement |
|---|---|---|
| macOS 15 or newer | Apple Silicon (M1 or newer) | Hypervisor.framework (included with macOS) |
| Windows | x86-64 (Intel or AMD) | Windows Hypervisor Platform enabled |
| Linux | x86-64 (Intel or AMD) | KVM with user access to `/dev/kvm` |

NeurodeskAppX assigns 8 GB of memory to Neurodesktop, so the computer needs additional memory for its host operating system. The welcome screen checks virtualization and disk space before downloading anything.

{{% alert color="warning" %}}
NeurodeskAppX does not require admin access. An administrator may still need to enable Windows Hypervisor Platform or grant your Linux account access to `/dev/kvm`.
{{% /alert %}}

## Download and run

Download the latest NeurodeskAppX release (currently v0.8.0) for your platform.

{{< tabpane text=true >}}
{{% tab header="macOS" %}}

1. [Download NeurodeskAppX for Apple Silicon macOS](https://github.com/tinyrange/vmsh/releases/latest/download/NeurodeskAppX_v0.8.0_darwin_arm64.zip).
2. Double-click the ZIP file to extract `NeurodeskAppX.app`.
3. For a user-profile installation, move the app to `~/Applications`. Otherwise, leave it in any folder you control.
4. Open `NeurodeskAppX.app`.

The macOS app is signed and notarized. It requires macOS 15 or newer and does not support Intel Macs.

{{% /tab %}}
{{% tab header="Windows" %}}

1. [Download NeurodeskAppX for x86-64 Windows](https://github.com/tinyrange/vmsh/releases/latest/download/NeurodeskAppX_v0.8.0_windows_amd64.exe).
2. Before the first run, optionally move the `.exe` to a folder in your user profile, such as `C:\Users\<username>\Applications\NeurodeskAppX`.
3. Double-click the `.exe` to start it.

NeurodeskAppX does not currently support Windows on ARM.

{{% /tab %}}
{{% tab header="Linux" %}}

1. [Download NeurodeskAppX for x86-64 Linux](https://github.com/tinyrange/vmsh/releases/latest/download/NeurodeskAppX_v0.8.0_linux_amd64).
2. Make it executable and run it from the download folder:

   ```bash
   chmod +x NeurodeskAppX_v0.8.0_linux_amd64
   ./NeurodeskAppX_v0.8.0_linux_amd64
   ```

Alternatively, move it to your user profile:

```bash
mkdir -p ~/.local/bin
mv NeurodeskAppX_v0.8.0_linux_amd64 ~/.local/bin/neurodeskappx
chmod +x ~/.local/bin/neurodeskappx
~/.local/bin/neurodeskappx
```

{{% /tab %}}
{{< /tabpane >}}

Download the [latest checksums](https://github.com/tinyrange/vmsh/releases/latest/download/checksums.txt), or see the [latest vmsh release](https://github.com/tinyrange/vmsh/releases/latest) for release notes and every available artifact.

## What's new in v0.8.0

NeurodeskAppX v0.8.0 reduces both startup time and the amount of data needed for image updates:

- Neurodesk tools are served through a persistent host-side CVMFS cache. NeurodeskAppX tests the configured mirrors before boot, selects a responsive mirror automatically, and keeps the cache bounded to 5 GiB.
- The Neurodesktop image remains compatible with standard OCI registries, but is stored compressed on disk. Updates reuse unchanged compressed ranges from the existing image instead of downloading complete large layers again.
- While the current desktop is running, a new image can be downloaded and verified in the background, then activated atomically on the next start. The existing working image remains available until the replacement is ready.
- Downloads run concurrently and display continuous transfer progress. Disk-space checks account for the compressed download, image indexes, temporary update data, and working headroom.
- The **Advanced** section lets you adjust memory and vCPU settings within the resources available on the host, and keeps those choices for later launches.

The full release also improves persistent-home recovery and filesystem performance used by SSH and VS Code Remote SSH. See the [v0.8.0 release notes](https://github.com/tinyrange/vmsh/releases/tag/v0.8.0) for the complete list.

## Welcome screen and first run

The welcome screen runs four checks before Neurodesktop starts:

1. **Virtualization** verifies that the system can start a hardware-accelerated virtual machine. A failure usually means Windows Hypervisor Platform is disabled or the Linux user cannot access `/dev/kvm`.
2. **Disk space** verifies that the application-data location has room for the compressed image, its indexes, temporary update data, and working headroom. Selecting **System install** changes the location being used.
3. **Desktop image** checks whether the Neurodesktop image is installed and current. Before the first launch, it shows the download size and estimated time.
4. **Virtual machine manager** checks for a newer NeurodeskAppX release. If this online check is unavailable, an installed desktop can still start.

The available options are:

- **SSH access:** Adds a managed SSH entry. While NeurodeskAppX is running, connect with `ssh neurodesk`.
- **System install:** Stores application data in your user cache. Leave it unchecked for portable mode. Neither choice requires admin access.
- **Shared folder:** Chooses the host folder available inside Neurodesktop. It defaults to `~/neurodesktop-storage`, the same folder used by the standard Neurodesk App.

Once the required checks pass, select **Download & start**, **Start NeurodeskAppX**, or **Update & start**, depending on the displayed state. Select **Skip** to start without applying an available update.

The initial download and image preparation take longer than subsequent launches. Closing the NeurodeskAppX window shuts down the virtual machine.

## Start JupyterLab

NeurodeskAppX starts directly in the native Neurodesktop environment. JupyterLab does not run in the background unless you request it.

To start it, double-click the **JupyterLab** icon on the Neurodesktop. A terminal displays startup progress while the systemd service starts. Once JupyterLab is ready, NeurodeskAppX forwards its port and opens it in your host web browser automatically.

You can close the progress terminal after the browser opens; JupyterLab continues to run inside Neurodesktop until the virtual machine shuts down. Clicking the icon again reopens the already-running JupyterLab session.

## Data and installation modes

### Shared data

Inside NeurodeskAppX, the shared host folder is available at `/neurodesktop-storage` and through the home-directory link `/home/jovyan/neurodesktop-storage`. The runtime mounts it at `/vmsh-neurodesktop-storage`, and the image provides the two standard links.

No extra configuration is needed to share the default folder with the standard Neurodesk App. If that app uses a custom storage location, select the same host folder in NeurodeskAppX and ensure your account can read and write it. The standard App's optional **Additional Directory** at `/home/jovyan/data` is separate.

Save important datasets and results in the shared folder so they remain independent of the app and its downloaded desktop image. See [Data Storage](/getting-started/neurodesktop/storage/#local-storage) for more guidance.

### Application data

Both modes run without admin/root access:

- **Portable mode (default):** On Windows and Linux, downloaded data is stored in a `NeurodeskAppX-data` directory beside the app. Keep that directory with the executable when moving the portable installation.
- **System install:** Downloaded data is stored in your user cache instead of beside the executable. The app remains a standalone file that you can place anywhere within your user profile.
- **macOS:** Application data is stored in a user cache in both modes because an app bundle or its containing folder may not be writable.
