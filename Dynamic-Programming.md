## Reading

* [Dynamic programming](https://en.wikipedia.org/wiki/Dynamic_programming).
* [Tower of Hanoi](https://en.wikipedia.org/wiki/Tower_of_Hanoi).
* [Longest common subsequence](https://en.wikipedia.org/wiki/Longest_common_subsequence_problem).
* [Knapsack problem](https://en.wikipedia.org/wiki/Knapsack_problem).

## Exercise

* [Source codes](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic).
* [Unit tests](../tree/master/src/test/java/edu/emory/mathcs/cs323/dynamic).

## Quiz

* For each k, how many times are the following methods called recursively?
 * [`RHanoi#solve(List<String> int, char, char, char)`](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/hanoi/RHanoi.java).
 * [`DHanoi#solve(List<String>, int, char, char, char, Map<String,int[]>)`](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/hanoi/DHanoi.java).
* Is there any clear pattern between k and the number of the method calls in each class?  Explain the pattern if there is one.
* Write a report about your findings and save it as `quiz5.pdf`.
* Submit `quiz5.pdf`: https://canvas.emory.edu/courses/32845/assignments/80855