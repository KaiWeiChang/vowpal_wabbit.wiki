The learning to search sub-system deals with problems that involve jointly predicting multiple mutual dependent output variables. To use the system, a developer has to define the search space as an imperative program (or use a predefined module in VW). Detailed usage  is described below. 

## Overview

### Joint Prediction
In joint prediction problems, the goal is creating good joint predictions. As an example, consider recognizing a
handwritten word where each character might be recognized in turn to understand the word. Here, it is commonly
observed that exposing information from related predictions (i.e. adjacent letters) aids individual predictions.
Furthermore, optimizing a joint loss function can improve the gracefulness of error recovery. 
Despite these advantages, it is empirically common to build independent predictors, because they are simpler to implement and faster to run. The goal of L2S sub-system is to make structured prediction algorithms as easy and fast as possible to program and to compute. Specifically, the L2S sub-system works as a compiler. A developer need only code desired test time behavior. Then, the compiler automatically translates the decoding function and labeled data into updates of the learning model, which learns to avoid compounding errors and makes a sequence of coherent decisions.

### System Architecture and Background
We first describe the system architecture in an abstract fashion. More details will be shown later. The system provides two library functions, `PREDICT(...)` and `LOSS(...)`. We explain the functionality of these two library functions using the following code for a part of speech tagger (or generic sequence labeler) under Hamming loss.

    Def MYRUN(X): % for sequence tagging, X: input sequence, Y: output
    1: Y ← []
    2: for t = 1 to LEN(X) do
    3: ref ← X[t].true_label
    4: Y[t] ← PREDICT(x=examples[t], y=ref , tag=t, condition=[1:t-1])
    5: LOSS(number of Y[t] != X[t].true_label)
    6: return Y

The algorithm takes as input a sequence of examples (e.g., words), and predicts the meaning of each element in
turn. The i-th prediction depends on previous predictions.  The function `PREDICT(...)` returns individual predictions based on x while `LOSS(...)` allows the declaration of an arbitrary loss for the point set of predictions. The
`LOSS(...)` function and the reference y inputted to `PREDICT(...)` are only used in the training phase and it has no effect in the test phase. This single library interface is sufficient for both testing and training, when augmented to include label “advice” from a training set as a reference decision (by the parameter y). This means that a developer only has to specify the desired test time behavior and gets training with minor additional decoration. As we mentioned, the underlying system works as a credit assignment compiler to translate the user-specified decoding function and labeled data into updates of the learning model. How can you learn a good PREDICT function given just an imperative program like Algorithm 1? It is essential to run the `MYRUN(...)` function many times, “trying out” different versions of `PREDICT(...)` to learn one that yields low `LOSS(...)`. Details can be found in the paper.

### References
For more information, please refer to the following tutorial and papers
* Tutorial: [Learning to Search](hunch.net/~l2s)
* L2s System - [A Credit Assignment Compiler for Joint Prediction](http://arxiv.org/pdf/1406.1837v5.pdf)
* L2S approach - [LOLS](http://www.jmlr.org/proceedings/papers/v37/changb15.pdf)
* L2S appraoch - [AggreVate](http://arxiv.org/abs/1406.5979)
* L2S approach - [Dagger](http://www.jmlr.org/proceedings/papers/v15/ross11a/ross11a.pdf)
* L2S approach - [Searn](http://hunch.net/~jl/projects/reductions/searn/searn.pdf)

## Command-Line Usage 
VW provides predefined structured prediction models for various applications, including sequential tagging, dependency parsing, and an entity-relation joint prediction task. 

Please see [this tutorial](l2s_command) for using the pre-defined structured prediction models. It also provides an overview of library support functions (e.g., predefined feature templates) and base learners (e.g., neural network learners). 

## Implementing Your Own Structured Prediction Model
- For implementing your own model using the C++ library, please see this [tutorial](l2s_implement_your_own_model)
- For python implementation, please see this [ipyhon notebook]()


### Implementation of MYRUN(x) for the sequntial tagging task
Now, let's look at an implementation of `MYRUN(x)` in VW for the sequential tagging tasks: [search_sequencetask.cc](https://github.com/JohnLangford/vowpal_wabbit/blob/master/vowpalwabbit/search_sequencetask.cc)
 
    1 void run(Search::search& sch, vector<example*>& ec)
    2 { Search::predictor P(sch, (ptag)0);
    3  for (size_t i=0; i<ec.size(); i++)
    4  { action oracle     = ec[i]->l.multi.label;
    5    size_t prediction = P.set_tag((ptag)i+1).set_input(*ec[i]).set_oracle(oracle).set_condition_range((ptag)i, sch.get_history_length(), 'p').predict();
    6    if (sch.output().good())
    7      sch.output() << sch.pretty_label((uint32_t)prediction) << ' ';
    8  }
    9 }

`Search::search&` is a reference to the environment variables.  `vector<example*>& ec` is a sequence of examples. The `PREDICT()` function is provided through a class `Search::predictor`. `(ptag)` is used to decorate calls to the `PREDICT()` function. This is especially useful for graphical models, where a tag is effectively the “name” of a particular variable in the graphical model. In line 4, oracle is the true label and is used as a reference for the prediction during the training. Line 5 calls the `PREDICT()` function and obtain a local prediction. Note that, we do not specify the loss function in the code because it is automatically enabled by a flag (see descriptions later).


