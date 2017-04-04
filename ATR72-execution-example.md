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
  * [regression_config.json](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/engine/definitions/regression_config.json)

* Make sure the following __schema file__ is added to *pilots/util/learningmodel/engine/definitions*:
  * [schema.json](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/engine/data/schema.json)

* Make sure the following __data file__ is added to *pilots/util/learningmodel/engine/data*: 
  * [training.csv](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/engine/data/training.csv)

* Make sure __server.json__ in *pilots/util/learningmodel/engine* is edited to include the new learning model by adding [these lines](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/engine/server.json#L3-L8).

* Make sure the learning model id is correctly mapped to __sklearn__ learning model in [pilots/util/learningmodel/engine/scbase/algorithms.py](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/engine/scbase/algorithms.py#L6).

* In __Terminal 1__, run the engineIO with the new learning model definition (while in *pilots/util/learningmodel/engine*):
```bash
python engineIO.py definitions/regression_config.json
```

## Run the learning model server:

In In __Terminal 1__, run __[server.sh](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/engine/server.sh)__ in *pilots/util/learningmodel/engine* 

(note: you may need to wait a few seconds for the server to start up)

## Run the Output Handler:

In __Terminal 2__, execute __[Handler](https://github.com/RPI-WCL/pilots/blob/learn_dev/examples_new_grammar/weight_errorsim/Handler)__ in *examples_new_grammar/weight_errorsim*.

## Compile and Run the PLT file:

In __Terminal 3__, compile __[ATR72.plt](https://github.com/RPI-WCL/pilots/blob/learn_dev/examples_new_grammar/weight_errorsim/without_cruise_detection/ATR72.plt)__ in *examples_new_grammar/weight_errorsim/without_cruise_detection* using the command:
```bash
plcsim ATR72.plt
```

In __Terminal 3__, compile the generated __ATR72.java__:
```bash
javac ATR72.java
```

In __Terminal 3__, execute the new ATR72 class file with the appropriate arguments. To simplify this process, execute the script __[atr72](https://github.com/RPI-WCL/pilots/blob/learn_dev/examples_new_grammar/weight_errorsim/without_cruise_detection/atr72)__ in *examples_new_grammar/weight_errorsim/without_cruise_detection*.

## Run the Producer:

In __Terminal 4__:

To produce the simulation that includes intentional error, execute __[producer_error](https://github.com/RPI-WCL/pilots/blob/learn_dev/examples_new_grammar/weight_errorsim/producer_error)__ in *examples_new_grammar/weight_errorsim*.

To produce the simulation that does not include the intentional error, execute __[producer_real](https://github.com/RPI-WCL/pilots/blob/learn_dev/examples_new_grammar/weight_errorsim/producer_real)__ in *examples_new_grammar/weight_errorsim*.

## Output simulated data to the Output Handler:

In __Terminal 3__, press __enter__. (After this, some warning messages may appear in this terminal, but they do not hinder the simulation.)



