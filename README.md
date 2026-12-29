<h1 align="center">STLR-MAE</h1>

<p align="center">
  <strong>Spatial–Temporal Latent Routing for Masked Autoencoding in Earth Observation</strong>
</p>

> **Coming Soon**
>
> We will release the official PyTorch implementation and pretrained weights here upon acceptance of the paper.

## Overview

STLR-MAE learns from satellite images of the same location taken at different times. During pretraining, it reconstructs masked image patches using evidence from nearby regions and other dates. A shared Transformer uses temporal and spatial queries to gather information across the image sequence.

## Downstream tasks

| Task | Prediction |
| --- | --- |
| Scene classification | The function of a site across multiple observations |
| Binary change detection | A map of where buildings have changed between two dates |
| Semantic change detection | Where land cover changed and which classes were present before and after |
| Multitemporal segmentation | Seasonal crop maps or per-date maps of land cover and buildings |
