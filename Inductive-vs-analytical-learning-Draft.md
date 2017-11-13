## Abstract
## Introduction
## History/evolution of the approach with related work
## Algorithm with mathematical notations and diagram
**KBANN**

The Knowledge-Based Artificial Neural Network (KBANN) algorithm uses prior knowledge to derive hypothesis from which to begin search.It first constructs a ANN that classifies every instance as the domain theory would.

**KBANN Algorithm**

_KBANN(domainTheory, trainingExamples)_
_DomainTheory: set of propositional non-recursive Horn clauses _

1. for each instance attribute create a network input.
2. for each Horn clause in DomainTheory, create a network unit 
3. Connect inputs to attributes tested by antecedents.
4. Each non-negated antecedent gets a weight W. 
5. Each negated antecedent gets a weight -W 
6. Threshold weight is -(n - .5), where n is the number of non-negated antecedents. 
7. Make all other connections between layers, giving these very low weights. 
8. Apply Backpropagation using training Examples

**KBANN Example**
Cup ← Stable, Liftable, OpenVessel

Stable ← BottomIsFlat

Liftable ← Graspable, Light

Graspable ← HasHandle

OpenVessel ← HasConcavity, ConcavityPointsUp 


## Example problem with the solution
## Applications
## Discussion
## Landmark research papers in the topic
## Resources 
**Books**
* Machine Learning: Fundamental Algorithms for Supervised and Unsupervised Learning With Real-World Applications by _Joshua Chapmann_
* Machine Learning: An Introduction To Supervised & Unsupervised Learning Algorithms
by _Michael Colins_
* Markov Models Supervised and Unsupervised Machine Learning: Mastering Data Science & Python
by _William Sullivan_
* Machine Learning for Absolute Beginners: A Plain English Introduction Paperback
by _Oliver Theobald _

**Code:**

* https://github.com/michaelimstepf/supervised-learning.git

**Relevant Software**
* Weka: https://www.cs.waikato.ac.nz/ml/weka/
* Rattle GUI: https://cran.r-project.org/bin/windows/base/
* KNIME: https://www.knime.com/downloads
* Wolfram Alpha : https://www.wolframalpha.com/

**Tutorials:**
* https://pdfs.semanticscholar.org/61d0/e02d025635d7befc9fff9e9ee362289e0461.pdf
* https://link.springer.com/article/10.1007/BF00849079

**Video lectures:**
* https://www.youtube.com/watch?v=WYYe93__FpI
* https://www.youtube.com/watch?v=pqXASFHUfhs&t=130s
* https://www.youtube.com/watch?v=-RlLVQYhJt8
* https://youtu.be/EWmCkVfPnJ8

## References
1. https://link.springer.com/article/10.1007/BF00849079
2. http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.64.3240&rep=rep1&type=pdf
3. https://www.d.umn.edu/~rmaclin/cs5751/notes/Chapter12-6PerPage.pdf
4. KBANN paper, http://citeseer.nj.nec.com/towell94knowledgebased.html
4. TangentProp paper: http://research.microsoft.com/~patrice/PS/tang_prop.ps
6. EBNN pape: http://citeseer.nj.nec.com/mitchell92explanationbased.html
7. citeseer:pazzani92utility, http://citeseer.nj.nec.com/pazzani92utility.html

