Before you start, you might want to read the [Hyperopt documentation](http://jaberg.github.io/hyperopt/), especially the [basic tutorial](https://github.com/jaberg/hyperopt/wiki/FMin).

## Introduction ##

We use Hyperopt to optimize the random forest training parameters, such as the number of trees to train, the number of feature candidates to evaluate during training, the number of pixels to sample per image, etc.
The parameter search is split into two processes.
One process inserts new trial to evaluate in a MongoDB database.
The other process fetches a new trial and evaluates a loss function which is minimized by Hyperopt in the long run. The loss function can be specified but is usually the average pixel accuracy of image segmentation or the average per-class accuracy.

The parameter search space is defined by the process which inserts new trials to the database.

## Example ##