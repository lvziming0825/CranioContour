![CranioContour — cranial base-referenced tooth–lip morphology](assets/cranio-contour-hero.png)

# CranioContour

**Cranial base-referenced dense contour quantification of tooth–lip morphology on lateral cephalograms.**

> **Code release pending.** This repository currently provides a project overview. The source code and example workflow will be made publicly available here after publication of the associated article.

## Overview

CranioContour is a research workflow for quantifying and visualizing tooth–lip morphological changes between pre- and post-treatment lateral cephalograms. It combines cranial base registration, operator-guided contour annotation, and measurements within a shared physical coordinate system.

The framework is described in the manuscript:

*How Can Tooth–Lip Morphology Be Quantified on Lateral Cephalograms? A Cranial Base–Referenced Dense Contour Approach*

Li Jiang, Yang Lyu, and Fengcong Wang.

Publication details and a formal citation will be added when available.

## Workflow

| Stage | Purpose |
| --- | --- |
| **1 · Register** | Calibrate physical image scale and align serial cephalograms using a cranial base region, operator-guided initialization, and ECC refinement. |
| **2 · Trace** | Annotate dental and lip contours, then resample and smooth them to obtain dense contour representations. |
| **3 · Quantify** | Express contour relationships in millimeters within the reference coordinate system and visualize registered image-intensity differences with heatmaps. |

The workflow supports morphological measurement and visualization. The associated study does not train an AI model or establish a treatment-prediction system. Image-intensity difference heatmaps are distinct from calibrated displacement measurements.

## Availability

- **Available now:** project description and conceptual artwork.
- **Planned after article publication:** source code, environment setup instructions, and an example workflow.
- **Clinical data:** patient radiographs and study records are not included in this repository. Data requests should follow the associated article's data-availability statement.

Installation and execution instructions will accompany the code release. There is currently no installable software package in this repository.

## About the illustration

The banner is an AI-generated conceptual illustration of registration, contour tracing, and quantification. It is not a patient image, a software screenshot, or a measured scientific result.

## Updates

The code release and publication details will be announced in this repository. You can use GitHub's **Watch** feature to follow updates.
