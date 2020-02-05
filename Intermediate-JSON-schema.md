# Description of the intermediate JSON schema

The following code is of an exemplary network with a dense layer:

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