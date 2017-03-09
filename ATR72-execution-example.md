### Add definition for linear regression model:

Make sure the definition file is added to *pilots/util/learningmodel/engine/definitions*: [regression_config.json](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/engine/definitions/regression_config.json)

Make sure the data file is added to *pilots/util/learningmodel/engine/data*: [training.csv](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/engine/data/training.csv)

In __Terminal 1__, run the engineIO with the new learning model definition (while in *pilots/util/learningmodel/engine*):
```bash
python engineIO.py definitions/regression_config.json
```

### Run the learning model server:

In In __Terminal 1__, run __[server.sh](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/engine/server.sh)__ in *pilots/util/learningmodel/engine*

### Run the PLT program with Producer and Output Handler

In __Terminal 2__, execute __[Handler](https://github.com/RPI-WCL/pilots/blob/learn_dev/examples_new_grammar/weight_errorsim/Handler)__ in *examples_new_grammar/weight_errorsim*.

In __Terminal 3__, compile __[ATR72.plt](https://github.com/RPI-WCL/pilots/blob/learn_dev/examples_new_grammar/weight_errorsim/without_cruise_detection/ATR72.plt)__ in *examples_new_grammar/weight_errorsim/without_cruise_detection* using the command:
```bash
plcsim ATR72.plt
```

In __Terminal 3__, compile the generated __ATR72.java__:
```bash
javac ATR72.java
```

In __Terminal 3__, execute the new ATR72 class file with the appropriate arguments. To simplify this process, execute the script __[atr72](https://github.com/RPI-WCL/pilots/blob/learn_dev/examples_new_grammar/weight_errorsim/without_cruise_detection/atr72)__ in *examples_new_grammar/weight_errorsim/without_cruise_detection*.




