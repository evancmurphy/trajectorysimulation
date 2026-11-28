# trajectorysimulation
2D trajectory simulation of a two-phase sounding rocket in Python, with Mach-dependent drag and a standard-atmosphere model, compared against published flight data. 

## **Goal:**
To create an accurate simulation of the flight path of the NASA Improved Orion Sounding Rocket in Python and return values for the rocket’s apogee, downrange, max speed, and flight time, as well as plots of the rocket’s altitude, speed, acceleration, and drag curve. 

## **Model:**

```math
\begin{aligned}
\frac{dx}{dt} &= v_x, \\
\frac{dy}{dt} &= v_y, \\
\frac{dv_x}{dt} &= \frac{T - D}{m}\,u_x, \\
\frac{dv_y}{dt} &= \frac{T - D}{m}\,u_y - g, \\
u_x &= \frac{v_x}{v}, \\
u_y &= \frac{v_y}{v}, \\
v &= \sqrt{v_x^2 + v_y^2}
\end{aligned}
```

```math
\begin{aligned}
T(t) &=
\begin{cases}
T_1 & 0 \le t < t_s \\
T_2 & t_s \le t < t_b \\
0 & t \ge t_b
\end{cases}, \\
m(t) &=
\begin{cases}
m_0 - \dot{m}_1 t & 0 \le t < t_s \\
m_0 - \dot{m}_1 t_s - \dot{m}_2 (t - t_s) & t_s \le t < t_b \\
m_0 - m_p & t \ge t_b
\end{cases}, \\
\dot{m}_2 &= \frac{m_p}{r\,t_s + (t_b - t_s)}, \\
\dot{m}_1 &= r\,\dot{m}_2
\end{aligned}
```

```math
D = \tfrac{1}{2}\,\rho\,C_d(M)\,A\,v^2, \quad M = \frac{v}{a}
```

```math
a = \sqrt{\gamma\,R\,T_{\text{air}}}
```

```math
\rho(y) = \rho_0\,e^{-y/H}
```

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

