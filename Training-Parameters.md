#### `--folderTraining <FOLDER>` ###
Required. Folder that contains training images. All images must have the same size. The format of the dataset is described in [the README](https://github.com/deeplearningais/curfil#dataset-format) in more detail.

#### `--outputFolder <FOLDER>` ###
Required. Folder where the trained trees are stored to.

#### `--trees <NUM>`
Required. Number of random decision trees to train.

### Dataset Preprocessing

#### `--useCIELab <BOOL>`
Whether to convert images to CIElab color space before training.

Default: True

#### `--useDepthFilling <BOOL>` ###
Optional. Whether to do simple depth filling.
Simple depth filling reconstructs missing depth information by taking depth of neighboring pixels.

Default: False

### Sampling of Training Images ##

#### `--samplesPerImage <NUM>` ###
Required. Number of pixels to sample per training image.

#### `--subsamplingType <TYPE>` ###
Type of sampling. TYPE is either `pixelUniform` or `classUniform`.
Pixel uniform sampling draws pixel uniformly from an image.
Class uniform sampling draws pixels such that the number of pixels per class is equal amongst all classes.

Default: 'classUniform'

#### `--maxImages <NUM>` ###
Optional. Maximum number of images to load for training each tree.
Set to 0 if all images should be loaded.
Note that every tree in a forest gets a different random sample of images.

Default: 0

#### `--ignoreColor R,G,B` ###
Optional. Skip sampling of pixels with this color. Format: R,G,B where 0 <= R,G,B <= 255

### Stopping Criteria ##

#### `--minSampleCount <NUM>` ###
Required. Stop splitting the node if a node falls short of this number of samples (pixels).

#### `--maxDepth <NUM>` ###
Required. Maximum depth of the tree. Training is stopped when this depth is reached.

### Feature Candidate Generation

#### `--featureCount <NUM>`
Required. Number of random feature candidates to sample that are evaluated as best split criterion.

#### `--numThresholds <NUM>`
Required. Number of threshold candidates that are selected for the evaluation of the best node split criterion.

#### `--boxRadius <NUM>`
Required. Specifies the interval from which to sample the offsets of the rectangular regions: [-NUM, +NUM]. Unit: pixel meter.

See the [documentation of visual features](Visual-Features) for more details.

#### `--regionSize <NUM>`
Required. Specified the interval from which to sample the width and height of the rectangular regions: [1, NUM].

See the [documentation of visual features](Visual-Features) for more details.

### Performance Parameters

#### `--mode <MODE>`
Optional. Acceleration mode. MODE is 'gpu' (default), 'cpu' or 'compare'. Compare is only used for debugging purposes. It executes all code on GPU and on CPU and compares the result.

Default: 'gpu'

#### `--deviceId <NUM>`
Optional. GPU device id that is used for training. Can occur multiple times. Training of multiple trees happens on different GPU devices in such a case. Only necessary if acceleration mode is GPU.

Default: 0

#### `--numThreads <NUM>`
Optional. Number of threads that are used for training.

Default: equal to number of cores in the system.

#### `--imageCacheSize <NUM>`
Optional. Image cache size on the GPU in Megabytes. 0 means automatic adjustment. Try to adjust this parameter if the GPU is out of memory during training.

Default: 0 (automatic)

#### `--trainTreesSequentially <BOOL>`
Optional. Flag to train trees in the forest sequentially instead of in parallel. This can help to reduce memory resources on the GPU.

Default: False

#### `--profile <BOOL>`
Optional. Enable or disable profiling output. Disabled by default.

Default: False

### Miscellaneous ##

#### `--randomSeed <SEED>`
Optional. Seed for pseudo random number generation.

Default: 4711

#### `--verboseTree <BOOL>`
Optional. Whether to store trees in a verbose format. Used for debugging and plotting of random forest details such as the training time per phase and per level.
Note that verbose trees are significantly larger on disk.

Default: False.