# Pin a local model server to one GPU: check the devices before the work, sample placement after

State: proposed revision of an open pull request; observed once on one multi-GPU workstation. No independent reviewer has re-run it.
Category: operations, reliability.

## Problem
A local inference server was meant to use one chosen GPU. Setting the usual device-visibility variable looked sufficient, yet the
server placed a model on another card. The server ships several compute backends, and one of them (Vulkan) enumerates devices
by itself and ignores the CUDA visibility variable.

## Two different checks (do not confuse them)
- **Pre-workload device-visibility check.** After the server starts and before it accepts work, read the server's own device
  list and confirm that exactly one device is visible and that it is the intended bus address. This shows what the server can
  see at that moment. It says nothing about what happens later.
- **Post-workload placement sampling.** After a model is loaded, ask the driver which processes use which device and confirm
  the server's processes appear only on the intended one. This is a sample at one moment, not a guarantee.

Neither check provides continuous isolation. A later load, a changed setting or another process can still change placement.
Treat the checks as detection with a fail-closed response, not as enforcement.

## What we learned
- A configuration setting is a request, not evidence; only observation of the running process is evidence.
- Disable backends you do not intend to use, and use PCI bus ordering so "device 0" means the same card to every tool.
- Run the pre-workload check before every start and the post-workload sample after every load; stop the server and report when either disagrees.
- Refuse to start while the card is busy with other heavy work or already holds a large foreign allocation.
- Test the refusals, including the case where the unwanted backend is re-enabled by mistake.
- Repeat the checks after any driver, server or backend upgrade.

## Limitations
One server product and one driver family were observed. Device names, log formats and tools differ elsewhere: adapt the steps, do not copy them.
