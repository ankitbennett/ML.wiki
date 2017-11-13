## Abstract
The classic machine learning procedure follows the scientific paradigm of induction and deduction. In the inductive step we learn the model from raw data (so called training set), and in the deductive step the model is applied to predict the behavior of new data. (Now ''prediction'' is used in vague sense, because the model itself - e.g. Bayesian network - can consist two kinds of propositions: hypothesis and evidence. We can predict the evidence (state of affairs), when the hypotheses is given, or search the most probable explanation, when some evidence is observed. Also the diagnosis of possible causes is probabilistic, i.e. ''prediction'', but both of these tasks are deductive use of the model.) 

## Introduction

**Inductive learning**

Inductive Learning is process of learning by example -- Where a system/machine tries to Introduce generalization by training data/observation.

**Given:**

Instance space X
Hypothesis space H
Training examples D of some target function f.
D = {hx1, f(x1)i, . . . hxn, f(xn)i}

**Determine:**
A hypothesis from H consistent with training examples D. 

**Analytic learning **
Analytical learning stems from the idea that when not enough training examples are provided, it may be possible to “replace” the “missing” examples by prior knowledge and deductive reasoning.

**Motivation for Analytic learning **
* Using prior knowledge and deductive reasoning to
* augment information given by trainings examples
* explanation-based learning
* Two variants: background-knowledge is or is not
* complete and correct
* Reach more accuracy with less examples

**Given:**
Instance space X
Hypothesis space H
Training examples D of some target function f.
D = {hx1, f(x1)i, . . . hxn, f(xn)i}
Domain theory B for explaining training examples

**Determine:**

A hypothesis from H consistent with both the training
examples D and domain theory B.
We say
B “explains” hx, f(x)i if x + B ⊢ f(x)
B is “consistent with” h if B ⊢ h

**Inductive and Analytical Learning**

***

Motivation
	Inductive Learning 	Analytical Learning
Goal 	Hypothesis fits data 	Hypothesis fits domain theory
Justification 	Statistical inference 	Deductive Inference
Advantages 	Requires little prior knowledge 	Learns from scarce data
Pitfalls 	Scarce data, incorrect bias 	Imperfect domain theory 


Inductive L. Analytical L.
Goal h fits data h fits domain th.
Justification statistical inference deductive inference
Advantages Little prior knowledge learns from scarce data
pitfalls scarce data, incorr. bias imperfect domain th.



## History/evolution of the approach with related work
Science courses are traditionally taught deductively. The instructor first teaches students relevant theory and mathematical models, then moves on to textbook exercises, and eventually—maybe—gets to real-world applications. Often the only motivation students have to learn the material, beyond grades, is the vague promise that it will be important later in the curriculum or in their careers. Failure to connect course content to the real world has repeatedly been shown to contribute to students leaving the sciences (Seymour and Hewitt 1997; Kardash and Wallace 2001).

A better way to motivate students is inductive teaching, in which the instructor begins by presenting students with a specific challenge, such as experimental data to interpret, a case study to analyze, or a complex real-world problem to solve. Students grappling with these challenges quickly recognize the need for facts, skills, and conceptual understanding, at which point the teacher provides instruction or helps students learn on their own. Bransford, Brown, and Cocking (2000) survey extensive neurological and psychological research that provides strong support for inductive teaching methods. The literature also demonstrates that inductive methods encourage students to adopt a deep approach to learning (Ramsden 2003; Norman and Schmidt 1992; Coles 1985) and that the challenges provided by inductive methods serve as precursors to intellectual development (Felder and Brent 2004).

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
* A theory and methodology of inductive learning
http://www.sciencedirect.com/science/article/pii/0004370283900164

* Inductive learning algorithms and representations for text categorization
https://dl.acm.org/citation.cfm?id=288651

* Class-dependent discretization for inductive learning from continuous and mixed-mode data
http://ieeexplore.ieee.org/abstract/document/391407/

* Machine learning in automated text categorization
https://dl.acm.org/citation.cfm?id=505283

* Collaborative Learning: Cognitive and Computational Approaches. Advances in Learning and Instruction Series.
https://eric.ed.gov/?id=ED437928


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