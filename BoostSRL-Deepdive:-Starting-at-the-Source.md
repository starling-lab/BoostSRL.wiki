# BoostSRL Deepdive: Starting at the Source

Java is sometimes referenced as the *lingua franca* of computer science, but if you are less familiar with large Java projects or the respective source code this tutorial is designed to help you get started with BoostSRL.

Prerequisites:

* [Eclipse oxygen](https://projects.eclipse.org/releases/oxygen)
* Java (*openjdk "1.8.0_144"* was is used here)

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

  <img src="https://github.com/boost-starai/BoostSRL-Misc/blob/master/Gifs/ImportToEclipse.gif" alt="Gif showing how to import the source code into Eclipse." width="576" height="432" border=1>

1. Start Eclipse.
2. Select `File > Import > General > Existing Projects into Workspace`.
3. Select root directory: `BoostSRL/code/` from the download location.
4. Click `Finish`.

### Step 3: Tweaking the build path

Sometimes the build path will need the JARs and system libraries added manually, these instructions help with this.

Example: *The type java.lang.Object cannot be resolved. It is indirectly referenced from required .class files*

  <img src="https://github.com/boost-starai/BoostSRL-Misc/blob/master/Gifs/AddingJars.gif" alt="Gif showing how to add the JAR files." width="576" height="432" border=1>

  1. Add the Jar files manually.

    1. Select `Project > Properties`  
    2. Find the tab on the left marked *Java Build Path*, select it.  
    3. Find the tab on the right marked *Libraries*, then *Add JARs...*.  
    4. Select `BoostSRL > lib` then select the JAR files.  
	5. Select `Add Library`, `Next>`, `Workspace default JRE`, then `Finish`.  
    5. Select *Apply and Close*.  
	6. Clean the build by selecting `Project > Clean... > Clean`

---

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
  -i -reg -model "/home/Alexander.Hayes/Boston-Housing/train_boston/models/" -test "/home/Alexander.Hayes/Boston-Housing/test_boston/" -target medv -trees 10
  ```
6. Click *Run*!
