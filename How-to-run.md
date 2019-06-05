...from Python Console.

### Running RENATE-OD starts with the creation of a beamlet instance and the calculation of the population evolution along the beamlet:

`from crm_solver.beamlet import Beamlet`

Calling sequence of Beamlet object is as follows:

`Beamlet(param=None, profiles=None, components=None, solver='numerical', data_path="beamlet/testimp0001.xml")`

The code support only a numerical solver for the moment. `param`, `profiles` and `components` dataframes are complementary to the path location of beamlet input. Quick run example:

`b = Beamlet(data_path)`

`b.solve_numerically()`

* data_path = path relative to 'data' directory/filename of the test xml
* eg. on development branch: data_path='beamlet/test0001.xml'
* eg. on adding-impurity branch: data_path='beamlet/testimp0001.xml'
* eg. on master branch: data_path='beamlet/testmaster0001.xml'


### The calculated profile and parameters can be written into a new HDF5 and a new xml files into your output/beamlet directory.

`from utility.writedata import WriteData`

`w = WriteData()`

`w.write_beamlet_profiles(b.param, b.profiles, subdir)`

* default subdir = 'output/beamlet/'
* the file path is printed: eg. 'Beamlet profile data written to file: output/beamlet/beamlet_test'

### Visualization of data from your pre-created result file:

`from visualization.profiles import Profiles`

`p = Profiles(param_path)`

`p.plot_all_profiles()`

* eg. param_path='/output/beamlet/beamlet_test.xml'

### /Under development
#### After creating your beamlet instance, you can run the observation module:

`from observation.observation import Obs1d`

`my_obs = Obs1d(beamlet=my_beamlet, data_path=path_relative_to_data_directory/filename_of_test_xml, beam_current=1e-3)`

`my_obs.calculate_light_profile()`

### Under development/







