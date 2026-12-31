# Learnings

## 01 — Local GPU engineering

- Verify native CUDA computation before beginning large downloads or model installation.
- ARM64 compatibility goes beyond PyTorch. Check compiled wheels, CUDA extensions and private binary dependencies separately.
- A user-space Python environment and persistent caches can solve many installation issues without administrator privileges.
- Long-running jobs need resumable downloads, persistent checkpoints and restartable scripts. Terminal multiplexing alone does not survive a container restart.
- Local inference can be operated over ordinary SSH; an additional coding agent on the GPU host is unnecessary.

## 02 — Believable human motion is a distinct problem

A generative video can have attractive frames while exhibiting unrealistic motion across time.

The main failure modes observed in the Wan 2.2 tests were unnatural gaze, poorly motivated expression changes, exaggerated steps, uncertain object contact and loss of character continuity. Shorter cuts can conceal some failures, which is useful in editing but does not demonstrate that generation improved.

Measure movement relative to the correct reference: eye direction and visible attention targets; feet relative to the floor; hand and prop movement relative to one another; camera movement relative to the environment.

Frame-level intensity differences are useful for detecting changes or frozen motion. They cannot directly measure human intention, eye tracking, physical contact or anatomical correctness.

A useful follow-up experiment would use reference performances for a glance, a restrained smile and a walk-stop-turn sequence, then compare motion transfer against uncontrolled image-to-video generation.

## 03 — From video to persistent 3D environments

Generative video and generative 3D solve different problems. Video generates a sequence of images. A Gaussian scene represents spatial appearance using position, scale, rotation, opacity and color, allowing a renderer to synthesize views from camera poses.

A typical generative-world pipeline can be studied as several stages:

1. Generate or supply a panorama.
2. Estimate depth and spatial geometry.
3. Construct Gaussians.
4. Export the representation.
5. Render novel views and validate them.

Separating these stages helps diagnose errors and identify portability constraints. In the Mundus Fast experiment, independent export made it possible to work around an incompatible x86-oriented dependency while preserving the original Gaussian construction. Full Dev is still untested.

## 04 — Evaluating generated 3D

High visual coverage is necessary for a useful novel view, but low-opacity pixel counts do not measure spatial accuracy. Inspect geometry, parallax, occlusions, thin structures, scale consistency and foreground deformation.

Test identical camera paths and several translation distances across variants. Keep the input fixed when isolating reconstruction quality. Use real panoramic photography as well as generated panoramas to compare upstream input quality with geometry reconstruction.

A static generative Gaussian world is a potential virtual set. Dynamic characters, realistic contact, collision geometry and animated water are separate challenges.

## 05 — Research discipline

- Distinguish actual generated outputs from synthetic calibration tests.
- Keep measured timings separate from downloads and setup.
- Preserve model variants, seeds and experiment settings.
- Report failed conditions alongside successful examples.
- Treat a single visually appealing result as evidence that inference works, then test repeatability and generalization.

The priority for the coming days is to deepen the fundamentals of multi-view reconstruction and rendering, then carry those lessons into dynamic splatting and a smartphone-first spatial-video workflow.
