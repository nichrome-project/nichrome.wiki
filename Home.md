There are many related languages and tools developed in recent years.

Languages
* [Probabilistic C](http://www.robots.ox.ac.uk/~brooks/probabilistic-c/)
* [Probabilistic Prolog](https://dtai.cs.kuleuven.be/problog/index.html)
* [Markov Logic](http://alchemy.cs.washington.edu/papers/)
* [Bayesian Logic](http://bayesianlogic.github.io/)
* [Probabilistic Soft Logic](http://psl.linqs.org/)
* [Church](http://projects.csail.mit.edu/church/wiki/Church)
* [PRISM](http://rjida.meijo-u.ac.jp/prism/)
* [VentureScript](http://probcomp.csail.mit.edu/venture/index.html)
* (Datalog related) [LogiQL](https://developer.logicblox.com/playground/)
* (Datalog related) [Semmle QL](https://semmle.com/products/semmle-ql/)
* (Datalog related) [Datomic](http://www.datomic.com/)

Tools
* ProbLog (2007) / [ProbLog2](https://dtai.cs.kuleuven.be/problog/index.html#download) (2015)
* [Alchemy](http://alchemy.cs.washington.edu) (2006 ~ 2012)
* [Tuffy](http://i.stanford.edu/hazy/tuffy/) (2011 ~ 2014)
* [DeepDive](http://deepdive.stanford.edu/) (2013 ~ )
* [Weighted First-Order Model Counting](https://dtai.cs.kuleuven.be/software/wfomc/)
* [Dimple](http://dimple.probprog.org/)
* [ProbCog](https://github.com/opcode81/ProbCog/wiki)
* [Venture](http://probcomp.csail.mit.edu/venture/index.html)



Other related work
* http://probabilistic-programming.org/wiki/Home

Note from Molham Aref (TODO):

MLN implemented with IP solver and MLN implemented with partitioning

I'm sending you the link to two of the projects I mentioned. The first is to RockIt, an MLN system where MAP inference is implemented via integer programming (https://code.google.com/p/rockit/) and the second is a link to a paper that describes how MLN's can be partitioned into smaller problems that where grounding and inference can be parallelized (https://people.mpi-inf.mpg.de/~rgemulla/publications/beedkar13pmln.pdf)

Here is one more based in IP:  https://code.google.com/p/thebeast/