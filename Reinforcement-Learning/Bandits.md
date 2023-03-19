# Bandits

For simplicity, we start the section on bandits with a non-associative problem (situation independent). The algorithm is given $k$ options and tasked with finding the best one. In this scenario, "actions" that our algorithm can take are stationary choices between the $k$ options. The problem: our algorithm intially does not know the outcome of any action. It must use exploration to find and optimize its choices. 

Let $A_t$ denote the action taken at time $t$ and $R_t$ be the reward from that action. The value of any action $a$ is the expected reward from choosing a: $ \mathbb{E}[R_t | A_t = a]$ which we denote at $q*$
