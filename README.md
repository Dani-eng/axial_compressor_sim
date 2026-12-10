# axial_compressor_sim
An educational Python simulator for simplified 1D axial-compressor stage calculations

This samll script loads a baseline input file, calculates an educational estimate for a single compressor stage, prints selected results, and displays two plots: velocity triangles and stage changes.

The script follows the following steps:
1. Reads examples/baseline.json relative to the script’s location.
2. Converts the JSON data into a StageInputs object.
3. Calls calculate_stage to calculate the stage results.
4. Prints blade speed, outlet temperature, specific work, outlet tangential velocity, and inlet and outlet flow angles.
5. Calls plotting functions to show the velocity triangles and stage changes.

List of main functions used:
- StageInputs: represents the inputs loaded from JSON.
- calculate_stage(inputs): calculates the stage results.
- plot_velocity_triangles(inputs, results): plots velocity triangles.
- plot_stage_changes(inputs, results): plots stage changes.  
