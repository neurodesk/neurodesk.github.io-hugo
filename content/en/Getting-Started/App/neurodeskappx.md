---
title: "NeurodeskAppX"
linkTitle: "NeurodeskAppX (portable)"
weight: 2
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

Download NeurodeskAppX v0.7.3 for your platform.

{{< tabpane text=true >}}
{{% tab header="macOS" %}}

1. [Download NeurodeskAppX for Apple Silicon macOS](https://github.com/tinyrange/vmsh/releases/download/v0.7.3/NeurodeskAppX_v0.7.3_darwin_arm64.zip).
2. Double-click the ZIP file to extract `NeurodeskAppX.app`.
3. For a user-profile installation, move the app to `~/Applications`. Otherwise, leave it in any folder you control.
4. Open `NeurodeskAppX.app`.

The macOS app is signed and notarized. It requires macOS 15 or newer and does not support Intel Macs.

{{% /tab %}}
{{% tab header="Windows" %}}

1. [Download NeurodeskAppX for x86-64 Windows](https://github.com/tinyrange/vmsh/releases/download/v0.7.3/NeurodeskAppX_v0.7.3_windows_amd64.exe).
2. Before the first run, optionally move the `.exe` to a folder in your user profile, such as `C:\Users\<username>\Applications\NeurodeskAppX`.
3. Double-click the `.exe` to start it.

NeurodeskAppX does not currently support Windows on ARM.

{{% /tab %}}
{{% tab header="Linux" %}}

1. [Download NeurodeskAppX for x86-64 Linux](https://github.com/tinyrange/vmsh/releases/download/v0.7.3/NeurodeskAppX_v0.7.3_linux_amd64).
2. Make it executable and run it from the download folder:

   ```bash
   chmod +x NeurodeskAppX_v0.7.3_linux_amd64
   ./NeurodeskAppX_v0.7.3_linux_amd64
   ```

Alternatively, move it to your user profile:

```bash
mkdir -p ~/.local/bin
mv NeurodeskAppX_v0.7.3_linux_amd64 ~/.local/bin/neurodeskappx
chmod +x ~/.local/bin/neurodeskappx
~/.local/bin/neurodeskappx
```

{{% /tab %}}
{{< /tabpane >}}

Release checksums are available on the [vmsh v0.7.3 release page](https://github.com/tinyrange/vmsh/releases/tag/v0.7.3).

## Welcome screen and first run

The welcome screen runs four checks before Neurodesktop starts:

1. **Virtualization** verifies that the system can start a hardware-accelerated virtual machine. A failure usually means Windows Hypervisor Platform is disabled or the Linux user cannot access `/dev/kvm`.
2. **Disk space** verifies that the application-data location has room for the download, expanded image, and workspace. Selecting **System install** changes the location being used.
3. **Desktop image** checks whether the Neurodesktop image is installed and current. Before the first launch, it shows the download size and estimated time.
4. **Virtual machine manager** checks for a newer NeurodeskAppX release. If this online check is unavailable, an installed desktop can still start.

The available options are:

- **SSH access:** Adds a managed SSH entry. While NeurodeskAppX is running, connect with `ssh neurodesk`.
- **System install:** Stores application data in your user cache. Leave it unchecked for portable mode. Neither choice requires admin access.
- **Shared folder:** Chooses the host folder available inside Neurodesktop. It defaults to `~/neurodesktop-storage`, the same folder used by the standard Neurodesk App.

Once the required checks pass, select **Download & start**, **Start NeurodeskAppX**, or **Update & start**, depending on the displayed state. Select **Skip** to start without applying an available update.

The initial download and image preparation take longer than subsequent launches. Closing the NeurodeskAppX window shuts down the virtual machine.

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
