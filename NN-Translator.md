Translates high-level neural network models to native code for specified backend

# Software architecture of the NN Translator
<p align="center"><img src="https://github.com/pg020196/Neural-Network-Translator/blob/Sprint06/.github/resources/wiki/nnt_translator_architecture.png" alt="Architecture of the NN Translator" width="100%"/></p>

# Function call and available parameters
|Opt|Long_Opt|Required|Description|Example|
|-----|---------|:-----:|--------------------|-------|
| f | frontend | True | Frontend type of the input file | keras |
| b | backend | True | Backend type to translate into | arduino |
| c | conversions | False | Conversions to be performed on data | float2int |
| i | input | True | Input file containing the neural network model | '/usr/tmp/model.h5' |
| o | output | True | Output file to write to | '/usr/tmp/output' |
| e | executable | False | Path to an executable file which contains the prediction call, when set the given file will be copied into the output directory | '/usr/tmp/exec.ino' |
| h | help | False | Show this help message and exit | |
