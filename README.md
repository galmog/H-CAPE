# H-CAPE: Hierarchical Part Correspondence for Category-Agnostic Pose Estimation

> **H-CAPE: Hierarchical Part Correspondence for Category-Agnostic Pose Estimation**
>
> Boaz Taitler, Gal Almog, Omri Dan, Nadav Magal
>
> Abstract: Keypoint detection is typically formulated as a supervised prediction problem tied to specific object categories and fixed keypoint definitions. Even recent category-agnostic pose estimation (CAPE) methods that employ matching (such as matching learned keypoint tokens to query features via cross-attention) still rely on training to internalize keypoint structure, limiting their generalization to domains and configurations seen during training. In this work, we argue that this limitation is inherent to treating keypoints as the primary learning target. We propose a fundamentally different matching formulation: rather than learning to match keypoint representations, we cast keypoint estimation as hierarchical region correspondence. Our approach, H-CAPE, decomposes objects into semantically coherent parts, retrieves corresponding parts across instances using pretrained embeddings, and transfers keypoints via dense pixel-level correspondence within matched regions. Unlike prior CAPE matching, which operates at the keypoint level and requires training on keypoint-annotated data, our matching operates hierarchically: first at the part level, then at the pixel level, using only frozen, pre-trained models. Keypoint locations emerge as a byproduct of region alignment, without requiring the model to internalize category-specific or keypoint-specific structure. This formulation enables a single, pre-trained model to operate across arbitrary visual domains and arbitrary keypoint definitions specified only through support data at inference time. Experiments across diverse domains and keypoint configurations demonstrate that this hierarchical matching approach generalizes more robustly than existing CAPE methods, particularly under domain shifts and novel keypoint definitions.

<p>
    <img src="docs/teaser.png" width="800px"/>  
    <br/>
    H-CAPE decomposes keypoint detection into three sequential stages. (1)<i>Part segmentation</i>: the query image is automatically decomposed into labeled part crops; support images are assumed to carry equivalent part annotations. (2)<i>Part alignment</i>: each query part is matched to its K most similar support parts of the same category using embedding similarity. (3) <i>Keypoint localization</i>: for each matched support part, a correspondence model produces a heatmap over the query part; heatmaps from all $K$ matches are aggregated to predict the final keypoint location.
</p>

Code and data will be released soon!
