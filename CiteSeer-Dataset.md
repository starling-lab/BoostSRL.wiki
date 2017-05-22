## Dataset 4: "CiteSeer"

**All Datasets:** [boost-starai/BoostSRL-Datasets](https://github.com/boost-starai/BoostSRL-Datasets)

by: Nandini Ramanan, Alexander L. Hayes

[<< "UW-CSE"](UW-CSE-Dataset) | [BoostSRL Wiki](Home) | ["WebKB" >>](WebKB-Dataset)

---

### Table of Contents:

1. [Overview](#overview)
2. [Download](#download)
3. [Setup](#setup)
4. [Modes](#modes)

---

### Overview

"CiteSeer" is a relational dataset of publication citations for [Alchemy](https://alchemy.cs.washington.edu/), the original dataset is available on [their website](https://alchemy.cs.washington.edu/data/citeseer/). This version has modifications to work with RDN-Boost; including the associated background, train/test folders, and the positives/negatives/facts.

Three targets are considered:

  * `infield_fauthor`
  * `infield_ftitle`
  * `infield_fvenue`

[Table of Contents](#table-of-contents) - [Wiki](Home)

---

### Download

Download: [CiteSeer.zip](https://github.com/boost-starai/BoostSRL-Misc/blob/master/Datasets/CiteSeer/CiteSeer.zip?raw=true) (1.62 MB)

* `md5sum`: e606e6f3fbe12f62cb5261285b39209c

* `sha256sum`: f5f6dd960a09d98e80cb2dcb735463dbc7dc5aaf2676f98d938be7df6edd2200

[Table of Contents](#table-of-contents) - [Wiki](Home)

---

### Setup

**Linux/Mac:**

1. After downloading, unzip CiteSeer.zip
  
  `unzip CiteSeer.zip`

2. If you're using a jar file, move it into the CiteSeer directory:
  
  `mv (jar file) CiteSeer/`

3. Learning:

  * **Learning may take a week on a dataset this large.**
  * `java -jar BoostSRL.jar -l -train train/ -target infield_fauthor,infield_ftitle,infield_fvenue -trees 10`

4. Inference:
  
  * `java -jar BoostSRL.jar -i -test test/ -models train/models/ -target infield_fauthor,infield_ftitle,infield_fvenue -trees 10`

**Windows:**

(Coming soon)

[Table of Contents](#table-of-contents) - [Wiki](Home)

---

### Modes

```text
// Parameters
usePrologVariables: true.
setParam: treeDepth=4.
setParam: nodeSize=2.
setParam: numOfClauses=8.
setParam: numOfCycles=8.
// Modes & Bridgers
mode: center(+bib, +pos).
mode: center(+bib, -pos).
mode: firstin(+bib, +pos).
mode: firstin(+bib, -pos).
mode: firstnonauthortitletkn(+bib, +pos).
mode: firstnonauthortitletkn(+bib, -pos).
mode: followby(+bib, +pos, #token).
mode: hascomma(+bib, +pos).
mode: hascomma(+bib, -pos).
mode: haspunc(+bib, +pos).
mode: haspunc(+bib, -pos).
mode: infield_ftitle(+bibpos).
mode: infield_fauthor(+bibpos).
mode: infield_fvenue(+bibpos).
mode: isalphachar(+token).
mode: isdate(+token).
mode: isdigit(+token).
mode: lastinitial(+bib, +pos).
mode: lastinitial(+bib, -pos).
mode: lessthan(+pos, -pos).
mode: lessthan(-pos, +pos).
mode: next(+pos, -pos).
mode: next(-pos, +pos).
bridger: next/2.
mode: nextbibpos(+bibpos, -bibpos).
mode: nextbibpos(-bibpos, +bibpos).
nextbibpos(BP1,BP2) :- isbibpos(BP1, B,P1), isbibpos(BP2,B,P2), next(P1,P2).
mode: isbibpos(+bibpos, -bib, -pos).
mode: isbibpos(+bibpos, +bib, -pos).
mode: isbibpos(+bibpos, -bib, +pos).
mode: isbibpos(-bibpos, +bib, +pos).
bridger: isbibpos/3.
mode: token(+token, +pos, +bib).
mode: token(+token, -pos, +bib).
mode: token(-token, +pos, +bib).
```

[Table of Contents](#table-of-contents) - [Wiki](Home)

---

[<< "UW-CSE"](UW-CSE-Dataset) | [BoostSRL Wiki](Home) | ["WebKB" >>](WebKB-Dataset)