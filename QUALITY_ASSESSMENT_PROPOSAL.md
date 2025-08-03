# Quality Assessment Proposal

## Visual Realism

The goal is to evaluate how realistic the generated image is to a viewer and also to determine how close it
is perceptually to the original image. Both stages are important: a realistic image is less likely to contain
artifacts that could damage evaluation (e.g. hands with incorrect number of fingers, multiple limbs) and a
perceptually similar image should be closer in terms of low level details that could affect the performance 
of an inference model.

Metrics used:
* Realism: FID score.
* Perceptual similarity: LPIPS.

Use the Fréchet Inception Distance to measure the quality of the generated image in terms of 
realism. A lower FID score indicates higher visual realism.

Use the LPIPS metric to measure perceptual similarity between patches of corresponding regions.

In both cases pad the augmented region crop in both source and augmented image with a zero shot object 
detector (image + object) or a bbox from an OCR model (image + text).

## Semantic consistency

The goal is to evaluate whether the generated image is consistent with the input image on a semantic level.
Here, semantic means "labels": an augmented image is only usable if the semantic property is as close as
possible to the original image. If the semantics change dramatically, we need to create new labels for inference,
and we have shifted the distribution bias towards the bias of the generative model. The latter we want to avoid, 
especially if the test set has been specifically collected for the target use case.

Metrics used (most are custom metrics):
* Percentages of failed insertions (custom).
* Object consistency (custom).
* Percentage of correct object insertions (custom).
* Text consistency (custom).
* Percentage of correct text insertions(custom).
* Image consistency (custom).
* CLIPScore.

### Added Object consistency and correct insertions.

Verify how many objects have been correctly added and output a correctness score for correctly added objects, so
that we can refine the model/prompts.

Use a VLM to extract a short descriptor (class label) of the object image, then
use a zero-shot object detector to crop the object in both the source image and object image.
* If no bbox is found in the object image, try again x times by producing another similar descriptor.
* If no bbox is found in the source image, it is a fail: discard and add to percentages of failed insertions.
* If both bboxes are found: compute cosine similarity in the feature space for both objects and add them to the object consistency metric (to be averaged).
* If the cosine similarity is above a certain threshold (to be empirically determined) add it to the percentage of correct object insertions.

### Added Text consistency and correct insertions.

Similar to previous metrics: verify how many texts have been correctly added and output a correctness score.

Run an OCR algorithm on both source and output image and find all texts. Take the diff of the two sets, if 
it's more than one or zero, add this sample to the failed insertions (there should be one and only one insertion).

If one more text is found in the output image, compute the Levenshtein distance between the input text and the one 
produced by OCR, normalize it by the length of the longest string, take the reciprocal and add it to the text 
consistency score as a measure of similarity between the two words. If the similarity is 1, add it to the 
percentage of correct text insertions.

### Image consistency metrics

Verify semantic consistency between source and augmented image. Also verify whether the augmented image has been
correctly augmented, provided that we passed a prompt to OmniGen2.

#### Image consistency

Use an OCR algorithm or zero shot object detector to identify the areas where the object or text was added.
Pad the area in both source image and output image, and measure semantic similarity (cosine similarity in feature space)
between the source image and target image. Add this value to the image consistency.

#### CLIPScore for augmented image padded and non-padded

Use CLIPScore to verify the consistency between the source image (padded) and the output image (padded) in terms of 
semantics. We expect the descriptions to match.

In case of the output image and a provided prompt to OmniGen2, one could also get a caption for the source
image, combine it with the prompt using an LLM to generate an 'augmented caption' and use this to compute
the CLIPScore for the augmented image without padding.

## Usefulness in training

Usefulness in training depends on the type of model and task that we are going to train. In general, the lesser
the capacity of the target model and the less complex the task, the more we could gain an advantage from synthetic training.

The goal should be to select only images that have been augmented successfully (object or text correctly inserted) and verify that the label 
did not change during the augmentation process.

A task-specific model might predict different labels for the augmented samples not due to poor augmentation
but rather low generalization capabilities of the target model. To verify semantic validity of existing labels,
a large general model such as a foundation model should be used to measure semantic consistency between source and 
augmented images by verifying label correspondence across several proxy tasks (padding out the augmented region)
such as semantic segmentation, object detection, pose estimation.

Useful images for training are the ones that retain semantic correspondence for the foundation model while confusing
the target model. These images could be added to the training loop in order to improve generalization capabilities of the 
target model.

Still, using augmented images for training is a tricky approach: the goal is to typically get rid of some dataset bias
(most often a 'web-image' bias). However, foundation models, while sometimes better at generalizing, often struggle with the
same kind of biases due to being trained on large amount of data from the web. Also, while some tasks might retain semantic
consistency (e.g. object detection), this could be less likely for tasks such as semantic segmentation that 
could require low level cues to match. In the latter case, a pseudo-labeling approach could be used in order to leverage foundation
models as teachers.
