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

NeurodeskAppX is a portable, standalone version of Neurodesktop for computers where you cannot install Docker, Podman, or the standard Neurodesk App. It does not need admin/root access to install or run and can be kept in a folder you control or installed entirely within your user profile.

NeurodeskAppX is powered by [vmsh and TinyRange](https://github.com/tinyrange/vmsh), but you do not need to install or configure either of them separately.

{{% alert color="info" %}}
If you have admin/root access and can install a container engine, use the [standard Neurodesk App](../neurodeskapp/) instead.
{{% /alert %}}

## System requirements

| Operating system | Supported hardware | Virtualization requirement |
|---|---|---|
| macOS 15 or newer | Apple Silicon (M1 or newer) | Hypervisor.framework (included with macOS) |
| Windows | x86-64 (Intel or AMD) | Windows Hypervisor Platform enabled |
| Linux | x86-64 (Intel or AMD) | KVM with user access to `/dev/kvm` |

The app configures the Neurodesktop virtual machine with 8 GB of memory, so the host needs enough additional memory to run its own operating system. The first-run screen checks virtualization and available disk space before downloading the desktop image.

{{% alert color="warning" %}}
NeurodeskAppX itself does not require admin access. However, an administrator may need to enable Windows Hypervisor Platform or grant your Linux account access to `/dev/kvm` if virtualization is not already available.
{{% /alert %}}

## Download and run

These links download NeurodeskAppX v0.7.3.

{{< tabpane text=true >}}
{{% tab header="macOS" %}}

1. [Download NeurodeskAppX for Apple Silicon macOS](https://github.com/tinyrange/vmsh/releases/download/v0.7.3/NeurodeskAppX_v0.7.3_darwin_arm64.zip).
2. Double-click the downloaded ZIP file to extract `NeurodeskAppX.app`.
3. Run it from the extracted location for portable use, or move it to `~/Applications` (or another folder you control) to keep it in your user profile.
4. Double-click `NeurodeskAppX.app` to start it.

The macOS app is signed and notarized. It requires macOS 15 or newer and does not support Intel Macs.

{{% /tab %}}
{{% tab header="Windows" %}}

1. [Download NeurodeskAppX for x86-64 Windows](https://github.com/tinyrange/vmsh/releases/download/v0.7.3/NeurodeskAppX_v0.7.3_windows_amd64.exe).
2. To keep the app in your user profile, move the `.exe` to a folder you control, such as `C:\Users\<username>\Applications\NeurodeskAppX`.
3. Double-click `NeurodeskAppX_v0.7.3_windows_amd64.exe` to start it.

NeurodeskAppX does not currently support Windows on ARM.

{{% /tab %}}
{{% tab header="Linux" %}}

1. [Download NeurodeskAppX for x86-64 Linux](https://github.com/tinyrange/vmsh/releases/download/v0.7.3/NeurodeskAppX_v0.7.3_linux_amd64).
2. Make the downloaded file executable:

   ```bash
   chmod +x NeurodeskAppX_v0.7.3_linux_amd64
   ```

3. Run it from the downloaded location for portable use:

   ```bash
   ./NeurodeskAppX_v0.7.3_linux_amd64
   ```

Alternatively, keep it in your user profile and run it from there:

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

When NeurodeskAppX opens, its welcome screen checks that the computer is ready and lets you choose where the app keeps its data. Wait for these four checks to finish:

1. **Virtualization** confirms that the operating system can start a hardware-accelerated virtual machine. If this check fails, verify that Hypervisor.framework is available on macOS, Windows Hypervisor Platform is enabled on Windows, or your user can access `/dev/kvm` on Linux.
2. **Disk space** checks the free space at the selected application-data location. It allows for the desktop-image download, an expanded working copy, and additional workspace capacity. Changing **System install** can change which disk or location is checked.
3. **Desktop image** checks whether the Neurodesktop image is already installed and whether it is current. Before the first launch, it also shows how much must be downloaded and an estimated download time.
4. **Virtual machine manager** checks whether a newer NeurodeskAppX release is available. This online update check timing out does not prevent an already installed desktop from starting.

The available options are:

- **SSH access:** Adds a clearly marked, managed entry to your SSH configuration so you can connect with `ssh neurodesk` while NeurodeskAppX is running. Leave this off if you only plan to use the graphical desktop.
- **System install:** Stores downloaded application data in your operating system's user cache. Leave this unchecked for portable mode. This is still a per-user installation and does not require admin/root access.
- **Shared folder:** Selects the host folder made available inside NeurodeskAppX. The default host folder is `~/neurodesktop-storage`, matching the standard Neurodesk App so both apps can access the same datasets and results without copying them. Inside NeurodeskAppX, open it at `/neurodesktop-storage` or through the home-directory link `/home/jovyan/neurodesktop-storage`.

NeurodeskAppX mounts the folder internally at `/vmsh-neurodesktop-storage`, but the Neurodesktop image links the standard paths above to that mount. No extra configuration is needed to share the default host folder between the two apps. The standard App's optional **Additional Directory**, mounted at `/home/jovyan/data`, is a separate setting. If your standard App uses a custom storage location, select that same host folder in NeurodeskAppX and ensure your account has read and write access. See [Data Storage](/getting-started/neurodesktop/storage/#local-storage) for more guidance.

Once all required checks pass, the main button becomes available:

- **Download & start** downloads and prepares the desktop image on the first run.
- **Start NeurodeskAppX** appears when the required image is already available.
- **Update & start** appears when an updated desktop image or application release is available; select **Skip** if you need to start the installed version without updating.

The initial download and image preparation take longer than subsequent launches. Closing the NeurodeskAppX window shuts down the virtual machine.

### Portable mode and system install

Both modes run without admin/root access:

- **Portable mode (default):** On Windows and Linux, downloaded data is stored in a `NeurodeskAppX-data` directory beside the app. Keep that directory with the executable when moving the portable installation.
- **System install:** Downloaded data is stored in your operating system's user cache instead of beside the executable. The app remains a standalone file that you can place anywhere within your user profile.
- **macOS:** Application data is stored in a user cache in both modes because an app bundle or its containing folder may not be writable.

Your selected shared folder is the safest place for data that must persist independently of the app or its downloaded desktop image. Keeping the default folder also makes it easy to move between NeurodeskAppX and the standard Neurodesk App.
