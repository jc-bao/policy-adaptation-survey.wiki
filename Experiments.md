# Policy

* Model-free family
  * Vanilla $\pi(x_t)$: robust control, worst performance. 
  * Inference
    * Whole: 
      * RNN $\pi(x_t, \dots, x_{t-T})$: no structure. 
    * Partial: 
      * RMA $\pi(x_t,\hat{z_t})$: comparable to 
  * Gradient
    * Whole: 
      * MAML $\pi(x_t)$
    * Partial: 
      * Evolution, inference, optimization, gradient, assemble $\pi(x_t, c)$
  * _Combined_
    * RMA + Trainable $\hat{z}$ / last layer / Residue policy
  * Expert $\pi(x,e)$
* Model-based family
  * Basically the same as MFRL. 
  * But can introduce more prior information. 
* Oracle: PID which can access to all information. (including the force.)

# Matric

* Number of real-world data needed. 
* Final tracking error. 