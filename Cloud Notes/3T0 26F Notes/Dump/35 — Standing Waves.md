---
updated_at: 2026-11-29T20:55:45.431-05:00
edited_seconds: 280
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

Consider now that this function is maximized when 