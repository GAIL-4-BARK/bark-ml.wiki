To generate expert trajectories select a map file (.xodr) and a corresponding tracks folder containing the tracks (.csv).

`<PATH-TO-INTERACTION-DATASET>` is the root folder of your interaction dataset clone.  
`<EXPERT-TRAJECTORIES-PATH>` is the folder where you want to output the expert trajectories.
 
```
bazel run //bark_ml/library_wrappers/lib_tf2rl:generate_expert_trajectories -- --map_file=<PATH-TO-INTERACTION-DATASET>/DR_DEU_Merging_MT/map/DR_DEU_Merging_MT_v01_shifted.xodr --tracks_folder=<PATH-TO-INTERACTION-DATASET>/DR_DEU_Merging_MT/tracks --expert_trajectories_path=<EXPERT-TRAJECTORIES-PATH>


bazel run //bark_ml/library_wrappers/lib_tf2rl:generate_expert_trajectories -- --map_file=<PATH-TO-INTERACTION-DATASET>/DR_DEU_Merging_MT/map/DR_DEU_Merging_MT_v01_shifted_extended.xodr --tracks_folder=<PATH-TO-INTERACTION-DATASET>/DR_DEU_Merging_MT/tracks --expert_trajectories_path=<EXPERT-TRAJECTORIES-PATH>


bazel run //bark_ml/library_wrappers/lib_tf2rl:generate_expert_trajectories -- --map_file=<PATH-TO-INTERACTION-DATASET>/DR_CHN_Merging_ZS/map/DR_CHN_Merging_ZS_partial_v02.xodr --tracks_folder=<PATH-TO-INTERACTION-DATASET>/DR_CHN_Merging_ZS/tracks --expert_trajectories_path=<EXPERT-TRAJECTORIES-PATH>
```  