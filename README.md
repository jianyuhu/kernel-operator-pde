# Kernel Operator for PDEs

This repository contains the implementation and numerical experiments for the paper:

**Kernel Learning of PDE Solution Operators**

## Structure

- `Comparison_Helmholtz/`: comparison between the kernel operator method and Green operator learning for the Helmholtz equation.
- `Heat equation/`: numerical experiments for the heat equation.
- `Darcy flow/`: numerical experiments for the Darcy flow problem.
- `Schrodinger Equation/`: numerical experiments for the Schrödinger equation.

## Requirements

The main dependencies are:

```bash
numpy
scipy
matplotlib
torch
