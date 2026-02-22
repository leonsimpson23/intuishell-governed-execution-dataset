IntuiShell — Governed Execution Dataset

This repository contains independent, repeatable execution records demonstrating a specific behavioral property:

An action either executes with validated authority — or it does not execute at all.

The included artifacts are observational, not operational.

No implementation, runtime, or architecture is provided here.

What this repository is

A public evaluation dataset.

Each case contains:

a request

a decision record

an execution outcome

a signed verification artifact

The purpose is to allow third-party inspection of behavior across multiple runs without requiring trust in the operator.

What this repository is NOT

Not a demo application

Not a framework

Not a simulation

Not an AI agent

Not source code

The system that produced these records is intentionally absent.

This dataset exists only so the behavioral property can be independently examined.

Why this matters

Today we can verify that an action happened.

We generally cannot prove that an unapproved action was impossible.

These records are published to allow that question to be evaluated.

Interpreting the data

You are not meant to understand how the system works.

You are meant to determine whether the following statement appears to hold across cases:

Execution only occurs after authority validation.

If you conclude the dataset does not demonstrate this — the dataset has failed.

If you conclude it does — a deeper technical discussion is required.

Disclosure

The producing system is not publicly documented.

This repository is a behavioral verification surface only.

Technical details are intentionally withheld.

For technical evaluation or reproduction discussion: private contact required.
