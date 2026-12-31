# 30 Days of Gaussian Splatting

A hands-on research journal exploring Gaussian splatting, generative 3D worlds, dynamic scenes and spatial video.

**Started:** 30 December 2026  
**Hardware:** NVIDIA DGX Spark (GB10, ARM64, CUDA 13)

The goal is to learn the technology by building, testing and measuring real systems. Each day documents experiments, observations, limitations and the questions that follow.

## Progress

| Day | Experiment | Outcome |
| --- | --- | --- |
| 01 | DGX Spark setup | Native ARM64 PyTorch and CUDA verified |
| 01 | Wan 2.2 generative video | First short film and human-motion benchmark |
| 02 | Mundus Fast on ARM64 | First generative 3D scene and novel-view render |

## Day 01 — Generative video and human motion

I began by configuring an NVIDIA DGX Spark for remote, local inference. The environment was ARM64 and initially had limited tooling, network access and temporary storage. Installing native PyTorch CUDA wheels in a user-space environment and moving caches to persistent storage enabled real GPU computation without administrator access.

### The Last Ferry

I tested **Wan 2.2 TI2V 5B** by turning a six-panel storyboard into a short romantic comedy. The objective was to determine whether image-to-video generation can produce believable character performance and maintain continuity.

| Experiment | Result |
| --- | ---: |
| Initial film duration | 41.25 seconds |
| Generation resolution | 448 × 800 |
| Inference steps | 30 |
| Completed human-motion experiments | 31 |
| Production baseline clips | 5 |
| Timed generations | 29 |
| V3 edited duration | 21.71 seconds |

I investigated four areas:

- **Eyes and gaze:** fixation, attention changes and blinks.
- **Facial expressions:** subtle smiles, eyebrows and emotional transitions.
- **Biomechanics:** walking, turning, weight transfer and ground contact.
- **Physical interactions:** character contact, shared props and continuity.

Some choices reduced visible facial-region pixel movement by 22–39% in selected comparisons. This is a narrow motion proxy; quieter pixels do not establish realistic gaze or acting. The final edit reused 47.4% of its frames from the first film. Shorter cuts and better editing contributed substantially to the improvement.

**Conclusion:** the motion remains unconvincing, particularly walking and interactions. This video baseline motivates the investigation of controllable motion, dynamic Gaussian representations and persistent spatial environments.

## Day 02 — A generative 3D world on ARM64

I explored **Mundus Dev (Fast)** by Sperid Labs. Unlike image-to-video generation, this system constructs a static, explorable Gaussian representation of a scene.

The official installation used an x86-64 binary dependency. The working ARM64 approach preserved the main Fast construction pipeline and used an independent Gaussian exporter. The full Dev variant has not been verified on this hardware.

The test scene was a ferry deck at golden hour, generated from a text prompt.

| Measured result | Value |
| --- | ---: |
| Gaussian count | 1,999,396 |
| Panorama resolution | 3200 × 1600 |
| Fast pipeline generation time | 118.8 seconds |
| Panorama generation | 76.0 seconds |
| Geometry construction | 36.8 seconds |
| Peak CUDA allocation | 38.6 GiB |
| Compressed SOG asset | 14.2 MB |
| Novel-view video | 10 seconds at 24 fps |

The scene can be rendered from translated and rotated camera poses. At the tested one-metre forward translation, around 0.74% of pixels had opacity below 0.5. This is a coverage measure and is insufficient to establish geometry accuracy.

The environment looked promising at its starting viewpoint. Railings and floor geometry showed deformation and texture smearing, and the static scene cannot model moving people or water.

**Next question:** how much of the error comes from the generated panorama versus depth estimation and Gaussian construction? A controlled test using a real 360-degree photograph should help isolate these stages.

## Technical roadmap

- Static 3D reconstruction from real photographs and camera poses.
- Gaussian parameterization, rasterization and scene representation.
- Novel-view quality, compression and interactive rendering.
- Dynamic scenes and 4D Gaussian splatting.
- Smartphone-first spatial-video creation.

The roadmap will evolve as the experiments reveal what works.

## Resources

- [Wan2.2](https://github.com/Wan-Video/Wan2.2)
- [Mundus Dev](https://github.com/speridlabs/mundus-dev)
- [Iris-360](https://github.com/speridlabs/iris-360)
- [Orb](https://github.com/speridlabs/orb)
- [SuperSplat](https://github.com/playcanvas/supersplat)

See [Learnings](LEARNINGS.md) for the technical conclusions and research questions that carry forward.

This is a documentation-only public journal. Source code, experimental videos, raw logs, model weights and private infrastructure details are maintained separately. Reported measurements summarize individual local experiments; they are not independent model benchmarks.
