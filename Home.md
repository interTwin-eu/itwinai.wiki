Welcome to the T6.5-AI-and-ML wiki!

More info about the roadmap towards a prototype for T6.5 AI workflows for
digital twins here: [Prototype for T6.5](Prototype-for-T6.5.md).

## Platform for machine learning workflows in digital twins

The goal of this platform is to provide ML researchers with an easy-to-use endpoint
to manage general-purpose machine learning (ML) workflows, with limited engineering overhead,
and providing state-of-the-art MLOps practices.

We call this platform `itwinai`.

The user is going to provide as input an set of configuration files, to fully describe ML workflows, in the context of digital twin (DT) applications. itwinai platform produces as output a visualization of ML metrics produced by executing the input ML configuration. As a result of ML training, the best model (on validation set) is saved to the Models Registry for future inference jobs.

![image](img/user-platform%20interaction%20full.png)

### Simulating a whole workflow

@MrGweep please integrate with CWL.

A DT workflow is more than ML. Generally speaking, MLOps can be considered just as a step of a larger DT workflow

![image](https://user-images.githubusercontent.com/48362942/237035125-2717e48e-c6f2-49af-aa7d-315397444ee3.png)
