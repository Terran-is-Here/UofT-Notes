---
updated_at: 2026-12-04T16:27:15.573-05:00
edited_seconds: 1080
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
## Wave Reflections
When a wave reaches a hard boundary (a fixed end that does not move), particles which want to move above equilibrium position are pulled down by the fixed end in order to prevent that end in moving. 

In other words, the same wave is transferred in the opposite direction with the opposite relative amplitude (i.e. an upward pulse will return back upsidedown.)

When a particle reaches a (soft boundary), the end can freely move upwards. Lack of vertical resistance from a pole makes the corresponding fixed end reach an amplitude of twice of the amplitude of the pulse. 

When a particle reaches a boundary with a different density, a slower wave pulse is transmitted to the thicker string, and a smaller downward wave pulse is reflected back onto the thin string. 

(You can see this with the reflection of light within glass). This is partially analogous to hitting a wave boundary; although the total energy in the system is still held constant. 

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
\ddot{y} & = \frac{F_{T}}{\mu} * \frac{1}{\Delta x}\left[ \left[ \frac{\partial y}{\partial x} \right]_{x_{2}} - \left[ \frac{\partial y}{\partial x} \right]_{x_{1}}  \right] & \ddot{y}  & = \frac{\partial^{2}y}{\partial t^{2}} \\
\frac{\partial^{2}y}{\partial t^{2}} & =\frac{F_{T}}{\mu} * \frac{1}{\Delta x}\left[ \left[ \frac{\partial y}{\partial x} \right]_{x_{2}} - \left[ \frac{\partial y}{\partial x} \right]_{x_{1}}  \right] &  & \lim_{ \Delta x \to 0 }  \frac{1}{\Delta x}\left[ \left[ \frac{\partial y}{\partial x} \right]_{x_{2}} - \left[ \frac{\partial y}{\partial x} \right]_{x_{1}}  \right] = \frac{\partial^{2}y}{\partial x^{2}} \\
\frac{\mu}{F_\text{T}} \frac{\partial^{2}y}{\partial t^{2}} & =   \frac{\partial^{2}x}{\partial x^{2}} &  & \boxed{\frac{\partial^{2}y}{\partial x^{2}} = \frac{1}{v^{2}}\ddot{y}} \\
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
\Delta K & = \frac{1}{2}\mu \Delta x(-A\omega \cos(kx-\omega t))^{2}  & \Delta x & \to dx \implies \Delta K \to dK\\
dK& =\frac{1}{2}\mu dxA^{2}\omega^{2}\cos ^{2}(kx-\omega t)  \\

\end{align}
$$
From here, we can consider integrating over the length of a wavelength, then we note that we now set $\cos ^{2}(kx-\omega t) \to \cos ^{2}(kx)$
$$
\begin{align}
\int_{0}^{k_{\lambda}} dK  & =\int_{0}^{\lambda}\frac{1}{2}\mu A^{2}\omega^{2}\cos ^{2}(kx)\,dx \\
K_{\lambda} & = \frac{1}{2}\mu A^{2}\omega^{2}\int_{0}^{\lambda}\cos ^{2}(kx)dx \\
 & =\frac{1}{2}\mu A^{2}\omega^{2}\left[ \frac{1}{2}x + \frac{1}{4k}\sin(2kx) \right]_{0}^{\lambda} \\
 & =\frac{1}{2}\mu A^{2}\omega^{2}\left[ \frac{1}{2}\lambda + \cancel{ \frac{1}{4k}\sin(2k\lambda) - \frac{1}{4k}\sin(0) } \right] \\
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
 \Delta U & = \frac{1}{2}\mu \omega^{2}A^{2}\sin ^{2}(kx)\Delta x &  & \Delta x \to dx  \implies \Delta U \to dU \\
 dU & = \frac{1}{2}\mu \omega^{2}A^{2}\sin ^{2}(kx)dx \\
 \int_{0}^{U_{\lambda}} dU & = \int_{0}^{\lambda} \frac{1}{2}\mu \omega^{2}A^{2}\sin ^{2}(kx)\,dx \\
 U_{\lambda} & = \frac{1}{2}\mu \omega^{2}A^{2}\int_{0}^{\lambda}\sin ^{2}(kx)\,dx  & \\
  & =\frac{1}{2}\mu \omega^{2}A^{2}\left[ \frac{1}{2}\lambda \right] = \frac{1}{4}\mu A^{2}\omega^{2}\lambda
