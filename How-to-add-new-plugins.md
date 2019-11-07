In order to create a new plugin for the Neural Network Translator a new python class has to be added in one of the folders (frontend, backend or conversation).
In the following sections the process for the specific plugins will be described in more detail.

# Frontend
A new frontend plugin has to inherit from the BackendPlugin class. Therefore, frontend plugins have to provide a method with the name transform_to_intermediate_format which converts the given input in form of a framework file to the intermediate format specified within this project.<br>
The signature of this method has to be as following<br>
<br>
The intermediate JSON-schema description can be found in the repository or as an described version [here](https://github.com/pg020196/Neural-Network-Translator/wiki/Intermediate-JSON-schema).

# Conversion

# Backend

