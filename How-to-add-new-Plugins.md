In order to create a new plugin for the Neural-Network-Translator, a new python class has to be added in one of the folders (frontend, backend or conversation).<br>
<br>
All plugins need a unique identifier in order to differentiate between the available plugins, and a description describing the use case of the plugin briefly.<br>
<br>
In the following sections, the process for the specific plugins will be described in more detail.

# Frontend
Frontend plugins transform a given input file, for example, an h5-file, containing the architecture of a neural network and the weights, produced by the training phase with a framework into an intermediate JSON format specified within this project.<br>
<br>
A new frontend plugin has to be inherited from the FrontendPlugin class. Therefore, all frontend plugins have to provide a method with the following signature in order to convert an input to the intermediate format:<br>
`def transform_to_intermediate_format(self, input)`<br>
<br>
The intermediate JSON-schema description can be found in the repository or as a described version [here](https://github.com/pg020196/Neural-Network-Translator/wiki/Intermediate-JSON-Schema).<br>
A new frontend plugin has to provide a JSON format following exactly this JSON Schema as it is validated after the transformation in order to guarantee the correctness of the produced intermediate format.<br>
<br>
All frontend plugins have to be placed in the folder _/frontend_ in order to be detected as available frontend plugins.

# Conversion
Conversion plugins perform different transformations on the intermediate format, such as converting float values to integer values, etc. The input and output of those plugins have to be a valid intermediate JSON format as stated before.<br>
<br>
A new conversion plugin has to be inherited from the ConversionPlugin class. Therefore, all conversion plugins have to provide a method with the following signature in order process the given input and perform the specific conversion:<br>
`def process(self, input)`<br>
<br>
Within the converter, conversions are performed after the transformation from the frontend to an intermediate format. In the first step, the conversions required by the backend plugin are performed. Afterward, the conversions specified by the user are executed.<br>
<br>
All conversion plugins have to be placed in the folder _/conversion_ in order to be detected as an available conversion plugin.

# Backend
Backend plugins convert data from the intermediate format into a specific output format which can be flashed and run on a microcontroller. For example, a plugin for the Arduino platform transforms the intermediate format into C-code.<br>
<br>
A new backend plugin has to inherit from the BackendPlugin class. Therefore, all backend plugins have to provide a method with the following signature in order to convert data from the intermediate format into a specific output format:<br>
`def translate_to_native_code(self, input)`<br>
<br>
In addition to an identifier and a description required conversions can be specified in the field _prerequisites_. The corresponding conversion plugins will be executed directly after the transformation into the intermediate format.<br>
<br>
For the conversion to C-code, there already exists a library with commonly needed methods as described [here](https://github.com/pg020196/Neural-Network-Translator/wiki/Usage-of-the-GCC-backend_utils), which can be utilized in order to simplify the creation of new backend plugins for C-code.<br>
<br>
All backend plugins have to be placed in the folder _/backend_ in order to be detected as available backend plugin.
