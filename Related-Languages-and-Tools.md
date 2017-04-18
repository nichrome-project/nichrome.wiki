# ProbLog
Pro**b**Log is a _probabilistic_ version of Prolog. A ProbLog program defines a _**distribution**_ over logic programs by specifying for each clause the probability that it belongs to a randomly sampled program, and these probabilities are mutually independent. 
For example, the following piece of code shows a ProbLog program, which describes the distribution over 64 (2^6) logic programs.

```
// an example of ProbLog program
1.0: likes(X,Y):- friendof(X,Y).
0.8: likes(X,Y):- friendof(X,Z), likes(Z,Y).
0.5: friendof(john,mary).
0.5: friendof(mary,pedro).
0.5: friendof(mary,tom).
0.5: friendof(pedro,tom).
```

The semantics of ProbLog is then defined by the success probability of a query, which corresponds to the probability that the query succeeds in a randomly sampled program. The success probability of ProbLog queries can be computed using a reduction to a _monotone DNF formula_, whose probability can then be determined using _BDDs_.