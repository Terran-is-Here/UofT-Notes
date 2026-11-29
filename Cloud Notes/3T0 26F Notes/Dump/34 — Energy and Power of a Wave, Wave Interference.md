---
updated_at: 2026-11-29T16:31:17.248-05:00
edited_seconds: 460
course: PHY180H1
tags:
  - PHY180H1
"Lecture #": 34
Lecture Date: 2026-12-04
Week:
---
Hub: [[PHY180 Hub]]
Previous: [[33 — Travelling and Transverse Waves]]
Next: [[35 — Standing Waves]]
> [!quote] Recommended Reading 
> Section 16.3 - 16.5 of University Physics
--- 
# Lecture Notes

---
# Pre-Lecture Notes
## Ropes and Masses
Consider now some rope under an applied force of tension on both ends. At rest, we find that the force of tension of either side of some mass element is equal. 

If we let $\mu = \frac{m}{l}$, where this is constant across the length, then we can define some mass member $\Delta m = \mu\Delta x$, where $\Delta x$ corresponds to the width of our mass member. 

If we pluck this string, we find that our spring experiences the following force balance. 
![[34 — Energy and Power of a Wave, Wave Interference-1795986361165.webp]]

We note that since $F_\text{T} =F_\text{T}$ on both sides, then the net force will solely be experienced in the $y$ direction, as some sum of both of the forces present. 

If we let $\Delta x$ be small, then our trigonometric expressions approach being equivalent to the slope of our function at that point, thus: 
$$
\begin{align}
\tan\theta_{1} = -\frac{F_{1}}{F_\text{T}}, \tan \theta_{2} = \frac{F_{2}}{F_\text{T}}
\end{align}
$$
We note that $\tan\theta_{1} \to \frac{\partial y}{\partial x}_{x_{1}}$, and $\tan \theta_{2} = \frac{\partial y}{\partial x}_{x_{2}}$, or in other words: 
$$
\begin{align}
 \left( \frac{\partial y}{\partial x} \right)_{x_{1}}  & = -\frac{F_{1}}{F_\text{T}} \\
 \left( \frac{\partial y}{\partial x} \right)_{x_{2}}  & = \frac{F_{2}}{F_{T}}
\end{align}
$$
Recalling the Linear Wave Equation: 
$$
\boxed{\frac{\partial^{2}y}{\partial x^{2}} = \frac{1}{v^{2}}\ddot{y}}
$$
Thus we can express the net force in the Y direction as: 
$$
\begin{align}
\Delta ma & = F_{T}\left[ \left[ \frac{\partial y}{\partial x} \right]_{x_{2}} - \left[ \frac{\partial y}{\partial x} \right]_{x_{1}}  \right] & \Delta m  & = \mu\Delta x, a = \ddot{y}\\
\mu\Delta x\ddot{y} & = F_{T}\left[ \left[ \frac{\partial y}{\partial x} \right]_{x_{2}} - \left[ \frac{\partial y}{\partial x} \right]_{x_{1}}  \right] \\
\ddot{y} & = \frac{F_{T}}{\mu} * \frac{1}{\Delta x}\left[ \left[ \frac{\partial y}{\partial x} \right]_{x_{2}} - \left[ \frac{\partial y}{\partial x} \right]_{x_{1}}  \right] & \ddot{y}  & = \frac{\partial^{2}y}{\partial x^{2}} \\
\frac{\partial^{2}y}{\partial x^{2}} & =\frac{F_{T}}{\mu} * \frac{1}{\Delta x}\left[ \left[ \frac{\partial y}{\partial x} \right]_{x_{2}} - \left[ \frac{\partial y}{\partial x} \right]_{x_{1}}  \right] &  & \lim_{ \Delta x \to 0 }  \frac{1}{\Delta x}\left[ \left[ \frac{\partial y}{\partial x} \right]_{x_{2}} - \left[ \frac{\partial y}{\partial x} \right]_{x_{1}}  \right] = \frac{\partial^{2}x}{\partial x^{2}} \\
\frac{\mu}{F_\text{T}} \frac{\partial^{2}y}{\partial x^{2}} & =   \frac{\partial^{2}x}{\partial x^{2}} &  & \boxed{\frac{\partial^{2}y}{\partial x^{2}} = \frac{1}{v^{2}}\ddot{y}} \\
\implies \frac{\mu}{F_{T}} & = \frac{1}{v^{2}} \\
v & = \sqrt{ \frac{F_\text{T}}{\mu}} 
\end{align}
$$
This expression gives us the speed of a pulse or wave on a string under tension, where $F_\text{T}$ corresponds to the force of tension present within the string, and $\mu$ corresponds to the mass per length of such a string.
### Generalizing
Note that for a string with some density and tension, we have the following expression for some wave's velocity: 
$$
v = \sqrt{ \frac{F_{T}}{\mu} }
$$
Generally, this can be expressed as: 
$$
v = \sqrt{ \frac{\text{elastic property}}{\text{inertial property}} }
$$
Where the *elastic* property corresponds towards the tendency of a particles of a medium to return to an initial position when perturbed, and the inertial property corresponding to a particle's tendency to resist acceleration.
* Normally, this inertial property is often some factor of mass, 
* The Elastic Property is normally some term in terms of the material's actual properties (e.g. $E$, $B$, from [[22 and 23 — Static Equilibrium and Elasticity]]). 
## Total Wave Energies
Recall from [[13 — Conservation of Energy, Stability]] that we can define the total energy of a system as the sum of the corresponding kinetic and potential energies present within it: 
$$
E_\text{T} =K + U 
$$
For the purposes of this, let us assume that we are analyzing the total kinetic energy of a string with a sinusoidal wave present ($y=A\sin(kx-\omega t)$). As such, we once again our infinitesimal term of mass as some function of $\Delta m = \mu\Delta x$.

Recalling our Kinetic Energy expression: 
$$
K = \frac{1}{2}mv^{2}
$$
Substituting $m = \mu\Delta x$, then: 
$$
\begin{align}
K  & = \frac{1}{2}mv_\text{y}^{2} & m & =\mu\Delta x \\
K & = \frac{1}{2}\mu\Delta xv_\text{y}^{2} & v_\text{y}  & =\dot{y} =-A\omega \cos(kx-\omega t) \\
K & = \frac{1}{2}\mu \Delta x
\end{align}
$$