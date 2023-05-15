This guide provides a detailed explanation on how to use the AI/ML workflow tool, developed in the context of interTwin.

**Target audience**: anyone aiming to simplify MLOps for their digital twin (DT) use case/project.

## 1. Clone this repo

```bash
git clone git@github.com:interTwin-eu/T6.5-AI-and-ML.git
```

A new use case/project can be added under `./use-cases` folder.

## 2. Define a DT workflow

You can define one or more workflows for your DT use case (e.g., ML training, ML inference, other). A workflow is defined through configuration files in the use case subfolder.

To begin with, you can start by looking at an example of the [MNIST toy use case](https://github.com/interTwin-eu/T6.5-AI-and-ML/tree/main/use-cases/mnist).

The workflow can be defined in two different styles: classical style and CWL style.
The classical style is described in the top of the .yml (`training-workflow.yml`) file. It is composed of the `datasets` and `steps` sections.

The datasets section defines the input and output datasets of the workflow. There are two datasets defined in this workflow: `preproc-images-train` and `ml-logs`.
The `preproc-images-train` dataset is the output of the preprocessing step and contains preprocessed image data for training. The `ml-logs` dataset contains logs generated during machine learning training.

The `steps` section defines the two steps of the workflow.
Step 1 is named `Preprocessing` and uses the `mnist-preproc.py` script to preprocess the MNIST dataset. It takes no input, generates an output dataset named `preproc-images-train`, and uses an environment defined in a YAML file named `preproc-env.yml` located in the `./use-cases/mnist` directory.
Step 2 is named `ml-training` and and trains a machine learning model using the preprocessed image data generated in the first step. The training is performed using the train command from the `itwinai` tool. The input dataset is `preproc-images-train`, and the output is `ml-logs`. The step uses an environment defined in a YAML file named `training-env.yml` located in the `./ai` directory. The machine learning model is configured using the `mnist-ai.yml` file located in the `./use-cases/mnist` directory.

In the CWL style, the workflow is defined in the bottom of the .yml (`training-workflow.yml`) file. The `workflowFileCWL` section defines the path to the CWL file that contains the workflow definition.
The `preprocessEnvironment` section defines the environment required to run the `mnist-preproc.py` script. It is a directory named `.venv-preproc`. The `preprocessScript` section defines the path to the script.
Training
The `trainingConfig` section defines the configuration for the machine learning model. It is a file named `mnist-ai.yml` located in the `./use-cases/mnist` directory. The `trainingEnvironment` section defines the environment required to run the machine learning training. It is a directory named `.venv-training` located in the `./ai` directory. The `trainingCommand` section defines the command to run the training.




TODO:

- introduce and describe each workflow configuration file
- document the format of each config file

## 3. Develop each step

Implement use case-specific steps. Note that AI/ML workflows will be addressed in the next step, and they can be implemented a bit more easily.

Each step of a workflow is characterized by its python virtual environment (PVE) and a command to be executed in that environment. A command can be implemented by providing, for instance, a python script to be executed in some PVE.

To execute a step, the workflow engine will run something like:

```bash
conda run -p PATH_TO_STEP_ENV CMD --input INPUT --output OUTPUT [--param1 PARAM_1_VAL ... --paramN PARAM_N_VAL]
```

Where:

- `PATH_TO_STEP_ENV` is the path to the PVE (conda) for this step.
- `CMD` is the command to execute in that PVE.
- `INPUT` is the path to the input dataset for this step.
- `OUTPUT` is the path to where to write the output of this step.
- The developer can use additional parameters to enrich the input of the workflow step

*Example*: in the MNIST toy use case, the preprocessing step is implemented by a python script, which downloads and splits the MNIST dataset in a specific location. Using a command similar to:

```bash
conda run -p ./use-cases/mnist/.venv-preproc \
    python ./use-cases/mnist/mnist-preproc.py \
    --input null \
    --output ./data/mnist/preproc-images-inference
```

## 4. Define AI/ML workflow

AI/ML workflows are implemented by the `itwinai` module. The DT developer who wants to include a new use case has to provide
only a reduced amount of code to describe its neural network, plus some configuration files.

TODO: explain how to provide a neural network arch (e.g., PL)

The developer must define two configuration files to access `itwinai` functionalities:

- One for high-level definition of ML workflow.
- Another specific for ML training, or inference.

TODO: document AI configuration files

## 5. Run the workflow

Once a workflow has been configured, it can be run by executing `run-workflow.py` in the root of this repo:

```bash
conda run -p ./.venv python run-workflow.py -f WORKFLOW_DEFINITION_FILE
```

This script performs two main actions:

1. Deploy ste steps of a workflow as python environments, managed with Conda.
2. Run a workflow step-by-step, following the directives given in the config file.

A workflow can be executed following CWL definition, adding the `--cwl` flag to the command above.

See some examples of workflow executions in [`examples.sh`](https://github.com/interTwin-eu/T6.5-AI-and-ML/blob/main/examples.sh) , for instance:

```bash
# Run workflow for MNIST toy use case
conda run -p ./.venv python run-workflow.py -f ./use-cases/mnist/training-workflow.yml
```
