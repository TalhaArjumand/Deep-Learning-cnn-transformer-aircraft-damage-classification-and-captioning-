# Classification Pipeline

The classification half of the project uses:

- `ImageDataGenerator` for preprocessing
- train / validation / test directory splits
- pretrained `VGG16(weights="imagenet", include_top=False)`
- a custom dense head for binary classification
- `binary_crossentropy` loss with `Adam`

The goal is to classify aircraft damage images into `dent` or `crack`.
