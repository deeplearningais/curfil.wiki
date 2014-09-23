### Basic parameters

| Parameter                          |  Required  |  Default   | Description |
|------------------------------------|------------|------------|-------------|
| <tt>--folderTesting&nbsp;FOLDER</tt>   |  Yes       |            | Folder that contains images for prediction. All images must have the same size. The format of the dataset is described in [the README](https://github.com/deeplearningais/curfil#dataset-format) in more detail. |
| <tt>--treeFile&nbsp;FILE</tt>     |  Yes       |            | Path to one of the trees in the random forest in the compressed JSON format. This parameter can (it usually does) occur multiple times. |
| <tt>--folderPrediction&nbsp;FOLDER</tt>   |  No       | Empty (No prediction images written)           | Folder to output prediction images to. Leave empty to suppress writing of prediction images. |
| <tt>--writeProbabilityImages&nbsp;BOOL</tt>   |  No       | False           | Whether to write PNGs with the per-class probabilities of the prediction. |

### Dataset Preprocessing

| Parameter                          |  Required  |  Default   | Description |
|------------------------------------|------------|------------|-------------|
| <tt>--useDepthFilling&nbsp;BOOL    | No         | False      | Whether to do simple depth filling. Simple depth filling reconstructs missing depth information by taking depth of neighboring pixels. |

### Performance Parameters

| Parameter                             |  Required  |  Default   | Description |
|---------------------------------------|------------|------------|-------------|
| <tt>--mode&nbsp;MODE</tt>             | No         | gpu        | Acceleration mode. <tt>MODE</tt> is 'gpu' (default), 'cpu' or 'compare'. Compare is only used for debugging purposes. It executes all code on GPU and on CPU and compares the result. |
| <tt>--deviceId&nbsp;NUM</tt>          | No         | 0          | GPU device id that is used for training. Only necessary if acceleration mode is GPU. |
| <tt>--numThreads&nbsp;NUM</tt>        | No         | Number of CPU cores in your system | Number of threads that are used for training. |
| <tt>--profile&nbsp;BOOL</tt>                | No |  False        | Whether to enable profiling output. |

### Special Parameters

| Parameter                             |  Required  |  Default   | Description |
|---------------------------------------|------------|------------|-------------|
| <tt>--histogramBias&nbsp;BIAS</tt>             | No         | 0.0        | Histogram bias where 0 <= BIAS <= 1.0. TODO: more detailed documentation. |
| <tt>--useLabelsPrior&nbsp;BOOL</tt>             | No         | True        | Whether to multiply histograms by the labels prior. |