# Creativity Framework

Java framework for evaluating how creative an artifact is, combining **novelty** and **value**.

## How it works

- **Novelty** is measured with Bayesian surprise (`novelty`).
- **Value** is measured with a synergy graph between the features of the artifact (`value`).
- Two [JADE](https://jade.tilab.com) agents do the work: one handles the dataset, the other judges the artifacts.

## Structure

| Package | Contents |
|---|---|
| `main` | `Core`, which starts the agents, and the artifact context |
| `data` | Dataset, instances, synergy graph and dataset agent |
| `judge` | Judge agent |
| `model` | Artifact, items, features and values |
| `parser` | Dataset and artifact parsers |

## Example

`src/test` has a complete example with clothing combinations. Run `apparel.main.ApparelMain`.

To use another domain, extend the context, parsers, judge and metrics as the example does. Dependencies are managed with Maven.
