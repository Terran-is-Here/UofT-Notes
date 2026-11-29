---
updated_at: 2026-11-29T16:50:46.246-05:00
edited_seconds: 780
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
\Delta K  & = \frac{1}{2}mv_\text{y}^{2} & m & =\mu\Delta x \\
\Delta K & = \frac{1}{2}\mu\Delta xv_\text{y}^{2} & v_\text{y}  & =\dot{y} =-A\omega \cos(kx-\omega t) \\
\Delta K & = \frac{1}{2}\mu \Delta x(-A\omega \cos(kx-\omega t))^{2}  & \Delta x & \to dx \implies \Delta x \to dk\\
dK& =\frac{1}{2}\mu dxA^{2}\omega^{2}\cos ^{2}(kx-\omega t)  \\

\end{align}
$$
From here, we can consider integrating over the length of a wavelength, then we note that we now set $\cos ^{2}(kx-\omega t) \to \cos ^{2}(kx)$
$$
\begin{align}
\int_{0}^{k_{\lambda}} dK  & =\int_{0}^{\lambda}\frac{1}{2}\mu A^{2}\omega^{2}\cos ^{2}(kx)\,dx \\
K_{\lambda} & = \frac{1}{2}\mu A^{2}\omega^{2}\int_{0}^{\lambda}\cos ^{2}(kx)dx \\
 & =\frac{1}{2}\mu A^{2}\omega^{2}\left[ \frac{1}{2}x + \frac{1}{4k}\sin ^{2}(2kx) \right]_{0}^{\lambda} \\
 & =\frac{1}{2}\mu A^{2}\omega^{2}\left[ \frac{1}{2}\lambda + \cancel{ \frac{1}{4k}\sin ^{2}(2k\lambda) - \frac{1}{4k}\sin ^{2}(0) } \right] \\
 K_{\lambda}& = \frac{1}{4}\mu A^{2}\omega^{2}\lambda
\end{align}
$$
Note as well that our function will have some restoring spring force. Recall from [[30 — Simple Harmonic Motion]] that: 
$$
\omega = \sqrt{ \frac{k_{s}}{m} } \implies \omega^{2}m= k_{s}
$$
Thus, for some mass member. Note that since this is in terms of a sinusoidal function, then $y=Asin(kx)$ for a wavelength, thus: 
$$
\begin{align}
\Delta U & = \frac{1}{2}k_{s}y^{2} \\
 & =\frac{1}{2}\Delta m\omega^{2}y^{2} \\
 \Delta U& =\frac{1}{2}\mu\Delta x\omega^{2}y^{2} \\
 \Delta U & = \frac{1}{2}\mu \omega^{2}A^{2}\sin ^{2}(kx)\Delta x & \Delta x \to dx & \implies \Delta U \to dU \\
 dU & = \frac{1}{2}\mu \omega^{2}A^{2}\sin ^{2}(kx)dx \\
 \int_{0}^{U_{\lambda}} dU & = \int_{0}^{\lambda} \frac{1}{2}\mu \omega^{2}A^{2}\sin ^{2}(kx)\,dx \\
 U_{\lambda} & = \frac{1}{2}\mu \omega^{2}A^{2}\int_{0}^{\lambda}\sin ^{2}(kx)\,dx \\
  & =\frac{1}{2}\mu \omega^{2}A^{2}\left[ \frac{1}{2}\lambda \right] = \frac{1}{4}\mu A^{2}\omega^{2}\lambda
\end{align}
$$
Noting that the total energy for a wavelength is the sum of these terms: 
$$
E_{T\lambda} = \frac{1}{4}\mu A^{2}\omega^{2}\lambda + \frac{1}{4}\mu A^{2}\omega^{2}\lambda = \frac{1}{2}\mu A^{2}\omega^{2}\lambda
$$
And the average power for this is in terms of the time to travel one wavelength, or in other words, some period $T$, thus: 
$$
P_{avg} = \frac{E_{T\lambda}}{T} = \frac{\mu A^{2}\omega^{2}}{4} \frac{\lambda}{T} = \frac{1}{4}\mu A^{2}\omega^{2}v
$$

### Intensity 
Note that we define the concept of intensity as the power per unit area: 
$$
I = \frac{P}{A}
$$
Where $A$ is dependent on how we define our terms of where our wave is actually operating in, and $P$ is the power carried by a wave through that area. Intensity is in terms of $[\text{watt}][D]^{-2}$. 

For instance, for a spherical geometry, then this is given by: 
$$
I = \frac{P}{4\pi r^{2}}
$$
