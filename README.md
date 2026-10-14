Topological priors derived from the graph structure of discrete environments
have been shown to accelerate learning in deterministic, fully observable
control tasks. Whether these priors remain effective when transitions are
stochastic or observations are partial is an open empirical question with
direct consequences for deploying graph-based reinforcement learning in noisy,
real-world settings. This work extends a graph-conditioned reinforcement
learning architecture with two orthogonal forms of uncertainty: action-failure
noise parameterised by a failure probability $\pfail$, and partial
observability implemented as a masked local observation of Chebyshev radius
one. Two compensation mechanisms are introduced: a recursive Bayesian belief
tracker that maintains a probability distribution over the hidden state via the
transition tensor $T(s' \mid s, a)$, and a fixed-length history-window feature
vector that augments the graph embedding with short-term observational memory.
The agent operates on a fused feature vector combining the belief-weighted
spectral embedding of the maze graph, the history window, and the belief
entropy, and learns a linear temporal-difference value function over these
features. Four configurations are evaluated: deterministic/fully observable
(Det/Full), stochastic/fully observable (Stoch/Full), deterministic/partially
observable (Det/Local), and stochastic/partially observable (Stoch/Local).
Experimental results on a $10 \times 10$ maze with $71$ navigable states and
diameter $18$ establish that action-failure noise of $\pfail = 0.2$ inflates
the converged step count from $20.9$ to $28.8$ while preserving a $100\%$
success rate, corresponding to a $+7.9$-step penalty that is well explained by
the theoretical cost of uniform action replacement. The belief tracker's
entropy diagnostic and the partially observable configurations reveal the
regime in which the topological prior absorbs uncertainty versus where it
requires additional representational support. The findings suggest that
graph-derived priors are conditionally robust: they remain informative under
moderate action noise but their advantage narrows as the observation mask
increases, motivating uncertainty-aware graph encoders as future work.
