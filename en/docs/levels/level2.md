<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=SafeWalk-Object-Detection-Project&view=level&level=2)

**Reading levels** · [1 Beginner](level1.md) · **2 Explorer** · [3 Practitioner](level3.md) · [4 Advanced](level4.md) · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# SafeWalk · Level 2 — Explorer

## Follow the dataset and training flow

| Stage | What changes |
| --- | --- |
| Label mapping | Dataset-specific names and IDs map to eight shared classes. |
| Merge and split | Five-field YOLO bounding-box rows are used; segmentation rows are excluded. Source splits are pooled and then split again. |
| Training | Individual-class runs precede joint fine-tuning from a selected starting model. |
| Evaluation | Read configuration and metric records from the same run before comparing results. |

The experiment notes separate Phase 1 class-specific training from the Phase 2 joint fine-tuning configuration. For the starting weights, Phase 2 first tries the available Phase 1 candidate with the highest AP50 on its class-specific test subset.

The project brings several sources into a shared set of eight classes.

Each box carries a location and a class.

[Full project guide](../../README.md) · [Korean level 2](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)

## Source materials at this level

- [Base notebook · Eight pedestrian-environment labels](../revisions/step-1.md#user-content-reading-level-2)
- [Experiment configuration and run records](../revisions/step-2.md#user-content-reading-level-2)
