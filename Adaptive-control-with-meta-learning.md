This is a basic overview of meta-learning for adaptive control. 
The question we want to answer here is: 
> Which scenario is most suitable for gradient-based meta-RL-based adaptive control? 

> Evaluation matrics: sample efficiency, final performance, performance in OOD/none-OOD case. 

> Possible uncertainty: model mismatch, parameter uncertainty. 

* [Original MAML paper](https://arxiv.org/abs/1703.03400) [🐙Code](https://github.com/tristandeleu/pytorch-maml-rl)
  * Task: running in different directions -> **Discrete task with different reward.**
  * Approach: classic gradient-based meta-learning
  * Contribution: first paper. 
  * Limitation: 1) discrete task. 2) not using the environment parameters
* [Deep Online Learning via Meta-Learning](https://arxiv.org/abs/1812.07671)
  * Task: 1) changing environment parameters: running in different slopes, malfunction of different models. -> need to identify the environmental parameters and avoid overfitting during the online adaptation 2) **environment changes with different frequencies**: malfunction of the randomly chosen motor given a period. 
  * Approach: Chinese restaurant process to automatically maintain a set of policies during the test. (training procedure is the same as MAML)
  * Contribution: 1) compared with k-shot adaptation: more expressive. 2) compare with continuous learning: less prone to overfitting to a single task. 
  * Limitation: 1) small margin. 2) not compare with the RMA series work. (i.e. not using the knowledge of changing parameters of the environment. )
* [Meta strategy optimization](https://arxiv.org/abs/1909.12995) [🐙Code](https://github.com/VincentYu68/policy_transfer)
  * Task: **model mismatch**, dynamic change, the environment changes: weakened motor, motor offset, carrying objects, sim2real, slope angle changes. 
  * Approach: 1) training: choose the best context variable $c$, then optimize the policy given that task. 2) testing: optimize context variable $c$ with random optimization. 
  * Contribution: 1) compared with direct projection: more expressive. 2) using a lower dimensional embedding to control a policy. 
  * Limitation: not using physical parameters. Just like low-dimensional meta-learning. 
* [Neural-fly](https://arxiv.org/abs/2205.06908) [🐙Code](https://github.com/aerorobotics/neural-fly)
  * Task: Quadcopter control in winds -> **Complex model.**
  * Approach: learnable residue dynamic + model-based. 
  * Contribution: the residue model meta-learning framework. (basis function+rubustness guarantee)
  * Limitation: 15min real-world data. 
* [Flight with suspended payloads](https://arxiv.org/abs/2004.11345)   [🐙Code](https://github.com/suneelbelkhale/model-based-meta-rl-for-flight)   [🐙related code](https://github.com/quanvuong/handful-of-trials-pytorch)
  * Task: transporting suspended payloads. The payload weight might change. -> **Dynamic model uncertainty.**
  * Approach: 1) latent dynamic variable: inference with data. 
  * Contribution: argument MBRL with stochastic latent variable. 
  * Limitation: human collected data; limited expressive capability. 
* [Evolutionary Meta-Learning](https://arxiv.org/abs/2003.01239) [🐙Code](https://github.com/google-research/google-research/tree/master/es_maml)
  * Task: sim2real -> **model mismatch, noise**. Altered payload, slippery ground.
  * Approach: 1) Batch Hill-Climbing adaptation operator. (Gaussian perturbation in the evolutionary algorithm. ) -> noise tolerance. 2) evolutionary strategy for meta-learning. 
  * Contribution: 1) non-differentiable, noise-tolerant adaptation operator. 2) real robot. 3) compared with the gradient-based method: 
  * Limitation: 1) 150s adaptation data. 2) not continuous gradient. 