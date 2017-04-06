# Complete the following steps:

## Build a PILOTS jar file

  In `$PILOTS_HOME`, run the [build script](https://github.com/RPI-WCL/pilots/blob/learn_dev/build.sh):
  ~~~
  $ ./build.sh    // (for Windows, use build.bat instead)
  ~~~
  
After doing so, pilots.jar will be created under the `$PILOTS_HOME/lib` directory.

## Configure CLASSPATH 

  When using the PILOTS libraries, be sure that your java CLASSPATH includes the three .jar files found in `$PILOTS_HOME/lib` (i.e., jfreechar-1.0.14.jar, jcommon-1.0.17.jar, and pilots.jar). 
  
 An example of setting the CLASSPATH along with some recommended aliases has been provided in the [`$PILOTS_HOME/setenv`](https://github.com/RPI-WCL/pilots/blob/learn_dev/setenv) script. To use it, run
  ~~~
  $ source setenv
  ~~~

## Add definition for linear regression model:

* Make sure the following __definition file__ is added to *pilots/util/learningmodel/engine/definitions*:
  * [regression_twice.json](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilhttps://github.com/RPI-WCL/pilots/blob/prediction_test/pilots/util/learningmodel/engine/definitions/regression_twice.json)

* Make sure the following __schema file__ is added to *pilots/util/learningmodel/engine/definitions*:
  * [twice_schema.json](https://github.com/RPI-WCL/pilots/blob/prediction_test/pilots/util/learningmodel/engine/data/twice_schema.json)

* Make sure the following __data file__ is added to *pilots/util/learningmodel/engine/data*: 
  * [twice_training.csv](https://github.com/RPI-WCL/pilots/blob/prediction_test/pilots/util/learningmodel/engine/data/twice_training.csv)

* Make sure __server.json__ in *pilots/util/learningmodel/engine* is edited to include the new learning model by adding [these lines](https://github.com/RPI-WCL/pilots/blob/prediction_test/pilots/util/learningmodel/engine/server.json#L9-L14).

* Make sure the learning model id is correctly mapped to __sklearn__ learning model in [pilots/util/learningmodel/engine/scbase/algorithms.py](https://github.com/RPI-WCL/pilots/blob/prediction_test/pilots/util/learningmodel/engine/scbase/algorithms.py#L7).

* In __Terminal 1__, run the engineIO with the new learning model definition (while in *pilots/util/learningmodel/engine*):
```bash
python engineIO.py definitions/regression_twice.json
```
## Run the learning model server:

In In __Terminal 1__, run __[server.sh](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/engine/server.sh)__ in *pilots/util/learningmodel/engine*

(note: you may need to wait a few seconds for the server to start up)

## Run the Output Handler:

In __Terminal 2__, execute __[outputHandler](https://github.com/RPI-WCL/pilots/blob/prediction_test/examples_new_grammar/PredictionTest/outputHandler)__ in *examples_new_grammar/PredictionTest*.

## Compile and Run the PLT file:

In __Terminal 3__, compile __[PredictionTest.plt](https://github.com/RPI-WCL/pilots/blob/prediction_test/examples_new_grammar/PredictionTest/PredictionTest.plt)__ in *examples_new_grammar/PredictionTest* using the command:
```bash
plcsim PredictionTest.plt
```

In __Terminal 3__, compile the generated __PredictionTest.java__ in *examples_new_grammar/PredictionTest*:
```bash
javac PredictionTest.java
```

In __Terminal 3__, execute the new PredictionTest class file with the appropriate arguments. To simplify this process, execute the script __[PredictionTest](https://github.com/RPI-WCL/pilots/blob/prediction_test/examples_new_grammar/PredictionTest/PredictionTest)__ in *examples_new_grammar/PredictionTest*.

## Run the Producer:

In __Terminal 4__, in order to produce the simulation, execute __[PredictionTestProducer](https://github.com/RPI-WCL/pilots/blob/prediction_test/examples_new_grammar/PredictionTest/PredictionTestProducer)__ in *examples_new_grammar/PredictionTest*.

## Output simulated data to the Output Handler:

In __Terminal 3__, press __enter__. (After this, some warning messages may appear in this terminal, but they do not hinder the simulation.)

## Final Output

If these steps are executed correctly, you should observe the following output in the __Output Handler__ (terminal 2):

[[images/PredictionTest_example_graph.png]]