This section covers everything you need to know if you want to run the Neural-Network-Translator and all its subcomponents in this repository. As an example, a neural network created with Keras will be converted into native C code for the GCC compiler. Then, it is shown how the generated code can be flashed to an Arduino microcontroller. Finally, both unit and integration tests are executed. The topics are presented in chronological order.

The following preparations are required for this example:

* The Conda Environment is set up as described [here](https://github.com/pg020196/Neural-Network-Translator/wiki/Getting-Started)
* The [Arduino IDE](https://www.arduino.cc/en/Main/Software) is installed and recognizes an Arduino device (tested with an Arduino Nano)
* The Neural-Network-Translator project is cloned to your local computer

## 1. Create Sample Neural Networks

In a first step, a model of a neural network will be created by using the Jupyter Notebook provided in the _samples/keras_-folder of this repository. To do so, simply launch the Jupyter Notebook server. If you followed the [Getting Started](https://github.com/pg020196/Neural-Network-Translator/wiki/Getting-Started)-guide you can start the Jupyter Notebook by simply clicking start and typing the following:

```
Jupyter Notebook (nnt)
```

Next, you should see the file navigation of the Jupyter server. Navigate to the location where you cloned the repository to, select _Neural-Network-Translator_ -> _samples_ -> _keras_" -> _keras example networks.ipynb_. Then, simply follow the Jupyter Notebook to create a sample neural network. In this example, we will only use the "2 Layer Diabetes" model.

You can also try to translate other neural network models that were created with Keras if the model does only contain supported layers and arguments. You can find the supported structures at the [NN_Model section](https://github.com/pg020196/Neural-Network-Translator/wiki/NN_Model-of-the-GCC-Backend) of this wiki.

## 2. Translate Neural Networks

After creating a neural network model, we now can translate it to native code. Therefore, launch the Anaconda Prompt. In the next step, activate the NNT-Environment by typing:

```
activate nnt
```

Next, navigate to the _Neural-Network-Translator_-project folder. Then, we will use the nn_translator.py-file to translate our model. [The NN Translator wiki page](https://github.com/pg020196/Neural-Network-Translator/wiki/Neural-Network-Translator) provides useful information about the Neural-Network-Translator's software architecture and its parameters. To see all parameters in your Anaconda Prompt, you can type:

```
python nn_translator.py -h
```

This will create the following output:

<p align="center"><img src="https://github.com/pg020196/Neural-Network-Translator/blob/master/.github/resources/wiki/how_to_run_nnt_help.png" alt="Screenshot of the Anaconda Prompt with the help menu of the nn_translator" width="90%"/></p>

In addition to all parameters, the help function will also show you all available frontend-, backend-, and conversion-plugins.

To actually translate the created neural network, use the following call while being in the root folder of the Neural-Network-Translator

```
python nn_translator.py -f keras -b gcc -i samples\keras\out\2_layer_diabetes.h5 -o 2ld-arduino -e samples\arduino\arduino.ino
```

 The parameters are set as follows:

* -f: The model is created with Keras, therefore, the frontend is set to Keras
* -b: The compiler used for the Arduino is the GCC compiler, therefore, the backend is set to GCC
* -i: This path specifies the location of the neural network model created earlier
* -o: This parameter specifies the name of the output file and directory
* -e: The Neural-Network-Translator simply creates a translation of the neural network model to native code. Thus, the *predict* method must be called by another code snippet. For instance, in our example we want to flash the neural network model on an Arduino controller and, therefore, a .ino-file is required which manages the platform-specific input and output operations. Since we do not want to manually copy the generated .h- and .c-files into the project folder of our .ino-file, we can simply provide a path to such an executable file which is then copied to the output directory specified above. This parameter is not required but can be used for convenience reasons.

The translation process should look like the following:

<p align="center"><img src="https://github.com/pg020196/Neural-Network-Translator/blob/master/.github/resources/wiki/how_to_run_nnt_translation.png" alt="Screenshot of the Anaconda Prompt with the translation process of the nn_translator" width="90%"/></p>

As a result, a new folder called __out_ should be created in the root directory of the Neural-Network-Translator folder which contains the folder with the name specified above, e.g. in our case _2ld-arduino_. Inside of this folder, three files should be present: _2ld-arduino.ino_, _nn_model.c_, and _nn_model.h_.

## 3. Flash the Model to the Microcontroller

After successfully translating the model, start the Arduino IDE and open the 2ld-arduino.ino file. If not done already, connect your Arduino board to the computer and select the corresponding settings in your IDE. Finally, click on "*Upload*" or "*Ctrl+U*" to start the flashing process. After the flashing is complete, open the serial monitor with "*Ctrl+Shift+M*". You can now enter the input values which are then used to perform the prediction with. To verify the results, you can use the provided input values from the Jupyter Notebook you created the model with. You can then compare the result of the original neural network with the one flashed on the Arduino. Please keep in mind that the resulting values may differ whenever you recreate the model. After flashing and entering some sample input values, it should look somehow like the following:

<p align="center"><img src="https://github.com/pg020196/Neural-Network-Translator/blob/master/.github/resources/wiki/how_to_run_nnt_flashed.png" alt="Screenshot of the Arduino IDE after the flashing process" width="90%"/></p>

## 4. Executing Units and Integration-Tests

After changing the code in any frontend-, backend- or conversion-plugin, the provided unit tests allow you to quickly check if everything still works as expected.

To run the unit tests, make sure that you are in the root directory of the Neural-Network-Translator folder and simply run the following command:

```
python -m test.complete_test_suite
```

If you don't want to run all tests at once, you can also run them individually with the following to commands:

```
python -m test.backend_utils_test
```

```
python -m test.gcc_backend_utils
```

<p align="center"><img src="https://github.com/pg020196/Neural-Network-Translator/blob/master/.github/resources/wiki/how_to_run_nnt_unit_test.png" alt="Screenshot of the Anaconda Prompt with the unit tests for the components" width="90%"/></p>

Unfortunately, at the moment no explicit unit tests for the C code are provided but you can check changes on the C code by using the integration test. Please keep in mind that the provided integration test only works with the "*2 Layer Diabetes*" and "*3 Layer Diabetes*" model. To check other models you might have to adjust the integration test, especially the input data. Nevertheless, since we are focusing on the 2 Layer Diabetes model in this example, we can simply run the integration test with the following command:

```
python -m samples.arduino.arduino_integration_test
 -c COM5 -b 9600 -m samples\keras\out\2_layer_diabetes.h5
```

<p align="center"><img src="https://github.com/pg020196/Neural-Network-Translator/blob/master/.github/resources/wiki/how_to_run_nnt_integration_test.png" alt="Screenshot of the Anaconda Prompt with the integration test of the flashed model" width="90%"/></p>