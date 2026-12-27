# Experiment configuration and run records

[Project overview](../../README.md) · [한국어](../../../docs/revisions/step-2.md)

[1 Beginner](#user-content-reading-level-1) · [2 Explorer](#user-content-reading-level-2) · [3 Practitioner](#user-content-reading-level-3) · [4 Advanced](#user-content-reading-level-4) · [5 Expert](#user-content-reading-level-5)

<div id="reading-level-1"></div>

## LEVEL 1 · Beginner

The experiment folder preserves configurations and records for reading the notebook workflow. It is supporting evidence for the same eight-class detection problem.

[Same level in Korean](../../../docs/revisions/step-2.md#user-content-reading-level-1) · [Previous: base notebook](step-1.md#user-content-reading-level-1)

<div id="reading-level-2"></div>

## LEVEL 2 · Explorer

Phase 1 configures 15–40 epochs by class. Phase 2 configures 150 epochs of joint fine-tuning. The published joint-training CSV contains validation rows for epochs 1–11. When run, the final evaluation cell computes v8 metrics on the test split. It uses 0.652 as the fixed v7 mAP50 reference. The public notebook does not store output for that cell.

[Same level in Korean](../../../docs/revisions/step-2.md#user-content-reading-level-2) · [Previous: base notebook](step-1.md#user-content-reading-level-2)

<div id="reading-level-3"></div>

## LEVEL 3 · Practitioner

The notebook first reserves test images for the bollard and crosswalk classes. Each reservation is capped at 100 images and at 15% of the images available for that class, rounded down. An image selected for both classes enters the test set once.

| Split | Allocation after the reservation |
| --- | --- |
| Training | 74% of the remaining images, rounded down |
| Validation | 21% of the remaining images, rounded down |
| Test | The rest of the remaining images plus the reserved images |

The percentages for training and validation use the remaining images as their denominator. Read the args.yaml and results.csv from the same run to compare epoch, precision, recall, mAP50 and mAP50–95. Inference, video demonstrations and exports require their own environment and weights.

[Same level in Korean](../../../docs/revisions/step-2.md#user-content-reading-level-3) · [Previous: base notebook](step-1.md#user-content-reading-level-3)

<div id="reading-level-4"></div>

## LEVEL 4 · Advanced

The historical timing recipe measures one randomly selected image with 10 warm-up iterations and 100 timed repetitions. Record the device and configuration alongside any timing.

[Same level in Korean](../../../docs/revisions/step-2.md#user-content-reading-level-4) · [Previous: base notebook](step-1.md#user-content-reading-level-4)

<div id="reading-level-5"></div>

## LEVEL 5 · Expert

The test set participates in starting-model selection. The runtime example shows class-based caution labels; distance and collision prediction and real-world pedestrian safety were outside the documented validation.

[Same level in Korean](../../../docs/revisions/step-2.md#user-content-reading-level-5) · [Previous: base notebook](step-1.md#user-content-reading-level-5)
