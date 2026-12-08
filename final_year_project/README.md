# FINAL YEAR PROJECT
## Zero-shot Forecasting with Time-series Foundation Models

This repository contains the implementation of my final-year university project, which explores the use of foundation models for time-series forecasting.

The project compares the forecasting performance of:

- Gradient Boosting Model (GBM)
- TimesFM (Zero-shot)
- Chronos (Zero-shot)
- Chronos Fine-Tuned on LoRA Adapters
- TiRex

Experiments are conducted on real-world dataset. Traffic monitoring data was collected from a road intersection in Iași, Romania where six HD IP cameras stream video at 25 FPS
over a private 5G network to a GPU powered Multi-access Edge Computing node running a video analytics pipeline.

Model performance is evaluated using common forecasting metrics such as MAE, MAPE, and WAPE.

Data:
* [EdgeTraffic](https://dl.acm.org/doi/10.1145/3802513.3803482) (Romania, experiment 1)
* [CarbonOracle](https://ieeexplore.ieee.org/document/10971854) (Cyprus, experiment 2)
