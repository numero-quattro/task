# Model Card

## Method Summary

The proposed solution uses [OmniGen2](https://huggingface.co/OmniGen2/OmniGen2) to perform the
task of image editing by adding either objects (provided as images) or text to an existing image.

The model was chosen due to the following advantages:
* Versatility: provides both instruction guided image editing and in-context generation.
* Availability of pre-trained weights.
* Mask-free: no input user mask is required, only a textual prompt.
* Could be tested on huggingface spaces.
* Apache-2.0 license (for OmniGen2 code) and research license for the backbone model.

While OmniGen requires a textual prompt, the task itself demands for an algorithms that only takes
image + image or image + text, therefore a default prompt is used and forwarded to the OmniGen2
model alongside the visual input. An option to forward a custom prompt is made available to the
user for better qualitative result.

## Inputs / Outputs

### Inputs:

An RGB image as the source image and either:
* an RGB image as the image containing the object to be inserted in
the source image.
* a text to be added to the source image.

Optionally:
* Customized prompt (string) to improve generation quality.
* Additional OmniGen2 arguments exposed for tuning:
  * text-guidance-scale (float): controls how strictly the output adheres to the text prompt.
  * image-guidance-scale (float): controls how much the final image should resemble the input reference image.

### Outputs:

An RGB image.

# Environment

Dry run has been tested on an Ubuntu 22.04 machine without GPU.

### Memory/GPU usage

As per documentation: OmniGen2 natively requires an NVIDIA RTX 3090 or an equivalent GPU with 
approximately 17GB of VRAM.

### Average processing time

As per public benchmarks: average computation time for an A800 GPU is 26 seconds for image + text
and 67 seconds for image + image.

## Limitations

### Reproducing the source image correctly

The model tends to globally modify the source image, sometimes with comic or cartoonish artifacts,
and this seems to be sometimes unavoidable, even with a high image guidance scale.

### Adding the object in a realistic way

Without a well tailored prompt, the algorithm struggles to insert elements realistically in the source image.
Results may vary, but default prompting often leads to either no insertion or non-realistic insertion, such as object
placed at wrong positions.

### Adding the text without a custom prompt

Asking the model to add the text, without providing an instruction on where to insert the text, results
often in no insertion. The model has to be told where to insert the text.

### Sensitivity to object scale when composing image + object

If the pixel scale of the object in the object image does not match the expected pixel scale of the same
object in the source image, the object will be inserted at the wrong scale: e.g. if the scale of the cap is too
large then it will be inserted as a giant cap. Even with a correct prompt, a variation in scale is still noticeable.

## Improvement ideas

From a preliminary analysis, the biggest weakness of the model seems to be its reliance on a well crafted prompt, followed
by a sensitivity to scale. Improvement ideas follow.

### Leverage masks

Moving away from OmniGen2 and instead using a method that accepts a mask or bounding box could improve results and reduce artifacts
outside the masked region. The challenge then would lie in automating the process of mask creation for the source image.

### Automatically improve prompt crafting with VLMs and LLMs

One could instead leverage LLMs and VLMs to automatically generate a text prompt for OmniGen2, 
the algorithm could work as follows (example for the image + image case):

* Ask OmniGen2 or another VLM to describe what's in the source image.
* Ask OmniGen2 or another VLM to describe which object is in the object image.
* Provide an LLM with the description of the source image and the object image, and ask it how the object in the object image could fit in the source image.
* Given the answer of the previous LLM, ask an LLM to provide a prompt for OmniGen2. Use in-context learning to drive the LLM towards a meaningful prompt.

### Automatically find the correct pixel scale of the object

Another involved two-step generation approach could improve the results by automatically finding the correct scale of the object in the object image
and then adjusting the scale of the object image:

* Follow the steps described in the previous approach to describe source and object images.
* Ask an LLM to craft an editing prompt to artificially insert the object in the source image, without providing the object image as reference.
* Use a zero-shot object detector to find the bboxes of the added object in the augmented image and object images. Use the ratios between the bboxes areas as the difference in scale and resize the object-image according to this ratio.
* Re-run the augmentation step with the resized object image.

## Reusability

OmniGen2's backbone consists of a LVLM (Qwen 2.5 VL) trained on a large corpus of multimodal data.
Identifying edge cases in different domains requires multiple tests, however we could assume
that, being Qwen a foundation model, it could be robust to domain shifts.