\end{align}
$$
Noting that the total energy for a wavelength is the sum of these terms: 
$$
E_{T\lambda} = \frac{1}{4}\mu A^{2}\omega^{2}\lambda + \frac{1}{4}\mu A^{2}\omega^{2}\lambda = \frac{1}{2}\mu A^{2}\omega^{2}\lambda
$$
And the average power for this is in terms of the time to travel one wavelength, or in other words, some period $T$, thus: 
$$
P_{avg} = \frac{E_{T\lambda}}{T} = \frac{\mu A^{2}\omega^{2}}{2} \frac{\lambda}{T} = \frac{1}{2}\mu A^{2}\omega^{2}v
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
## Wave Interference
Recall from the Linear Wave Equation that: 
$$
\frac{\partial^{2}y(x,t)}{\partial x^{2}} = \frac{1}{v^{2}} \frac{\partial^{2}y(x,t)}{\partial t^{2}} \lor \frac{\partial^{2}y(x,t)}{\partial x^{2}} = \frac{\ddot{y}}{v^{2}}
$$
Recall how, for any wave function $y(x,t) = f(x \mp vt)$, if the argument is linear, this acts as a valid solution to this expression. Note as well that if this is true for two wave functions, then their corresponding sum is also a solution to the wave equation. 

* Note for mechanical waves, this is only true if the corresponding amplitudes are reasonably small. If they are too large, the corresponding restoring force will become non-linear. 

Waves can therefore be superimposed either constructively or destructively (i.e. amplitudes are added / amplitudes are subtracted). For instance, take the Superposition of Sinusoidal Waves which have a differing phase shift, that is: 
$$
\begin{align}
y_{1}(x,t) & = A\sin(kx - \omega t + \phi) \\
y_{2}(x,t) & = A\sin(kx-\omega t)
\end{align}
$$
The resulting wave equation of their sum can be expressed as: 
$$
y_\text{R}(x,t) = A\sin(kx-\omega t+\phi) + A\sin(kx-\omega t)
$$
To simplify this, we introduce the following trigonometric identity: 
$$
\sin a + \sin b = 2\sin\left( \frac{a+b}{2} \right)\cos\left( \frac{a-b}{2} \right)
$$
Setting $a = kx - \omega t + \phi$ and $b = kx-\omega t$, then we realize that our expression above takes this form, then: 
$$
\begin{align}
y_\text{R}(x,t) & = 2A\sin\left( \frac{kx-\omega t+\phi+kx-\omega t}{2} \right)\cos\left( \frac{\cancel{ kx-\omega t }+\phi\cancel{ -kx+\omega t }}{2} \right) \\
 & =2A\sin\left( \frac{2kx-2\omega t+\phi}{2} \right)\cos\left( \frac{\phi}{2} \right) \\
y_\text{R}(x,t) & = 2A\cos\left( \frac{\phi}{2} \right)\sin\left( kx-\omega t + \frac{\phi}{2} \right) \\
 & =\left[ 2A\cos\left( \frac{\phi}{2} \right) \right]\sin\left( kx-\omega t+\frac{\phi}{2} \right)
\end{align}
$$
Or in other words, we note that the corresponding wave has the same wave number and angular frequency, an amplitude of $2A\cos\left( \frac{\phi}{2} \right)$, and a phase shift equal to half of the original wave function's phase shift. Note what this implies: 
* If $\phi=0$, then our waves double their corresponding amplitude ($2A\cos\left( \frac{0}{2} \right) \to 2A$)
* If $\phi = \pi = 180\degree$, then our waves have destructive interference. ($2A\cos\left( \frac{\pi}{2} \right)\to 2A(0) = 0$). 

