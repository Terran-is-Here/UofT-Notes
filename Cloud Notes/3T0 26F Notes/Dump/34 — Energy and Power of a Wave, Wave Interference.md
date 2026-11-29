---
updated_at: 2026-11-29T16:11:21.472-05:00
edited_seconds: 260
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
Thus we can express the net force in the Y direction as: 
$$
\begin{align}
\Delta ma & = F_{T}\left[ \left[ \frac{\partial y}{\partial x} \right]_{x_{2}} - \left[ \frac{\partial y}{\partial x} \right]_{x_{1}}  \right] & \Delta m  & = \mu\Delta x, a = \ddot{y}\\
\mu\Delta x\ddot{y} & = F_{T}\left[ \left[ \frac{\partial y}{\partial x} \right]_{x_{2}} - \left[ \frac{\partial y}{\partial x} \right]_{x_{1}}  \right] \\
\ddot{y} & = \frac{F_{T}}{\mu} * \frac{1}{\Delta x}\left[ \left[ \frac{\partial y}{\partial x} \right]_{x_{2}} - \left[ \frac{\partial y}{\partial x} \right]_{x_{1}}  \right] & \ddot{y}  & = \frac{\partial^{2}y}{\partial x^{2}} \\
\frac{\partial^{2}y}{\partial x^{2}} & =\frac{F_{T}}{\mu} * \frac{1}{\Delta x}\left[ \left[ \frac{\partial y}{\partial x} \right]_{x_{2}} - \left[ \frac{\partial y}{\partial x} \right]_{x_{1}}  \right] & \lim_{ \Delta x \to 0 }  
\end{align}
$$