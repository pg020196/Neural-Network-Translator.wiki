Grundkonzept
C-File mit Markern
Bildet Funktionalität eines neuronalen Neztzes ab
Was wird unterstützt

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
| 0 | DropOut | ✔️ |
| 1 | Dense | ✔️  |
| 2 | Flatten| ✔️ |
| 3 | MaxPooling1D      | ✔️ |
| 3 | MaxPooling2D | ✔️ |
| 3 | MaxPooling3D | |
| 4 | AvgPooling1D| ✔️ |
| 4 | AvgPooling2D | ✔️ |
| 4 | AvgPooling3D|  |
| 5 | Conv1D |  |
| 5 | Conv2D  |  |
| 5 | Conv3D |  |
| 6 | Activation | ✔️ |
| 7 | (Batch Normalization) |  |
| 8 | Bias | ✔️ |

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
| const array of uint16_t values | Array lenght: ###dimNumberLayers###<br/> Array values: ###indicesWeights### | ??? | ??? |

## BIASES_START_INDEX

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint16_t values | Array lenght: ###dimNumberLayers###<br/> Array values: ###indicesBias### | ??? | ??? |

##  BIAS_ENABLED

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint8_t values | Array lenght: ###dimNumberLayers###<br/> Array values: ###useBias### | ??? | ??? |

## WEIGHTS

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of float values | Array lenght: ###dimWeights###<br/> Array values: ###weights### | ??? | ??? |

## BIASES

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of float values | Array lenght: ###dimBias###<br/> Array values: ###bias### | ??? | ??? |

## POOL_WIDTH

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint16_t values | Array lenght: ###dimNumberLayers###<br/> Array values: ###poolWidth### | ??? | ??? |

## POOL_HEIGHT

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint16_t values | Array lenght: ###dimNumberLayers###<br/> Array values: ###poolHeight### | ??? | ??? |

## HORIZONTAL_STRIDE

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint16_t values | Array lenght: ###dimNumberLayers###<br/> Array values: ###horizontalStride### | ??? | ??? |

## VERTICAL_STRIDE

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint16_t values | Array lenght: ###dimNumberLayers###<br/> Array values: ###verticalStride### | ??? | ??? |


## PADDING

| Type | Marker | Description | Example |
| ------------- |-------------|-------|:-------:|
| const array of uint8_t values | Array lenght: ###dimNumberLayers###<br/> Array values: ###padding### | ??? | ??? |


# Functions