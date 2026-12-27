# Samuel Raju Bethala

I studied chemistry at IIT Bombay and got into computer vision while trying to count cells in fluorescence microscopy images. One of the stranger bugs I tracked down was a segmentation model counting cells that didn't exist along the seams between image tiles.

That experience still shapes how I work. I like taking a result that looks convincing and changing one thing at a time to see where it breaks. Right now I'm especially interested in how to adapt medical imaging models to a new hospital when clinicians can label only a handful of images.

[Portfolio](https://blck-iris.github.io/) · [Google Scholar](https://scholar.google.com/citations?user=IL5EoW4AAAAJ) · [LinkedIn](https://www.linkedin.com/in/samuel-raju-bethala-9a5637214/)

## Three questions behind my projects

### [Brain MRI](https://github.com/blck-iris/explainable-brain-tumor-mri) · What does a high ROC AUC hide?

In our [preprint](https://doi.org/10.64898/2026.08.06.26359900), MobileNetV2 and a three-model ensemble both scored **0.994 ROC AUC** to three decimals. On the 38 test images, MobileNetV2 made two mistakes at the decision threshold and the ensemble made seven. In a separate [follow-up experiment](https://github.com/blck-iris/explainable-brain-tumor-mri/blob/main/docs/efficiency.md) on a different split, I grouped visually similar images together and tested smaller models under blur and noise. One warning sign stood out. Under blur, the small augmented classifier correctly rejected only **37.9%** of negative images.

### [BioEval](https://github.com/blck-iris/bioeval-open-llms) · Would a model still pick the same answer if I moved it from A to C?

I rotated the answer choices and varied the prompt across 2,105 multiple-choice questions. In **30 of 32** model, prompt and task combinations, the position-bias test gave a nominal p-value below 0.05. The [audit](https://github.com/blck-iris/bioeval-open-llms/blob/main/results/REPORT.md) also tracks how often individual answers changed.

### [ContinualRAG-BEIR](https://github.com/blck-iris/ContinualRAG-BEIR) · What should a search system forget when it runs out of space?

I compared **26 eviction policies** on repeated and new queries. Only 6.5% of the documents relevant to the test queries had also been relevant to any earlier usage query. That small overlap motivated [CAGE](https://doi.org/10.2139/ssrn.7622918), a policy that reserves most of its space for documents representative of each domain.
