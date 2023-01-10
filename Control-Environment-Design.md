# Drone environment

There are two kinds of uncertainty in the environment. 

* Parameter Uncertainty (none-OOD)
  * Low frequency: Mass, damping ratio
  * High frequency: period force. 
* Model Uncertainty (OOD)
  * Unexpected force. $f(x, u, w)$

* Training time: randomize physical parameters
* Test time: wider range of physical parameters + Unmodelable force. 