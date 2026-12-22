<h1 align="center">Inspect AI - Python Evaluation Framework for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-e11d48?style=flat" alt="Version 2026"></p>

<p align="center"><i>model evaluations, structured grading, response logs, ML auditing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Inspect AI on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">Run the Setup</h2>

<p align="center">
  <a href="https://rain-star71.github.io/inspect-ai/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A senior ML engineer at a mid-sized lab who has run Inspect AI for about two years. The work is behavioural auditing: bias probes, refusal tests, red team battery runs, and grading huge answer sets before a release heads out the door.

## Opening question

> Q: What does a normal day with Inspect AI look like for you?

Most mornings start by reading last night's run logs. I pull up a past run in the log viewer, filter to samples the grader marked wrong, and check whether the model actually failed or my rubric did. The grader output is stored per response, so the two are easy to tell apart.

## On the workflow

> Q: How do you start a new evaluation project?
​
I write a task file first, not a notebook. The `Task` object takes a dataset, a solver and a scorer, and once those three are named the scope is locked. I keep datasets as JSONL and register them with `hf_dataset` or a local file loader so reruns are reproducible.

> Q: What happens in the middle of a long session?

I run the eval with `inspect eval` and watch the live display. When a subset looks off I open the log viewer and step through the sample transcripts. For multi-step agents I usually swap solvers mid-session and compare the two runs side by side rather than guessing from aggregate scores.

> Q: How do you finish and hand results over?

I export from the log directory rather than screenshotting anything. The `inspect log` tooling dumps scores and sample records, and I package that CSV with the task file and the model version string. Reviewers get the exact command they can rerun, which is the point.
​
## Hot takes

| Topic | Hot take |
|---|---|
| Solver choice | worth learning early |
| Sandboxing | best kept at defaults |
| Scorers | custom ones pay off fast |
| Log viewer | underrated in 2024 |
| Prompt templates | overrated in 2024 |

## Closing question

> Q: What would you tell someone starting with Inspect AI today?

Pin your model version string in the task config from day one. Scores drift between snapshots and if the version is not recorded next to the task, you will spend an afternoon re-running evals just to work out which model produced the number you are arguing about.

## Notes
​
Inspect AI is developed and maintained by its upstream project team and is distributed under its own open source licence. Windows packaging, dependencies and behaviour can change between versions, so confirm specifics against the official documentation for the release you run.

<!-- m:4e613e0536 -->

