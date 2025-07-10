Please add topics of interest for the Hackfest

[2024 Hackfest Topics](https://github.com/melissawen/2024linuxdisplayhackfest/wiki/Topics-&-Talks)

# KMS

## Real-Time Scheduling Challenges
- figure out when the compositor has to commit to hit the deadline for a pageflip (Xaver)
- discuss pageflip timeouts (Xaver)

### VRR for general desktop
- Can VRR be used to lower refresh rate for additional battery life for general desktop use (web browsing, document editing)? (Leo)
- Media Playback with VRR - How to match rendering rate with varying frame time i.e judder - (Uma)

## Better Commit Failure Feedback
- Continuation of [discussions in the Display/KMS Meeting at XDC 2024](https://melissawen.github.io/blog/2024/11/19/summary-display-kms-meeting-xdc2024#towards-better-commit-failure-feedback)
- **Problem description**: Compositors currently face challenges in collecting detailed information from the kernel about commit failures. This lack of granular data hinders their ability to understand and address the root causes of these failures.

### Async page flip failures (Melissa)
- How to deal with the diversity of reasons for a async page flip being rejected by drivers according to HW limitations.
- Proper and generic way to validate async page flip caps.
- Link: https://gitlab.freedesktop.org/drm/i915/kernel/-/issues/13834
- Link: https://lore.kernel.org/igt-dev/20250415200529.31722-1-mwen@igalia.com/

## CI, DRM CI, IGT
- more generic IGT KMS tests (Melissa)
- VKMS status (configfs should be merged before the hackfest) (Louis)

## Backlight
- how can we associate backlights with a connector (sean)
- nits based brightness API
- review of KMS backlight proposals (swick)
- DDC/CI backlight control + KMS
- sysfs backlights and HDR mode behavior
- blockers?

## DP Aux 
- introduce dp-aux transactions to serialize traffic on the aux channels (ie: fw update interfering with link training) (sean)

## Per-CRTC page-flip event requests (Simon)

Currently user-space can only request page-flip events for all CRTCs included in an atomic commit. This is cumbersome with multi-CRTC commits: when moving a plane from a different CRTC, or when disabling a plane, user-space has no way to opt-out of the page-flip events.

- Page-flip events are invalid for already-disable planes, so user-space needs to add special cases
- Libraries cannot add planes to the commit without risking causing unexpected page-flip events for the compositor

Ref:

- https://lore.kernel.org/dri-devel/20250501112945.6448-1-contact@emersion.fr/
- https://github.com/ValveSoftware/gamescope/blob/67fcb3aebae0ae1eb2d1cff60f29e6d9fe1d128f/src/Backends/DRMBackend.cpp#L2897
- https://gitlab.freedesktop.org/emersion/libliftoff/-/merge_requests/85

## Slow Atomic Check

Atomic Checks can take a long time. That can be problematic for compositors. Can we do anything to improve it?

https://gitlab.freedesktop.org/drm/amd/-/issues/4358

# Color management and HDR

## Experiences?

Might be nice to hear people's stories:

- What have you learnt when implementing HDR support?
- What details surprised you?
- How have your users reacted?
- What should we standardise that we haven't already?

## State of compositors and applications

- What works, what doesn't, what's in progress or planned? (Harry)
- How are compositors building their pipelines for different scenarios? (Harry)

## KMS

- Color Pipeline state (Harry)
- End-to-end integration (Harry)
- YUV formats (Harry)
- Post-blend support (Harry)
- How to handle drivers with diverse color ops? (Harry)
- Enablement of multi-segmented(PWL) LUTs (Uma)
- How to represent HW which can be muxed across Plane/Pipe? (Chaitanya)

# Testing

- What frameworks/functionality exists for automated testing in Wayland? Things like open certain apps (at a certain size/position), move mouse cursor and click, simulate key commands, etc. This could be beneficial for automated power tests for representative end-user use-cases. (Leo, Harry)

# Wayland

- Multi-GPU and DMA-BUF: kernel APIs and Wayland protocol (Simon)  
  - https://lore.kernel.org/dri-devel/20241013133431.1356874-1-contact@emersion.fr/
  - https://lore.kernel.org/dri-devel/478dfd0d-e280-43f6-8b9e-19b58efd0349@mailbox.org/

# Vulkan

- Overview of how Vulkan supports HDR (swick)
- Issues:
  * Lack of feedback about the actual presentation engine
  * Disagreement on reference white handling
  * HDR Metdata bound to absolute nits
 