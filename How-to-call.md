### Running RENATE-OD starts with the creation of a beamlet instance and the calculation of the population evolution along the beamlet:

from crm_solver.beamlet import Beamlet

my_beamlet = Beamlet(data_path=path_relative_to_data_directory/filename_of_test_xml)

my_beamlet.solve_numerically()

### The calculated profile and parameters are written into a new HDF5 and a new xml file in your output directory.
### Profiles and parameters are also stored in the class instance and can be called as my_beamlet.profiles and my_beamlet.params.

### After creating your beamlet instance, you can run the observation module:

from observation.observation import Obs1d

my_obs = Obs1d(beamlet=my_beamlet, data_path=path_relative_to_data_directory/filename_of_test_xml, beam_current=1e-3)

my_obs.calculate_light_profile()


### Or you can visualize data from your pre-created result file:

from visualization import profiles.Profiles

my_profiles = profiles.Profiles(param_path = 'output/beamlet/result_xml_name.xml')

my_profiles.plot_populations() 
   
### or call any other function




