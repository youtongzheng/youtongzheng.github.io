# WEAVE Lab rules for reproducible research folders

Source: https://youtongzheng.github.io/handbook/#research-habits (Youtong Zheng's group, University of Houston).

These rules apply to every formal piece of work: a paper, a formal presentation, or an important unpublished result. Each one gets a self-contained folder that reproduces the result end to end, from getting the data to the final figures.

## The goal

Someone with no access to you (a future student, a reviewer, or you a year from now) gives the folder to an AI agent and gets the same figures and numbers, without asking anyone a question.

The rules below say what the folder must achieve, not how it must look. Projects differ (observational analysis, model simulations, machine learning), so choose the structure that fits yours.

## What every folder must have

### 1. A README that explains everything

It must cover, in whatever headings suit the project:

- **Purpose:** what the folder reproduces; citation and DOI if published.
- **Data:** where every dataset comes from (see rule 2).
- **Environment:** language, key packages and versions, other tools, hardware if it matters.
- **Workflow:** every step in run order, what it reads and what it writes.
- **Outputs:** which step makes which figure and which number.
- **How to check:** the key figures and numbers to compare, and how big a difference would matter.
- **Known issues:** anything fragile, unusual, or not yet automated.

### 2. Data that can be obtained exactly

Raw data is often too large to include. Then the README, or a download script, must let anyone get exactly the same data:

- Name, version, link, variables, region, time period, resolution, size, and download date.
- Anything that can go wrong: accounts or API keys needed (never the key itself), request forms, slow queues, files that moved, versions the provider replaced.
- Small data you made yourself (masks, station lists, derived tables) goes in the folder.

### 3. A clear path from start to finish

- Someone can tell what runs first, what runs next, and where it ends. One entry script is ideal. When that's not possible (HPC jobs, long model runs), describe how to submit each step and roughly how long it takes.
- Every figure and number in the paper or talk is made by code in the folder. No figures edited by hand, no numbers copied from an interactive session.

### 4. No hidden dependencies

- No personal absolute paths; put paths and settings in one place.
- No undocumented manual steps.
- Random seeds recorded where they matter.
- No passwords, API keys, or tokens.

## An example layout (adapt it to your project)

    project-name/
      README.md
      environment.yml
      scripts/       download, preprocess, analyze, plot, numbered in run order
      data/          small data only
      results/       key numbers written by the scripts
      figures/       final figures written by the scripts

Other projects need different pieces. A model study needs namelists or configuration files, the model version and compile settings, and run scripts. A machine-learning study needs the train/validation/test split, hyperparameters, and where trained weights are stored.

## Instructions for an AI agent preparing a research folder

1. Read the user's code, data, and notes. Ask what the formal result is and which figures and numbers it contains.
2. Identify the type of project and propose a structure that fits it, using the example above only as a starting point. Wait for the user to agree before moving files.
3. Find hidden dependencies: absolute paths, hard-coded settings, manual steps, unrecorded data sources, missing versions. Fix them with the user.
4. Document the data source by source. If you don't know a dataset's version or exact variables, ask; never guess.
5. Write the README and whatever entry script or run instructions the project needs.
6. Before calling it done, check that rules 1–4 are met and that every figure and number is listed under Outputs. If you can, rerun the workflow in a fresh environment and compare against "How to check". Say which steps you could not test.
7. Report what you changed, what is still missing, and what was not tested.
