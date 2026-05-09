# README for Datasets

## Overview

These datasets are used in the manuscript titled:

**“Bayesian Fuzzy Optimization Using Fuzzy Gaussian Process”**

The datasets are used to demonstrate the application of the proposed Bayesian Fuzzy Optimization (BFO) framework in climate data analysis and fuzzy optimization experiments.

---

# Dataset 1: `temp_dataset_annual.csv`

## Description

This dataset contains annual temperature observations for India over multiple years. The dataset is used for analyzing uncertain climate trends and demonstrating fuzzy-valued function optimization using the proposed Bayesian fuzzy optimization framework.

## Contents

The dataset typically contains:

* Year or time index
* Annual average temperature values
* Processed temperature information used for fuzzy modeling

## Purpose in the Paper

This dataset is used to:

* Model uncertain climate behavior
* Construct fuzzy-valued objective functions
* Evaluate the predictive capability of Gaussian fuzzy processes
* Demonstrate optimization and uncertainty-aware prediction

## Source

The dataset was prepared for research and experimental purposes based on Indian temperature records.

---

# Dataset 2: `Indian_5.csv`

## Description

This dataset contains fuzzy-valued financial or optimization-related observations used in the experimental section of the paper.

The dataset is used as input for Bayesian fuzzy optimization experiments involving uncertainty represented through fuzzy numbers.

## Contents

The dataset may include:

* Input variables/features
* Fuzzy-valued observations
* Optimization-related quantities
* Experimental evaluation data

## Purpose in the Paper

This dataset is used to:

* Test the Bayesian fuzzy optimization framework
* Evaluate fuzzy Gaussian process behavior
* Analyze optimization performance under uncertainty

## Notes

The values may contain fuzziness or imprecision represented using fuzzy number structures.

---

# Dataset 3: `Indian_5_normal.csv`

## Description

This dataset is the normalized version of `Indian_5.csv`.

Normalization is performed to improve numerical stability and optimization performance during Gaussian fuzzy process modeling and Bayesian fuzzy optimization experiments.

## Purpose in the Paper

This normalized dataset is used to:

* Improve training stability
* Facilitate optimization experiments
* Compare optimization behavior on scaled data
* Support reproducibility of results

## Preprocessing

Normalization/scaling techniques were applied to the original dataset before performing the experiments.

---

# Software and Environment

The experiments in the manuscript were implemented using Python.

Commonly used libraries include:

* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* SciPy

---

# Citation

If you use these datasets or related materials, please cite the associated manuscript:

**Sourav Das, Debdas Ghosh, Debjani Chakraborty, and Pabitra Mitra**

*Bayesian Fuzzy Optimization Using Fuzzy Gaussian Process*

---

# Contact

For questions regarding the datasets or implementation, please contact:

Sourav Das
Indian Institute of Technology Kharagpur
Email: [souravdas.maths@kgpian.iitkgp.ac.in](mailto:souravdas.maths@kgpian.iitkgp.ac.in)
