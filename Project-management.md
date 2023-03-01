Needs of the moment:
- Prototype for T6.5
- Assess OpenEO and Delft-FEWS: general assessment, 6.5 interface, physics assessment.
- Deliverable D6.1: requirements and modules definition for WP6 (functional requirements). Requirements analysis from stakeholder requirements (WP4), producing lower-level requirements for ourselves and a first conceptual design. Deadline: end of March.

#### TODO

- Agree with FZJ on development tasks to be carried out by them.

## Needs

### Prototype

See milestone [here](https://github.com/interTwin-eu/T6.5-AI-and-ML/milestone/2)

- **What?** A simple prototype for 6.5. This means that this is **not** a full DT workflow, for this first iteration.
- **How good?** Simplified distributed ML, HPO for training and validation workflows. Research, at least, on how to deploy and validate a "living" ML model. 
	- Interface with 6.1 is **simulated**.
	- This does not have to be optimized: it is out first prototype for T6.5
- **Why?** Learn by doing, learn bottom-up (Agile mindset).
- **Deadline**: mid April

#### Steps

1. Develop and update a conceptual design for T6.5:  [Resp: Matteo]
2. Analyse tools: Horovod, Ray Tune, etc. And their connections. [Resp: Alex or Matteo, Rakesh (FZJ)]
3. Setup development environment: CERN v. FZJ [Resp: Alex]
4. Develop prototype skeleton [Resp: Matteo, Alex]
5. Scale prototype to HPC (PoC-like), on FZJ infrastructure [Resp: Rakesh (FZJ)]


### Assess OpenEO as workflow composition

See milestone [here](https://github.com/interTwin-eu/T6.5-AI-and-ML/milestone/3)

- **What?** Assessment of OpenEO before and after 28th Feb, to provide requirements to connect 6.1 and 6.5. Also provide a feedback from physics use case, on the compatibility of OpenEO with their computation/data formats. This is of key importance.
- **How good?** Reach a solid agreement
	- Engage with OpenEO developers
	- Analyse and compare with Delft-FEWS
	- Primary importance to act **soon** and **good**, to prevent incompatibilities in the future.
- **Why?** Avoid incompatibilities in the future. It has been "requested" in interTwin tech board meeting and it will be object of discussion of future WP meetings. **Provide a solid assessment, rather than high-level opinions**.
- **Deadline**: end of March

#### Steps

1. Research OpenEO doc [Resp: Kalliopi (T4.2) and Matteo (T6.5)]
2. Webinars [Resp: Kalliopi (T4.2) and Matteo (T6.5)]
3. Follow-up with developers [Resp: Kalliopi (T4.2) and Matteo (T6.5)]
4. Develop a prototype. For T6.5 simulate interaction, for 4.2/7.7 write workflow using OpenEO. [Resp: Kalliopi (T4.2) and Matteo (T6.5)]


### D6.1

See milestone [here](https://github.com/interTwin-eu/T6.5-AI-and-ML/milestone/4)

- **What?** Prepare deliverable concerning requirements and modules definition for WP6 (functional requirements). Requirements analysis from stakeholder requirements (WP4), producing lower-level requirements for ourselves and a first conceptual design. 
- **How well?** Collect good-quality high-level results from use cases, which are going to be analysed in the deliverable.
- **Why?** Deliverable. Furthermore, formal requirements analysis is of primary importance to prevent risk. Communicating with use cases is expensive: need to be reduced.
- **Deadline**: end of March.

#### Steps

1. Formalize a requirements template for T6.5 [Resp: Alex (and Matteo?)]
2. Contact use cases (independently) and elaborate the collected requirements in some structured way [Resp: Alex]
3. Analyse high-level requirements from use cases, include OpenEO feedback, and produce system/component-level requirements for T6.1 [Resp: Matteo and Alex]
4. Update T6.5 conceptual design diagrams [Resp: Matteo]
5. Compose deliverable. Merge high-level use case requirements, requirements for T6.1 and other WP6 tasks, diagrams in D6.1 deliverable [Resp: Matteo, Alex, Rakesh (FZJ)]
