# GLAMAX — AI-Powered Virtual Try-On Platform

A B.Tech Artificial Intelligence & Machine Learning major project exploring virtual garment visualization using Computer Vision and Generative AI.

**Project portfolio by:** Deepanshu Garkoti  
**Role:** Computer Vision Specialist — Perception & Processing Lead  
**Institute:** Dr. A.P.J. Abdul Kalam Institute of Technology, Tanakpur  
**Project period:** January–June 2026

## Overview

GLAMAX aims to help users preview garments on their own images. The project workflow described in the academic report combines person and garment inputs, pose estimation, semantic clothing-region processing, and a diffusion-based virtual try-on pipeline to generate a visual result.

## Application walkthrough

The screenshots below are arranged in the order of the demonstrated workflow.

### 1. Input interface

The starting interface for providing the person image and garment input before processing.

![GLAMAX input interface](screenshots/01-input-interface.png)

### 2. Masked person output

The prepared person image with the clothing region mask, used as an intermediate input for the try-on workflow.

![Masked person output](screenshots/02-masked-output.png)

### 3. Try-on inputs

The person image, selected garment, and masked output are shown together before generation. This illustrates how the inputs are brought together for the virtual try-on step.

![GLAMAX try-on inputs](screenshots/03-tryon-inputs.png)

### 4. Generated virtual try-on result

The final preview showing the garment visualization on the person image.

![Generated virtual try-on result](screenshots/04-generated-tryon.png)

## Demo video

A screen recording of the application is available in the [demo folder](demo/).  
*The video will appear here once the MP4 has been uploaded to the repository.*

## Key workflow

1. Upload a person image and select a garment.
2. Prepare the input images.
3. Estimate human pose and identify relevant clothing regions.
4. Process the inputs through a generative virtual try-on pipeline.
5. Display the generated try-on preview.

## Technology areas

- Python and PyTorch
- Computer Vision and image preprocessing
- OpenPose / MediaPipe
- IDM-VTON and diffusion-based image generation
- Hugging Face Diffusers
- FastAPI and React.js

*This technology list reflects the project report and team project context; it is not a claim that every component was independently implemented by me.*

## My role

I contributed as **Computer Vision Specialist — Perception & Processing Lead** within the final-year project team, focusing on the computer-vision/perception side.

This was a collaborative academic project. This repository is my individual portfolio presentation of the project; it does not claim sole authorship of the complete system.

## Repository structure

- `docs/ARCHITECTURE.md` — conceptual system workflow
- `docs/PROJECT_NOTES.md` — project scope and publishing notes
- `screenshots/` — ordered application screenshots
- `demo/` — screen-recording demo

## Source-code availability

The original application source code is not included in this repository at present. This repository currently serves as project documentation and a visual portfolio entry, not as a runnable code release.

## Academic report

The report can be added after checking team consent and removing student IDs, signatures, contact details, and other private information.

---

**Presented by Deepanshu Garkoti.**
