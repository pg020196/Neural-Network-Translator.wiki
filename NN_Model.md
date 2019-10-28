# Variables # 

## NUMBER_OF_LAYERS
Description: Describes the actual number of layers. This includes the input and the output layer as well as all hidden layers.
Marker: ###numberLayers###
Type: uint16_t
Example: ???

## LAYER_TYPE

| Value | Layer Type           | Status |
| ------------- |:-------------:|:-------:|
| 0 | Dense | :heavy_check_mark: |
| 1 | Flatten| :heavy_check_mark:|
| 2 | MaxPooling1D      | :heavy_check_mark:|
| 3 | MaxPooling2D | :heavy_check_mark:|
| 4 | MaxPooling3D | |
| 5 | AvgPooling1D| :heavy_check_mark:|
| 6 | AvgPooling2D | :heavy_check_mark:|
| 7 | AvgPooling3D|  |
| 8 | Conv1D |  |
| 9 | Conv2D  |  |
| 10 | Conv3D |  |

## ACTIVATION_FUNCTION

## WEIGHTS_START_INDEX

## BIASES_START_INDEX

##  BIAS_ENABLED

## WEIGHTS

## BIASES

# Functions