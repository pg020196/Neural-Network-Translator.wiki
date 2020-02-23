The NN Translator class is the central component of the project, serves to call the program and takes care of the flow control of the translation process. Therefore it handles tasks like parsing command line parameters, dealing with exceptions or searching for available frontend, backend and conversion plugins.

# Software architecture of the NN Translator

<p align="center"><img src="https://github.com/pg020196/Neural-Network-Translator/blob/Sprint06/.github/resources/wiki/nnt_translator_architecture.png" alt="Architecture of the NN Translator" width="100%"/></p>

# Function call and available parameters
In order to give the user options to control what is happening while converting a given neural network, the NN Translator provides some command line parameters.<br>
The following table shows all available parameters with short and long opt name, a short description and an example parameter value:

|Opt|Long_Opt|Required|Description|Example|
|-----|---------|:-----:|--------------------|-------|
| f | frontend | True | Frontend type of the input file | keras |
| b | backend | True | Backend type to translate into | arduino |
| c | conversions | False | Conversions to be performed on data | float2int |
| i | input | True | Input file containing the neural network model | '/usr/tmp/model.h5' |
| o | output | True | Output file to write to | '/usr/tmp/output' |
| e | executable | False | Path to an executable file which contains the prediction call, when set the given file will be copied into the output directory | '/usr/tmp/exec.ino' |
| h | help | False | Show this help message and exit | |

The parameters -f, -b and -c in the help message will automatically search for available plugins in the project folder and show a list of plugins which can be used.
