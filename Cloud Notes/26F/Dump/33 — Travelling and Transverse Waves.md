---
updated_at: 2026-12-03T10:34:19.310-05:00
edited_seconds: 910
course: PHY180H1
tags:
  - PHY180H1
"Lecture #": 33
Lecture Date: 2026-12-03
Week: 12
---
Hub: [[PHY180 Hub]]
Previous: [[32 — Damped and Forced Oscillations]]
Next: [[34 — Energy and Power of a Wave, Wave Interference]]
> [!quote] Recommended Reading 
> Section 16.1, 16.2 of University Physics
> [[12.1 — Multivariable Calculus (PHY180)]] (Partial Derivatives)
--- 
# Lecture Notes
## Introduction
> [!caution] Note
> This section was written during the 11-30 lecture, but the majority of the rest of this lecture notes section has been written on the actually desired lecture date. 


Waves carry energy from place to place through a medium (a medium can be modelled as a finite amount of simple harmonic oscillators connected to each other). 
## Equations 
Alternatively, recall how in our pre-lecture notes, we defined our wave as a pure function of $x,t$: 
$$
f(x,t)
$$
If we recall from kinematics that we can actually represent this instead with: 
$$
x = x_{0} - vt
$$
Then: 
$$
f(x,t) = f(x_{0}-vt)
$$
To generalize this to a sinusoidal wave, we multiply the term by a term of $\frac{2\pi}{\lambda}$, thus: 
$$
\begin{align}
\frac{2\pi}{\lambda}(x_{0} - vt)  & = \frac{2\pi}{\lambda}x_{0} - \frac{2\pi}{\lambda}vt & v = \frac{\lambda}{T} \\
 & =\frac{2\pi}{\lambda}x_{0} - \frac{2\pi}{\cancel{ \lambda }}* \frac{\cancel{ \lambda }}{T}vt &  & \frac{2\pi}{T} = \dot{\theta}= \omega \\
\theta& =\frac{2\pi}{\lambda}x_{0} - \omega t  & \frac{2\pi}{\lambda}  = k \\
\implies f(kx_{0}-\omega t)
\end{align}
$$
Where this returns to us the same property we derived earlier within our equations below. Note that we plug this into a term, there $v=\lambda T$, then: 
* $\frac{2\pi}{\lambda}=k$ (Representing the wave number)
* $\frac{2\pi}{T}=\omega$ (representing angular frequency)
* $A$ is the maximum distance of a point of the medium from it's equilibrium position
* $v=\frac{\omega}{k}$ (representing wave speed) 
In terms of the wave, we can ave the following: 
$$
y = A\sin(kx-\omega t + \phi)
$$


---
# Pre-Lecture Notes
## Travelling Waves
Recall from [[30 — Simple Harmonic Motion]] that we can model a significant amount of physical motion as the result of the corresponding differential equation: 
$$
\ddot{x} = -Cx , \omega=\sqrt{ C }
$$
We also noted that these systems have a corresponding term of time in terms of how frequently they oscillate: 
$$
f =\omega= \frac{2\pi}{T}, T=  \frac{2\pi}{f}
$$
However, more generally:
$$
f = \frac{1}{T}, T=\frac{1}{f}
$$
Where these are the corresponding reciprocal values of each other. We recall that, of waves within this form-factor, there exists some term of wavelength, some $\lambda$ between the crests / peaks of the waves, thus we recall the wave-speed equation: 
$$
\boxed{v = \frac{\lambda}{T} = \lambda f}
$$
Where this corresponds to the velocity of the wave itself, the distance that a crest moves as some function of time. This equation allows one to seamlessly relate all key properties pertaining to the nature of a wave-system with each other, so do take note of that. 

## Modelling Travelling Waves
To determine an equation for the corresponding values of a Travelling Wave, recall that we can define a wave as some trigonometric function (in this case, a sine wave): 
$$
y(x) = \sin(x)
$$
Consider that this has a period of $2\pi$ radians inherently on its own, and we note that since it travels one full oscillation, by definition it travels $\lambda$ distance. Noting that $x$ would be some term of radius, then: 
$$
\begin{align}
\frac{\theta}{x} = \frac{2\pi}{\lambda}
\end{align}
$$
Or: 
$$
\theta = \frac{2\pi}{\lambda}x
$$
Noting that a wave function also oscillates by some vertical factor of $A$, then we find that: 
$$
y(x) = A\sin\left( \frac{2\pi}{\lambda}x \right)
$$
Noting that our wave is also translated horizontally to the right by some term $vt$, due to it's inherent wave speed, then: 
$$
\begin{align}
y(x,t)  & = A\sin\left( \frac{2\pi}{\lambda}(x-vt) \right) \\
 & =A\sin\left( \frac{2\pi}{\lambda}x - \frac{2\pi}{\lambda}vt \right) & v = \frac{\lambda}{T} \\
 & =A\sin\left( \frac{2\pi}{\lambda}x - \frac{2\pi}{\cancel{ \lambda }}\left( \frac{\cancel{ \lambda }}{T} \right)t \right) \\
 & =A\sin\left( \frac{2\pi}{\lambda}x - \frac{2\pi}{T}t \right) & \omega=\frac{2\pi}{T} \\
 & =A\sin\left( \frac{2\pi}{\lambda}x-\omega t \right)
