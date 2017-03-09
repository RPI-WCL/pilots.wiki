### Add definition for linear regression model:

Make sure the definition file is added to *pilots/util/learningmodel/engine/definitions*: [regression_config.json](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/engine/definitions/regression_config.json)

Make sure the data file is added to *pilots/util/learningmodel/engine/data*: [training.csv](https://github.com/RPI-WCL/pilots/blob/learn_dev/pilots/util/learningmodel/engine/data/training.csv)

Run the engineIO with the new learning model definition (while in *pilots/util/learningmodel/engine/
*):
```bash
python engineIO.py definitions/regression_config.json
```
