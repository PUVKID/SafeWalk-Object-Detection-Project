<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=SafeWalk-Object-Detection-Project&view=level&level=4)

**Reading levels** · [1 Beginner](level1.md) · [2 Explorer](level2.md) · [3 Practitioner](level3.md) · **4 Advanced** · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# SafeWalk · Level 4 — Advanced

## Check where data and measurements diverge

Review the actual class mapping before training. If name mapping fails entirely, the sorted-ID fallback requires verification. Pre-existing train, validation and test splits are pooled before splitting again, and the notebook does not check duplicate image content.

The historical timing recipe repeatedly uses one randomly generated 640×640 image, with ten warm-up calls and one hundred timed calls. Keep that recipe and device configuration with any reported time. It does not describe a field test.

Check coordinate conversions after resize and padding.

Inspect small, partially hidden objects separately.

[Full project guide](../../README.md) · [Korean level 4](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)

## Source materials at this level

- [Base notebook · Eight pedestrian-environment labels](../revisions/step-1.md#user-content-reading-level-4)
- [Experiment configuration and run records](../revisions/step-2.md#user-content-reading-level-4)
