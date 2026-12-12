---
updated_at: 2026-12-12T13:30:46.761-05:00
edited_seconds: 940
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
Next: [[ESC195 Hub]]. [[01 — Review]]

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
Since this is a linear equation, we can solve these independently: 
$$
\begin{align}
y_{p_{1}}'' + ay_{p_{1}}' + by_{p_{1}} = \phi_{1}(x) \\
y_\text{p2}'' + ay_\text{p2}' + by_\text{p2}= \phi_{2} & (x)
\end{align}
$$
Then our solution is essentially the sum of the solutions: 
$$
y = y_\text{p1} + y_\text{p2}
$$

For example, consider the following example: 
$$
y'' + y = \sin(x)
$$
Where $y_{c} = C_{1}\cos(x) + C_{2}\sin(x)$
Note that $\phi(x) = \sin(x)$, then if $y_{c}=C_{1}\cos(x)+C_{2}\sin (x)$ we end up by one of our terms disappearing. To deal with this, we simply multiply by x: 

$$
y_\text{p} = A\cos(x) + B\sin(x) \implies Ax\cos(x) + Bx\sin(x)
$$
For instance: 
$$
y'' - y' -6y v= e^{-2x}
$$
Then we find our Aux equation: 
$$
r^{2} - r - 6 = 0 \implies r_{1}=-2, r_{2}=3
$$
Thus: 
$$
y_{c} = C_{1}e^{-2x} + C_{2}e^{3x}
$$
But note that the complimentary solution has our trial solution, thus we put a term of $x$ in front of our terms: 
$$
y_{p} = Axe^{-2x}
$$
Thus: 
$$
\begin{align}
y_{p}  & = Axe^{-2x} \\
y'_{p}  & = Ae^{-2x} - 2Axe^{-2x} \\
y''_{p} & = -2Ae^{-2x} -2Ae^{-2x} + 4Axe^{-2x} \\
 & =(4Ax-4A)e^{-2x}
\end{align}
$$
Plugging this into our NHLEDE, then: 
$$
\begin{align}
(4Ax-4A)e^{-2x} - (A-2Ax)e^{-2x} - 6Axe^{-2x} = e^{-2x} \\
xe^{-2x}: 4A + 2A - 6A= 0 \implies 0=0\text{ (ok!)} \\
e^{-2x}: -4A - A =1 \implies A=-\frac{1}{5}
\end{align}
$$
Satisfying our conditions, then we set $A=-\frac{1}{5}$, thus our solution is therefore: 
$$
y = -\frac{1}{5}xe^{-2x} + C_{1}e^{-2x} +C_{2}e^{3x}
$$
## Variation of Parameters (Method) 
The Variation of Parameters is a process in which we approach a solution to a 2nd order NHLE. Consider the following: 
$$
y'' + ay' + by = 0 \implies y_{c}=C_{1}y_{1}(x) + C_{2}y_{2}(x)
$$
Where we simply recall the solution of a complimentary equation, constants multiplied by our solutions. 

The Method of Variation of Parameters essentially states that our function will have a similar form, but we instead substitute functions into our constant terms: 

$$
y'' + ay' + by = \phi(x) \implies y_{p} = U_{1}(x)y_{1}(x) + U_{2}(x)y_{2}(x)
$$
Where our job is to now solve for $U_{1}(x),U_{2}(x)$. 

# Lecture Notes (2) 
> [!caution] Note
> This section was written in the final 12-07 lecture. 

## Continuing Variation of Parameters
Recall that for a NHLDE: 
$$
y'' + Ay' + By = \phi(x)
$$
We noted that under Variation of Parameters, the particular solution can be expressed as the following: 
$$
y_{p} = U_{1}(x)y_{1}(x) + U_{2}(x)y_{2}(x)
$$
Noting that if we differentiate this, we find that: 
$$
\begin{align}
y_{p}'  & = U_{1}y_{1}' + U_{1}'y_{1} + U_{2}y_{2}' + U_{2}'y_{2} \\
 & = (U_{1}y_{1}' + U_{2}y_{2}') + \underbrace{ (U_{1}' y_{1} + U_{2}'y_{2}) }_{ \text{Assume = 0} }
