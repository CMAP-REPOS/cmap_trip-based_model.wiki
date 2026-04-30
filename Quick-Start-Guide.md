To run additional scenarios after setting up the first, copy
the first scenario before submitting it, and repeat the steps below starting
from step 3.

1. Create a folder using <model version>_<scenario code>_<run_start_date> (e.g, c26q2_100_20260430) as the naming convention. Then, clone the repository to that folder and checkout the main branch.

2. Run *Scripts\manage_envs\install_envs.ps1*

3. Update configuration settings in *Database\batch_file.yaml*.

4. Update the `similar_model_version` setting in
*Scripts\prepare\conformity_scenario\hand\config.yaml*.

5. Run *Scripts\prepare\conformity_scenario\run.cmd* to:
      * copy data from a similar run.
      * export warm start matrices from the copied data.
      * rename the project.

   After the script runs, follow the instructions in the console to:
      * set the trip growth factors.  
      * set the TNC surcharge rates.

6. Run *Database\build_scenario_networks.bat* to:
      * clean up for a rerun.
      * build all time-of-day highway and transit networks.
      * check the transit networks for errors.

7. Run *Database\trip_gen.bat* module 3

8. Run *Database\Submit_Full_Regional_Model_SOLA.bat* mode 2