The contributors to this repository agreed to implement a [Scrum methodology](https://www.atlassian.com/agile/scrum) (Agile) to manage collaborative DevOps, fostering synchronization, communication and knowledge transfer (e.g., DevOps best practices).

A set of reasons advocating for efficient collaborative DevOps can be found [here](https://cernbox.cern.ch/index.php/s/aGf9zeJF9faJhVS).

A summary on how to contribute to this project can be found [here](https://github.com/interTwin-eu/T6.5-AI-and-ML/wiki/How-to-contribute-to-this-project).

Tasks overview (e.g., active tasks and task owners) can be found [at this Kanban board](https://github.com/orgs/interTwin-eu/projects/3), and below.

# Current sprint 🏃‍♀️🏃‍♂️

**Deadline**: 18th October 2023

**Parent milestone**: 1st November 2023. [See details](https://github.com/interTwin-eu/T6.5-AI-and-ML/milestone/9).

## Tasks 🚩

[@matbun](https://github.com/matbun)
- [ ] PyTorch distributed trainer for MNIST
- [ ] PyTorch lightning distributed trainer for MNIST
- [ ] Unit/Integration tests for above
- [ ] Onboard other developers

[@MrGweep](https://github.com/MrGweep)
- [ ] Dockerfile for PyTorch and TF base environments (no use case custom dependency requirements)
- [ ] Docker images for MNIST (torch-based)
- [ ] Vertical integration of torch distributed (MNIST) into SLURM (startscript) and K8s (Pod file) with containerized envs
- [ ] (optional, TBD) automated `docker build` with GH actions
- [ ] (optional, TBD) automated integration tests for containerized envs

[@r-sarma](https://github.com/r-sarma)
- [ ] Mock-up for training a MNIST classifier with Kubeflow pipelines, using Kubeflow's Python APIs.
- [ ] Mock-up for Kubeflow pipelines to demonstrate the execution of our [custom pipeline definition](https://github.com/interTwin-eu/T6.5-AI-and-ML/blob/dev/use-cases/mnist/torch/pipeline.yaml)  with Kubeflow, with MNIST use case

[@MarioRuettgers](https://github.com/MarioRuettgers)
- [ ] Mock-up for Horovod distributed training of MNIST classifier
- [ ] Mock-up for DeepSpeed distributed training of MNIST classifier
- [ ] Unit/Integration tests for the above (supported by [@matbun](https://github.com/matbun))
- [ ] Integration into the core API of the above

[@KalliopiTsolaki](https://github.com/KalliopiTsolaki)
- [ ] Start integration of CERN use case (torch-lightning) into `dev` branch
