<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=SafeWalk-Object-Detection-Project&view=level&level=3)

**Reading levels** · [1 Beginner](level1.md) · [2 Explorer](level2.md) · **3 Practitioner** · [4 Advanced](level4.md) · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# SafeWalk · Level 3 — Practitioner

## Match the settings to a run

1. Read the class-name/ID mapping output before using merged labels.
2. Check the reported split counts. Bollards and crosswalks have a forced test allocation capped at 100 images and 15% per class. The rest use the documented 74% training, 21% validation and remainder testing settings.
3. Pair the configuration file and epoch results for the same run. Read precision, recall, mAP50 and mAP50–95 with their epoch and split.
4. Treat video inference and exports as separate tasks that require the matching weights and environment.

**Inspect sample boxes after merging labels.**

Verify the class index against the final class list before running evaluation.

[Full project guide](../../README.md) · [Korean level 3](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md)

## Source materials at this level

- [Base notebook · Eight pedestrian-environment labels](../revisions/step-1.md#user-content-reading-level-3)
- [Experiment configuration and run records](../revisions/step-2.md#user-content-reading-level-3)
