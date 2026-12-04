---
updated_at: 2026-12-04T13:46:50.685-05:00
edited_seconds: 240
course: ESC194H1
tags:
  - ESC194H1
"Lecture #": 36
Lecture Date: 2026-12-04
Week:
cards-deck: 26F::ESC194
Created: December 4th 2026, 1:28:21 pm
---
Hub: [[ESC194 Hub]]
Previous: [[35 — Homogenous Second Order Differential Equations]]
Next: N/A 

--- 
# Lecture Notes

## Non-Homogenous Linear Equations
Consider now the following case: 

$$
y'' + ay' + by = O(x)
$$

Where $O(x)$ is some constant, that is: 

$$
y'' + ay' + by = O(x)
$$

Note that in this case, our *complimentary* equation can be expressed as the following: 

$$
y'' + ay' + by = 0
$$

We can solve this equation as per the concepts discussed in the previous note. To solve for a NHLEDE, we need the following theorem. 
### Theorem

> [!theorem] Theorem
> The general solution of a non-homogeneous 2nd order linear DE with constant coefficients is given by the following expression: 
>
> $$y = y_{p}(x) + y_{x}(x)$$
>
> Where $y_{c}(x)$ is the solution to a complimentary equation, and $y_{p}(x)$ is the solution to the particular solution. 
> In other words, combining the solutions of $y'' +ay' + by = 0$ and $y'' + ay' + by = c$. 

We can prove that this works, if we first assume that we have two solutions for our particular equation, thus consider the following. 

$$
z=yp_{1} - yp_{2}
$$

Let's assume that both $p_{1},p_{2}$of these are solutions to $y'' + ay' + by = C$. We want to show that the difference is also a solution (as per our theorem earlier). Putting it earlier, then: 

$$
\begin{align}
y_\text{p2}  &  = y_\text{p1}-z & y_\text{p2}'  & = y_\text{p1}' -z' & y_\text{p2}'' =y_\text{p1}'' - z'' \\
y_\text{p2}'' + ay_\text{p2}' + by_\text{p2} & = \phi(x) \\
y_\text{p1}'' - z'' + a(yp_\text{1}' - z') + b(y_\text{p1}-z)  & =\phi(x)  \\
[y_\text{p1}'' + ay_\text{p1}' + by_\text{p1}'] - [z'' + az' + bz] & = \phi (x) \\
\emptyset(x)  -[z'' + az' + bz]  & =\phi(x) \\
\implies z''+az' + bz & = 0
\end{align}
$$

Where we note that $z$ is the solution of the corresponding complimentary equation. 
## Method of Undetermined Coefficients 
Recall how we guessed our solution for a homogenous solution $y'' + ay' + by=0$, where $y=e^{rx}$ as an informed guess. We shall do the same for this. 

Assume that our solution is of the same form as our function $\phi(x)$. For instance: 

$$
\begin{align}
y'' - 6y' + 8y = x^{2}+2x
\end{align}
$$

Our Aux equation gives us the following: 

$$
\begin{align}
r^{2} -6r + 8=0 \implies r_{1}=2, r_{2}=4 \\
y_{c}= C_{1}e^{2x}+C_{2}e^{4x}
\end{align}
$$

For our particular solution, we note that we have a degree two polynomial as $\phi(x)$, thus we guess that our solution is some polynomial: 

$$
\begin{align}
y_{p} = Ax^{2} + Bx + C
\end{align}
$$

Our goal is to now substitute this into our expression above, then simply solve for our desired outcome. Taking the derivatives: 

$$
\begin{align}
y_{p}'  & =2Ax +B \\
y''_{p} &=2A
\end{align}
$$
Plugging it into our expression earlier: 
$$
\begin{align}
y'' - 6y' + 8y  & = x^{2}+2x \\
2A-6(2Ax+B) + 8(Ax^{2}+Bx+C) & =x^{2}+2x \\
x^{2}: 8A=1  & \implies A=\frac{1}{8} \\
x : -12A + 8B=2 & \implies B=\frac{7}{16} \\
1: 2A-6B+8C & \implies C=\frac{19}{64}
\end{align}
$$
Combining our solutions, then: 
$$
y_{p} = \frac{1}{8}x^{2} + \frac{7}{16}x + \frac{19}{64}
$$
Thus our general solution is: 
$$
\begin{align}
y(x)  & = y_{p}(x) + y_{c}(x) \\
 & = C_{1}e^{2x} + C_{2}e^{4x}+ \frac{1}{8}x^{2} + \frac{7}{16}x + \frac{19}{64} 
\end{align}
$$

Note that our guess for $y_{p}$ is always defined by the form of whatever $\phi(x)$ is.  
$$
\begin{align}
\phi(x) =e^{3x} & \overbrace{ \implies }^{ \text{try} } y_{p} =Ae^{3x} \\
\phi(x)  = C\cos(kx) \lor C\sin(kx) & \implies A\cos(kx) + B\sin(kx) & \text{have to include trig for solutions}
\end{align}
$$

### Principle of Superposition
Consider that our $\phi(x)$ could have multiple components: 
$$
y'' + ay' + by = \phi_{1}(x) + \phi_{2}(x)
$$