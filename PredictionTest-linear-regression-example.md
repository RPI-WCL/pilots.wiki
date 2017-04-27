# Overview

In this example, a new linear regression learning model will be trained to recognize the relationship b=2*a. Then, this this learning model will be implemented and the learned relationship will be compared to another output, generated __from c.txt__, which is similar to [b.txt](https://github.com/RPI-WCL/pilots/blob/master/data/Twice/b.txt) from the Twice (simulated mode) example found from the [PILOTS tutorial examples page](http://wcl.cs.rpi.edu/pilots/tutorial/examples.html). As such, this example will produce an output similar to the Twice (simulated mode) example.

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

## Add definition for linear regression model:

* Make sure the following __definition file__ is added to *pilots/util/learningmodel/engine/definitions*
  * [regression_twice.json](https://github.com/RPI-WCL/pilots/blob/master/pilots/util/learningmodel/engine/definitions/regression_twice.json)

* Make sure the following __schema file__ is added to *pilots/util/learningmodel/engine/data*
  * [twice_schema.json](https://github.com/RPI-WCL/pilots/blob/master/pilots/util/learningmodel/engine/data/twice_schema.json)

* Make sure the following __data file__ is added to *pilots/util/learningmodel/engine/data* 
  * [twice_training.csv](https://github.com/RPI-WCL/pilots/blob/master/pilots/util/learningmodel/engine/data/twice_training.csv)
    * *(Notice that this data file maintains an approximate linear pattern of __b = 2a__ with some variation.)*

* Make sure __server.json__ in *pilots/util/learningmodel/engine* is edited to include the new learning model by adding [these lines](https://github.com/RPI-WCL/pilots/blob/master/pilots/util/learningmodel/engine/server.json#L9-L14).

* Make sure the learning model id is correctly mapped to __sklearn__ learning model in [pilots/util/learningmodel/engine/scbase/algorithms.py](https://github.com/RPI-WCL/pilots/blob/master/pilots/util/learningmodel/engine/scbase/algorithms.py#L7)

* In __Terminal 1__, run the engineIO with the new learning model definition (while in *pilots/util/learningmodel/engine*):
```bash
python engineIO.py definitions/regression_twice.json
```
## Run the learning model server:

In In __Terminal 1__, run __[server.sh](https://github.com/RPI-WCL/pilots/blob/master/pilots/util/learningmodel/engine/server.sh)__ in *pilots/util/learningmodel/engine*

(note: you may need to wait a few seconds for the server to start up)

## Add Data for Producers

Make sure that the following __data files__ are added to *data/PredictionTest_twice*
* [a.txt](https://github.com/RPI-WCL/pilots/blob/master/data/PredictionTest_twice/a.txt)
* [c.txt](https://github.com/RPI-WCL/pilots/blob/master/data/PredictionTest_twice/c.txt)

## Run the Output Handler:

In __Terminal 2__, make sure to call __source setenv__ from the [root directory](https://github.com/RPI-WCL/pilots), and then execute __[outputHandler](https://github.com/RPI-WCL/pilots/blob/master/examples/PredictionTest_twice/outputHandler)__ in *examples/PredictionTest_twice*

## Compile and Run the PLT file:

In __Terminal 3__, make sure to call __source setenv__ from the [root directory](https://github.com/RPI-WCL/pilots), and then compile __[PredictionTest_twice.plt](https://github.com/RPI-WCL/pilots/blob/master/examples/PredictionTest_twice/PredictionTest_twice.plt)__ in *examples/PredictionTest_twice* using the command:
```bash
plcsim PredictionTest_twice.plt
```

In __Terminal 3__, compile the generated __PredictionTest_twice.java__ in *examples/PredictionTest_twice*
```bash
javac PredictionTest_twice.java
```

In __Terminal 3__, execute the new PredictionTest_twice class file with the appropriate arguments. To simplify this process, execute the script __[PredictionTest_twice](https://github.com/RPI-WCL/pilots/blob/master/examples/PredictionTest_twice/PredictionTest_twice)__ in *examples/PredictionTest_twice*

(Notice that the classpath is defined within this execution script.)

## Run the Producer:

In __Terminal 4__, make sure to call __source setenv__ from the [root directory](https://github.com/RPI-WCL/pilots), and then (in order to produce the simulation) execute __[PredictionTest_twiceProducer](https://github.com/RPI-WCL/pilots/blob/master/examples/PredictionTest_twice/PredictionTest_twiceProducer)__ in *examples/PredictionTest_twice*

## Output simulated data to the Output Handler:

In __Terminal 3__, press __enter__. (After this, some warning messages may appear in this terminal, but they do not hinder the simulation.)

## Final Output

If these steps are executed correctly, you should observe the following output in the __Output Handler__ (terminal 2):

[[images/prediction_twice_modified.png]]

Notice that this result is very similar to the [Twice (simulated mode)](https://wcl.cs.rpi.edu/pilots/tutorial/examples.html) example. In that example, the output of input __a__ (b) was *explicitly* defined as __twice__ that of __a__. In this learning model example, the output of input __a__ (c) was *learned* to be about __twice__ that of __a__.
