In order to test new functionalities and refactorings of the Neural-Network-Translator some unit tests have been implemented.<br>
### Execution of all available Unit Tests
To execute all available unit tests for this project, the following command can be executed (from the root directory of the repository): <br>`python -m test.complete_test_suite`<br><br>
This module will call all test cases from all available unit test suites.<br>
<br>
### Naming Convention for Unit Tests
The names of all unit tests are oriented to the following naming scheme:<br>
`[test_MethodName_StateUnderTest_ExpectedBehavior]`<br><br>
This should facilitate the interpretation of the unit test methods by their name.<br>
<br>

## Components with currently available Unit Tests
### Unit Tests for the GCC Backend Plugin
The unit tests for the GCC backend include one test at the moment.<br>
<br>
**Available unit tests:**
* test_buildMarkers_validIntermediateFormat_validMarkerDict

This tests can also be executed seperately with the following command (executed from the root directory of the repository): <br> 
`python -m test.gcc_backend_test` <br>

### Unit Tests for the backend_utils
The unit tests for the backend_utils class include 26 tests at the moment.<br>
<br>
**Available unit tests:**
* test_replaceMarkers_stringWithSingleMarker_correctReplacedMarker
* test_replaceMarkers_stringWithMultipleSameMarkers_correctReplacedMarkers 
* test_replaceMarkers_stringWithMultipleDifferentMarkers_correctReplacedMarkers 
* test_replaceMarkers_stringWithMultipleSameMarkersInRow_correctReplacedMarkers 
* test_replaceMarkers_stringWithNotExistentMarker_noReplacementDone
* test_convertArrayToString_onlyIntegerValues_correctStringRepresenationOfIntegerValues
* test_convertArrayToString_onlyFloatValues_correctStringRepresenationOfFloatValues
* test_convertArrayToString_mixedIntegerFloatValues_correctStringRepresenationOfIntegerFloatValues
* test_convertArrayToString_singleValue_correctStringRepresenationOfSingleValue
* test_getNumberOfLayers_2DenseLayerInput_correctNumberOfLayers 
* test_getNumberOfLayers_3DenseLayerInput_correctNumberOfLayers 
* test_getLayerTypesString_2DenseLayerInput_correctLayerTypesString 
* test_getLayerTypesString_FlattenPoolingLayerInput_correctLayerTypesString 
* test_getOutputDimensions_2DenseLayerInput_correctHeightWidthDepthDimensions 
* test_getOutputDimensions_3DenseLayerInput_correctHeightWidthDepthDimensions
* test_getOutputDimensions_FlattenDenseDropOutLayerInput_correctHeightWidthDepthDimensions
* test_getOutputDimensions_poolingLayerInput_correctHeightWidthDepthDimensions 
* test_getOutputDimensions_activationLayerInput_correctHeightWidthDepthDimensions 
* test_getActivationFunctionString_differentActionfunctionReluSigmoidInput_correctActivationFunctionString 
* test_getActivationFunctionString_differentActionfunctionLinearTanhSoftmaxInput_correctActivationFunctionString 
* test_getBiasInformation_3DenseLayerAllUsingBiasTrueInput_correctBiasValueStringBiasIndicesString
* test_getBiasInformation_2DenseLayerAllUsingBiasTrueInput_correctBiasValueStringBiasIndicesString 
* test_getBiasInformation_MixedLayerSomeUsingBiasTrueInput_correctBiasValueStringBiasIndicesString 
* test_getWeightInformation_3DenseLayerAllUsingWeightsTrueInput_correctWeightsValueStringWeightsIndicesString 
* test_getWeightInformation_2DenseLayerAllUsingWeightsTrueInput_correctWeightsValueStringWeightsIndicesString 
* test_getWeightInformation_MixedLayerSomeUsingWeightsTrueInput_correctWeightsValueStringWeightsIndicesString

This tests can also be executed seperately with the following command (executed from the root directory of the repository): <br> 
`python -m test.backend_utils_test` <br>