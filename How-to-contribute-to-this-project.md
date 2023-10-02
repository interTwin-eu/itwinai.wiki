# DevOps guidelines

This quick guide describes the guidelines to follow when contributing to this repository.
See also: [Collaborative DevOps notes](https://cernbox.cern.ch/index.php/s/aGf9zeJF9faJhVS).

Development is done on the [`dev` branch](https://github.com/interTwin-eu/T6.5-AI-and-ML/tree/dev). On the completion of each [milestone](https://github.com/interTwin-eu/T6.5-AI-and-ML/milestones), once the code is stable, the `dev` branch is merged into the [`main` branch](https://github.com/interTwin-eu/T6.5-AI-and-ML/tree/main).

**New feature or bug fix**:

1. Create new GH issue
2. Create new branch related to that issue, branching out from [`dev`](https://github.com/interTwin-eu/T6.5-AI-and-ML/tree/dev), **NOT** `main`.
3. Commit changes to branch
4. Open a pull request to merge the *changes* into `dev` branch.

**Test-driven development**: write tests before you write the application code.

1. Write the test function.
2. Run the test function - which should fail.
3. Write the feature that is intended for the test.
4. Run the test again. If the test passes, move on to the next test.
Merge `dev` branch into `main` branch once all unit and integration tests pass.

## Collaborative development

During collaborative development, you need be in sync with the others:

- Push your changes so that the other are aware of your changes.
- Pull changes to be up-to-date with the recent changes, **making sure you are not working on an outdated version of the codebase**.

**Goal**: do not diverge from other people's work.

#### How often to merge into the `dev` branch

A change to the `dev` branch is described in the associated GH issue. The granularity of a change is a critical parameter: breaking a problem into too small changes and merging to `dev` too often is an overhead, whereas too many changes at the same time *delay* the update of the dev branch.

Delayed updates to the dev branch are bad: risk of diverging from the work of the others. Remember to merge into dev branch frequently. Thus, the granularity of the problem you are solving should be adequate.

#### Sync with the latest changes in the `dev` branch

When working on a new issue, you will branch out from `dev` and commit some changes in some feature branch, resulting in a situation like this:

![06 Developing a feature in a dedicated branch](https://github.com/interTwin-eu/T6.5-AI-and-ML/assets/48362942/d67ba0c4-4855-4e66-ab51-227a880b57dd)

In parallel, your colleagues are working on their private branches, regularly merging their changes into `dev`, once stable enough. Your code will become outdated with respect to the latest version on `dev`:

![01 A forked commit history](https://github.com/interTwin-eu/T6.5-AI-and-ML/assets/48362942/4e9984d6-fbed-4f7a-8936-4907e910cbfe)

You need to bring the new changes into your branch to make sure your work does not diverge from is on `dev`: time to **rebase** your branch on top of `dev`:

```bash
git checkout your-branch-name
git rebase dev
```

![03 Rebasing the feature branch into main](https://github.com/interTwin-eu/T6.5-AI-and-ML/assets/48362942/4e8d0d59-aff3-4b9f-9555-30b66bf9954f)

The rebase command will replay all the commits on your branch as if they were executed on the current "head" of the dev branch. Rebasing is of critical importance if you are collaboratively developing the **same** feature, thus you need to be always in sync with the updates on the feature.

Reference and picture credits to [Atlassian's Git guide](https://www.atlassian.com/git/tutorials/merging-vs-rebasing).
