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
(Target)/
├── background.txt
├── BoostSRL.jar
├── test
│   ├── query_(target).db
│   ├── results_(target).db
│   ├── test_bk.txt
│   ├── test_facts.txt
│   ├── test_infer_dribble.txt
│   ├── test_neg.txt
│   └── test_pos.txt
└── train
    ├── models
    │   ├── bRDNs
    │   │   ├── dotFiles
    │   │   │   ├── CombinedTrees(target).dot
    │   │   │   ├── rdn.dot
    │   │   │   ├── WILLTreeFor_(target)0.dot
    │   │   │   ├── ...
    │   │   │   └── WILLTreeFor_(target)9.dot
    │   │   ├── (target).model
    │   │   ├── (target)_testsetStats_pos_neg_Lits1Trees10Skew2.txt
    │   │   ├── old_(target).model
    │   │   ├── predictions_pos_neg_Lits1Trees10Skew2.csv
    │   │   └── Trees
    │   │       ├── CombinedTreesTreeFile(target).tree
    │   │       ├── (target)Tree0.tree
    │   │       ├── ...
    │   │       └── (target)Tree9.tree
    │   └── WILLtheories
    │       ├── (target)_learnedWILLregressionTrees.txt
    │       └── old_(target)_learnedWILLregressionTrees.txt
    ├── schema.db
    ├── train_bk.txt
    ├── train_facts.txt
    ├── train_gleaner.txt
    ├── train_learn_dribble.txt
    ├── train_neg.txt
    └── train_pos.txt
```

[Table of Contents](#table-of-contents) | [BoostSRL Wiki](Home)

---

[<< "Getting Started"](Getting-Started) | [BoostSRL Wiki](Home) | ["Basic Usage Parameters" >>](Basic-Usage-Parameters)