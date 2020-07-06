# Visualizing the training metrics with Tensorboard

The `TF2RL` library stores log information in a time stamped directory under a specified log directory (specified in `params['ML']['GAILRunner']['tf2rl']['logdir']`). The data in this time stamped log dir can be visualized using Tensorboard to have a better understanding about what goes on during training. (Losses diverge ect.). To use this, one should run the following command from an active virtual environment:

`tensorboard --logdir path/to/dir`

where `path/to/dir` can be a relative or an absolute path as well. Running this command initializes a local host, the address of which is given back in the command window. Clicking on that will open the local host where the plots can be seen.

It is also possible to specify several log directories. This can come handy for example if one is trying to find sufficient hyperparameters. In this case if one specifies a directory under which there are several logdirs, Tensorboard finds all of them and the logged values with same names will be presented in the same plot. This makes it very easy to compare the performance between different runs.