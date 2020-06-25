## Set Paths
We set the paths to the interaction dataset folder and the expert trajectories output path via environment variables.  
We then only have to set them once and can run the generate commands as often as we want without the need to replace anything in the commands by hand.  
This makes it really much more convenient to use the generate commands.

`INTERACTION_DATASET` is the root folder of your interaction dataset clone.  
`EXPERT_TRAJECTORIES_PATH` is the folder where you want to output the expert trajectories.

Run the following in your terminal:
```
# Run in your terminal once to set the environment variables to the interaction dataset and output path
INTERACTION_DATASET = <PATH-TO-YOUR-CLONE>
EXPERT_TRAJECTORIES_PATH = <OUTPUT-PATH-FOR-THE-EXPERT-TRAJECTORIES>
```

***

## Generate Expert Trajectories
Now that the environment variables are set just run the following commands for the maps.  
You can run all three, or just one as you like.

```
# Run all or pick just one.
# Remember to set the environment variables for the paths (really much suggested!)
# or replace $INTERACTION_DATASET and $EXPERT_TRAJECTORIES_PATH by hand. (really much NOT suggested!)

# DR_DEU_Merging_MT_v01_shifted.xodr
bazel run //bark_ml/library_wrappers/lib_tf2rl:generate_expert_trajectories -- --map_file=$INTERACTION_DATASET/DR_DEU_Merging_MT/map/DR_DEU_Merging_MT_v01_shifted.xodr --tracks_folder=$INTERACTION_DATASET/DR_DEU_Merging_MT/tracks --expert_trajectories_path=$EXPERT_TRAJECTORIES_PATH

# DR_DEU_Merging_MT_v01_shifted_extended.xodr
bazel run //bark_ml/library_wrappers/lib_tf2rl:generate_expert_trajectories -- --map_file=$INTERACTION_DATASET/DR_DEU_Merging_MT/map/DR_DEU_Merging_MT_v01_shifted_extended.xodr --tracks_folder=$INTERACTION_DATASET/DR_DEU_Merging_MT/tracks --expert_trajectories_path=$EXPERT_TRAJECTORIES_PATH

# DR_CHN_Merging_ZS_partial_v02.xodr
bazel run //bark_ml/library_wrappers/lib_tf2rl:generate_expert_trajectories -- --map_file=$INTERACTION_DATASET/DR_CHN_Merging_ZS/map/DR_CHN_Merging_ZS_partial_v02.xodr --tracks_folder=$INTERACTION_DATASET/DR_CHN_Merging_ZS/tracks --expert_trajectories_path=$EXPERT_TRAJECTORIES_PATH
```  

***

## Generate Expert Trajectories with rendering
You can watch the simulation by either using the Matplotlib Viewer or the PyGame Viewer.  
PyGame is much faster, Matplotlib more detailed.  
If one of the renderers is not working for you, please chose the other one or completely omit the `--renderer=...` flag. 

Therefore just add the renderer flag:
```
--renderer=matplotlib  # or
--renderer=pygame
```

So combined with the generate commands it is:

```
# Run all or pick just one.
# Remember to set the environment variables for the paths (really much suggested!)
# or replace $INTERACTION_DATASET and $EXPERT_TRAJECTORIES_PATH by hand. (really much NOT suggested!)

# DR_DEU_Merging_MT_v01_shifted.xodr
bazel run //bark_ml/library_wrappers/lib_tf2rl:generate_expert_trajectories -- --map_file=$INTERACTION_DATASET/DR_DEU_Merging_MT/map/DR_DEU_Merging_MT_v01_shifted.xodr --tracks_folder=$INTERACTION_DATASET/DR_DEU_Merging_MT/tracks --expert_trajectories_path=$EXPERT_TRAJECTORIES_PATH --renderer=pygame

# DR_DEU_Merging_MT_v01_shifted_extended.xodr
bazel run //bark_ml/library_wrappers/lib_tf2rl:generate_expert_trajectories -- --map_file=$INTERACTION_DATASET/DR_DEU_Merging_MT/map/DR_DEU_Merging_MT_v01_shifted_extended.xodr --tracks_folder=$INTERACTION_DATASET/DR_DEU_Merging_MT/tracks --expert_trajectories_path=$EXPERT_TRAJECTORIES_PATH --renderer=pygame

# DR_CHN_Merging_ZS_partial_v02.xodr
bazel run //bark_ml/library_wrappers/lib_tf2rl:generate_expert_trajectories -- --map_file=$INTERACTION_DATASET/DR_CHN_Merging_ZS/map/DR_CHN_Merging_ZS_partial_v02.xodr --tracks_folder=$INTERACTION_DATASET/DR_CHN_Merging_ZS/tracks --expert_trajectories_path=$EXPERT_TRAJECTORIES_PATH --renderer=pygame
```  

***

# VS Code

I created launch configs for all three map and tracks combinations.  
You DO NOT have to set the environment variables when debugging with VS Code, but you might have to adjust the paths in launch.json for the `--map_file` and `--tracks_folder`.

Just run one of the following launch.json configs:
```
Python: bark_ml/library_wrappers/lib_tf2rl/generate_expert_trajectories (DR_DEU_Merging_MT_v01_shifted)
Python: bark_ml/library_wrappers/lib_tf2rl/generate_expert_trajectories (DR_DEU_Merging_MT_v01_shifted_extended)
Python: bark_ml/library_wrappers/lib_tf2rl/generate_expert_trajectories (DR_CHN_Merging_ZS_partial_v02)
```