\end{align}
$$
We define the concept of a Wave Number as the value $k$: 
$$
k = \frac{2\pi}{\lambda}
$$
Where $k = [m^{-1}]$ in terms of units. From here, recall what we defined as the wave speed equation. It should be no surprise that; 
$$
\begin{align}
v = f\lambda  & =\frac{\lambda}{T} \\
\frac{\lambda}{T}* \frac{2\pi}{2\pi}  & = \frac{2\pi}{T} \frac{\lambda}{2\pi} = \frac{\omega}{k} = v_{wave}
\end{align}
$$


We note as well that our wave could also be moving in the opposite direction. We also note that there could exist some initial set of conditions at $x=0,t=0$, thus we also include our familiar phase shift term. With this,  we come with the final equation pertaining to modelling a simple wave: 
$$
\boxed{y(x,t) = A\sin(kx \mp\omega t+\phi)}
$$
Where $\mp$ originates from that idea that our wave could be moving in positive $x$ or negative $x$ if required. Note that the angular term within: 
$$
kx \mp\omega t + \phi
$$
Corresponds to the *phase* of the function, primarily as some function of $t$. This is mainly important when we get to deal with the concept that waves can either constructively or destructively interfere with each other when they meet. 

### Partial Derivatives
Recall our solution to the Linear Wave Motion equation that we derived in terms of $\sin$: 
$$
y(x,t) = A\sin(kx \mp\omega t + \phi)
$$
Recall that particles in this context oscillate upwards and downwards, in a plane normal to the direction in which our wave is moving, thus we find that these particles must exhibit some form of velocity and acceleration. These can be found by taking the partial derivatives of our expressions with respects to time: 
$$
\begin{align}
\dot{y}  & = \frac{\partial y(x,t)}{\partial t}A\sin(kx-\omega t + \phi) \\
 & = -A\omega \cos(kx - \omega t + \phi) \\
\ddot{y} & = \frac{\partial^{2}y(x,t)}{\partial t^{2}} = \frac{\partial \dot{y}}{\partial t}  \\
 & = -A\omega^{2}\sin(kx - \omega t + \phi)
\end{align}
$$
Where we let $|A\omega| = v_{max}$, and $|A\omega^{2}| = a_{max}$. You should realize that these are the same terms that we originally had for our previous equations of simple harmonic motion, thus: 
$$
\begin{align}
\dot{y}(x,t) = \frac{\partial y(x,t)}{\partial t} = -A\omega \cos(kx-\omega t+\phi)  & = -v_{max}\cos(kx-\omega t+\phi)\\
\ddot{y}(x,t) = \frac{\partial^{2}y(x,t)}{\partial t^{2}} = -A\omega^{2}\sin(kx-\omega t+\phi) & = -a_{max}\sin(kx-\omega t+\phi) \\
a_{max}=  A\omega^{2}, v_{max}=A\omega
\end{align}
$$

Consider now taking this in terms of a Spatial Derivative. Then our function is equivalent to the slope and curvature of our wave at some certain point: 
$$
\begin{align}
\frac{\partial y}{\partial x}  & = Ak\cos(kx-\omega t+\phi) \\
\frac{\partial^{2}y}{\partial x^{2}} & = -Ak^{2}\sin(kx-\omega t+\phi)
\end{align}
$$
Note that now, if we take the ratio between the curvature and the acceleration, then: 
$$
\begin{align}
\frac{\frac{\partial^{2}y}{\partial x^{2}}}{\ddot{y}}  & = \frac{\cancel{ -A }k^{2}\cancel{ \sin(kx-\omega t+\phi) }}{\cancel{ -A }\omega^{2}\cancel{ \sin(kx-\omega t+\phi) }} \\
\frac{\partial^{2}y}{\partial x^{2}} & = \ddot{y} \frac{k^{2}}{\omega^{2}} & \frac{k^{2}}{\omega^{2}} = \frac{1}{v^{2}} \\
\frac{\partial^{2}y}{\partial x^{2}} & = \frac{1}{v^{2}} \frac{\partial^{2}y}{\partial t^{2}}
\end{align}
$$
This equation here is the Linear Wave Equation: 
$$
\boxed{\frac{\partial^{2}y}{\partial x^{2}} = \frac{1}{v^{2}}\ddot{y}}
$$
Where $y(x,t) = f(x \mp vt)$ serves as a solution to this problem. Note that this has the crucial implication that linear wave functions can be algebraically added with each other: 

