# Overview

This page will detail instructions on how to execute a given PILOTS example and how to interact with the learning model.

# Training a Learning Model

In order to train a new model for the machine learning component in this project, follow the specifications for the JSON definition file that are detailed in the [README in the learningmodel directory.](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/README.mdhttps://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/README.md)

Once this is done, execute the *engineIO* from the __pilots/util/learningmodel/engine/__ directory with the new JSON definition file as the command line argument:

```bash
python engineIO.py <training definition file>
```

# Running Learning Model Server

A socket connection must be made with the learning model server client in order to have runtime interaction between the PILOTS runtime and the machine learning component. Therefore, before running the PILOTS program, run the learning model server by executing the *server.sh* script in __pilots/util/learningmodel/__:

```bash
./server.sh
```