---
updated_at: 2026-11-29T21:45:35.341-05:00
edited_seconds: 530
course: PHY180H1
tags:
  - PHY180H1
"Lecture #": 35
Lecture Date: 2026-11-29
Week:
---
Hub: [[PHY180 Hub]]
Previous: [[34 — Energy and Power of a Wave, Wave Interference]]
Next: N/A (ITS THE LAST NOTE HOLY SHIT)
> [!quote] Recommended Reading 
> Section 16.6 of University Physics

--- 
# Lecture Notes

---
# Pre-Lecture Notes
## Standing Waves
Recall that so far, we've been discussing travelling waves using the Linear Wave Equation: 
$$
\frac{\partial^{2}y(x,t)}{\partial x^{2}} = \frac{1}{v^{2}}\ddot{y} \lor \frac{\partial^{2}y(x,t)}{\partial x^{2}} = \frac{1}{v^{2}} \frac{\partial^{2}y(x,t)}{\partial t^{2}}
$$
And we have now discussed the concept of Superposition, where we state that a combination of solutions to a linear wave equation is itself, another solution to the Linear Wave Equation. 

Consider now the case of Standing Waves: These are waves which appear to be still, albeit oscillating in place. These are actually formed from the superposition of two waves travelling with the same characteristics, albeit in opposite directions. 


As such, we can solve this as the case in which we have the superposition of two wave functions with the same characteristics, albeit with opposite set of directions in terms of time: 
$$
\begin{align}
y_{1}(x,t) = A\sin(kx-\omega t) \\
y_{2}(x,t) = A\sin(kx+\omega t)
\end{align}
$$
Noting that the resulting wave function will be a superposition of these functions, then: 
$$
\begin{align}
y_\text{R}(x,t)  & = y_{1}(x,t) + y_{2}(x,t) \\
 & = A\sin(kx-\omega t) + A\sin(kx+\omega t)  \\
  & =A[\sin(kx-\omega t) + \sin(kx+\omega t) ] \\
  & =A[\sin(kx)\cos(\omega t)\cancel{ -\sin(\omega t)\cos(kx) } + \sin(kx)\cos(\omega t) +\cancel{ \sin (\omega t)\cos(kx) }  ] \\
  & =2A\sin(kx)\cos(\omega t) \\
  y_\text{R}(x,t) & = [2A\sin(kx)]\cos(\omega t) 
\end{align}
$$
Noting that now, we essentially have a case in which, our values oscillate in terms of $t$, but the magnitude varies as a function of **position** $x$. Recall that $k=\frac{2\pi}{\lambda}$.

Consider now that this function is maximized when our functions are in phase, or in other words, when $\cos(\omega t)$ is maximized. IN this case, this is given when: 
$$
t = n \frac{T}{2}, n\in \mathbb{Z}
$$
When our waves are **out** of phase, this is when $\cos (\omega t)$ is minimized, or when: 
$$
t = \frac{n}{4}T, n\in \mathbb{Z}
$$

### Nodes and Antinodes
Conversely, we find that another means in which we can minimize a value, is noting our sine term. 

We have a **node**, where our sine function equals 0: 
$$
\begin{align}
\sin(kx)  & =0  \\
kx & = 0, \pi, 2\pi, 3\pi, \dots    & k=\frac{2\pi}{\lambda}\\
\frac{2\pi}{\lambda}x & = 0,\pi,2\pi,3\boldsymbol{\pi}.. \\
x & =0,\ \frac{\lambda}{2}, \lambda, \frac{3}{2}\lambda,\dots, \frac{n}{2} \lambda, n\in \mathbb{Z}
\end{align}
$$
Conversely, we have an **antinode** where our sine function equals $1$: 
$$
\begin{align}
\sin(kx) & = 1 \\
kx & = \frac{\pi}{2}, \frac{3\pi}{2}, \frac{5\pi}{2},\dots \\
\frac{2\pi}{\lambda}x & = \frac{\pi}{2}, \frac{3\pi}{2}, \frac{5\pi}{2}, \dots \\
x & = \frac{\lambda}{4}, \frac{3}{4}\lambda, \frac{5}{4}\lambda,\dots, \frac{n}{4}\lambda, n\in \{ 1,3,5,\dots \}
\end{align}
$$
Nodes are defined as where our function seemingly remains constant, whilst an antinode represents the standing waves oscillating part as we expect.
* Antinodes oscillate between $\pm 2A$, as $\cos(\omega t)$ oscillates between $\pm1$

With all the following properties, noting that amplitude varies as a function of distance, whilst it's proportionally scaled by a factor of time, gives the appearance that this wave has no apparent movement in the $x$ direction, even if it is the superposition of two linear travelling waves. 

## Harmonics
Note that if we have a bound system on both ends, what we actually essentially have, if we applied some fundamental frequency, is a standing wave! 

Recall from our previous note, that for a string bounded at both ends, and with a force of tension pulling it taut, we have the following term for the corresponding speed of waves: 

$$
v = \sqrt{ \frac{F_{T}}{\mu} }  \to v= \sqrt{ \frac{mg}{\mu} }
$$
Assume that $F_\text{T} = mg$ for some mass holding it taut. Consider now increasing the frequency until the first mode $n=1$ appears; where half a wavelength is formed. 

In other words, what occurs is that two nodes are present within our equation. As such, for some length of rope $L$, $\frac{1}{2}\lambda = L$, or in other words, half a wavelength is fitted on $L$. 

Increasing values of $n$ increase the amount of half-wavelengths that fit within this interval, where: 
$$
\lambda_{n} = \frac{2}{n}L
$$
For some object with length $L$ being subjected to an oscillating force. Recall that: 
$$
v = \lambda f = \frac{\lambda}{T}
$$
Thus: 
$$
\begin{align}
\frac{2L}{n}f  & = v  \\
f & =\frac{v}{2L}n = nf_{1}
\end{align}
$$
Where in both of these cases, $n\in \{ 1,2,3,4\dots \}$