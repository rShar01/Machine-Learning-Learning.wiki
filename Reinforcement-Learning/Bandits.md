# Bandits

For simplicity, we start the section on bandits with a non-associative problem (situation independent). The algorithm is given $k$ options and tasked with finding the best one. In this scenario, "actions" that our algorithm can take are stationary choices between the $k$ options. The problem: our algorithm intially does not know the outcome of any action. It must use exploration to find and optimize its choices. We will call this algorithm the "bandit".

Let $A_t$ denote the action taken at time $t$ and $R_t$ be the reward from that action. The value of any action $a$ is the expected reward from choosing a: $\mathbb{E}[R_t | A_t = a]$ which we denote at $q*$. Since the bandit does not know what $q*$ actually is, it can only hope to estimate the the value of $a$, we call this estimate $Q(a)$. 

One way of estimating the value of an action is through average reward. By the law of large numbers, we can assume that $Q_t(a)$ converges to $q*(a)$ as the number of samples reaches $\infty$. More percisely:
$$Q_t(a) = \frac{\sum\_{i=1}^{t-1} R_i \cdot I(A_i = a)}{\sum\_{i=1}^{t-1}I(A_i = a)}$$ Where $I(X=x)$ is the indicator function, returning 1 when the label matches (X=x) and 0 otherwise. If we have not yet chosen action $a$, we set $Q_t(a)$ to some default value.

Therefore, the simplist rule a bandit may use is to greedily select the best action: $A_t = \text{argmax}_a Q_t(a)$.


## Exploration
The problem with the above bandit is that it may never find an optimal policy. Suppose we have a non-associate problem with each reward following a normal distribution. Say there exists some optimal choice $c$, and that our bandit was exteremely unlucky with our initial sampling - getting very low rewards for $c$ and large rewards for some other choice $p$. In this scenario, the bandit would be making poor greedy selections. Our naive rule would continue to sample from a worse distribution, being unable to recover from it's bad initial sampling as all rewards are weighed the same. 


To fix this problem we introduce the $\epsilon$-greedy rule. Rather than *always* choosing the best option, we will sometimes choose a random action with probability $\epsilon$. With this rule, every action will have the chance to be sampled evetually, an infinite number of times as $n\rightarrow\infty$ ensuring that all $Q(a)$ will converge to their $q*(a)$.

Asymptotically, this will find the best rule with certainty. In practice, it is much harder to guarentee.

### Choice of $\epsilon$
With larger choices of $\epsilon$, we find that our bandit will explore more often. This is good at the start and intermediate periods of the algorithm - we want the bandit to sample and approxiate $q*(a)$. However, as time progresses, the larger $\epsilon$ may be disadvantageous. In a stationary environment, the distributions and expected reward does not change. Thus, after the bandit finds the true best action, we would prefer if it *only* chose that action. However, with larger $\epsilon$, the bandit will continute to make suboptimal choices.

With small $\epsilon$, it will take longer for $Q(a)$ to converge to $q*(a)$ as we are exploring less. The benefit of smaller $\epsilon$ is that our bandit will not often choose randomly after it finds the optimal action. 

A potential workaround is to decay our value of $\epsilon$ over time, the specifics of "how to decay" varies depending on the application, the reward distributions, and the noise.
- Noiser examples require more exploration to overcome the variance
- Rewards with no variance require little to no exploration


In a more general case where the environment is non-associative (non-stationary), exploration is required to adapt to changes in our greedy selection.