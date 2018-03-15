# BoostSRL Deepdive: Starting at the Source

Java is sometimes referenced as the *lingua franca* of computer science, but if you are less familiar with large Java projects or the respective source code this tutorial is designed to help you get started with BoostSRL.

Prerequisites:

* [Eclipse oxygen](https://projects.eclipse.org/releases/oxygen)
* Java (*openjdk "1.8.0_144"* was used here)

---

### Step 1: Downloading the source code.

Option 1: Clone the repository with git:

  * master branch:

    `git clone https://github.com/boost-starai/BoostSRL.git`

  * development branch:

    `git clone -b development https://github.com/boost-starai/BoostSRL.git`

Option 2: Download a zip

  1. Navigate to the [BoostSRL directory](https://github.com/boost-starai/BoostSRL).
  2. Find the *"Clone or download"* button.
  3. Select *"Download ZIP"*.

  <img src="https://github.com/boost-starai/BoostSRL-Misc/blob/master/Gifs/DownloadMasterZip.gif" alt="Gif showing how to download." width="576" height="432" border=1>

### Step 2: Importing to Eclipse

For this tutorial we use Eclipse oxygen.

  <img src="https://github.com/boost-starai/BoostSRL-Misc/blob/master/Gifs/ImportAsMaven.gif" alt="Gif showing how to import the source code into Eclipse." width="576" height="432" border=1>

1. Start Eclipse.
2. Select `File > Import > Maven > Existing Maven Projects`.
3. Select root directory: `BoostSRL/` from the download location.
4. Click `Finish`.

### Step 3: Tweaking the Build Path

If you run into errors along the lines of "could not find main class", try some of the following steps:

1. Restart Eclipse
2. Set `src/` as the source directory: on the Project Explorer, right click `src/`, then go to `Build Path > Use as Source Folder`

<!--
### Step 3: Tweaking the build path

Sometimes the build path will need the JARs and system libraries added manually, these instructions help with this.

Example: *The type java.lang.Object cannot be resolved. It is indirectly referenced from required .class files*

  <img src="https://github.com/boost-starai/BoostSRL-Misc/blob/master/Gifs/AddingJars.gif" alt="Gif showing how to add the JAR files." width="576" height="432" border=1>

1. Select `Project > Properties`  
2. Find the tab on the left marked *Java Build Path*, select it.  
3. Find the tab on the right marked *Libraries*, then *Add JARs...*.  
4. Select `BoostSRL > lib` then select the JAR files.  
5. Select `Add Library`, `Next>`, `Workspace default JRE`, then `Finish`.  
6. Select *Apply and Close*.  
7. Clean the build by selecting `Project > Clean... > Clean`

---
-->
## Learning a regression model

Download the "Boston Housing Dataset"

1. Navigate to `Run > Run Configurations`.
2. Right-click "Java Application" and click *"New"*.
3. Name it `Regression_Learning`
4. Under *"Main class:"*, write:  
  ```
  edu.wisc.cs.will.Boosting.Regression.RunBoostedRegressionTrees
  ```
5. Click on the arguments tab (under the name), find *"Program arguments:"*, write:  
  ```
  -l -reg -train "/home/user/Boston-Housing/train_boston/" -target medv -trees 10
  ```
6. Click *Run*!

---

## Inference using the regression model

1. Navigate to `Run > Run Configurations`.
2. Right-click "Java Application" and click *"New"*.
3. Name it `Regression_Inference`
4. Under *"Main class:"*, write:  
  ```
  edu.wisc.cs.will.Boosting.Regression.RunBoostedRegressionTrees
  ```
5. Click on the arguments tab (under the name, find *"Program arguments:"*, write:  
  ```
  -i -reg -model "/home/user/Boston-Housing/train_boston/models/" -test "/home/user/Boston-Housing/test_boston/" -target medv -trees 10
  ```
6. Click *Run*!

---

## Learning a Relational Dependency Network for Classification

Download the "UW-CSE" Dataset.

1. Navigate to `Run > Run Configurations`.
2. Right-click "Java Application" and click *"New"*.
3. Name it `Classification_Learning`
4. Under *"Main class:"*, write:  
  ```
  edu.wisc.cs.will.Boosting.RDN.RunBoostedRDN
  ```
5. Click on the arguments tab (under the name), find *"Program arguments:"*, write:  
  ```
  -l -train "/home/user/UW-CSE/train/" -target advisedby -trees 10
  ```
6. Click *Run*!

---

## Classification Inference with the RDN

1. Navigate to `Run > Run Configurations`.
2. Right-click "Java Application" and click *"New"*.
3. Name it `Classification_Inference`
4. Under *"Main class:"*, write:  
  ```
  edu.wisc.cs.will.Boosting.Regression.RunBoostedRegressionTrees
  ```
5. Click on the arguments tab (under the name, find *"Program arguments:"*, write:  
  ```
  -i -reg -model "/home/user/Boston-Housing/train_boston/models/" -test "/home/user/Boston-Housing/test_boston/" -target medv -trees 10
  ```
6. Click *Run*!