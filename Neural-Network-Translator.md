The NN_Translator class is the central component of the project, that serves to call the program and takes care of the flow control of the translation process. Therefore, it handles tasks like parsing command line parameters, dealing with exceptions, or searching for available frontend, backend, and conversion plugins.

# Software Architecture of the Neural-Network-Translator
Each translation of a given neural network consists of several steps. These steps are performed by plugins which can be added dynamically to the project. There are three different types of plugins: frontend, backend, and conversion plugins as can be seen in the image below. This plugin structure allows the functionality of the Neural-Network-Translator to be changed or extended without modification of the central components of the system. <br>
All plugin types inherit from one general plugin class and extend the functionality by specified methods such as transforming the given neural network to the intermediate format in case of a frontend plugin or translating the intermediate format to native code in case of a backend plugin. For more details about the specific plugin types see [How to add new Plugins](https://github.com/pg020196/Neural-Network-Translator/wiki/How-to-add-new-Plugins).<br>
The NN Translator keeps track of the available plugins through the PluginCollection class which is capable of searching and loading plugins at runtime and managing their availability for the Neural-Network-Translator. The Neural-Network-Translator class initializes three PluginCollections, one for each type of plugin.<br>
<br>
The following image shows the software architecture of the Neural-Network-Translator and the relations between the different components:

<p align="center"><img src="https://github.com/pg020196/Neural-Network-Translator/blob/Sprint06/.github/resources/wiki/nnt_translator_architecture.png" alt="Architecture of the NN Translator" width="100%"/></p>

# Function Call and Available Parameters
In order to give the user options to control what is happening while converting a given neural network, the Neural-Network-Translator provides various command line parameters.<br>
The following table shows all available parameters with short and long opt name, a short description, and an example parameter value:

|Opt|Long_Opt|Required|Description|Example|
|-----|---------|:-----:|--------------------|-------|
| f | frontend | True | Frontend type of the input file | keras |
| b | backend | True | Backend type to translate into | arduino |
| c | conversions | False | Conversions to be performed on data | float2int |
| i | input | True | Input file containing the neural network model | '/usr/tmp/model.h5' |
| o | output | True | Output file to write to | '/usr/tmp/output' |
| e | executable | False | Path to an executable file which contains the prediction call, when set the given file will be copied into the output directory | '/usr/tmp/exec.ino' |
| h | help | False | Show this help message and exit | |

The parameters -f, -b and -c in the help message will automatically search for available plugins in the project folder and show a list of plugins that can be used.