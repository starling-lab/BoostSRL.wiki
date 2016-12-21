### Part 1: Getting Started
_Part 1 in a Series on RDN-Boost_

by: Alexander L. Hayes, Sriraam Natarajan

Like many things in computer science, usually the best way to learn something is by doing it. Feel free to download a copy of this repository and follow along with this guide!

---

##### Table of Contents:

1. [Background](#background)
2. [Setup](#setup)
3. [From Tables to Lists](#from-tables-to-lists)
4. [Training a Model](#training-a-model)
5. [Testing a model](#testing-a-model)
6. [Evaluating Results](#evaluating-results)

Previous Page - [Wiki](Home) - Next Page

---

##### Background

_Prerequisites:_
  1. some programming experience is recommended
  2. basic shell experience (moving between folders, viewing files)
  3. an Apple/Linux machine (Windows coming soon)

<!--When we explain a phenomenon, we want to state our conclusion and show the steps we took to arrive at it. Neural networks may be capable of producing enticing results, but even if we can explain _how_ they work, using rule extraction to explain _why_ they make a decision is an open research question. The algorithms discussed here are extremely useful because we can explain _why_ they make a decision. For purposes of validation and system confidence, this is a useful ability.-->

At its core, this is a brief "Inductive Logic Programming" (ILP) tutorial. However, we are learning probabilistic (weighted) clauses. Following any standard logic learner, we assume that the data is structured i.e., consists of objects and relationships between the objects. The goal is to induce a theory (regression trees with logical variables in them) from a set of examples (positive and negative as separate files), facts (values of the attributes and/or relationships) and some background knowledge, all in predicate logic format. More on the background knowledge later. Like a typical ILP learner, ours is a discriminative learner and hence requires both positive and negative examples.

[Table of Contents](#table-of-contents) - [Wiki](Home)

---

##### Setup as Tables

  * Suppose we have data about some people and some of their relationships. (we'll refer to this information as "facts," more on that later)

  | Name(x) | Sex(x) | ChildrenOf(x) | SiblingOf(x)
  :---:|:---:|:---:|:---:
  Mrs. Bennet | Female | [Elizabeth, Jane] | -
  Mr. Bennet | Male | [Elizabeth, Jane] | -
  Mr. Lucas | Male | [Charlotte] | -
  Lady Lucas | Female | [Charlotte] | -
  Elizabeth | Female | - | [Jane]
  Jane | Female | - | [Elizabeth]
  Charlotte | Female | - | -
  Darcy | Male | - | -

Note that the ChildrenOf and SiblingOf are multi-arity relations and hence can have sets of values instead of a single value.

  * Assume that the goal is to learn _FatherOf(y)_?

  | Name(x) | Sex(x) | ChildrenOf(x) | SiblingOf(x) | FatherOf(x)
  :---:|:---:|:---:|:---:|:---:
  Mrs. Bennet | Female | [Elizabeth, Jane] | 0 | ?
  Mr. Bennet | Male | [Elizabeth, Jane] | 0 | ?
  Mr. Lucas | Male | [Charlotte] | 0 | ?
  Lady Lucas | Female | [Charlotte] | 0 | ?
  Elizabeth | Female | 0 | [Jane] | ?
  Jane | Female | 0 | [Elizabeth] | ?
  Charlotte | Female | 0 | 0 | ?
  Darcy | Male | 0 | 0 | ?

  * We'll start by labeling some positive and negative examples:
<!--
  | Name(x) | Sex(x) | ParentOf(y) | SiblingOf(y) | FatherOf(y) | Positive/Negative
  :---:|:---:|:---:|:---:|:---:|:---:
  Mrs. Bennet | Female | [Elizabeth, Jane] | 0 | 0 | Positive
  Mr. Bennet | Male | [Elizabeth, Jane] | 0 | [Elizabeth, Jane] | Positive
  Mr. Lucas | Male | [Charlotte] | 0 | [Charlotte] | Positive
  Lady Lucas | Female | [Charlotte] | 0 | [Charlotte] | Negative
  Elizabeth | Female | 0 | [Jane] | [Charlotte] | Negative
  Jane | Female | 0 | [Elizabeth] | 0 | Positive
  Charlotte | Female | 0 | 0 | [Jane] | Negative
  Darcy | Male | 0 | 0 | [Mr. Bennet] | Negative
-->
[Table of Contents](#table-of-contents) - [Wiki](Home)

---

##### From Tables to First-order Predicate Logic Notation

Once we have the high-level idea of what these relationships look like, the next step is to convert this into predicate logic format. This is the standard format for most Prolog-based systems but based on feedback from the users of the previous version, we provide a more detailed tutorial on its construction. However, we recommend that a script be used for this automatic construction.

A key difference to standard Prolog systems is that our system makes a restrictive assumption - no function symbols. We only handle predicate (boolean) symbols for ease of learning. However, note that a n-valued function can be represented using n different binary predicates with a mutual exclusive constraint. 

A few things to consider during the transition:
  1. 'Name' is an identifier. If you are familiar with database systems, it is the primary\.
  2. 'Sex' is assumed to be either male or female, so we can simplify by making it a True/False value.
  3. parentOf, siblingOf, and fatherOf are binary relations, i.e., they encode the relation between two people (e.g. parentOf(jane,mrbennet), denotes that Mr. Bennet is the parent of Jane)

The target we want to learn is _FatherOf(x,y)_. To learn this rule, the algorithm learns a decision tree that most effectively splits the positive and negative examples. This example is fairly small, and hence a single tree should suffice. However, for more complex problems we need more trees to learn a robust model. In most of our experiments, we use at least 20 trees. 

> _Positive Examples_ [View](https://github.iu.edu/hayesall/RDN-Boost-Tutorial/blob/master/FatherTest/train/train_pos.txt)
  
  ```bash
  fatherOf(mrbennet,elizabeth).
  fatherOf(mrbennet,jane).
  fatherOf(mrlucas,charlotte).
  ```

> _Negative Examples_ [View](https://github.iu.edu/hayesall/RDN-Boost-Tutorial/blob/master/FatherTest/train/train_neg.txt)
  
  ```bash
  fatherOf(mrsbennet,elizabeth).
  fatherOf(mrlucas,elizabeth).
  fatherOf(mrslucas,charlotte).
  fatherOf(mrslucas,darcy).
  fatherOf(mrslucas,jane).
  fatherOf(elizabeth,charlotte).
  fatherOf(elizabeth,darcy).
  fatherOf(jane,mrbennet).
  fatherOf(jane,mrsbennet).
  fatherOf(jane,mrlucas).
  fatherOf(jane,mrslucas).
  fatherOf(charlotte,charlotte).
  fatherOf(charlotte,mrbennet).
  fatherOf(darcy,mrbennet).
  fatherOf(darcy,mrsbennet).
  fatherOf(darcy,mrslucas).
  ```

> _Facts_ [View](https://github.iu.edu/hayesall/RDN-Boost-Tutorial/blob/master/FatherTest/train/train_facts.txt)
  
  ```bash
  male(mrsbennet,0).
  male(mrbennet,1).
  male(mrlucas,1).
  male(mrslucas,0).
  male(elizabeth,0).
  male(jane,0).
  male(charlotte,0).
  male(darcy,1).
  parentOf(mrsbennet,elizabeth).
  parentOf(mrsbennet,jane).
  parentOf(mrbennet,elizabeth).
  parentOf(mrbennet,jane).
  parentOf(mrlucas,charlotte).
  parentOf(mrslucas,charlotte).
  siblingOf(elizabeth,jane).
  siblingOf(jane,elizabeth).
  ```

[Table of Contents](#table-of-contents) - [Wiki](Home)

---

##### Training a Model

There's one more piece we need: the _background_.

> _background_ [View](FatherTest/father_bk.txt)

  ```bash
  setParam: loadAllBasicModes=false.
  setParam: loadAllLibraries=false.
  setParam: maxTreeDepth=3.
  setParam: nodeSize=1.
  setParam: numOfClauses=4.
  setParam: numOfCycles=5.
  setParam: miniLCTree=10.
  setParam: incrLCTree=2.
  
  importLibrary: listsInLogic.
  
  mode: male(+name,#val).
  mode: parentOf(+name,-name).
  mode: siblingOf(+name,-name).
  mode: fatherOf(+name,-name).
  ```

Enter the directory and run the jar file to train the model.

`cd FatherTest`

`java -jar RDNBoost-wTreeAdderApproxCount.jar -l -combine -train train/ -target fatherOf -trees 10 >outlog.txt 2>&1 &`

First it finds parentOf(A,B):

_"fathers are parents"_

![first learned tree, showing that fathers are probably parents](https://github.com/boost-starai/tutorial-images/blob/master/images/WILLTreeFor_fatherOf0.png "first learned tree, showing that fathers are probably parents")

Next, if the person is male (1=true), they are also more likely to be a father:

_"fathers are male"_

![tenth learned tree, we've built on the error of the previous models, so now we show that fathers are probably male](https://github.com/boost-starai/tutorial-images/blob/master/images/WILLTreeFor_fatherOf9.png "tenth learned tree, we've built on the error of the previous models, so now we show that fathers are probably male")

Each tree builds on the error of the previous tree. By combining the trees the model learned, we can see the decision the model finds most accurate.

![trees one through ten, combined](https://github.com/boost-starai/tutorial-images/blob/master/images/CombinedTreesfatherOf.png "trees one through ten, combined")

This tree shows that fatherOf(D,E) is most likely to be true when _D_ is the parent of _E_, and _D_ is also male.

[Table of Contents](#table-of-contents) - [Wiki](Home)

---

##### Testing a Model

_Technically_ we're querying a model for an answer here, but we'll call it the testing phase.

1. We have a new set of data, and we want to know about the _FatherOf(y)_ relationship:

  | Name(x) | Sex(x) | ParentOf(y) | SiblingOf(y) | FatherOf(y)
  :---:|:---:|:---:|:---:|:---:
  James Potter | Male | [Harry] | 0 | ?
  Lily Potter | Female | [Harry] | 0 | ?
  Harry | Male | 0 | 0 | ?
  Mr. Granger | Male | [Hermione] | 0 | ?
  Mrs. Granger | Female | [Hermione] | 0 | ?
  Hermione | Female | 0 | 0 | ?
  Lucius Malfoy | Male | [Draco] | 0 | ?
  Narcissa Malfoy | Female | [Draco] | 0 | ?
  Draco | Male | 0 | 0 | ?

2. Outline the facts and "positive examples" to test:

  > _Facts_ [View](https://github.iu.edu/hayesall/RDN-Boost-Tutorial/blob/master/FatherTest/test/test_facts.txt)

    ```bash
    male(mrgranger,1).
    male(mrsgranger,0).
    male(hermione,0).
    male(jamespotter,1).
    male(lilypotter,0).
    male(harrypotter,1).
    male(luciusmalfoy,1).
    male(narcissamalfoy,0).
    male(dracomalfoy,1).
    parentOf(mrgranger,hermione).
    parentOf(mrsgranger,hermione).
    parentOf(jamespotter,harrypotter).
    parentOf(lilypotter,harrypotter).
    parentOf(luciusmalfoy,dracomalfoy).
    parentOf(narcissamalfoy,dracomalfoy).
    ```

  > _Positive Examples_ [View](https://github.iu.edu/hayesall/RDN-Boost-Tutorial/blob/master/FatherTest/test/test_pos.txt)

  In this case, we'll only add the examples we want to test.

  ```bash
  fatherOf(jamespotter,harrypotter)
  fatherOf(lilypotter,harrypotter)
  fatherOf(narcissamalfoy,dracomalfoy)
  fatherOf(narcissamalfoy,hermione)
  fatherOf(dracomalfoy,luciusmalfoy)
  ```

3. Run the testing command from the `FatherTest` directory:
  
  `java -jar RDNBoost-wTreeAdderApproxCount.jar -i -model train/models -test test/ -target fatherOf -trees 10 >outlog.txt 2>&1 &`
  
4. Enter the `test` directory and look at the results:

  * `cd test`
  * `less results_fatherOf.db`

  The results will look something like this:

  ```bash
  fatherOf(jamespotter, harrypotter) 0.8515650320107754
  fatherOf(lilypotter, harrypotter) 0.6183976863961023
  fatherOf(narcissamalfoy, dracomalfoy) 0.6183976863961023
  fatherOf(narcissamalfoy, hermione) 0.0417147941044513
  fatherOf(dracomalfoy, luciusmalfoy) 0.13352859920895557
  ```

5. Results in a nicer format:

  | Person A | Person B | Probability fatherOf(A,B)
  :---:|:---:|:---:
  James Potter | Harry Potter | 85.156%
  Lily Potter | Harry Potter | 61.839%
  Narcissa Malfoy | Draco Malfoy | 61.839%
  Narcissa Malfoy | Hermione | 4.171%
  Draco Malfoy | Lucius Malfoy | 13.352%

[Table of Contents](#table-of-contents) - [Wiki](Home)

---

##### Evaluating Results

1. Your first question is probably: "Why is there a 61% chance that Lily is Harry's father?"
2. Your second question might be: "Why is there only an 85% chance that James is Harry's father?"

Both questions have the same answer: the most important factor in determining if _A_ is the father of _B_ is that _A_ is a parent of _B_. This is closely followed by the probability that _A_ is male.

Assuming that the only knowledge we have about a person is their parentage, we can be 50-60% accurate in saying they are the father.

Is this a good thing?

Yes! It allows us to reason over uncertain domains using the power of probabilities and our knowledge about the underlying structure. Together, these are the central themes to _Statistical Relational Artificial Intelligence_.

[Table of Contents](#table-of-contents) - [Wiki](Home)

---