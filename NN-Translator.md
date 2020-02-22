Translates high-level neural network models to native code for specified backend

|Opt|Long_Opt|Required|Description|Example|
|-----|---------|:-----:|--------------------|-------|
| f | frontend | True | Frontend type of the input file | keras |
| b | backend | True | Backend type to translate into | arduino |
| c | conversions | False | Conversions to be performed on data | float2int |
| i | input | True | Input file containing the neural network model | '/usr/tmp/model.h5' |
| o | output | True | Output file to write to | '/usr/tmp/output.ino' |

- Screenshot of software architecture form Sprint02