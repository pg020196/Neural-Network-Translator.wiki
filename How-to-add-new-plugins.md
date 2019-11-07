In order to create a new plugin for the Neural Network Translator a new python class has to be added in one of the folders (frontend, backend or conversation).
In the following sections the process for the specific plugins will be described in more detail.

# Frontend
Frontend plugins transform a given input file, for example an h5-file, containing the architecture of a neural network and the trained weights, produced by a framework into an intermediate JSON format specified within this project.<br>
<br>
A new frontend plugin has to inherit from the FrontendPlugin class. Therefore, all frontend plugins have to provide a method with the following signature in order to convert from an input to the intermediate format:<br>
`def transform_to_intermediate_format(self, input)`<br>
<br>
The intermediate JSON-schema description can be found in the repository or as an described version [here](https://github.com/pg020196/Neural-Network-Translator/wiki/Intermediate-JSON-schema).<br>
A new frontend plugin has to provide exactly this JSON-schema as it is validated after the transformation in order to guarantee the correctness of the produced intermediate format.

# Conversion

# Backend

