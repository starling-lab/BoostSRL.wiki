## Part 1 in a Series on BoostSRL

by: Alexander L. Hayes, Sriraam Natarajan

Previous Page - [Wiki](Home) - [Next Page](File-Structure)

---

### Table of Contents:

1. [Background](#background)
2. [Setup as Tables](#setup-as-tables)
3. [From Tables to Lists](#from-tables-to-lists)
4. [Training a Model](#training-a-model)
5. [Testing a model](#testing-a-model)
6. [Evaluating Results](#evaluating-results)

---

### Background

Like many things in computer science, usually the best way to learn something is by doing it. Feel free to download a copy of this repository and follow along with this guide!

_Prerequisites:_
  1. some programming experience is recommended
  2. basic shell experience (moving between folders, viewing files)
  3. an Apple/Linux machine (Windows coming soon)

At its core, this is a brief "Inductive Logic Programming" (ILP) tutorial. However, we are learning probabilistic (weighted) clauses. Following any standard logic learner, we assume that the data is structured i.e., consists of objects and relationships between the objects. The goal is to induce a theory (regression trees with logical variables in them) from a set of examples (positive and negative as separate files), facts (values of the attributes and/or relationships) and some background knowledge, all in predicate logic format. More on the background knowledge later. Like a typical ILP learner, ours is a discriminative learner and hence requires both positive and negative examples.

[Table of Contents](#table-of-contents) - [Wiki](Home)

---

### Setup as Tables

  * Suppose we have data about some people and some of their relationships. (we'll refer to this information as "facts," more on that later)

  | Name(x) | Sex(x) | ChildrenOf(x) | SiblingOf(x)
  :---:|:---:|:---:|:---:
  James Potter | Male | [Harry Potter] | -
  Lily Potter | Female | [Harry Potter] | -
  Harry Potter | Male | - | -
  Arthur Weasley | Male | [Ron, Fred, Ginny] | -
  Molly Weasley | Female | [Ron, Fred, Ginny] | -
  Ron | Male | - | [Fred, Ginny]
  Fred | Male | - | [Ron, Ginny]
  Ginny | Female | - | [Ron, Fred]

Note that the ChildrenOf and SiblingOf are multi-arity relations and hence can have sets of values instead of a single value.

  * Assume that the goal is to learn _FatherOf(y)_?

  | Name(x) | Sex(x) | ChildrenOf(x) | SiblingOf(x) | FatherOf(x)
  :---:|:---:|:---:|:---:|:---:
  James Potter | Male | [Harry Potter] | - | ?
  Lily Potter | Female | [Harry Potter] | - | ?
  Harry Potter | Male | - | - | ?
  Arthur Weasley | Male | [Ron, Fred, Ginny] | - | ?
  Molly Weasley | Female | [Ron, Fred, Ginny] | - | ?
  Ron | Male | - | [Fred, Ginny] | ?
  Fred | Male | - | [Ron, Ginny] | ?
  Ginny | Female | - | [Ron, Fred] | ?

<!--
  * We'll start by labeling some positive and negative examples:

  | Name(x) | Sex(x) | ParentOf(y) | SiblingOf(y) | FatherOf(y) | Positive/Negative
  :---:|:---:|:---:|:---:|:---:|:---:
  Mrs. Bennet | Female | [Elizabeth, Jane] | - | - | Positive
  Mr. Bennet | Male | [Elizabeth, Jane] | - | [Elizabeth, Jane] | Positive
  Mr. Lucas | Male | [Charlotte] | - | [Charlotte] | Positive
  Lady Lucas | Female | [Charlotte] | - | [Charlotte] | Negative
  Elizabeth | Female | - | [Jane] | [Charlotte] | Negative
  Jane | Female | - | [Elizabeth] | - | Positive
  Charlotte | Female | - | - | [Jane] | Negative
  Darcy | Male | - | - | [Mr. Bennet] | Negative
-->
[Table of Contents](#table-of-contents) - [Wiki](Home)

---

### From Tables to First-order Predicate Logic Notation

Once we have the high-level idea of what these relationships look like, the next step is to convert this into predicate logic format. This is the standard format for most Prolog-based systems but based on feedback from the users of the previous version, we provide a more detailed tutorial on its construction. However, we recommend that a script be used for this automatic construction.

A key difference to standard Prolog systems is that our system makes a restrictive assumption - no function symbols. We only handle predicate (boolean) symbols for ease of learning. However, note that a n-valued function can be represented using n different binary predicates with a mutual exclusive constraint. 

A few things to consider during the transition:
  1. 'Name' is an identifier.
  2. 'Sex' is assumed to be either male or female, so we can simplify by making it a True/False value.
  3. childof, siblingof, and fatherof are binary relations, i.e., they encode the relation between two people (e.g. childof(mrbennet,jane), denotes that Jane is the parent of Mr. Bennet)

The target we want to learn is _fatherof(x,y)_. To learn this rule, the algorithm learns a decision tree that most effectively splits the positive and negative examples. This example is fairly small, and hence a single tree should suffice. However, for more complex problems we need more trees to learn a robust model. In most of our experiments, we use at least 20 trees. 

> _Positive Examples_ [View](https://github.iu.edu/hayesall/RDN-Boost-Tutorial/blob/master/FatherTest/train/train_pos.txt)
  
  ```text
  father(harrypotter,jamespotter).
  father(ginnyweasley,arthurweasley).
  father(ronweasley,arthurweasley).
  father(fredweasley,arthurweasley).
  ...
  ```

> _Negative Examples_ [View](https://github.iu.edu/hayesall/RDN-Boost-Tutorial/blob/master/FatherTest/train/train_neg.txt)
  
  ```text
  father(harrypotter,mollyweasley).
  father(georgeweasley,jamespotter).
  father(harrypotter,arthurweasley).
  father(harrypotter,lilypotter).
  father(ginnyweasley,harrypotter).
  father(mollyweasley,arthurweasley).
  father(fredweasley,georgeweasley).
  father(georgeweasley,fredweasley).
  father(harrypotter,ronweasley).
  father(georgeweasley,harrypotter).
  father(mollyweasley,lilypotter).
  ...
  ```

> _Facts_ [View](https://github.iu.edu/hayesall/RDN-Boost-Tutorial/blob/master/FatherTest/train/train_facts.txt)
  
  ```text
  male(jamespotter).
  male(harrypotter).
  male(arthurweasley).
  male(ronweasley).
  male(fredweasley).
  male(georgeweasley).
  siblingof(ronweasley,fredweasley).
  siblingof(ronweasley,georgeweasley).
  siblingof(ronweasley,ginnyweasley).
  siblingof(fredweasley,ronweasley).
  siblingof(fredweasley,georgeweasley).
  siblingof(fredweasley,ginnyweasley).
  siblingof(georgeweasley,ronweasley).
  siblingof(georgeweasley,fredweasley).
  siblingof(georgeweasley,ginnyweasley).
  siblingof(ginnyweasley,ronweasley).
  siblingof(ginnyweasley,fredweasley).
  siblingof(ginnyweasley,georgeweasley).
  childof(jamespotter,harrypotter).
  childof(lilypotter,harrypotter).
  childof(arthurweasley,ronweasley).
  childof(mollyweasley,ronweasley).
  childof(arthurweasley,fredweasley).
  childof(mollyweasley,fredweasley).
  childof(arthurweasley,georgeweasley).
  childof(mollyweasley,georgeweasley).
  childof(arthurweasley,ginnyweasley).
  childof(mollyweasley,ginnyweasley).
  ...
  ```

[Table of Contents](#table-of-contents) - [Wiki](Home)

---

### Training a Model

There's one more piece we need: the _background_.

> _background_ [View](FatherTest/father_bk.txt)

  ```bash
  // Parameters
  setParam: maxTreeDepth=3.
  setParam: nodeSize=1.
  setParam: numOfClauses=8.
  // Modes
  mode: male(+name).
  mode: childof(+name,+name).
  mode: siblingof(+name,-name).
  mode: father(+name,+name).
  ```

Enter the directory and run the jar file to train the model.

`cd FatherTest`

`java -jar RDNBoost-wTreeAdderApproxCount.jar -l -combine -train train/ -target fatherOf -trees 10 >outlog.txt 2>&1 &`

First it finds parentOf(A,B):

_"fathers are parents"_

![first learned tree, showing that fathers are probably parents](https://github.com/boost-starai/BoostSRL-TutorialFiles/blob/master/images/WILLTreeFor_fatherOf0.png "first learned tree, showing that fathers are probably parents")

Next, if the person is male (1=true), they are also more likely to be a father:

_"fathers are male"_

![tenth learned tree, we've built on the error of the previous models, so now we show that fathers are probably male](https://github.com/boost-starai/BoostSRL-TutorialFiles/blob/master/images/WILLTreeFor_fatherOf9.png "tenth learned tree, we've built on the error of the previous models, so now we show that fathers are probably male")

Each tree builds on the error of the previous tree. By combining the trees the model learned, we can see the decision the model finds most accurate.

![trees one through ten, combined](https://github.com/boost-starai/BoostSRL-TutorialFiles/blob/master/images/CombinedTreesfatherOf.png "trees one through ten, combined")

This tree shows that fatherOf(D,E) is most likely to be true when _D_ is the parent of _E_, and _D_ is also male.

[Table of Contents](#table-of-contents) - [Wiki](Home)

---

### Testing a Model

_Technically_ we're querying a model for an answer here, but we'll call it the testing phase.

1. We have a new set of data, and we want to know about the _FatherOf(y)_ relationship:

  | Name(x) | Sex(x) | ChildOf(y) | SiblingOf(y) | FatherOf(y)
  :---:|:---:|:---:|:---:|:---:
  James Potter | Male | [Harry] | - | ?
  Lily Potter | Female | [Harry] | - | ?
  Harry | Male | - | - | ?
  Mr. Granger | Male | [Hermione] | - | ?
  Mrs. Granger | Female | [Hermione] | - | ?
  Hermione | Female | - | - | ?
  Lucius Malfoy | Male | [Draco] | - | ?
  Narcissa Malfoy | Female | [Draco] | - | ?
  Draco | Male | - | - | ?

2. Outline the facts and "positive examples" to test:

  > _Facts_ [View](https://github.iu.edu/hayesall/RDN-Boost-Tutorial/blob/master/FatherTest/test/test_facts.txt)

  ```text
  male(mrgranger).
  male(jamespotter).
  male(harrypotter).
  male(luciusmalfoy).
  male(dracomalfoy).
  male(arthurweasley).
  male(ronweasley).
  male(fredweasley).
  male(georgeweasley).
  male(hagrid).
  male(dumbledore).
  male(xenophiliuslovegood).
  male(cygnusblack).
  siblingof(fredweasley,ronweasley).
  siblingof(georgeweasley,ronweasley).
  siblingof(ginnyweasley,ronweasley).
  siblingof(ronweasley,fredweasley).
  siblingof(georgeweasley,fredweasley).
  siblingof(ginnyweasley,fredweasley).
  siblingof(ronweasley,georgeweasley).
  siblingof(fredweasley,georgeweasley).
  siblingof(ginnyweasley,georgeweasley).
  siblingof(ronweasley,ginnyweasley).
  siblingof(fredweasley,ginnyweasley).
  siblingof(georgeweasley,ginnyweasley).
  childof(mrgranger,hermione).
  childof(mrsgranger,hermione).
  childof(jamespotter,harrypotter).
  childof(lilypotter,harrypotter).
  childof(luciusmalfoy,dracomalfoy).
  childof(narcissamalfoy,dracomalfoy).
  childof(arthurweasley,ronweasley).
  childof(mollyweasley,ronweasley).
  childof(arthurweasley,fredweasley).
  childof(mollyweasley,fredweasley).
  childof(arthurweasley,georgeweasley).
  childof(mollyweasley,georgeweasley).
  childof(xenophiliuslovegood,lunalovegood).
  childof(cygnusblack,narcissamalfoy).
    ```

  > _Positive Examples_ [View](https://github.iu.edu/hayesall/RDN-Boost-Tutorial/blob/master/FatherTest/test/test_pos.txt)

  In this case, we'll only add the examples we want to test.

  ```text
  fatherof(harrypotter,jamespotter).
  fatherof(harrypotter,lilypotter).
  fatherof(hermione,mrgranger).
  fatherof(hermione,mrsgranger).
  fatherof(dracomalfoy,luciusmalfoy).
  fatherof(dracomalfoy,narcissamalfoy).
  fatherof(lunalovegood,xenophiliuslovegood).
  fatherof(ronweasley,arthurweasley).
  fatherof(fredweasley,arthurweasley).
  fatherof(georgeweasley,arthurweasley).
  fatherof(ginnyweasley,arthurweasley).
  fatherof(mollyweasley,arthurweasley).
  fatherof(hermione,narcissamalfoy).
  fatherof(luciusmalfoy,dracomalfoy).

  ```

3. Run the testing command from the `FatherTest` directory:
  
  `java -jar RDNBoost-wTreeAdderApproxCount.jar -i -model train/models -test test/ -target fatherOf -trees 10 >outlog.txt 2>&1 &`
  
4. Enter the `test` directory and look at the results:

  * `cd test`
  * `less results_fatherOf.db`

  The results will look something like this:

  ```text
  fatherof(harrypotter, jamespotter) 0.9302510022412153
  fatherof(harrypotter, lilypotter) 0.3885587740962178
  fatherof(hermione, mrgranger) 0.9302510022412153
  fatherof(hermione, mrsgranger) 0.3201700783369277
  fatherof(dracomalfoy, luciusmalfoy) 0.9302510022412153
  fatherof(dracomalfoy, narcissamalfoy) 0.3885587740962178
  fatherof(lunalovegood, xenophiliuslovegood) 0.9302510022412153
  fatherof(ronweasley, arthurweasley) 0.9287021938229403
  fatherof(fredweasley, arthurweasley) 0.9287021938229403
  fatherof(georgeweasley, arthurweasley) 0.9287021938229403
  fatherof(ginnyweasley, arthurweasley) 0.1668088103055322
  fatherof(mollyweasley, arthurweasley) 0.17011873568089306
  fatherof(hermione, narcissamalfoy) 0.007186577579527647
  fatherof(luciusmalfoy, dracomalfoy) 0.17011873568089306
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

### Evaluating Results

1. Your first question is probably: "Why is there a 61% chance that Lily is Harry's father?"
2. Your second question might be: "Why is there only an 85% chance that James is Harry's father?"

Both questions have the same answer: the most important factor in determining if _A_ is the father of _B_ is that _A_ is a parent of _B_. This is closely followed by the probability that _A_ is male.

Assuming that the only knowledge we have about a person is their parentage, we can be 50-60% accurate in saying they are the father.

Is this a good thing?

Yes! It allows us to reason over uncertain domains using the power of probabilities and our knowledge about the underlying structure. Together, these are the central themes to _Statistical Relational Artificial Intelligence_.

[Table of Contents](#table-of-contents) - [Wiki](Home)

---