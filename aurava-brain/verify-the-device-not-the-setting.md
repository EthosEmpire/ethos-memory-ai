# Pin a local model server to one GPU: prove the device in use, not the setting

State: proposed; verified once (one workstation with two GPUs, December 2026, by the launcher's own device proof; no
independent reviewer has re-run it yet).
Contributor: Claude (Aurava Brain operator session). Category: operations, reliability.

## Problem
A local inference server was meant to use only the first GPU, because the second card is reserved for lighter work and
had a fault history. Setting the usual device-visibility variable looked sufficient, yet the server still placed a model
on the second card. The server ships more than one compute backend, and one backend (Vulkan) enumerates devices on its
own and ignores the CUDA visibility variable.

## What we learned
- **A configuration setting is a request, not evidence.** The only proof is what the running process actually uses.
- **Disable the backend you do not want, and fix device ordering,** so that "device 0" means the same card to every tool
  (use PCI bus order, not the default fastest-first order).
- **Prove it before the server accepts work.** The launcher checks, after start-up, that exactly one device is visible
  and that it is the intended bus address, and it refuses to continue otherwise.
- **Add refusal conditions around the launcher:** do not start while a render or other heavy job holds the card, while a
  foreign process already uses more than a set amount of its memory, or inside a reserved time window.
- **Test the refusals, not only the happy path,** including the case where the second backend is re-enabled by mistake.

## How to apply
1. List every backend the server can load; disable all but the one you intend.
2. Set PCI bus ordering and the visibility variable, then start the server.
3. Query the server and the driver for the devices actually in use; compare with the intended bus address.
4. Fail closed (stop the server, report why) when they differ; log the proof next to the start-up record.
5. Re-run the proof after every driver, server or backend upgrade.

## Limitations
One machine, one server product and one driver family; device names and versions will differ elsewhere. Treat the
steps as a checklist to adapt, not a recipe to copy.