\end{align}
$$
In other words, we solve the following, then: 
$$
\begin{align}
U_{1}'y_{1} + U_{2}'y_{2}  & = 0 \\
\therefore y'_{p}= u_{1}y_{1}' + u_{2}y_{2}' 
\end{align}
$$
Taking the second derivative, then: 
$$
y''_{p} = u_{1}y_{1}'' + u_{1}' y_{1}' + u_{1}y_{2}'' + u_{1}'y_{2}'
$$
Plugging these both into our expression above, then: 
$$
\begin{align}
y'' + Ay' + By  & = \phi(x)  \\
(u_{1}y_{1}'' + u_{1}'y_{1}' + u_{1}y_2'' + u_{1}'y_{2}') + A(u_{1}y_{1}' + u_{2}y_{2}') + B(u_{1}y_{1} + u_{2}y_{2})  & = \phi(x) \\
\underbrace{ (y_{1}'' + ay_{1}' + by_{1}) }_{ =0 }u_{1} + \underbrace{ (y_{2}'' + ay_{2}' + by_{2}) }_{ =0 }u_{2} + (u_{1}'y_{1}' + u_{2}'y_{2}') & = \phi(x) \\
\implies u_{1}'y_{1}' + u_{2}'y_{2}' & =\phi(x)
\end{align}
$$
Note as well that from earlier, we find the following linear system: 
$$
\begin{align}
u_{1}y_{1}' + u_{2}y_{2}'  & = 0  \\
u_{1}'y_{1}' + u_{2}'y_{2}' & = \phi(x)

\end{align}
$$
### Example
For instance, take the following: 
$$
y'' + y' - 2y = e^{x}
$$
Solving our complimentary equation: 
$$
r^{2} + r - 2 = 0 \implies r_{1} = 1, r_{2}=-2
$$
Then: 
$$
y_{c} = C_{1}e^x{} + C_{2}e^{-2x} \implies y_{1}=e^{x}, y_{2}=e^{-2x}
$$
Then plugging this into our corresponding particular equation which we defined above: 
$$
\begin{align}
u_{1}'(e^{x}) + u_{2}'(-2e^{-2x}) & = e^{x} \\
u_{1}'(e^{x}) + u_{2}'(e^{-2x}) & =0 \\
\implies u_{2}'e^{-2x} & = -u_{1}'e^{2x} \\
\implies u_{1}'e^{x} + 2u_{1}'e^{x}  & = e^{x}
\end{align}
$$
Thus we find that: 
$$
\begin{align}
\implies 3u_{1}' = 1 \implies u_{1}' = \frac{1}{3} \implies a_{1} = \frac{x}{3} \\
\therefore u_{2}' e^{-2x } = -\frac{1}{3}e^{x} \\
\implies u_{2}' = \frac{1}{3}e^{3x }\implies u_{2} = \frac{1}{9}e^{3x}
\end{align}
$$
Thus: 
$$
y_{p} = \frac{1}{3}xe^{x} - \frac{1}{9}e^{3x}e^{-2x} = \frac{1}{3}xe^{x} -\frac{1}{9}e^{x}
$$
And combining this, then
$$
y = C_{1}e^{x } + C_{2}e^{-2x} + \frac{1}{3}xe^{x}
$$



Consider now the following: 
$$
y'' + y = 3\sin(x)\sin(2x)
$$

Solving the auxillary: 
$$
r^{2} + 1 = 0 \implies r = \pm i
$$Thus: 
$$
y_c = Acos(x) +Bsin(x)
$$

Solving our particular equation: 
$$
\begin{align}
y_{p}  & = u_{1}(x)\cos(x) + u_{2}(x)\sin(x) \\
 \\
u_{1}'\cos(x) + u_{2}'\sin(x) & =0  \\
-u_{1}' \sin(x) + u_{2}' \cos(x)  & = 3\sin(x)\sin(2x)
\end{align}
$$

$$$$
Solving this system thus gives us that: 
$$
\begin{align}
u_{1}'  & = -\frac{y_{2}\phi}{y_{1}y_{2}' - y_{2}y_{1}'} = \frac{-\sin(x)3\sin(x)\sin(2x)}{\cos(x)\cos(x)-\sin(x)(-\sin(x))} = -3\sin ^{2}(x)\sin (2x) \\
u_{2}' & = \frac{y_{1}\phi}{y_{1}y_{2}' - y_{2}y_{1}'} = 3\cos(x)\sin(x)\sin(2x)
\end{align}
$$
Solving this, then we find that: 
$$
\begin{align}
u_{1} & = -3\int \sin ^{2}(x)\sin(2x)\,dx = -3\int(\sin ^{2}x)(2\sin x\cos x)\,dx  \\
 & =-6\int \sin ^{3}(x)\cos(x)\,dx = -\frac{3}{2}\sin ^{4}(x) \\
