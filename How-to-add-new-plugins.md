In order to create a new plugin for the Neural Network Translator a new python class has to be added in one of the folders (frontend, backend or conversation).
In the following sections the process for the specific plugins will be described in more detail.

# Frontend
A new frontend plugin has to inherit from the FrontendPlugin class. Therefore, frontend plugins have to provide a method  which converts a given input (in form of a file containing the architecture and weights produced by a framework) to the intermediate format specified within this project.<br>
<br>
The signature of this method has to look as follows:<br>
`def transform_to_intermediate_format(self, input)`<br>
<br>
The intermediate JSON-schema description can be found in the repository or as an described version [here](https://github.com/pg020196/Neural-Network-Translator/wiki/Intermediate-JSON-schema).<br>
A new frontend plugin has to provide exactly this JSON-schema as it is validated after the transformation in order to guarantee the correctness of the produced intermediate format.

# Conversion

# Backend

