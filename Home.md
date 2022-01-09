Welcome to the Linear-Control-System wiki!

File description-

samrudhup/Linear-Control-System/Step response/CAR-
Consider a car, and let’s call Hvθ(s) be the transfer function from the throttle angle command θ to the speed v. The throttle angle can vary between 0 and 43◦. The car is taken onto a test track and the engine is started. Starting from rest, the driver floors the gas pedal and holds it there. After a few seconds, the speed of the car reaches 120 mph and stays there. A table of speed vs time from the measurements during the test are assumed; where t = 0 corresponds to the time when the driver floors the gas pedal. Note that the throttle angle reaches its maximum value when the gas pedal is floored. The transfer function was estimated and a plot of predicted vs realistic speed is presented.


samrudhup/Linear-Control-System/Step response/Lead Controller-
Design of a stable lead controller for a plant P(s)=2/(s2 +0.1s+5) with the steady state error within ±10% of the magnitude of the reference.


samrudhup/Linear-Control-System/Step response/Noisy Step Response-
Finding the best low order transfer function for an observed data. (The data used are in file NoisyStepResponse(a) and NoisyStepResponse(b)).

samrudhup/Linear-Control-System/Step response/PID controller-
Design of stable PID-class controller with with 0 steady state tracking error for plant with the transfer function G(s) = 2 /(s2 +2s+5).


samrudhup/Linear-Control-System/Step response/Simulink model-
Simulink model to compute the output of the plant P (s) = 2s − 10 (s+2)(s2 +4s+5)
in response to the input u(t) = sin(2t) + sin(10t + π/3) + n(t), where n(t) is a Gaussian random noise signal with mean 0 and standard deviation 1, for t = 0 to t = 100.

