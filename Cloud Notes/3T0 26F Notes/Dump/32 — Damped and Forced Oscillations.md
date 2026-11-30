---
updated_at: 2026-11-30T16:44:50.832-05:00
edited_seconds: 1250
course: PHY180H1
tags:
  - PHY180H1
"Lecture #": 32
Lecture Date: 2026-11-30
Week:
---
Hub: [[PHY180 Hub]]
Previous: [[31 — SHM Analysis and Pendulums]]
Next: [[33 — Travelling and Transverse Waves]]
> [!quote] Recommended Reading 
> 15.5, 15.6 of University Physics
--- 
# Lecture Notes
## Issues with SHM (LEC) 
Recall that, for the following differential expression: 
$$
\ddot{x} = -Cx
$$
If $x$ is some term of cosine, we assume that this continues endlessly. Note that in real life, the **amplitude** decreases with time, but the frequency remains constant. To lower the amplitude as a function of time, we introduce the concept known as Damping. 

## Damping (LEC) 
For instance, a source of damping could be Stokes' Law: 

$$
F_{s} = 6\pi r\eta v 
$$
Where we set $b=6\pi r\eta$, then this becomes: 
$$
F_{s} = bv = b\dot{x}
$$
In general, a damping force is a force where the magnitude of the force is proportional to the velocity, that is then our net force equation as: 

$$
\begin{align}
F_{net}  & = ma = -kx - bv \\
m\ddot{x} & = -kx-b\dot{x} \\
m\ddot{x} + b\dot{x} + kx & = 0
\end{align}
$$
This is the core differential equation for Dampened Oscillation. We can see the solutions within the Pre-Lecture notes if required. 
### Damping Cases
Recall our solution of $\omega$ in our expression above from our derivation in the Pre-Lecture Notes: 
$$
\omega = \sqrt{ \frac{k}{m} - \left( \frac{b}{2m} \right)^{2} }
$$

1. (Underdamped) If $b<\sqrt{ 4mk }$, then $\omega$ is a real value, and thus the amplitude decays exponentially as the mass oscillates with an angular frequency $\omega$
In this case, we have the Envelope Function being our Exponential: 
$$
A_{0}e^{\frac{-b}{2m}t}
$$
Where $A_{0}$ represents the initial amplitude of our system. 

2. (Critically Damped) $b=\sqrt{ 4mk }$, then $\omega=0$, then our function simply decays towards the equilibrium value
3. (Overdamped) $b>\sqrt{ 4mk }$, then $\omega$ is imaginary, and position tends towards equilibrium, but takes a longer time to get there. 

## Resonance & Driven Vibration (LEC) 
Recall from Undampened SHM that: 
$$
\omega = \sqrt{ \frac{k}{m} }
$$
And that frequency is given by: 
$$
f = \frac{\omega}{2\pi}
$$
Then: 
$$
f_{0} = \frac{1}{2\pi}\sqrt{ \frac{k}{m} }
$$
Consider that if there exists a periodic external force being applied onto a system with it's own driving frequency, $f_{ext}$. We note that the amplitude of oscillations is generally not every high if $f_{ext}$ differs much from $f_{0}$, then there exists minimal effect.

Conversely, if $f_\text{ext}$ is close to $f_{0}$, then the amplitude of the oscillatory motion rises dramatically. 
### Example
For some bridge of the following properties: 
$$
k = 10^{8} \frac{N}{m}\\
m=  1000\times 10^{3} kg
$$
Thus it's natural frequency is given by the following
$$
f_{0} = \frac{1}{2\pi}\sqrt{ \frac{k}{m} } = \frac{1}{2\pi}\sqrt{ \frac{10^{8}}{1000\times  10^{3}} } = \frac{10}{2\pi} \approx 1.59 \text{hz}
$$
As such, the frequency that would put this bridge in the most danger of resonance would be $\approx{1}.59\text{hz}$. Consider now that energy is imparted onto a bridge as $100kW$, then in terms of how long until the amplitude is in terms of $0.5m$, then: 

$$
\begin{align}
E=\frac{1}{2}kA^{2} \\
t=\frac{E}{P} & =\frac{0.5kA^{2}}{P} \\
t & = \frac{0.5*10^{8}*0.5^{2}}{100\times 10^{3}} \approx 125s
\end{align}
$$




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
> [!ila] $b$
> For $b$ this arises from our velocity force. If we set this equal to 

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
x(t) = A\cos(\omega t+\phi)
$$

Verifying this solution: 
$$
\begin{align}
x  & = A\cos(\omega t+\phi) \\
\dot{x} & = -A\omega \sin(\omega t+\phi) \\
\ddot{x} & = -A\omega^{2}\cos(\omega t+\phi)
\end{align}
$$
Substituting these back in: 
$$
\begin{align}
-kA\cos(\omega t+\phi) + bA\omega \sin(\omega t+\phi) + F_{0}\sin(\omega t)  & = -mA\omega^{2}\cos(\omega t+\phi) \\
F_{0}\sin(\omega t) & = -mA\omega^{2}\cos(\omega t+\phi) - bA\omega \sin(\omega t+\phi) + kA\cos(\omega t+\phi) \\
 F_{0}\sin(\omega t)& = A(-m\omega^{2}\cos(\omega t+\phi) - b\omega \sin(\omega t+\phi) + k\cos(\omega t+\phi)) \\
 \frac{F_{0}}{A}\sin(\omega t)  & =[k-m\omega^{2}]\cos(\omega t+\phi) - b\omega \sin(\omega t+\phi) \\
  & = [k-m\omega^{2}](\cos(\omega t)\cos(\phi) - \sin(\omega t)\sin (\phi)) - b\omega(\sin (\omega t)\cos(\phi) + \sin(\phi)\cos(\omega t)) \\
 \frac{F_{0}}{A}\sin (\omega t) & = [k-m^{2}]\cos(\omega t)\cos \phi - [k-m^{2}]\sin(\omega t)\sin \phi - b\omega \sin(\omega t)\cos \phi -b\omega \sin(\phi)\cos(\omega t) \\
  
 \vdots \\
 A  & = \frac{F_{0}}{\sqrt{ m^{2}(\omega^{2}-\omega^{2}_{0})^{2} + b^{2}\omega^{2} }}
\end{align}
$$
> I still need to finish these later. 

Where $\omega_{0}$ still represents the natural frequency of our system, that is $\omega_{0}=  \sqrt{ \frac{k}{m} }$, assuming that Hooke's Law is still the force providing the restoring force for our simple harmonic oscillator. 