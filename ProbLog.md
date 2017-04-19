[ProbLog](https://dtai.cs.kuleuven.be/problog/index.html) is a _probabilistic_ version of Prolog. A ProbLog program defines a _**distribution**_ over logic programs by specifying for each clause the probability that it belongs to a randomly sampled program, and these probabilities are mutually independent. 

```
// an example of ProbLog program
1.0: likes(X,Y):- friendof(X,Y). 
0.8: likes(X,Y):- friendof(X,Z), likes(Z,Y). 
0.5: friendof(john,mary). 
0.5: friendof(mary,pedro). 
0.5: friendof(mary,tom). 
0.5: friendof(pedro,tom).
```
The above ProbLog program describes a distribution over 64 (2^6) logic programs, one of which could be as follows:
```
// the probability of this program
// 1.0 * (1-0.8) * 0.5 * 0.5 * (1-0.5) * (1-0.5) = 0.0125
likes(X,Y):- friendof(X,Y).
friendof(john,mary).
friendof(mary,pedro).
```

The semantics of ProbLog is then defined by the success probability of a query, which corresponds to the probability that the query succeeds in a randomly sampled program. That is, the sum of probabilities of programs in which the query can be derived, e.g.
```
// the success probability of query likes(john,tom): 
P({r1,r2,r3,r5}) + P({r1,r2,r3,r5,r6}) + P({r1,r2,r3,r4,r5}) + P({r1,r2,r3,r4,r6}) + P({r1,r2,r3,r4,r5,r6}) = 0.25
// where {..ri..} represents a program, which contains the i-th rule of the original ProbLog program
```
The success probability of ProbLog queries can be computed using a reduction to a _monotone DNF formula_, whose probability can then be determined using _BDDs_. An approximation algorithm is to combine _iterative deepening_ search with BDD.

# ProbLog2
ProbLog2 is closer in spirit to the work on graphical models and Statistical Relational Learning (like Markov Logic).
Compared with ProbLog, it focusses on different tasks, namely computing marginal probabilities and the probability of evidence, as well as learning from interpretations. ProbLog2 consists of a number of relatively loosely-coupled components, which are existing state-of-the-art programs from Answer Set Programming community and Markov Logic Network community.