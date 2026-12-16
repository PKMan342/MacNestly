# MacNestly

MacNestly is a Linux desktop application for creating and managing macOS virtual machines. Its interface and Debian package are MacNestly-branded. The current VM engine is Reims vGPU through `reims-ctl`; MacNestly does not yet contain its own QEMU or vGPU engine.

## Current capabilities

- Guided VM creation with macOS version, CPU, RAM, disk size, host Vulkan GPU, graphics backend, display, audio, and network settings.
- VM start, stop, settings, status, logs, and safe deletion controls.
- USB passthrough with device return to Linux, device capacity limits, and iPhone troubleshooting.
- Shared folders over QEMU's private SMB network.
- Native GTK app and local web interface.

The current accelerated path uses the selected host Vulkan GPU. It runs macOS graphics through the Reims vGPU device and its guest drivers; this is GPU sharing, not exclusive PCI passthrough, and does not assign a fixed amount of VRAM to the guest. See [the MacNestly GPU backend plan](docs/GPU_BACKEND.md).

## Run from source

Install the Linux runtime dependencies declared in `debian/control`, install the current Reims vGPU engine separately, then run:

```sh
python3 native_app.py
```

## Updates

Update checking is shown in the interface but disabled until MacNestly has an official GitHub repository and release feed. It cannot offer packages from another project.

## Platform scope

The current app targets Linux with QEMU/KVM and Reims vGPU. Windows support and a MacNestly-owned VM/vGPU engine have not been implemented.
