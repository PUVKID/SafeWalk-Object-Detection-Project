<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=SafeWalk-Object-Detection-Project&view=level&level=5)

**Reading levels** · [1 Beginner](level1.md) · [2 Explorer](level2.md) · [3 Practitioner](level3.md) · [4 Advanced](level4.md) · **5 Expert**

<!-- portfolio-doc-nav:end -->

# SafeWalk · Level 5 — Expert

## Bound the generalization claim

Phase 1 compares AP50 on class-specific subsets from the overall test split. Phase 2 tries the highest-scoring available weights first. Its final evaluation uses the overall test split, including images used for model selection. Match each per-class result to its evaluated class ID before relying on the printed class labels, especially when a class has no test labels.

When run, the final evaluation cell computes v8 metrics on the test split. It uses 0.652 as the fixed v7 mAP50 reference. The public notebook does not store output for that cell.

For a separate generalization check, use an independent holdout. Group nearby frames by capture sequence or location and inspect duplicate content across splits. These are proposed checks rather than completed results. The example class-based cautions do not demonstrate distance estimation, collision prediction or pedestrian safety.

Split by location or capture sequence when testing generalization.

Nearby frames may otherwise make the test set unusually easy.

[Full project guide](../../README.md) · [Korean level 5](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)

## Source materials at this level

- [Base notebook · Eight pedestrian-environment labels](../revisions/step-1.md#user-content-reading-level-5)
- [Experiment configuration and run records](../revisions/step-2.md#user-content-reading-level-5)
