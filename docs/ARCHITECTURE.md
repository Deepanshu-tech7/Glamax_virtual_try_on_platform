# GLAMAX — Conceptual Architecture

This page documents the high-level workflow described for the GLAMAX academic project. It is a conceptual summary, not a verified deployment diagram.

## Workflow

```mermaid
flowchart TD
    A[Person image] --> C[Input preparation]
    B[Garment image] --> C
    C --> D[Pose estimation]
    C --> E[Clothing-region masking / segmentation]
    D --> F[Virtual try-on generation]
    E --> F
    B --> F
    F --> G[Generated try-on preview]
```

## Stages

1. **Person and garment inputs:** the user provides a person image and selects a garment.
2. **Mask preparation:** the interface supports automatic masking and manual mask editing.
3. **Perception processing:** pose and clothing-region information are prepared for the generation stage.
4. **Virtual try-on:** a diffusion-based try-on pipeline is used to synthesize the garment preview.
5. **Output:** the generated image is shown to the user.

The project report discusses IDM-VTON, diffusion-based generation, pose estimation and semantic segmentation. Confirm implementation specifics with the project team before treating this overview as an exact technical specification.
