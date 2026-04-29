To run additional scenarios after setting up the first, copy
the first scenario before submitting it, and repeat the steps below starting
from step 2.

1. Clone the repository and checkout the main branch or download a copy of the main branch. 

2. Update configuration settings in *Database\batch_file.yaml*.

3. Update the `similar_model_version` setting in
*Scripts\prepare\conformity_scenario\hand\config.yaml*.

4. Run *Scripts\prepare\conformity_scenario\run.cmd* to:
      * copy data from a similar run.
      * export warm start matrices from the copied data.
      * rename the project.

   After the script runs, follow the instructions in the console to:
      * set the trip growth factors.  
      * set the TNC surcharge rates.

5. Run *Database\build_scenario_networks.bat* to:
      * clean up for a rerun.
      * build all time-of-day highway and transit networks.
      * check the transit networks for errors.

6. Run *Database\trip_gen.bat* module 3

7. Run *Database\Submit_Full_Regional_Model_SOLA.bat* mode 2