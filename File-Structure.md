## BoostSRL Basics Part 2: "File Structure"

by: Alexander L. Hayes, Kaushik Roy

[<< "Getting Started"](Getting-Started) | [BoostSRL Wiki](Home) | ["Basic Usage Parameters" >>](Basic-Usage-Parameters)

---

### Table of Contents:

1. [Basic File Structure](#basic-file-structure)
2. [Advanced File Structure](#advanced-file-structure)

---

### Basic File Structure

Files that **BoostSRL** operates on are stored in a folder with three things:

1. `background.txt` : Modes
2. `train/` folder :
  * `train_bk.txt` : Pointer to the background file.
  * `train_facts.txt` : Facts
  * `train_pos.txt` : Positive examples
  * `train_neg.txt` : Negative examples
3. `test/` folder :
  * `test_bk.txt` : Pointer to the background file.
  * `test_facts.txt` : Facts
  * `test_pos.txt` : Positive examples
  * `test_neg.txt` : Negative examples

Example:

![basic file structure for the Cora dataset](https://github.com/boost-starai/BoostSRL-TutorialFiles/blob/master/images/basicFileStructure.png "basic file structure for the Cora dataset")

*File structure for the [Cora dataset](Cora-Dataset), notice that the background is called "cora_bk.txt" in this example.*

This is okay if `train_bk.txt` and `test_bk.txt` both point correctly with: `import: "../cora_bk.txt".`

[Table of Contents](#table-of-contents) | [BoostSRL Wiki](Home)

---

### Advanced File Structure

After training/testing, more files and folders will appear. This advanced guide explains what each of them are, including the contents of the `models`, `dotFiles`, `bRDNs`, and `WILLtheories` directories.

```text
1 :Data/
2 :├── background.txt
3 :├── BoostSRL.jar
4 :├── test
5 :│   ├── query_(target).db
6 :│   ├── results_(target).db
7 :│   ├── test_bk.txt
8 :│   ├── test_facts.txt
9 :│   ├── test_infer_dribble.txt
10:│   ├── test_neg.txt
11:│   └── test_pos.txt
12:└── train
13:    ├── models
14:    │   ├── bRDNs
15:    │   │   ├── dotFiles
16:    │   │   │   ├── CombinedTrees(target).dot
17:    │   │   │   ├── rdn.dot
18:    │   │   │   ├── WILLTreeFor_(target)0.dot
19:    │   │   │   ├── ...
20:    │   │   │   └── WILLTreeFor_(target)9.dot
21:    │   │   ├── (target).model
22:    │   │   ├── (target)_testsetStats_pos_neg_Lits1Trees10Skew2.txt
23:    │   │   ├── old_(target).model
24:    │   │   ├── predictions_pos_neg_Lits1Trees10Skew2.csv
25:    │   │   └── Trees
26:    │   │       ├── CombinedTreesTreeFile(target).tree
27:    │   │       ├── (target)Tree0.tree
28:    │   │       ├── ...
29:    │   │       └── (target)Tree9.tree
30:    │   └── WILLtheories
31:    │       ├── (target)_learnedWILLregressionTrees.txt
32:    │       └── old_(target)_learnedWILLregressionTrees.txt
33:    ├── schema.db
34:    ├── train_bk.txt
35:    ├── train_facts.txt
36:    ├── train_gleaner.txt
37:    ├── train_learn_dribble.txt
38:    ├── train_neg.txt
39:    └── train_pos.txt
```

[Table of Contents](#table-of-contents) | [BoostSRL Wiki](Home)

---

[<< "Getting Started"](Getting-Started) | [BoostSRL Wiki](Home) | ["Basic Usage Parameters" >>](Basic-Usage-Parameters)