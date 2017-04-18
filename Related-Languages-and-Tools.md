# ProbLog
Pro**b**Log is a _probabilistic_ version of Prolog. A ProbLog program defines a _**distribution**_ over logic programs by specifying for each clause the probability that it belongs to a randomly sampled program, and these probabilities are mutually independent. 

```
// an example of ProbLog program
1.0: likes(X,Y):- friendof(X,Y). // r1
0.8: likes(X,Y):- friendof(X,Z), likes(Z,Y). //r2
0.5: friendof(john,mary). // r3
0.5: friendof(mary,pedro). // r4
0.5: friendof(mary,tom). // r5
0.5: friendof(pedro,tom). // r6
```
The above ProbLog program describes a distribution over 64 (2^6) logic programs.
```
// the probability of this program {r1,r3,r4}:
// 1.0 * (1-0.8) * 0.5 * 0.5 * (1-0.5) * (1-0.5) = 0.0125
likes(X,Y):- friendof(X,Y).
friendof(john,mary).
friendof(mary,pedro).
```

The semantics of ProbLog is then defined by the success probability of a query, which corresponds to the probability that the query succeeds in a randomly sampled program. The success probability of ProbLog queries can be computed using a reduction to a _monotone DNF formula_, whose probability can then be determined using _BDDs_.