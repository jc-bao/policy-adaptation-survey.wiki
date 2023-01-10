# Policy

* Model-free family
  * ✅ Vanilla $\pi(x_t)$: robust control, worst performance. 
  * Inference
    * Whole: 
      * 2️⃣ RNN $\pi(x_t, \dots, x_{t-T})$: no structure. 
    * Partial: 
      * ✅ RMA $\pi(x_t,\hat{z_t})$: comparable to 
  * Gradient
    * Whole: 
      * 1️⃣ MAML $\pi(x_t)$
    * Partial: 
      * 1️⃣  Evolution, inference, optimization, gradient, assemble $\pi(x_t, c)$
  * _Combined_
    * 1️⃣  RMA + Trainable $\hat{z}$ / last layer / Residue policy
  * Expert $\pi(x,e)$
* Model-based family
  * Basically the same as MFRL. 
  * But can introduce more prior information. 
  * 1️⃣ Model-based RMA: training on real-world data. 
* Oracle: PID, which can access all information. (including the force.)

# Matric

* Number of real-world data needed. 
* Final tracking error. 