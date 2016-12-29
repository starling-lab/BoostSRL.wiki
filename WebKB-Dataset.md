## Dataset 5: "WebKB"

**All Datasets:** [boost-starai/BoostSRL-Datasets](https://github.com/boost-starai/BoostSRL-Datasets)

by: Nandini Ramanan, Alexander L. Hayes

[<< "CiteSeer"](CiteSeer-Dataset) | [BoostSRL Wiki](Home) | ["Toy Cancer" >>](Toy-Cancer-Dataset)

---

### Table of Contents:

1. [Overview](#overview)
2. [Download](#download)
3. [Setup](#setup)
4. [Modes](#modes)

---

### Overview

The [Alchemy WebKB Dataset](https://alchemy.cs.washington.edu/data/webkb/) was adapted from a [dataset by the same name](http://www.biostat.wisc.edu/~craven/webkb) from Mark Craven's website (from the University of Wisconsin-Madison). **WebKB** consists of web pages and hyperlinks "from four computer science departments: Cornell University, The University of Texas, The University of Washington, and The University of Wisconsin."

This version contains the necessary background and train/test folders.

Target: `faculty`

The facts contain information on five labels: `courseprof`, `courseta`, `project`, `sameperson`, `student`.

[Table of Contents](#table-of-contents) - [BoostSRL Wiki](Home)

---

### Download

Download: [WebKB.zip](https://github.com/boost-starai/BoostSRL-Datasets/blob/master/WebKB/WebKB.zip?raw=true) (49 KB)

* `md5sum`: c8cb0c825a1fddc80f3a15ce38234efa

* `sha256sum`: 9ad7417e50d61b96adafbafd2f3620c2553fd87ffc7143edfdd0a27575cb8764

[Table of Contents](#table-of-contents) - [BoostSRL Wiki](Home)

---

### Setup

**Linux/Mac:**

1. After downloading, unzip WebKB.zip
  
  `unzip WebKB.zip`

2. If you're using a jar file, move it into the WebKB directory:
  
  `mv (jar file) WebKB/`

3. Learning:

  * `java -jar BoostSRL.jar -l -train train/ -target faculty -trees 10`

4. Inference:
  
  * `java -jar BoostSRL.jar -i -test test/ -models train/models/ -target faculty -trees 10`

**Windows:**

(Coming soon)

[Table of Contents](#table-of-contents) - [BoostSRL Wiki](Home)

---

### Modes

```text
setParam: loadAllLibraries = false.
setParam: treeDepth=3.
setParam: nodeSize=3.
setParam: numOfClauses=8.
mode:courseprof(-Course, +Person).
mode:courseprof(+Course, -Person).
mode: courseta(+Course, -Person).
mode: courseta(-Course, +Person).
mode:faculty(+Person).
mode:project(-Proj, +Person).
mode:project(+Proj, -Person).
mode:sameperson(-Person, +Person).
mode:student(+Person).

```

[Table of Contents](#table-of-contents) - [BoostSRL Wiki](Home)

---


[<< "CiteSeer"](CiteSeer-Dataset) | [BoostSRL Wiki](Home) | ["Toy Cancer" >>](Toy-Cancer-Dataset)