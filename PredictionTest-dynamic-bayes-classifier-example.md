# Overview

In this example, a Bayes classifier learning model will be trained to 2 modes of relationships between b and a.

| Mode| Relationship |
| ---- |:-----------:|
|  0   |   b/a = 2   |
|  1   |   b/a = 3   |

After training the model, this dynamic learning model will be tested with some input data and will be able to recognize when the input data matches these 2 trained modes as well as 2 new modes (which will be automatically categorized as mode 2 and mode 3.

*Note: The following commands shown for the command line are assumed to be implemented in the bash shell* 

# Complete the following steps:

## Build a PILOTS jar file

  In `$PILOTS_HOME`, run the [build script](https://github.com/RPI-WCL/pilots/blob/master/build.sh):
  ~~~
  $ ./build.sh    // (for Windows, use build.bat instead)
  ~~~
  
After doing so, pilots.jar will be created under the `$PILOTS_HOME/lib` directory.

## Configure aliases

  In order to make sure that aliases for the PLC and PLCSIM compiler commands are correctly figured as well as the definition of $PILOTS_HOME, make sure that you are in the [*root directory*](https://github.com/RPI-WCL/pilots/tree/master) of the project and then use the following command:

~~~
source setenv
~~~

## Add definition for dynamic Bayes classifier model:

* Make sure the following __definition file__ is added to *pilots/util/learningmodel/engine/definitions*
  * [bayes_prediction_test.json](https://github.com/RPI-WCL/pilots/blob/master/pilots/util/learningmodel/engine/definitions/bayes_prediction_test.json)

* Make sure the following __schema file__ is added to *pilots/util/learningmodel/engine/data*
  * [prediction_test_mode_schema.json](https://github.com/RPI-WCL/pilots/blob/master/pilots/util/learningmodel/engine/data/prediction_test_mode_schema.json)

* Make sure the following __data file__ is added to *pilots/util/learningmodel/engine/data* 
  * [prediction_test_mode.csv](https://github.com/RPI-WCL/pilots/blob/master/pilots/util/learningmodel/engine/data/prediction_test_mode.csv)
    * *(Notice that this data file classifies mode 0 when b/a=2 and mode 1 when b/a=3.)*

* Make sure __server.json__ in *pilots/util/learningmodel/engine* is edited to include the new learning model by adding [these lines](https://github.com/RPI-WCL/pilots/blob/master/pilots/util/learningmodel/engine/server.json#L15-L20).

* Make sure the learning model id is correctly mapped to __sklearn__ learning model in [pilots/util/learningmodel/engine/scbase/algorithms.py](https://github.com/RPI-WCL/pilots/blob/master/pilots/util/learningmodel/engine/scbase/algorithms.py#L10)

* In __Terminal 1__, run the engineIO with the new learning model definition (while in *pilots/util/learningmodel/engine*):
```bash
python engineIO.py definitions/bayes_prediction_test.json
```
## Run the learning model server:

In In __Terminal 1__, run __[server.sh](https://github.com/RPI-WCL/pilots/blob/master/pilots/util/learningmodel/engine/server.sh)__ in *pilots/util/learningmodel/engine*

(note: you may need to wait a few seconds for the server to start up)

## Add Data for Producers

Make sure that the following __data file__ is added to *data/PredictionTest_mode*
* [data.txt](https://github.com/RPI-WCL/pilots/blob/master/data/PredictionTest_mode/data.txt)

## Run the Output Handler:

In __Terminal 2__, make sure to call __source setenv__ from the [root directory](https://github.com/RPI-WCL/pilots), and then execute __[outputHandler](https://github.com/RPI-WCL/pilots/blob/master/examples/PredictionTest_twice/outputHandler)__ in *examples/PredictionTest*

## Compile and Run the PLT file:

In __Terminal 3__, make sure to call __source setenv__ from the [root directory](https://github.com/RPI-WCL/pilots), and then compile __[PredictionTest_mode.plt](https://github.com/RPI-WCL/pilots/blob/master/examples/PredictionTest_mode/PredictionTest_mode.plt)__ in *examples/PredictionTest_mode* using the command:
```bash
plcsim PredictionTest_mode.plt
```

In __Terminal 3__, compile the generated __PredictionTest_mode.java__ in *examples/PredictionTest_mode*
```bash
javac PredictionTest_mode.java
```

In __Terminal 3__, execute the new PredictionTest_mode class file with the appropriate arguments. To simplify this process, execute the script __[PredictionTest_mode](https://github.com/RPI-WCL/pilots/blob/master/examples/PredictionTest_mode/PredictionTest_mode)__ in *examples/PredictionTest_mode*

(Notice that the classpath is defined within this execution script.)

## Run the Producer:

In __Terminal 4__, make sure to call __source setenv__ from the [root directory](https://github.com/RPI-WCL/pilots), and then (in order to produce the simulation) execute __[PredictionTest_modeProducer](https://github.com/RPI-WCL/pilots/blob/master/examples/PredictionTest_mode/PredictionTest_modeProducer)__ in *examples/PredictionTest_mode*

## Output simulated data to the Output Handler:

In __Terminal 3__, press __enter__. (After this, some warning messages may appear in this terminal, but they do not hinder the simulation.)

## Final Output

If these steps are executed correctly, you should observe the following output in the __Output Handler__ (terminal 2):

[[images/bayes_predict_new_format.png]]

Notice in this output that modes 0 and 1 were correctly identified in the appropriate moments in the input data (from the producer). Additionally, 2 new modes were dynamically discovered when (b/a) fell into significantly new patterns (which were b/a=4 and b/a=0.5).
