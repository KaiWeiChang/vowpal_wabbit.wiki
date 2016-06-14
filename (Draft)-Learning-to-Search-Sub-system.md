The learning to search sub-system deals with problems that involve jointly predicting multiple mutual dependent output variables. To use the system, a developer has to define the search space as an imperative program (or use a predefined module in VW). Detailed usage  is described below. 

### References
For more information, please refer to the following tutorial and papers
* Tutorial: [Learning to Search](hunch.net/~l2s)
* L2s System - [A Credit Assignment Compiler for Joint Prediction](http://arxiv.org/pdf/1406.1837v5.pdf)
* L2S approach - [LOLS](http://www.jmlr.org/proceedings/papers/v37/changb15.pdf)
* L2S appraoch - [AggreVate](http://arxiv.org/abs/1406.5979)
* L2S approach - [Dagger](http://www.jmlr.org/proceedings/papers/v15/ross11a/ross11a.pdf)
* L2S approach - [Searn](http://hunch.net/~jl/projects/reductions/searn/searn.pdf)

### Joint Prediction
In joint prediction problems, the goal is creating good joint predictions. As an example, consider recognizing a
handwritten word where each character might be recognized in turn to understand the word. Here, it is commonly
observed that exposing information from related predictions (i.e. adjacent letters) aids individual predictions.
Furthermore, optimizing a joint loss function can improve the gracefulness of error recovery. 
Despite these advantages, it is empirically common to build independent predictors, because they are simpler to implement and faster to run. The goal of L2S sub-system is to make structured prediction algorithms as easy and fast as possible to program and to compute. Specifically, the L2S sub-system works as a compiler. A developer need only code desired test time behavior. Then, the compiler automatically translates the decoding function and labeled data into updates of the learning model, which learns to avoid compounding errors and makes a sequence of coherent decisions.

### System Architecture
The system provides two library functions, PREDICT(...) and LOSS(...). We explain the functionality of these two library functions using the following code for a part of speech tagger (or generic sequence labeler) under Hamming loss.

    void run(Search::search& sch, vector<example*>& ec)
    { Search::predictor P(sch, (ptag)0);
      for (size_t i=0; i<ec.size(); i++)
      { action oracle     = ec[i]->l.multi.label;
        size_t prediction = P.set_tag((ptag)i+1).set_input(*ec[i]).set_oracle(oracle).set_condition_range((ptag)i, sch.get_history_length(), 'p').predict();

        if (sch.output().good())
          sch.output() << sch.pretty_label((uint32_t)prediction) << ' ';
      }
    }



We first describe the proposed programmable joint prediction paradigm. Algorithm 1 shows sample
code for a part of speech tagger (or generic sequence labeler) under Hamming loss. The algorithm
takes as input a sequence of examples (e.g., words), and predicts the meaning of each element in
turn. The ith prediction depends on previous predictions.3
It uses two underlying library functions,
PREDICT(...) and LOSS(...). The function PREDICT(...) returns individual predictions based on x
while LOSS(...) allows the declaration of an arbitrary loss for the point set of predictions. The
LOSS(...) function and the reference y inputted to PREDICT(...) are only used in the training phase
and it has no effect in the test phase. Surprisingly, this single library interface is sufficient for both
testing and training, when augmented to include label “advice” from a training set as a reference
decision (by the parameter y). This means that a developer only has to specify the desired test time
behavior and gets training with minor additional decoration. The underlying system works as a
credit assignment compiler to translate the user-specified decoding function and labeled data into
updates of the learning model.
How can you learn a good PREDICT function given just an imperative program like Algorithm 1?
In the following, we show that it is essential to run the MYRUN(...) function (e.g., Algorithm 1)
many times, “trying out” different versions of PREDICT(...) to learn one that yields low LOSS(...).
We begin with formal definitions of joint prediction and a search space.



The function PREDICT(...) returns individual predictions, and the LOSS(...) allows the declaration of an arbitrary loss
for the point set of predictions. The LOSS(...) function is used for facilitating training and has no effect in the test
phase. The underlying system works as a credit assignment compiler 
Algorithm 1 shows a sequence labeling implementation un-
der this library. The algorithm takes as input a sequence of
examples (e.g., words), and predicts the meaning of each
element in turn. The ith prediction depends on previous
predictions.5 Surprisingly, this single library interface is
sufﬁcient for both testing and training, when augmented
to include label “advice” from a training set as a reference
decision (by the parameter ref). This means that a devel-
oper needs only code desired test time behavior and gets
training with minor additional decoration. The question
that arises is how to learn a good PREDICT function given
just an imperative program like Algorithm 1. We will show
later that it is essentially to run the MYRUN(...) (Algorithm
1) function many times, “trying out” different versions of
PREDICT in order to learn one that yields low LOSS.
The underlying algorithms behind these library functions
are search-based structured prediction methods such as
Searn (Daumé III et al., 2009), DAgger (Ross et al., 2011),
AggreVaTe (Ross and Bagnell, 2014) or LOLS (Chang
et al., 2015b). These approaches solve structured predic-
tion problems by (1) decomposing the production of the
structured output in terms of an explicit search space (we
will show later how programs like Algorithm 1 deﬁne the
search space); and (2) learning hypotheses that control
a policy that traverse this search space with the goal to
achieve the minimal loss. These have formal correctness
guarantees which differ qualitatively from graphical mod-
els such as the conditional log loss guarantees in CRFs.

