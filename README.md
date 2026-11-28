# Sounding Rocket Trajectory Simulation
2D trajectory simulation of the NASA Improved Orion sounding rocket in Python, with Mach-dependent drag and a standard-atmosphere model, compared against published flight data. 

## Goal
To create an accurate simulation of the flight path of the NASA Improved Orion Sounding Rocket in Python and return values for the rocket’s apogee, downrange, max speed, and flight time, as well as plots of the rocket’s altitude, speed, acceleration, and drag curve. 

## Model
Equations of Motion:
```math
\frac{dx}{dt} = v_x,\frac{dy}{dt} = v_y, \frac{dv_x}{dt} = \frac{T - D}{m}\,u_x, \frac{dv_y}{dt} = \frac{T - D}{m}\,u_y - g, v = \sqrt{v_x^2 + v_y^2}
```
Mass:
```math
m(t) = m0 - \int \dot{m} dt
```
Drag: 
```math
D = \tfrac{1}{2}\,\rho\,v^2\,A\,C_d
```
Speed of sound:
```math
a = \sqrt{\gamma\,R\,T_{\text{air}}}
```
Air density:
```math
\rho(y) = \rho_0\,e^{-y/H}
```

Parameters:
|Symbol|Meaning|Value|Units|
|---|---|---|---|
|g|Force of acceleration due to gravity|9.81|m/s^2|
|rho0|Air density at sea level|1.225|kg/m^3|
|H|Scale height|7500|m|
|gamma|Ratio of specific heats for air|1.4|unitless|
|R|Gas constant for air|287|J/(kg·K)|
|theta|Launch angle|85|degrees|
|d|Principal diameter of the rocket|0.3556|m|
|A|Frontal area of the rocket|0.099|m^2|
|m0|Total mass of the rocket|514|kg|
|m_fuel|Total propellant mass|290|kg|
|thrust1|Thrust during the boost phase|88,960|N|
|thrust2|Thrust during the sustain phase|17,790|N|
|t_switch|Time when the rocket switches from the boost phase to sustain phase|6|s|
|t_burn|Total burn time|24|s|
|mdot1|Fuel burn rate during boost phase|30.21|kg/s|
|mdot2|Fuel burn rate during sustain phase|6.04|kg/s|

<details>
  <summary> Drag coefficient vs. Mach number table</summary>
  
|Mach|Cd|
|---|---|
|0.0|0.61|
|0.2|0.61|
|0.4|0.62|
|0.6|0.64|
|0.7|0.66|
|0.8|0.71|
|0.9|0.81|
|0.95|0.91|
|1.0|1.04|
|1.05|1.11|
|1.1|1.14|
|1.2|1.11|
|1.4|1.04|
|1.6|0.96|
|2.0|0.84|
|2.5|0.74|
|3.0|0.68|
|3.5|0.63|
|4.0|0.60|
|5.0|0.56|
|6.0|0.52|
|7.0|0.51|
  
</details>

## Results
||Simulated Value|Published Value|Percent Error|
|---|---|---|---|
|Apogee(km)|104.5|~100|4.51%|
|Flight Time(s)|309.1|~300|3.03%|
|Downrange(km)|61.2|N/A|N/A|
|Max Speed(km/s)|1.36|N/A|N/A|

![Results](results.png)

[Full Technical Write-up](trajectorysimulationreport.pdf)

## Assumptions and Limitations
 - Point-mass model: no rotation or angle of attack
 - Constant thrust and burn rate within each phase
 - Constant specific impulse, constant scale height
 - Estimated drag coefficient, real values were not published
 - Simplified assumptions for air density and air temperature
 - No wind, non-rotating Earth

## How to Run
Open [`sounding_rocket_trajectory_simulation.ipynb`](sounding_rocket_trajectory_simulation.ipynb) in Google Colab and run all cells in order. Requires Python 3 with NumPy, SciPy, and Matplotlib.



## Acknowledgment
I developed this project with generative AI assistance, which I used to learn the underlying concepts, debug code, and review explanations. I wrote, ran, and verified the simulation myself.
