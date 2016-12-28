## BoostSRL Basics Part 3: "Basic Usage Parameters"

By: Tushar Khot, Sriraam Natarajan

[Previous Page](File-Structure) - [Wiki](Home) - [Next Page](Advanced-Usage-Parameters)

---

Note that this is for learning a RDN. The basic version boosts a single conditional relational probability distribution. 

Simple Usage

  java -cp WILL.jar edu.wisc.cs.Boosting.RDN.RunBoostedRDN [Args]


Args

Usage:
    -l : Use this flag, if you want to enable learning.

    -i : Use this flag, if you want to enable inference.

    -noBoost : Use this flag, if you do not want to use Boosting (i.e., learns a single relational regression tree).

    -train <Training directory> : Path to the training directory in predicate logic format.

    -test <Testing directory> : Path to the testing directory in predicate logic format format.
   
    -model <Model directory> : Path to the directory with the
           stored models[or where they will be stored]. Default
           location: "Training directory"/models

    -target <target predicates> : Comma separated list of
            predicates that need to be learned/inferred.

    -trees <Number of trees>: Number of Boosting trees. Default: 20.
            Ignored if noBoost is set.

    -step <Step Length>: Default step length for functional
          gradient. Default: 1.

    -modelSuffix <suffix> All the trees/models are saved with this 
          suffix appended to the filenames.

    -aucJarPath <path to auc.jar>. If this is not set correctly, 
                 AUC values are not computed.

    -testNegPosRatio <Negative/Positive ratio>: Ratio of
                     negatives to positive for testing. Default: 2.
                     Set to -1 to disable sampling.  
    