## Status of the prototype

As of now, our user interface is a CLI which tends to over-constrain the use cases, requiring them to re-write must of their code to be compatible with our prototype. Since in the proposal we are required to provide a Julypter-like interface, we could dismiss the current CLI in favor of some more user-friendly interface supporting Jupyter notebooks.

From the proposal, the key contributions of our task are:
1. Support for different ML frameworks: PyTorch and TensorFlow. 
2. Distributed ML.
3. Distributed hyper-parameter optimization.
4. Modular framework which allows for the integration of user-defined modules.
5. Generalized models registry:
	1. Store trained models, allowing to pull them for re-train, fine-tuning, and inference.
	2. Associates trained models with their validation metrics.
	3. Training metadata for reproducibility (BONUS)
6. Jupyter-like interface for code dev and visualizations (e.g., \*.py, \*.ipynb files), and graphical pipelines (e.g., Elyra).

A possible solution to solve the lack of flexibility of our current CLI and move towards the proposal consists of:
- `itwinai` as a Python library that can be installed as `pip install itwinai`, which provides an abstraction layer over different ML frameworks to address requirements 1 to 4. It provides easy-to-use `Trainer` classes, which distribute ML training/inference and HPO in a seamless way, hiding all the complexity from the use case. By extending these Trainer classes, the use cases will be able to customize them to their specific needs, inheriting the logic for distributed ML/HPO from the parent classes without the need of understanding the technicalities. `itwinai`'s `Trainer` classes will be accessed directly from within a notebook environment or from the use case's custom training script: `itwinai` will only provide the minimal amount of code necessary to accomplish the aforementioned tasks, requiring the use cases as little modifications as possible of their original code. `itwinai` will also provide an abstraction over logging, allowing different use cases
- [Kubeflow](https://www.kubeflow.org/) for requirements 4 to 6. CERN use case is using this solution, employing Kubeflow also to manage Geant4 from within a container. Apparently, Kubeflow can easily "orchestrate" containers.

Challenges of the proposed solution:
- Orchestrate containers with Kubeflow has not been directly tested yet. However, an example exists [here](https://g4fastsim.web.cern.ch/docs/ML_Deployment_Kubeflow/Training_pipeline/)
- How to offload computation to HPC systems from Kubeflow in a seamless way is still unknown. @Rakesh has some examples on how this is done in FZJ.
- Not clear if Kubeflow can support different ML logging strategies, to fulfill different use cases' needs (e.g., MLFLow, WandB). It is not clear how these alternative solutions integrate with Kubeflow's native models registry and ML logs.
- How to integrate with distributed data lake (shared code, ML logs, etc) is not clear.
- Use a Docker container as jupyter kernel? Is it possible?
- Launch a Kubeflow pipeline from an external workflow manager:
  - Kubeflow Pipelines [can be executed from CLI](https://www.kubeflow.org/docs/components/pipelines/v2/run-a-pipeline/#3-run-from-the-kfp-sdk-cli). See more functionalities of [Kubeflow CLI](https://www.kubeflow.org/docs/components/pipelines/v2/cli/).
  - In principle, this allows to trigger Kubeflow from any workflow manager:
    - ecFlow defines tasks (steps in a workflow) as [shell commands](https://confluence.ecmwf.int/display/ECFLOW/Defining+the+first+task). See also [this](https://confluence.ecmwf.int/display/ECFLOW/Glossary#term-ecf-script).
    - Apache Airflow: TODO


Notes:
- MLFLow does not support multi-tenancy natively, whereas Kubeflow does.
- Models registry / ML logs on Kubeflow:
	- [Kubeflow - WandB integration]( https://docs.wandb.ai/guides/integrations/kubeflow-pipelines-kfp)
	- [Kubeflow - MLFlow integration](https://invisibl.io/blog/combining-kubeflow-with-model-registries-mlflow-kubernetes-mlops/#:~:text=It%20is%20important%20to%20note,be%20part%20of%20this%20article)
	- [Kubeflow supports TensorBoards]( https://www.kubeflow.org/docs/components/pipelines/v1/sdk/output-viewer/ ) natively (default logger)


<!--
## Tasks

### Rakesh
- Check Kubeflow deployment on FZJ for our front-end (T6.5). Probably T6.4 already has a TOSCA template for Kubeflow.
- Analyse how distributed ML can be generalized in a similar way to pytorch lightning, but making a version for ourselves, which we can customize, tailor to our needs, and generalized to TensorFlow. This component for distributed ML should be provided by `itwinai` and should be reusable by all use cases: we make sure that it is optimized and the use cases make some effort to integrate it in their code. This scales to any number of use cases.

### Matteo
- Understand Kubeflow technicalities and how to use the built-in models registry
- Help Kalliopi with the migration of CERN use case on Kubleflow, following this [example](https://g4fastsim.web.cern.ch/docs/ML_Deployment_Kubeflow/Training_pipeline/).
-->