$$
\begin{align}
\frac{\partial^{2}(f+g)}{\partial x^{2}} = \frac{1}{v^{2}} \frac{\partial^{2}(f+g)}{\partial t^{2}} \\
\frac{\partial^{2}f}{\partial x^{2}} + \frac{\partial^{2}g}{\partial x^{2}} = \frac{1}{v^{2}} \left[ \frac{\partial^{2}f}{\partial t^{2}} + \frac{\partial^{2}g}{\partial t^{2}} \right]
\end{align}
$$
Or in other words, the sum of a set of linear wave function is itself, a linear wave function. In other words, If: 
$$
\begin{align}
 & y_{1}(x,t) = f(x \mp vt), y_{2}(x,t) = g(x\mp vt) \\
 & \implies  Ay_{1}(x,t) + By_{2}(x,t)
\end{align}

$$
Is also a solution to our linear wave equation above. This is otherwise known as the Principle of Superposition. 
### Example
For instance, consider the following system of equations. This is transcribed from the textbook's own example section: 

>Consider a very long string held taut by two students, one on each end. Student A oscillates the end of the string producing a wave modeled with the wave function $y_{1}(x,t) = A\sin(kx-\omega t)$ and student B oscillates the string producing at twice the frequency, moving in the opposite direction. Both waves move at the same speed $v=\frac{\omega}{k}$ The two waves interfere to form a resulting wave whose wave function is $y_\text{R}(x,t) = y_{1}(x,t) + y_{2}(x,t)$. Find the velocity of the resulting wave using the linear wave equation. 

We first need to determine our two terms, thus: 
$$
\begin{align}
y_{1}(x,t) & = A\sin(kx-\omega t) & \iff y_{2}\text{'s } \omega = 2\omega, \implies y_{2}\text{'s } k = 2k \\
y_{2}(x,t)  & = A\sin(2kx + 2\omega t)
\end{align}
$$
Thus, finding the resulting function $y_R$ and determining it's partial derivatives: 
$$
\begin{align}
y_\text{R} (x,t) & = A\sin(kx-\omega t) + A\sin(2kx+2\omega t) \\
\frac{\partial y_\text{R}(x,t)}{\partial t} & = -A\omega \cos(kx-\omega t) + 2A\omega\cos(2kx+2\omega t) \\
\ddot{y}=\frac{\partial^{2}y_\text{R}(x,t)}{\partial t^{2}} & =  -A\omega^{2}\sin(kx-\omega t) -4A\omega^{2}\cos(2kx+2\omega t) \\
\frac{\partial y_\text{R}(x,t)}{\partial x}  & = Ak\cos(kx-\omega t) + 2Ak\cos(2kx+2\omega t) \\
\frac{\partial^{2}y_\text{R}(x,t)}{\partial x^{2}} & = -Ak^{2}\sin(kx-\omega t) - 4Ak^{2}\cos(2kx+2\omega t)
\end{align}
$$
Recalling the linear wave equation then: 
$$
\frac{\partial^{2}y}{\partial x^{2}} = \frac{1}{v^{2}}\ddot{y}
$$
Substituting in, then: 
$$
\begin{align}
-Ak^{2}\sin(kx-\omega t) - 4Ak^{2}\cos(2kx+2\omega t)  & =\frac{1}{v^{2}}[-A\omega^{2}\sin(kx-\omega t) -4A\omega^{2}\cos(2kx+2\omega t)] \\
\cancel{ -A }k^{2}\cancel{ [\sin(kx-\omega t) +4\cos(2kx+2\omega t)]   }& = \cancel{ - }\frac{\cancel{ A }\omega^{2}}{v^{2}}\cancel{ [\sin(kx-\omega t) +4\cos(2kx+2\omega t)] } \\
k^{2} & = \frac{\omega^{2}}{v^{2}} \\
v^{2} & = \frac{\omega^{2}}{k^{2}} \implies |v| = \frac{\omega}{k}
\end{align}
$$
Which is as expected. 