---
updated_at: 2026-11-28T12:48:54.602-05:00
edited_seconds: 900
course: PHY180H1
tags:
  - PHY180H1
"Lecture #": 32
Lecture Date: 2026-11-23
Week:
---
Hub: [[PHY180 Hub]]
Previous: [[31 — SHM Analysis and Pendulums]]
Next: [[33 — Travelling and Transverse Waves]]
> [!quote] Recommended Reading 
> 15.5, 15.6 of University Physics
--- 
# Lecture Notes

---
# Pre-Lecture Notes
## Damped Oscillations
Recall our earlier differential equation pertaining to SHM: 
$$
\ddot{x} = -Cx \lor \frac{d^{2}x}{dt^{2}} = -Cx
$$
Note that this assumes that for some oscillation, this continues endlessly. In the real world, some other force normally exists to dampen the motion such that it eventually ceases. In the case in which we have a dampened system, we must now consider the following mechanical system. 

Assuming that a harmonic oscillator is provided by a spring force, and is affected by some damping force proportional to the velocity of the object, then: 
$$
ma = -bv - kx
$$
Where both of these act *opposite to* the direction of motion. Rewriting this in terms of a differential (specifically a Homogenous? second order differential?) then: 
$$
m\ddot{x} + b\dot{x} + kx = 0
$$
Or: 
$$
m\frac{d^{2}x}{dt^{2}} + b \frac{dx}{dt} + kx = 0
$$
Where the solution to this differential is given by the following: 
$$
x = A_{0}e^{-\frac{b}{2m}t}\cos(\omega t+\phi)
$$

Verification
Noting that $x$ is given by the following expression, then differentiating it twice gives us: 
$$
\begin{align}
x  & = A_{0}e^{-\frac{b}{2m}t}\cos(\omega t+\phi) \\
\dot{x} & = A_{0}\left( e^{\frac{-b}{2m}t}(-\omega\sin(\omega t +\phi)) + e^{\frac{-b}{2m}t}\left( -\frac{b}{2m} \right)\cos(\omega t+\phi) \right) \\
 & =A_{0}\left(-\omega e^{\frac{-b}{2m}t}\sin(\omega t+\phi) - \frac{e^{\frac{-b}{2m}t}b}{2m}\cos(\omega t+\phi)\right)  \\
& = A_{0}e^{\frac{-b}{2m}t}\left( -\omega \sin(\omega t+\phi) - \frac{b}{2m}\cos(\omega t+\phi) \right)\\
\ddot{x} & = A_{0}\left( -\omega^{2}e^{\frac{-b}{2m}t}\cos(\omega t+\phi) + \omega\frac{e^{\frac{-b}{2m}t}b}{2m}\sin(\omega t+\phi) + \omega \frac{e^{\frac{-b}{2m}t}b}{2m}\sin(\omega t+\phi)  + 
\frac{e^{\frac{-b}{2m}t}b^{2}}{4m^{2}} \cos(\omega t+\phi) \right) \\
 & =A_{0}e^{\frac{-b}{2m}t}\left( -\omega^{2}\cos(\omega t+\phi) + \frac{\omega b}{m}\sin(\omega t+\phi) + \frac{b^{2}}{4m^{2}}\cos (\omega t+\phi) \right) \\
 & =A_{0}e^{\frac{-b}{2m}t}\left( \left[ \left( \frac{b}{2m} \right)^{2}-\omega^{2} \right]\cos(\omega t+\phi) + \frac{\omega b}{m}\sin(\omega t+\phi) \right)
\end{align}
$$
Plugging these expressions in: 
$$
\begin{align}
m\cancel{ A_{0}e^{\frac{-b}{2m}t} }\left( \left[ \left( \frac{b}{2m} \right)^{2}-\omega^{2} \right]\cos(\omega t+\phi) + \frac{\omega b}{m}\sin(\omega t+\phi) \right) + b\cancel{ A_{0}e^{\frac{-b}{2m}t} }\left( -\omega \sin(\omega t+\phi) - \frac{b}{2m}\cos(\omega t+\phi) \right) + k\cancel{ A_{0}e^{-\frac{b}{2m}t} }\cos(\omega t+\phi) = 0 \\
m\left[ \left( \frac{b}{2m} \right)^{2}-\omega^{2} \right]\cos(\omega t+\phi) + \cancel{ \omega b\sin(\omega t+\phi) -b\omega \sin(\omega t+\phi)  }- \frac{b^{2}}{2m}\cos(\omega t+\phi) + k\cos(\omega t+\phi) & =0 \\
\frac{\cancel{ m }b^{2}}{4m^{\cancel{ 2 }}}\cos(\omega t+\phi) - m\omega^{2}\cos(\omega t+\phi) - \frac{b^{2}}{2m}\cos(\omega t+\phi) + k\cos(\omega t+\phi)  & =0 \\
\frac{b^{2}}{4m}\cos(\omega t+\phi) - m\omega^{2}\cos(\omega t+\phi) -\frac{b^{2}}{2m}\cos(\omega t+\phi) + k\cos(\omega t+\phi) & =0 \\
\cos(\omega t+\phi)\left[ \frac{b^{2}}{4m} - m\omega^{2} - \frac{b^{2}}{2m}+ k \right]= 0
\end{align}
$$
Note that since $\cos(\omega t+\phi)$ is not always necessarily zero, we can solve for the term on the right instead: 
$$
\begin{align}
 \frac{b^{2}}{4m} - m\omega^{2} - \frac{b^{2}}{2m}+ k   & = 0 \\
 -m\omega^{2} & = -k + \frac{b^{2}}{4m} \\
 \omega^{2} & = \frac{k}{m} -\frac{b^{2}}{4m^{2}} \\
 \omega & = \sqrt{ \frac{k}{m}- \frac{b^{2}}{4m^{2}}} = \sqrt{ \frac{k}{m}- \left( \frac{b}{2m} \right)^{2} }
\end{align}
$$
Which is as desired.

### Angular Frequencies
Note that this is the solution if and only if: 
$$
\omega = \sqrt{ \frac{k}{m}- \left( \frac{b}{2m} \right)^{2} }
$$
Recall that from the previous note, we found that the angular frequency of an object in SHM, with Hooke's Law is given by the following: 
$$
\ddot{x} = -\frac{k}{m}x \implies \omega_{0} = \sqrt{ \frac{k}{m} }
$$
Thus we find that: 
$$
\omega = \sqrt{ \omega_{0}^{2} - \left( \frac{b}{2m} \right)^{2} }
$$
Where $\omega_{0}$ represents the **natural angular frequency** of a piece of material. 

## Driven Vibration
> [!quote] Recommended Reading 
> Astute readers will note that this is DAF from CIV102. 

Consider now the case in which vibration is **driven** by another oscillating force, that is our differential above is now represented by: 
$$
\begin{align}
-kx - b\dot{x} + F_{0}\sin(\omega t) = m\ddot{x}
\end{align}
$$
Where the term $F_{0}\sin (\omega t)$ represents the driving force applied to our system. We thus note that the system's **steady state solution** is given by the following expression: 
$$
x(t) = A\cos
$$