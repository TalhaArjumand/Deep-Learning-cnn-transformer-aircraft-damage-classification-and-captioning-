# Captioning Pipeline

The captioning half of the project uses:

- pretrained `BlipProcessor`
- pretrained `BlipForConditionalGeneration`
- a custom `tf.keras.layers.Layer` wrapper
- a helper function `generate_text(image_path, task)`

The same image can be passed with different task prompts to produce either:
- a caption
- a summary
