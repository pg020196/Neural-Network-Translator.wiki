# Variables # 

## NUMBER_OF_LAYERS

| Type | Marker | Description | Example |
| ------------- |:-------------:|-------|:-------:|
| const uint16_t | ###numberLayers### | Describes the actual number of layers. This includes the input and the output layer as well as all hidden layers. | ??? |

## LAYER_OUTPUT_WIDTH

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint16_t values | Array lenght: ###numberLayers###<br/> Array values: ###layerOutputWidth### | ??? | ??? |

## LAYER_OUTPUT_HEIGHT
| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint16_t values | Array lenght: ###numberLayers###<br/> Array values: ###layerOutputHeight### | ??? | ??? |

## LAYER_TYPE

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint8_t values | Array lenght: ###dimNumberLayers###<br/> Array values: ###layerTypes### | ??? | ??? |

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

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint8_t values | Array lenght: ###dimNumberLayers###<br/> Array values: ###activationFunctions### | ??? | ??? |

| Value | Activation Function           | Status |
| ------------- |:-------------:|:-------:|
| 0 | Linear| ✔️  |
| 1 | Sigmoid| ✔️ |
| 2 | ReLu | ✔️ |
| 3 | TanH| ✔️ |
| 4 | Softmax| ✔️ |

## WEIGHTS_START_INDEX

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint8_t values | Array lenght: ###dimNumberLayers###<br/> Array values: ###activationFunctions### | ??? | ??? |

## BIASES_START_INDEX

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint8_t values | Array lenght: ###dimNumberLayers###<br/> Array values: ###activationFunctions### | ??? | ??? |

##  BIAS_ENABLED

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint8_t values | Array lenght: ###dimNumberLayers###<br/> Array values: ###activationFunctions### | ??? | ??? |

## WEIGHTS

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint8_t values | Array lenght: ###dimNumberLayers###<br/> Array values: ###activationFunctions### | ??? | ??? |

## BIASES

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint8_t values | Array lenght: ###dimNumberLayers###<br/> Array values: ###activationFunctions### | ??? | ??? |

## POOL_WIDTH

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint8_t values | Array lenght: ###dimNumberLayers###<br/> Array values: ###activationFunctions### | ??? | ??? |

## POOL_HEIGHT

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint8_t values | Array lenght: ###dimNumberLayers###<br/> Array values: ###activationFunctions### | ??? | ??? |

## HORIZONTAL_STRIDE

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint8_t values | Array lenght: ###dimNumberLayers###<br/> Array values: ###activationFunctions### | ??? | ??? |

## VERTICAL_STRIDE

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint8_t values | Array lenght: ###dimNumberLayers###<br/> Array values: ###activationFunctions### | ??? | ??? |


## PADDING

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint8_t values | Array lenght: ###dimNumberLayers###<br/> Array values: ###padding### | ??? | ??? |


# Functions