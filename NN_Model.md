# Variables # 

## NUMBER_OF_LAYERS

| Type | Marker | Description | Example |
| ------------- |:-------------:|-------|:-------:|
| const uint16_t | ###numberLayers### | Describes the actual number of layers. This includes the input and the output layer as well as all hidden layers. | ??? |

## LAYER_OUTPUT_WIDTH

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint16_t values | Array lenght: ###numberLayers###<br/> Array values: ###layerOutputWith### | ??? | ??? |

## LAYER_TYPE

| Value | Layer Type           | Status |
| ------------- |:-------------:|:-------:|
| 0 | Dense | ✔️  |
| 1 | Flatten| ✔️ |
| 2 | MaxPooling1D      | ✔️ |
| 3 | MaxPooling2D | ✔️ |
| 4 | MaxPooling3D | |
| 5 | AvgPooling1D| ✔️ |
| 6 | AvgPooling2D | ✔️ |
| 7 | AvgPooling3D|  |
| 8 | Conv1D |  |
| 9 | Conv2D  |  |
| 10 | Conv3D |  |
| 10 | Activation |  |
| 10 | (Batch Normalization) |  |

## ACTIVATION_FUNCTION

| Value | Activation Function           | Status |
| ------------- |:-------------:|:-------:|
| 0 | Linear| ✔️  |
| 1 | Sigmoid| ✔️ |
| 2 | ReLu | ✔️ |
| 3 | TanH| ✔️ |
| 4 | Softmax| ✔️ |

## WEIGHTS_START_INDEX

## BIASES_START_INDEX

##  BIAS_ENABLED

## WEIGHTS

## BIASES

# Functions