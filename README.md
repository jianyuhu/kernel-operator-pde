# Kernel Operator for PDEs

This repository contains the implementation of the kernel operator method for learning PDE solution operators, together with the numerical experiments reported in the paper

*Kernel Learning of PDE Solution Operators*.

The code includes experiments on the Helmholtz equation, heat equation, Darcy flow, and Schrödinger equation, as well as comparisons with Green operator learning methods.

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
