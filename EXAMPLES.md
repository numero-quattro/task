# Examples of generated images

Editing images without a custom prompt often results in unrealistic augmentations (with objects) or
no augmentations (with text). With a custom prompt, the generation quality improves.

## With a default prompt

Adding images with a default prompt results in very unrealistic generations, 
such as the ones displayed below. 

### Adding a synthetic cap

The model is also very sensitive to image scale, as demonstrated by the augmentation below, where
the cap in the object-image is on a much larger scale compared to the scale of the objects in the source.

![image](resources/cap_giant.jpg)

Downsizing the synthetic image helps in at least achieving the correct scale, but
this means that the actual scale of the object should be known beforehand. The object
is still not automatically placed on the head of the person.

![image](resources/cap_ground.jpg)

![image](resources/cap_on_cake.jpg)

### Adding a synthetic stick

The stick is placed in the image, but at the wrong scale and in an unlikely location.

![image](resources/stick_wrong.jpg)

### Adding text (RESARO)

I was not able to add text successfully with a default prompt using OmniGen2. I assume
it is possible, but very unlikely to happen.

![image](resources/resaro_missing.jpg)

## With a custom prompt

Inserting a custom prompt helps in improving the quality of the generation.
But overall, the quality is to be improved, and many generation have still failed in my tests.

### Adding a synthetic cap

e.g. Edit the first image: add the cap in the second image on the head of the person of the first image.

![image](resources/cap_correct.jpg)

![image](resources/cap_funny.jpg)

### Adding text (RESARO)

Experiments with adding text with a prompt have proven to be more successful, e.g. Edit the first image:
write the word RESARO on the shirt of the person in the first image.

![image](resources/resaro_top.jpg)