u_{2} & = 3\int \cos(x)\sin(x)\sin(2x)\,dx  =\frac{3}{2}\int \sin ^{2}(2x)\,dx \\
 & = \frac{3}{2}\int \frac{1}{2}(1-\cos(4x))\,dx = \frac{3}{4}\left( x-\frac{1}{4}\sin(4x) \right) \\
\implies y_{p} & = -\frac{3}{2}\cos(x)\sin ^{4}(x) + \frac{3}{16}(4x-\sin(4x))\sin(x)
\end{align}
$$
## Physical Examples 
### Mechanical Vibrations
Recall the concept of spring-based oscillations, that is: 
$$
F = -kx(t)
$$
And with Newton's Second Law, thus: 

$$
mx'' + kx = 0
$$
Or: 
$$
x'' +\omega^{2}x = 0
$$
Where we set that $\omega^{2} = \frac{k}{m}$. We note that this is a trivial system to solve, as: 
$$
r^{2} + \omega^{2} = 0 \implies r = \pm i\omega
$$
Our solution is thus: 
$$
x_{t} = C_{1}\cos(\omega t) + C_{2}\sin(\omega t)
$$
Re-expressing this in terms of a sign shift, where we recall the angle sub formula: 
$$
\begin{align}
\sin(\omega t + \phi_{1}) &  = \sin(\omega)\cos(\phi_{1}) + \cos(\omega)\sin(\phi_{1}) \\
 & =A\sin(\omega t ) + B\cos(\omega t) \\
x(t)  & = A\sin(\omega t + \phi_{0}) & A = \text{amplitude} >0, \phi_{0} &  = \text{phase shift}
\end{align}
$$


### Dampened Vibration
This is the same solution for simple harmonic motion that we derived in [[30 — Simple Harmonic Motion]]. Consider now the concept of *dampened* vibration, where we have a force of friction proportional to the velocity: 

$$
F_{f} = -cx'
$$
Thus expressing this in our system from earlier: 
$$
x'' +\frac{c}{m}x' + \frac{k}{m}x =0
$$
Solving this system's aux equation: 
$$
r^{2} + \frac{c}{m}r + \frac{k}{m} = 0 \implies r = \frac{-C \pm \sqrt{ c^{2}-4km }}{2m}
$$
Noting that if our discriminant becomes negative, we find that: 
$$
r = -\frac{C}{2m} \pm i\omega, \omega=\frac{\sqrt{ 4km-c^{2}}}{2m}
$$
Thus: 
$$
x = e^{-\frac{c}{2m}t}(C_{1}\cos(\omega t) + C_{2}\sin(\omega t))
$$
Alternatively: 
$$
x = Ae^{-\left( \frac{c}{2m} \right)t}(C_{1}\cos(\omega t) + C_{2}\sin(\omega t))
$$
Using our earlier definition, then setting $C_{2}=0$ gives us: 
$$
x= Ae^{- \frac{c}{2m}t}\sin(\omega t+\phi_{0})
$$

If our discriminant is positive, then: 
$$
\begin{align}
r_{1} &  = \frac{-c+\sqrt{ c^{2}-4km }}{2m} \\
r_{2} & = \frac{-c - \sqrt{ c^{2}-4km }}{2m} \\
\implies x & = C_{1}e^{r_{1}t} + C_{2}e^{r_{2}t}
\end{align}
$$

And noting if our discriminant is equal to 0, then: 
$$
C^{2}=4km \implies r=-\frac{c}{2m}
$$
### Forced Vibration
Consider now the case in which a force applied was applied in an oscillating motion, that is: 
$$
F_{a} = F_{0}\cos(\gamma t)
$$
Thus:
$$
x'' + \omega^{2}x = \frac{F_{0}}{m}\cos(\gamma t)
$$
Where $\omega^{2}=\frac{k}{m}$, considering the following cases, then: 
$$
\gamma \neq \omega
$$
Solving via Undetermined Coefficients: 
$$
\begin{align}
x_{p}  & = \frac{\frac{F_{0}}{m}}{\omega^{2}-\gamma^{2}}\cos(\gamma t) \\
x & =A\sin(\omega t+\phi_{0}) + \frac{\frac{F_{0}}{m}}{\omega^{2}-\gamma^{2}}\cos (\gamma t)
\end{align}
$$
Considering the other case: 
$$
\gamma = \omega
$$
Thus, solving it, we get the following: 
$$
\begin{align}
x_{p}  & = \frac{F_{0}}{2\omega m}t\sin\omega t \\
x   & = A\sin(\omega t+\phi_{0}) + \frac{F_{0}}{2\omega m}t\sin(\omega t)
\end{align}
$$
