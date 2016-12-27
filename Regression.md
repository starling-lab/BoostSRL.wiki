## Regression

by: Navdeep Kaur

Previous Page - [Wiki](Home) - Next Page

---

### Table of Contents:

1. [Overview](#overview)
2. [Preparing Data for Regression](#preparing-data-for-regression)
3. [Usage Commands](#usage-commands)

---

### Overview

*This tutorial is based on the [Boston Housing Dataset](Boston-Housing-Dataset). The results will not be perfect because the data is non-relational, but this shows that BoostSRL can handle regression with this type of data.*

Regression is a technique in statistics and machine learning that attempts to find the relation between a dependent variable and an independent variable. Imagine graphing features as points on a coordinate plane, then fitting a line to show how the variables influence one another.

The type of regression implemented here is "**LSBoost Tree Boosting**," which learns a series of boosted regression trees and aims to minimize a loss function on the previous tree's error each time.

Loss function: `L(y,F(x)) = (y - F(x))^2`

[Table of Contents](#table-of-contents) - [Wiki](Home)

---

### Preparing Data for Regression

1. Facts

  BoostSRL regression cannot currently handle continuous features (this will be implemented in a future version). In order to input facts into BoostSRL, we need to discretize the continuous features using [Weka](http://www.cs.waikato.ac.nz/ml/weka/). For example: we discretize the Boston dataset using equal frequency 10-bins on these features: *Crim, Indus, Nox, Rm, Age, Dis, Ptratio, B, and Lstat.*

  ```text
zn(id257,90).
nox(id314,1).
nox(id280,2).
indus(id124,8).
tax(id202,348).
tax(id267,264).
tax(id6,222).
nox(id357,9).
age(id25,7).
rm(id131,2).
nox(id217,1).
indus(id206,6).
ptratio(id295,1).
rm(id143,9).
nox(id294,5).
...(etc.)
  ```

2. Positive Examples

  The target predicate *medv(exampleid,targetvalue)* should be wrapped inside the predicate *regressionExample()*.

  For example: the target predicate for the Boston Dataset is *medv(exampleid,targetvalue)*, so the target example will be *regressionExample(medb(exampleid,targetvalue)).*

  ```text
regressionExample(medv(id60),19.6).
regressionExample(medv(id70),20.9).
regressionExample(medv(id63),22.2).
regressionExample(medv(id207),24.4).
regressionExample(medv(id153),15.3).
...(etc.)
  ```

3. Negative Examples

  There are no negative examples in regression. Because of this, an empty file named `train_neg.txt` should be provided to show that there are none.

  ```text

  ```

[Table of Contents](#table-of-contents) - [Wiki](Home)

---

### Usage Commands

1. Learning:

  `java -cp BoostSRL.jar edu.wisc.cs.will.Boosting.Regression.RunBoostedRegressionTrees -reg -l -train train/ -target medv -trees 20`

2. Inference:

  `java -cp BoostSRL.jar edu.wisc.cs.will.Boosting.Regression.RunBoostedRegressionTrees -i -test test/ -target medv -model train/models/ -trees 20`

[Table of Contents](#table-of-contents) - [Wiki](Home)