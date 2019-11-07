In order to create a new plugin for the Neural Network Translator a new python class has to be added in one of the folders (frontend, backend or conversation).<br>
<br>
All plugins need a unique identifier in order to differentiate between the available plugins, and a description describing the use case of the plugin briefly.<br>
<br>
In the following sections the process for the specific plugins will be described in more detail.

# Frontend
Frontend plugins transform a given input file, for example an h5-file, containing the architecture of a neural network and the trained weights, produced by a framework into an intermediate JSON format specified within this project.<br>
<br>
A new frontend plugin has to inherit from the FrontendPlugin class. Therefore, all frontend plugins have to provide a method with the following signature in order to convert from an input to the intermediate format:<br>
`def transform_to_intermediate_format(self, input)`<br>
<br>
The intermediate JSON-schema description can be found in the repository or as an described version [here](https://github.com/pg020196/Neural-Network-Translator/wiki/Intermediate-JSON-schema).<br>
A new frontend plugin has to provide exactly this JSON-schema as it is validated after the transformation in order to guarantee the correctness of the produced intermediate format.<br>
<br>
All frontend plugins have to be placed in the folder _/frontend_ in order to be detected as available frontend plugin.

# Conversion
Conversion plugins perform different transformations on the intermediate format, like converting from float to integer values etc. The input and output of those plugins have to be a valid intermediate JSON format as stated before.<br>
<br>
Within the converter conversions are performed after the transformation from frontend to intermediate format. In a first step the conversions required by the backend plugin are performed. Afterwards the conversions specified by the user are executed.<br>
<br>
All conversion plugins have to be placed in the folder _/conversion_ in order to be detected as available conversion plugin.

# Backend

All backend plugins have to be placed in the folder _/backend_ in order to be detected as available backend plugin.

