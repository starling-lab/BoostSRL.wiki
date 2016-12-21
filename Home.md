**Relational Dependency Networks (RDNs)** are graphical models that extend dependency networks to relational domains where the joint probability distribution over the variables is approximated as a product of conditional distributions. This higher expressiveness, however, comes at the expense of a more complex model-selection problem: an unbounded number of relational abstraction levels might need to be explored.

Current learning approaches for RDNs learn a single probability tree per random variable, but **RDN-Boost** learns a series of relational function-approximation problems using gradient-based boosting. In doing so, one can easily induce highly complex features over several iterations and quickly estimate an expressive model.

---

**Starting out with RDN-Boost**
  1. [Getting Started](wiki/Getting-Started)
  2. [File Structure](wiki/File-Structure)
  3. [Basic Usage Parameters](wiki/Basic-Usage-Parameters)
  4. [Advanced Usage Parameters](wiki/Advanced-Usage-Parameters)
  5. [Basic Modes Guide](wiki/Basic-Modes-Guide)
  6. [Advanced Modes Guide](wiki/Advanced-Modes-Guide)

**Extending RDN-Boost**
  1. [Knowledge-based Probabilistic Logic Learning](wiki/Knowledge-based-Probabilistic-Logic-Learning)
  2. [Regression](wiki/Regression)

**Datasets**
  1. IMDB
  2. Cora
  3. uw_cse
  4. citeseer
  5. webkb
  6. toy_cancer
  7. Boston Housing