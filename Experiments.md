# Policy

* Model-free family
  * ✅ Vanilla $\pi(x_t)$: robust control, worst performance. 
  * Inference
    * Whole: 
      * 2️⃣ RNN $\pi(x_t, \dots, x_{t-T})$: no structure. Worse than RMA. 
    * Partial: 
      * ✅ RMA $\pi(x_t,\hat{z_t})$: good in none-OOD case. for OOD case: worse. 
  * Gradient
    * Whole: 
      * 1️⃣ MAML $\pi(x_t)$: for ordinary case: same or worse than vanilla. for OOD parameter and model mismatch case: better. 
    * Partial: 
      * 1️⃣ Evolution, inference, optimization, gradient, last layer, assemble $\pi(x_t, c)$: need less real-world data than MAML. 
  * _Combined_
    * 1️⃣ RMA (or expert) + Trainable $\hat{z}$ / last layer / Residue policy
  * Expert $\pi(x,e)$: best in none-OOD case. worse at 
* Model-based family
  * Basically the same as MFRL. 
  * But can introduce more prior information. 
  * 1️⃣ Model-based RMA: training on real-world data. 
* Oracle: 
  * Expert without model mismatch. 
  * PID, which can access all information. (including the force.)

# Matric
* Given none-OOD/OOD test case: performance. 
* Number of real-world data needed. 
* Final tracking error. 