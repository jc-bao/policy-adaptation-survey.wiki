This is a basic overview of meta-learning for adaptive control. 
The question we want to answer here is: 
> Which scenario is most suitable for gradient-based meta-RL-based adaptive control? 

> Evaluation matrics: sample efficiency, final performance, performance in OOD/none-OOD case. 

> Possible uncertainty: model mismatch, parameter uncertainty. 

# Overview of different approaches

* Model-based v.s. Model-free: 
  * MB: sample efficiency, real-world data
  * MF: better performance, less real-world data (leverage simulation)
  * We hope: to make policy learned in simulators adaptable in the real world. 
* Gradient-based meta-learning v.s. Inference-based meta-learning
  * Gradient: expressive
  * Inference: fast
  * We hope: to combine two approaches. 
* Update partial model v.s. update all
  * Partial: Theoretical guarantee, Sample efficiency 
  * Entire: Simple, Expressive
  * We hope: to update the entire policy in sim for performance and partial policy in real for sample efficiency. 

# Meta learning for adaptive control

## Gradient-based meta-learning

Update policy during the deployment. 

* Pros: More experssive
* Cons: Slow, more real-world data. 
* Approaches: 
  * Whole policy: MAML
  * Embedding: Suspended payload (inference), Evolutionary meta (evolution), Strategy optimization (random search), Neural-fly (linear combination. )

## Inference-based meta-learning

Not updating policy during the deployment. 

* Pros: fast, less real-world data. 
* Cons: sim2real gap
* Approaches: 
  * Whole policy: RNN policy
  * Embedding: RMA

# Related Papers

* [Original MAML paper](https://arxiv.org/abs/1703.03400) [🐙Code](https://github.com/tristandeleu/pytorch-maml-rl)
  * Task: running in different directions -> **Discrete task with different reward.**
  * Approach: classic gradient-based meta-learning
  * Contribution: first paper. 
  * Limitation: 1) discrete task. 2) not using the environment parameters. 3) only for reward changes. 
* [No-Reward Meta Learning](https://arxiv.org/pdf/1903.01063) [🐙Code](https://github.com/google-research/google-research/tree/master/norml)
  * Task: 1) point agent example with disoriented actions, 2) a cartpole with sensor bias, 3) a half-cheetah with wiring errors, remove observations. 
  * Approach: 1) meta-learned advantage function. -> no reward needed. 2) offset policy -> better exploration. $\theta_{\text{explore}}=\theta+\theta_{\text{offset}}$
  * Contribution: 1) works on dynamic changes between the task. (dynamic changes, sensor drift, missing reward function. )
  * Limitation: 1) 10 episodes 2) relatively simple test case. 
* [Linear Representation Meta-Reinforcement](https://arxiv.org/2101.04750)
  * Task: 1) Ant-Dir (reward, ant running to different directions. train: 75% directions. test: 25% directions. ) 2) Cheetah-Vel (reward, half cheetah running at different speeds. train: low speed, test: high speed. ) 3) Randomly to invert control joint. 4) random dynamic parameters. 
  * Approach: 1) linear network + adaptor network for last layer. 
  * Contribution: 1) better OOD performance 2) 8x sample efficiency. 
  * Limitation: 1) mimic a robust policy (policy dose not use extra information. )
* [MBRL Meta learning](https://arxiv.org/abs/1803.11347) [🐙Code](https://github.com/iclavera/learning_to_adapt)
  * Task: disable motor, terrain change, block physical properties -> **Environment parameters in OOD cases.**
  * Approach: MBRL + Meta RL 
  * Contribution: First MB Meta RL paper. 
  * Limitation: number of real-world data needed. 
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