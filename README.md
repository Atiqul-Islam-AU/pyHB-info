# pyHB

pyHB is a Python package for estimating rheological model parameters from shear rate and shear stress data. The package implements the methodologies of Kelessidis et al. (2006) and Mullineux (2008) for Herschel-Bulkley and Power-Law model parameter estimation within a unified computational framework. It also supports the evaluation and visualisation of parameter estimation results.

## Features

- Yield stress estimation using the Kelessidis method
- Flow behaviour index estimation using the Mullineux method
- Parameter estimation using linear regression in log-log space
- Parameter estimation using nonlinear least-squares regression
- Performance evaluation using:
  - Coefficient of Determination (R²)
  - Sum of Squared Errors (Q2)
  - Best Index Value (BIV)

## Installation

### Local Installation

Install pyHB from the project root directory:

pip install -e .

Installation from GitHub

Available to authorised users with access to the repository:

pip install git+https://github.com/Atiqul-Islam-AU/pyHB.git

### Future PyPI Installation

If pyHB is available on PyPI, install it using:

pip install pyhb

## Quick Start

from pyhb import *

results = initial_yield_stress(data_shear_rate, data_shear_stress)

tau_y0 = results["Initial value of yield stress"]

tau_min = results["Minimum value of shear stress"]

print(tau_y0)

print(tau_min)

## Modules

### kelessidis

Functions implementing the methodology of Kelessidis et al. (2006) for:

- Fluid behaviour index estimation
- Yield stress estimation using Golden Section Search algorithm
- Herschel-Bulkley parameter estimation
- Power-law parameter estimation
- Model performance evaluation

### mullineux

Functions implementing the methodology of Mullineux (2008) for:

- Fluid behaviour index estimation
- Herschel-Bulkley parameter estimation
- Model performance evaluation

### common

Shared utility functions used throughout the package.

## Documentation

All public functions include NumPy-style docstrings describing:

- function purpose
- Input parameters
- Return values
- Mathematical formulation
- Usage notes

Documentation can be accessed directly from within Python:

help(function_name)

For example:

help(r2_score)

## Scientific Background

The package provides a unified Python implementation of established Herschel-Bulkley parameter estimation methodologies for rheological analysis of non-Newtonian fluids.

## Citation

If you use pyHB in research, teaching, consultancy, or other scholarly work, please cite both the pyHB software package and the associated publication describing its methodology and implementation.

### Software

Islam, M. A. (2026). pyHB: A Python software package for estimating Herschel-Bulkley model parameters for modelling non-Newtonian fluids. Hydrology and Water Resources Symposium 2026, Adelaide, Australia.

### Methodological References

Please also cite the original methodological sources implemented in pyHB:

- Kelessidis, V. C., Maglione, R., Tsamantaki, C., and Aspirtakis, Y. (2006). Optimal determination of rheological parameters for Herschel-Bulkley drilling fluids and impact on pressure drop, velocity profiles and penetration rates during drilling. Journal of Petroleum Science and Engineering, 53(3-4), 203-224.
- Mullineux, G. (2008). Non-linear least squares fitting of coefficients in the Herschel-Bulkley model. Applied Mathematical Modelling, 32(12), 2538-2551.

Users are encouraged to cite the associated pyHB publication in addition to the original methodological references.

## Author

**Md Atiqul Islam**  
SMEC Services Pty Ltd  
Brisbane, Australia

ORCID: https://orcid.org/0000-0001-9976-2934

## License

All Rights Reserved.

Copyright (c) 2026 Md Atiqul Islam.
