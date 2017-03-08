# Overview

This page details instructions on how to execute a given PILOTS example and how to interact with the learning model.

Running a PILOTS program entails updating the machine learning server and generating new estimator files with new learning model definitions (with corresponding data) and using a PILOTS script to interact with the server to predict using these predefined models.

[[images/interaction_diagram.png]]
*Overview of Interaction with Machine Learning Component*

# Training a Learning Model

In order to train a new model for the machine learning component in this project, follow the specifications for the JSON definition file that are detailed in the [README in the learningmodel directory.](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/README.md)

Once this is done, execute the __engineIO__ from the *pilots/util/learningmodel/engine/* directory with the new JSON definition file as the command line argument:

```bash
python engineIO.py <training definition file>
```

After running the __engineIO__, the __server.json__ should be updated with the new model and a new __\<learning_model\>.estimator__ should be created which corresponds to the given JSON definition file.

# Running Learning Model Server

A socket connection must be made with the learning model server client in order to have runtime interaction between the PILOTS runtime and the machine learning component. Therefore, before running the PILOTS program, run the learning model server by executing the __server.sh__ script in *pilots/util/learningmodel/*:

```bash
./server.sh
```

# Running the PILOTS program

*(For the purposes of this overview,the __ATR72.plt__ file from the __[examples_new_grammar/weight_errorsim/without_cruise_detection/](https://github.com/RPI-WCL/pilots/blob/learn_dev/examples_new_grammar/weight_errorsim/without_cruise_detection/ATR72.plt)__ directory will be used as an example.)*

1. Once the previous steps are completed and a valid __.plt__ file has been selected, first run the desired output handler script for the corresponding PILOTS program in a new terminal.
   * *In the case of this example, run the __Handler__ executable in examples_new_grammar/weight_errorsim/*
2. Next, in a separate terminal, follow the instructions in the [Compiling and running a program](https://wcl.cs.rpi.edu/pilots/tutorial/running.html) section of the *PILOTS: Running Tutorial* page. 
   * *In the case of this example, apply these instructions to the __ATR72.plt__ file in* examples_new_grammar/weight_errorsim/without_cruise_detection/ directory.
3. Finally, in a separate terminal, run the necessary __producer__ script that will provide the input data. 
   * *In the case of this example, run either __producer_error__ or __producer_real__.*

To summarize, the following commands would be executed for the ATR72 example:

*in pilots/examples_new_grammar/weight_errorsim:*
```bash
./Handler
```

*in pilots/examples_new_grammar/weight_errorsim/without_cruise_detection:*
```bash
plc ATR72.plt
```

*in pilots/examples_new_grammar/weight_errorsim/without_cruise_detection:*
```bash
javac ATR72.java
```
*in pilots/examples_new_grammar/weight_errorsim/without_cruise_detection (this is also the same as running the [script](https://github.com/RPI-WCL/pilots/blob/learn_dev/examples_new_grammar/weight_errorsim/without_cruise_detection/atr72)):*
```bash
java -DcurrLocTime=pilots.runtime.SimTimeService -DtimeSpan="2016-07-22 004837-0400~2016-07-22 010710-0400" ATR72 -input=8888 -outputs=127.0.0.1:9999,127.0.0.1:9998 -omega=1 -tauh=0.99
```

*in pilots/examples_new_grammar/weight_errorsim:*
```bash
./producer_error
```

# Additional Notes
* The learning model used in the __predict__ function in a __plt__ file must refer to the specific corresponding id in [pilots/util/learningmodel/engine/server.json](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/engine/server.json)

(In the ATR72 example, the id __linear__ was used in both the [ATR72.plt file](https://github.com/RPI-WCL/pilots/blob/learn_dev/examples_new_grammar/weight_errorsim/without_cruise_detection/ATR72.plt#L4) and the [server.json file](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/engine/server.json#L4)) 

[[images/id_comparison.png]]

* There is no compilation step for the output handler and for the producer because it is assumed that the corresponding java files are already compiled in a separate directory (i.e. [pilots/util/ChartServer.java](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/ChartServer.java) and [pilots/util/FileInputProducer.java](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/FileInputProducer.java))