# trajectorysimulation
2D trajectory simulation of a two-phase sounding rocket in Python, with Mach-dependent drag and a standard-atmosphere model, compared against published flight data. 

## **Goal:**
To create an accurate simulation of the flight path of the NASA Improved Orion Sounding Rocket in Python and return values for the rocket’s apogee, downrange, max speed, and flight time, as well as plots of the rocket’s altitude, speed, acceleration, and drag curve. 

## **Model:**

Equations of Motion:
Thrust and Mass:
Air Density Approximation: 
Speed of Sound: 
Drag:

**Parameters:**
|Symbol|Meaning|Value|Units|
|---|---|---|---|
|g|Force of acceleration due to gravity|9.81|m/s^2|
|rho0|Air density at sea level|1.225|kg/m^3|
|H|Scale height|7500|m|
|gamma|Ratio of specific heats for air|1.4|unitless|
|R|Gas constant for air|287|J/(kg*K)
|theta|Launch angle|1.48|radians|
|d|Principal diameter of the rocket|0.3556|m|
|A|Frontal area of the rocket|0.099|m^2|
|m0|Total mass of the rocket|514|kg|
|m_fuel|Total propellant mass|290|kg|
|thrust1|Thrust during the boost phase|88,960|N|
|thrust2|Thrust during the sustain phase|17,790|N|
|t_switch|Time when the rocket switches from the boost phase to sustain phase|6|s|
|t_burn|Total burn time|24|s|

