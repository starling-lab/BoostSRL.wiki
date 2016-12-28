## BoostSRL Basics Part 2: "File Structure"

by: Tushar Khot, Alexander L. Hayes

[Previous Page](Getting-Started) - [Wiki](Home) - [Next Page](Basic-Usage-Parameters)

---

### Table of Contents:

1. [Basic File Structure](#basic-file-structure)
2. [Advanced File Structure](#advanced-file-structure)

---

### Basic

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

[Table of Contents](#table-of-contents) | [Wiki](Home)

---

### Advanced

[Table of Contents](#table-of-contents) | [Wiki](Home)

---

[Previous Page: "Getting Started"](Getting-Started) - [Wiki](Home) - [Next Page: "Basic Usage Parameters"](Basic-Usage-Parameters)