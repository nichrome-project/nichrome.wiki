<p>Nichrome currently supports <a href="https://en.wikipedia.org/wiki/Maximum_a_posteriori_estimation">MAP</a> inference for MLN programs.
			Below is an example MLN program for the graph reachability problem, which we refer to as "graph.mln"
		</p>
		<pre>
// graph.mln
// Define the relations. The "*" means closed-world assumption holds for the specified relation. Otherwise, open-world assumption is applied.
*edge(node,node)
path(node,node)

// Reflexivity
path(n,n).
// If there is a edge from n1 to n2, and there is a path from n2 to n3, then there is a path from n1 to n3.
// This rule can also be written as
// !edge(n1,n2) v !path(n2,n3) v path(n1,n3)
edge(n1,n2),path(n2,n3) => path(n1,n3).

// Least-fix-point contraint. Do not derive unnecessary paths.
1 !path(n1,n2)</pre>
<p>
The file below ("graph.edb") is an input file which defines a graph a --> b --> c.
</p>
<pre>
// graph.edb
edge(a,b)
edge(b,c)
</pre>
<p>
To solve the graph reachability on the graph defined above, we run Nichrome using the command below:
<pre>
java -jar Nichrome.jar -conf Nichrome.conf -e graph.edb  -r result.txt  -i graph.mln -verbose 2 -solver lbxmcs  -lbxTimeout 18000 -lbxLimit 1 -printVio > log.txt
</pre>
Nichrome will output the result to "result.txt". Below is the content of it after runing the above command.
	</p>
<pre>
// 0 Optimum value: 3.0
// 1 The following variables should be set to true:
edge(a,b)
edge(b,c)
path(a,a)
path(b,b)
path(c,c)
path(b,c)
path(a,b)
path(a,c)

// 2 The following grounded clauses are not satified:
// 1.0: NOT path(a,a)
// 1.0: NOT path(b,b)
// 1.0: NOT path(c,c)
// 1.0: NOT path(b,c)
// 1.0: NOT path(a,b)
// 1.0: NOT path(a,c)
</pre>
<p>For details about the command options, please run "java -jar Nichrome.jar -help".</p>
	</div>
</div>