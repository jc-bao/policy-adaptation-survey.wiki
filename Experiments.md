# Policy

* Model-free family
  * Vanilla $\pi(x_t)$: robust control, worst performance. 
  * Inference
    * Whole: 
      * RNN $\pi(x_t, \dots, x_{t-T})$
    * Partial: 
      * RMA $\pi(x_t,\hat{z_t})$
  * Gradient
    * Whole: 
      * MAML $\pi(x_t)$
    * Partial: 
      * Evolution, inference, optimization, gradient $\pi(x_t, c)$
  * Combined
  * Expert $\pi(x,e)$
* Model-based family
  * Vanilla: 
  * Inference
    * Whole: 
    * Partial: 
  * Gradient
    * Whole: 
      * MB-MAML
    * Partial: 
      * Neural-fly family. 
  * Combined
  * Expert

# Matric

* Number of real-world data needed. 
* Final tracking error. 