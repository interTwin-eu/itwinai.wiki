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

TODO:

- introduce and describe each workflow configuration file
- document the format of each config file

## 3. Develop each step

Implement use case-specific steps. Note that AI/ML workflows will be addressed in the next step, and they can be implemented a bit more easily.

TODO: provide example

## 4. Define AI/ML workflow

There are two configuration files to write:

- One for high-level definition of ML workflow
- Another specific for ML training, or inference.

TODO: document AI configuration files

## 5. Run the workflow

Once a workflow has been configured, it can be run by executing `run-workflow.py` in the root of this repo:

```bash
conda run -p ./.venv python run-workflow.py -f ./use-cases/mnist/training-workflow.yml
```

This script performs two main actions:

1. Deploy ste steps of a workflow as python environments, managed with Conda.
2. Run a workflow step-by-step, following the directives given in the config file.

A workflow can be executed following CWL definition, adding the `--cwl` flag to the command above.
