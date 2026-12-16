# MacNestly graphics backend plan

## Current state

The app currently launches and configures VMs through `reims-ctl`. Reims vGPU presents a paravirtual graphics device to macOS; guest graphics commands are processed on the Linux host through a Vulkan driver and the selected host GPU. This is shared host-GPU execution, not passing the physical GPU's PCI function into macOS. The current app exposes the host GPU selector and the existing Reims graphics option, but does not contain or own that engine.

The current engine does not provide a user-set “VRAM size” control. Avoid presenting a fake 1 GB VRAM slider: the amount and placement of guest-visible graphics memory is part of the virtual device protocol and host allocation design, not a QEMU video-memory knob.

## MacNestly engine boundary

Keep the app independent from implementation details behind a VM-engine adapter. The UI should call a stable MacNestly API for:

- host capability discovery (KVM, Vulkan devices, memory, storage, supported guest architectures);
- VM create, list, inspect, start, stop, delete, and settings;
- USB attach/detach and shared-folder configuration;
- logs, health checks, and graphics-backend status.

The first adapter can continue to call `reims-ctl` so the existing VM workflow remains usable. A later adapter can use a MacNestly-built QEMU and graphics backend without rewriting the GTK and web interfaces. Do not label the current Reims-backed path as a MacNestly engine until that replacement exists.

## Work needed for an owned vGPU

An app rename alone does not create a virtual GPU. A compatible implementation requires coordinated components on both sides of the VM boundary:

1. A documented guest-visible device contract: device identity, queues/rings, shared-memory buffers, synchronization, interrupts, reset, display modes, and failure behavior.
2. A QEMU device that exposes that contract to the guest and safely maps guest memory to the host graphics process.
3. A macOS guest driver and Metal-facing command encoder that send supported work to the virtual device.
4. A host Vulkan renderer/runtime that decodes and executes that work on the selected GPU, presents frames, and handles device loss.
5. Versioned compatibility, resource limits, cleanup, diagnostics, and tests on each supported Vulkan driver family.

Start with a narrow, testable surface (device discovery, command submission, one render path, display presentation) before claiming broad Metal or macOS-version support. Keep CPU fallback and the existing Reims adapter available while a new backend is experimental.

## Host and packaging rules

- Detect host Vulkan GPUs explicitly and show the selected device name. Never silently fall back to CPU rendering while claiming acceleration.
- Explain that the VM shares the host GPU and that fixed VRAM is not currently configurable.
- Keep engine binaries and VM data in MacNestly's user-space data locations or package-owned paths. Do not change system configuration as an automatic setup step.
- Track licenses and provenance for any upstream code or binary used. Do not rebrand upstream components as MacNestly-owned work.

## References

- [Reims vGPU architecture](https://github.com/steelbrain/reims-vgpu/blob/master/docs/architecture.md)
- [Reims vGPU project overview](https://github.com/steelbrain/reims-vgpu)
- [Reims vGPU installation and host requirements](https://reims-vgpu.com/docs/install/)
