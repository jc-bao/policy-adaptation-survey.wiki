# Drone environment

There are two kinds of uncertainty in the environment. 

## Settings

* Parameter Uncertainty (none-OOD)
  * Low frequency: Mass, damping ratio
  * High frequency: period force. 
* Model Uncertainty (OOD)
  * Unexpected force. $f(x, u, w)$\ (emulate the real world case. )

## Training and testing

* Training time: randomize physical parameters
* Test time: wider range of physical parameters + Unmodelable force. 
  * Case 1: same with training in "simulation"
  * Case 2: with a wider range of parameters. 
  * Case 3: with unmodelable force. 
  * Case 4: 2+3