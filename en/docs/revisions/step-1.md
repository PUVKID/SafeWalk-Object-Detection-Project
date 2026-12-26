# Base notebook · Eight pedestrian-environment labels

[Project overview](../../README.md) · [한국어](../../../docs/materials/001-step-1/README.md)

[1 Beginner](#user-content-reading-level-1) · [2 Explorer](#user-content-reading-level-2) · [3 Practitioner](#user-content-reading-level-3) · [4 Advanced](#user-content-reading-level-4) · [5 Expert](#user-content-reading-level-5)

<a id="reading-level-1"></a>

## LEVEL 1 · Beginner

The notebook combines object-detection examples from pedestrian environments into eight classes: bicycle, kickboard, bollard, car, motorcycle, stairs, crosswalk and people.

[Same level in Korean](../../../docs/materials/001-step-1/README.md#user-content-reading-level-1) · [Next: experiment records](step-2.md#user-content-reading-level-1)

<a id="reading-level-2"></a>

## LEVEL 2 · Explorer

Dataset-specific class names map to a shared set of IDs before training. The merge uses five-field YOLO bounding-box labels. Segmentation rows are excluded.

[Same level in Korean](../../../docs/materials/001-step-1/README.md#user-content-reading-level-2) · [Next: experiment records](step-2.md#user-content-reading-level-2)

<a id="reading-level-3"></a>

## LEVEL 3 · Practitioner

For bollards and crosswalks separately, the notebook rounds down 15% of the images labeled with that class and reserves up to 100 images for testing. If the same image is selected for both classes, it appears once in the test set. Of the remaining image count, the notebook rounds down 74% for training and 21% for validation. The remaining images go to testing. The notebook cell title says 7:2:1.

[Same level in Korean](../../../docs/materials/001-step-1/README.md#user-content-reading-level-3) · [Next: experiment records](step-2.md#user-content-reading-level-3)

<a id="reading-level-4"></a>

## LEVEL 4 · Advanced

The workflow trains individual classes before joint fine-tuning. Example inference uses confidence 0.4, IoU 0.45, image size 640 and at most 50 detections.

[Same level in Korean](../../../docs/materials/001-step-1/README.md#user-content-reading-level-4) · [Next: experiment records](step-2.md#user-content-reading-level-4)

<a id="reading-level-5"></a>

## LEVEL 5 · Expert

Earlier source splits are pooled before re-splitting and the notebook does not check duplicate image content. Its sorted-ID fallback deserves review when name matching fails. Test scores are used to choose the starting model for the next phase.

[Same level in Korean](../../../docs/materials/001-step-1/README.md#user-content-reading-level-5) · [Next: experiment records](step-2.md#user-content-reading-level-5)
