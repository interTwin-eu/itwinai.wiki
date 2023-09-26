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

When working on a new issue, you will branch out from `main` and commit some changes in some feature branch, resulting in a situation like this:

![06 Developing a feature in a dedicated branch](https://github.com/interTwin-eu/T6.5-AI-and-ML/assets/48362942/a7fbba5d-f192-4e11-bb20-02edebda50c9)

In parallel, your colleagues are working on their private branches, regularly merging their changes into `main`, once stable enough. Your code will become outdated with respect to the latest version on `main`:

![01 A forked commit history](https://github.com/interTwin-eu/T6.5-AI-and-ML/assets/48362942/ee5f4be6-a3f9-44e2-bcf2-53fe41b5d9f8)

You need to bring the new changes into your branch to make sure your work does not diverge from is on `main`: time to **rebase** your branch on top of `main`:

```bash
git checkout your-branch-name
git rebase main
```

![03 Rebasing the feature branch into main](https://github.com/interTwin-eu/T6.5-AI-and-ML/assets/48362942/3a8e6f7a-b033-437b-9d52-639384ef3624)

The rebase command will replay all the commits on your branch as if they were executed on the current "head" of the main branch. Rebasing is of critical importance if you are collaboratively developing the **same** feature, thus you need to be always in sync with the updates on the feature.

Reference and picture credits to [Atlassian's Git guide](https://www.atlassian.com/git/tutorials/merging-vs-rebasing).