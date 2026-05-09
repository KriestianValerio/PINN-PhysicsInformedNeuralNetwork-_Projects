## Simple Physics Informed Neural Network Prediction 
Using three types of loss considerations:
 
 (1) Data loss (fit noisy data)
 
 (2) ODE loss: dh/dt = v0 - g * t
 
 (3) Initial condition loss: h(0) = h0

 I construct a synthetic data and make a PINN approach that outperforms basic predictions on noisy data
