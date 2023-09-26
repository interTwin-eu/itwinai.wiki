# DevOps guidelines

This quick guide describes the guidelines to follow when contributing to this repository.

**New feature or bug fix**:
1. Create new GH issue
2. Create new branch related to that issue
3. Commit changes to branch
4. Open a pull request to merge the *changes* into `main` branch.

**Test-driven development**: write tests before you write the application code.
1. Write the test function.
2. Run the test function - which should fail.
3. Write the feature that is intended for the test.
4. Run the test again. If the test passes, move on to the next test.
## Collaborative development

During collaborative development, you need be in sync with the others:
- Push your changes so that the other are aware of your changes.
- Pull changes to be up-to-date with the recent changes, **making sure you are not working on an outdated version of the codebase**.   

**Goal**: do not diverge from other people's work.
#### How often to merge into the `main` branch
A change to the `main` branch is described in the associated GH issue. The granularity of a change is a critical parameter: breaking a problem into too small changes and merging to `main` too often is an overhead, whereas too many changes at the same time *delay* the update of the main branch. 

Delayed updates to the main branch are bad: risk of diverging from the work of the others. Remember to merge into main branch frequently. Thus, the granularity of the problem you are solving should be adequate.
#### Sync with the latest changes in the `main` branch

When working on a new issue, you will branch out from `main`, resulting in a situation like this:

![06 Developing a feature in a dedicated branch](https://github.com/interTwin-eu/T6.5-AI-and-ML/assets/48362942/ebf07086-f1ec-46d0-a1c5-b0b1ae026953)
