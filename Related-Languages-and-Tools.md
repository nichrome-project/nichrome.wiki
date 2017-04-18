# ProbLog
Pro**b**Log is a _probabilistic_ version of Prolog. Each logical rule is attached with some probability, which is the likelihood of belonging to a randomly sampled program. Probabilities are mutually independent. 

The semantics of ProbLog is then defined by the success probability of a query, which corresponds to the probability that the query succeeds in a randomly sampled program. The success probability of ProbLog queries can be computed using a reduction to a _monotone DNF formula_, whose probability can then be determined using _BDDs_.