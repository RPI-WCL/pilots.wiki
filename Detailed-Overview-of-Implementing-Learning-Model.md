# Overview

__In order to follow along with this guide, make sure to refer to the [learn_dev](https://github.com/RPI-WCL/pilots/tree/learn_dev) branch of this project.__

*Note: If the __learn_dev__ branch is not visible, refer to the following [forum](http://stackoverflow.com/questions/67699/how-to-clone-all-remote-branches-in-git)*

This page details instructions on how to execute a given PILOTS example and serves as a guide for constructing and implementing new learning models. 

Running a PILOTS program entails updating the machine learning server, generating new estimator files with new learning model definitions (with corresponding data), and using a PILOTS script to interact with the server to predict results using predefined models.

[[images/interaction_diagram.png]]
*Overview of Interaction with Machine Learning Component*

The steps for interacting with the machine learning component of PILOTS are as follows:

1. Installation of Necessary Packages
2. Build a PILOTS jar file (from home directory)
3. Configure CLASSPATH (from home directory)
4. Train any new necessary learning models (offline)
5. *(If using simulation)* Add Data for Producers
6. Run the learning model server
7. Compile and run the plt program with Producer and Output Handler
8. *(If using simulation)* Output producer data to Output Handler

# Installation of Necessary Packages

Make sure to install the following before working with the learning model component of PILOTS:

1. [python-pip](https://pypi.python.org/pypi/pip)
2. [python-matplotlib](http://matplotlib.org/)
3. [virtualenv](https://virtualenv.pypa.io/en/stable/)


Then simply run at the [root directory](https://github.com/RPI-WCL/pilots/tree/learn_dev) of the project:

~~~
virtualenv .
source bin/activate
~~~

Finally run the following in the [*pilots/util/learningmodel/*](https://github.com/RPI-WCL/pilots/tree/learn_dev/pilots/util/learningmodel) directory:

~~~
pip install -r requirements.txt
~~~


# Build a PILOTS jar file

  In `$PILOTS_HOME`, run the [build script](https://github.com/RPI-WCL/pilots/blob/learn_dev/build.sh)
  ~~~
  $ ./build.sh    // (for Windows, use build.bat instead)
  ~~~
  
After doing so, pilots.jar will be created under the `$PILOTS_HOME/lib` directory.

# Configure CLASSPATH 

  When using the PILOTS libraries, be sure that your java CLASSPATH includes the three .jar files found in `$PILOTS_HOME/lib` (i.e., jfreechar-1.0.14.jar, jcommon-1.0.17.jar, and pilots.jar). 
  
 An example of setting the CLASSPATH along with some recommended aliases has been provided in the [`$PILOTS_HOME/setenv`](https://github.com/RPI-WCL/pilots/blob/learn_dev/setenv) script. To use it, run
  ~~~
  $ source setenv
  ~~~

# Training a Learning Model (Offline)

Before implementing a new learning model in PILOTS, the model has to be trained offline. In order to train a new model for the machine learning component in the PILOTS project, follow the specifications for the JSON definition file that are detailed in the [README in the learningmodel directory.](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/README.md)

Also, follow the specifications for the corresponding JSON schema file that are detailed in the [README in the learningmodel directory.](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/README.md) and add the corresponding data file in the same directory as the schema file. Within this data, make sure that the input data is separated by adjacent columns and that the first row acts as the header.

In [server.json](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/engine/server.json), add the loading path of the “.estimator” file with the name to be exposed to the PILOTS program.
For example, look at the [linear regression model component](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/engine/server.json#L3-L8) of the server.json file. 

Finally, make sure that the id used is mapped to a given __sklearn__ learning model in *pilots/util/learningmodel/engine/scbase/algorithms.py* (for example, look at [line 6](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/engine/scbase/algorithms.py#L6))

Once this is done, execute the __engineIO__ from the *pilots/util/learningmodel/engine/* directory with the new JSON definition file as the command line argument (this will train the model that you have defined based on your definition file, schema, and data):

```bash
python engineIO.py <training definition file>
```

After running the __engineIO__, the __server.json__ should be updated with the new model and a new __\<learning_model\>.estimator__ should be created which corresponds to the given JSON definition file.

# Add Data for Producers

Make sure that the data that you intend to use for your producers in a simulation are stored in the [data directory](https://github.com/RPI-WCL/pilots/tree/learn_dev/data).

Follow the format similar to [a.txt](https://github.com/RPI-WCL/pilots/blob/learn_dev/data/PredictionTest_twice/a.txt) from the [PredictionTest linear regression example](https://github.com/RPI-WCL/pilots/wiki/PredictionTest-linear-regression-example).

*Note: Notice that the first line of the file must be a header beginning with a pound sign (#). If you are expecting an output for the input, based on the learning model, then make sure to also include the label of the output similar to that defined in the model training data.*

# Running Learning Model Server

A socket connection must be made with the learning model server client in order to interact with the PILOTS machine learning component. Therefore, before running the __plt__ program, run the learning model server by executing the __server.sh__ script in *pilots/util/learningmodel/*

```bash
./server.sh
```

When the server is run, any new “.estimator” files will be loaded into the predictive server (loading the models defined in server.json)

(note: you may need to wait a few seconds for the server to start up)

# Running the plt program with Producer and Output Handler

Once the previous procedures are completed, follow these 3 main steps:

1. Run the desired output handler script for the corresponding PILOTS program in a new terminal.
2. In a separate terminal, follow the instructions in the [Compiling and running a program](https://wcl.cs.rpi.edu/pilots/tutorial/running.html) section of the *PILOTS: Running Tutorial* page. This involves the PILOTS compiler, javac, and execution.
   * If you are running a simulation in which all the pre-existing producer data is sent at once, compile the _plt_ file using the command *__plcsim__*
   * If you are running a real-time program in which the producer data is continuously streamed, compile the _plt_ file using the command *__plc__*
3. In a separate terminal, run the necessary __producer__ script that will provide the input data. 

# *(If using simulation)* Output Producer Data to Output Handler

If a simulation is being run, go back to the terminal running the class generated from the plt file, and press __enter__. (After this, some warning messages may appear in this terminal, but they do not hinder the simulation.)

# Examples

For some simple examples of the execution of a PILOTS program with the machine learning component (offline), refer to the:
* [PredictionTest Linear Regression example](https://github.com/RPI-WCL/pilots/wiki/PredictionTest-linear-regression-example)
* [PredictionTest Dynamic Bayes Classifier example](https://github.com/RPI-WCL/pilots/wiki/PredictionTest-dynamic-bayes-classifier-example)

# Additional Notes
* The learning model (first command line argument) used in the __predict__ function in a __plt__ file must refer to the specific corresponding id in [pilots/util/learningmodel/engine/server.json](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/engine/server.json)

(In the following example, the id __linear__ was used in both the [ATR72.plt](https://github.com/RPI-WCL/pilots/blob/learn_dev/examples_new_grammar/weight_errorsim/without_cruise_detection/ATR72.plt#L4) and the [server.json file](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/engine/server.json#L4)) 

[[images/id_comparison_v2.png]]

* There is no compilation step for the output handler and for the producer because it is assumed that the corresponding java files are already compiled in a separate directory (i.e. [pilots/util/ChartServer.java](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/ChartServer.java) and [pilots/util/FileInputProducer.java](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/FileInputProducer.java))