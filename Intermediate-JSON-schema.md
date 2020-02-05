Within the Neural-Network-Translator the frontend plugins transform a given network model created with a specific framework into an intermediate format, which can be translated into a executable form for a specific backend.<br>
In the following this intermediate format will be described in more detail in order to understand what happens in a frontend plugin.<br>
<br>
The correctness of the generated network model is checked after the transformation by the respective frontend plugin during the program run of the Neural-Network-Translator and the program run is aborted if the result does not correspond to the defined schema.<br>
The intermediate format was created as json and thus can be easily generated and read in Python.<br>
The basic structure of the format looks like follows:

```JSON 
{
    "class_name" : <type of the network>,
    "config" : {
        "name" : <name of the network>,
        "layers" : [
            {
                "class_name" : <type of the layer>,
                "config" : <configuration of the layer>
            },
            ...
        ]
    }
}
```

The configuration of the layer can contain multiple attributes which define the behaviour of the layer.<br>
The following attributes are valid entries in the configuration object:

| Key | Value |
|-----|-------|
| batch_input_shape |  |
| dtype |  |
| units |  |
| activation |  |
| use_bias |  |
| kernel_values |  |
| bias_values |  |
| data_format |  |
| pool_size |  |
| padding |  |
| strides |  |

**The following code is of an exemplary network with a dense layer:**

```JSON
{
    "class_name": "Sequential",
    "config": {
        "name": "sequential_1",
        "layers": [
            {
                "class_name": "Dense",
                "config": {
                    "name": "dense_1",
                    "batch_input_shape": [
                        null,
                        8
                    ],
                    "dtype": "float32",
                    "units": 8,
                    "activation": "sigmoid",
                    "use_bias": true
                },
                "kernel_values": [...],
                "bias_values": [...]
              }, ...
        ], ...
    }
}
```