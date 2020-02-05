The GCC backend_utils provide a set of commonly needed functionality for the GCC backend. Although those functions were created for the use in the GCC backend, they can be used in other backends using a similiar structure as the GCC backend too.

At the moment the following functions are available:

| Method name | Parameters | Functionality | 
|-------------|------------|---------------|
| replace_markers | file, markers | Replaces all given markes in given file with their respective value |
| read_marker_file | filename | Reads file with given filename |
| write_header_and_c_file | out_dir, h_file, h_file_name, c_file_source, c_file_name, exec_file | Writes header- and c-file in given output directory (created if necessary) |
| convert_array_to_string | array | Returns a string containing the given array |
| get_number_of_layers | input | Returns the number of layers in the neural network |
| get_layer_types_string | input, layer_types | Returns a string containing an array of indices representing the layer type for each layer |
| get_output_dimensions | input | Returns an array with height values, an array with width values and an array with depth values of the given input |
| get_pool_size_strings | input | Returns an array with pool height values and an array with pool width values of the given input |
| get_strides_strings | input | Returns an array with stride height values and an array with stride width values of the given input |
| get_padding_string | input, padding_types |  |
| get_activation_function_string | input, activation_functions | Returns a string containing an array of indices representing the activation function for each layer |
| get_bias_information | input | Returns a string containing an array of bools indicating the usage of biases,
       a string containing an array of indices indicating the start position of biases for each layer,
       and a flattened array of weights values |
| get_weight_information | input, layerOutputHeight | Returns a string containing an array of indices indicating the start position of weights for each layer, and a flattened array of weights values |