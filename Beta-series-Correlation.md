# Betaseries correlations with NiBetaseries

## What is Betaseries correlations?

Beta series tracks the event-to-event hemodynamic fluctuations modeled in task functional magnetic resonance imaging (task fMRI). Beta series fills an important analytical gap between measuring hemodynamic fluctuations in resting-state fMRI and measuring regional activations via cognitive subtraction in task fMRI.

[Check more about Betaseries here](https://nibetaseries.readthedocs.io/en/stable/betaseries.html)

## What is NiBetaSeries?

NiBetaSeries is BIDS-compatible application that calculates betaseries correlations. In brief, a beta coefficient (i.e., parameter estimate) is calculated for each trial (or event) resulting in a series of betas (“betaseries”) that can be correlated across regions of interest.

[Check more about NiBetaseries here](https://nibetaseries.readthedocs.io/en/stable/index.html)

## How to run it

1. To run NiBetaseries enter in a terminal:

``nibetaseries-v0.6.0.sif nibs bids_dir derivatives_pipeline output_dir {participant,group}``

[Check here for the descriptions of all arguments](https://nibetaseries.readthedocs.io/en/stable/usage.html)

## How to extract single trials beta values (to use in prediction models)