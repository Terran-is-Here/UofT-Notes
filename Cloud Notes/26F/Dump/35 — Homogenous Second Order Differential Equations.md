---
updated_at: 2026-12-04T13:28:22.671-05:00
edited_seconds: 500
course: ESC194H1
tags:
  - ESC194H1
"Lecture #": 35
Lecture Date: 2026-12-03
Week:
cards-deck: 26F::ESC194
---
Hub: [[ESC194 Hub]]
Previous: [[34 — Complex Numbers]]
Next: [[36 — Non-Homogeneous Linear Equations]]
> [!quote] Recommended Reading 
> ??? Somewhere. I don't know. 
> [[17 — Numerical Solutions to First Order Differential Equations]] (ESC103) 
> [[18— Numerical Solutions to Second Order Differential Equations]] (ESC103)

--- 
# Lecture Notes
## Linear Equations
Consider now the following second order linear equation: 
$$
p(x) y'' + q(x)y' + r(x)y = g(x)
$$
Alternatively: 
$$
p(x) \frac{d^{2}y}{dx^{2}} + q(x) \frac{dy}{dx} + r(x)y = g(x)
$$
For now, we will consider if our equations are constants, that is the following equation: 
$$
y'' + ay' + by = g(x)
$$
We'll actually take an even simpler case, $g(x)=0$. We note that this is now a Homogenous Second Order Differential Equation: 
$$
y'' + ay' + by = 0
$$
## Homogenous Second Order DEs 
### Theorems
To solve our system above, we actually need some of the following theorems: 


> Theorem 1
> If $y_{1}(x), y_{2}(x)$ are both solutions of a Homogenous Second Order Linear DE, and $C_{1},C_{2}$ are any constants, then the linear combination: 
> $$y(x) = C_{1}y_{1}(x) + C_{2}y_{2}(x)$$
> This to is a valid solution to the HSOLDE. 

We can see a proof of this, for instance: 
$$
\begin{align}
y'' + ay' + by  & = 0 \\
(C_{1}y_{1} + C_{2}y_{2})'' + a(C_{1}y_{1}+C_{2}y_{2})' + b(C_{1}y_{1}+ C_{2}y_{2} )&  = 0 \\
C_{1}(y_{1}'' + ay_{1}' + by_{1}) + C_{2}(y_{2}'' + ay_{2}' + by)  & = 0 & \text{both are valid solutions, thus}\\
\implies C_{1}(0) +C_{2}(0) = 0
\end{align}
$$

> Theorem 2 (Uniqueness) 
> If $y_{1}(x)$ and $y_{2}(x)$ are linearly independent solutions to a homogenous 2nd order linear DE, then $y(x) = C_{1}y_{1}(x) + C_{2}y_{2}(x)$ is the General Solution.

Note that linear independence in this context is essentially stating that $y_{2}(x) \neq y_{1}(x)\implies\text{linear independence}$

### Solving HSODEs 
Consider now the following differential equation: 
$$
y'' + ay' + by = 0
$$
Recall that we can define and solve linear differential equations with the first degree: 
$$
y' + ky = 0 \implies y = e^{-kx}
$$
We can try using this solution above, then let's try $e^{rx}$ 
$$
\begin{align}
y'' + ay' + by  & =0 \\
(e^{rx})^{''} + a(e^{rx})^{'} + b(e^{rx}) & =0 \\
(r^{2}-ar+b) e^{rx} & =0
\end{align}
$$
Note that exponentials are never 0, thus we evaluate the quadratic inside to solve for 0 (where the solutions are our terms for our coefficients): 
$$
\begin{align}
r^{2} +ar + b  & = 0 \\
r & = \frac{-a\pm \sqrt{ a^{2}-4b }}{2}
\end{align}
$$
> [!ila] Accessory Equation
> Note that the equation we had above: 
> $$r^{2}+ar+b$$
> Is an accessory equation defined from:
> $$y'' + ay' + by = 0$$

We need to break this up per case depending on what that discriminant gives us: 

> Case 1: $a^{2}-4b >0$
> We thus find some $r_{1},r_{2}$ which are real and distinct, thus:
> $y_{1} = e^{r_{1}x}$, $y_{2} = e^{r_{2}x}$, and our general solution is thus:
> $$y(x) = C_{1}e^{r_{1}x}+C_{2}e^{r_{2}x}$$

For instance, consider the following: 

$$
\begin{align}
y'' + \frac{7}{3}y' -2y & =0  \\
\therefore , a= \frac{7}{3}, b  & = -2 \\
\text{auxillary equation} \implies r^{2} + \frac{7}{3}r -2  & = \left( r-\frac{2}{3} \right)(r+3) = 0 \\
 & \implies r_{1}=\frac{2}{3}, r_{2}=-3 \\
 y(x) & = C_{1}e^{\frac{2}{3}} + C_{2}e^{-3}
\end{align}
$$

> Case 2: $a^{2}-4b=0$
> We thus find solely one term of $r$: 
> $$r_{1}=r_{2} = -\frac{a}{2} = r$$
> Thus a solution is then: 
> $$y_{1} = e^{rx}$$
> We note that another solution is also: 
> $$y_{2} = xe^{rx}$$
> Thus: 
> $$y = C_{1}e^{rx} + C_{2}xe^{rx}$$

Showing that this does work: 
$$
\begin{align}
y_{2}'' + ay_{2}' + by_{2}  & = 0  \\
(xr^{2}e^{rx} + 2re^{rx} + 2re^{rx})  + a(xre^{rx} + e^{rx}) + bxe^{rx} & = 0 \\
(r^{2} + ar + b)xe^{rx} + (2r+1)e^{rx} & =0  \\
r^{2}+ar+b =0, (2r+1) = 0,  & \implies \text{valid solution}
\end{align}
$$
Consider now the following example: 

$$
\begin{align}
y'' - 6y' + 9y  & = 0 \\
\text{auxillary} \implies (r^{2}-6r + 9) & =(r-3)^{2} = 0 \\
r_{1}=r_{2}=r & =3 \\
\implies y & = C_{1}e^{3x} + c_{2}xe^{3x}
\end{align}
$$

> Case 3 $a^{2} -4b <0$
> In this case, our discriminant would give us a complex root: 
> $$\begin{align}r_{1} & =\alpha + i\beta \\r_{2} = \bar{r_{1}} & = \alpha-i\beta\end{align}$$
> Where
> $$\alpha = -\frac{a}{2}, \beta = \frac{\sqrt{ 4b-a^{2}}}{2}$$
> Recalling Euler's Formula:
> $$e^{i\theta}= \cos\theta + i\sin\theta$$
> Thus: 

$$
\begin{align}
y & = C_{1}e^{(\alpha+i\beta)x} + C_{2}e^{(\alpha-i\beta)x} \\
 & =C_{1}e^{\alpha x}(\cos\beta x +i\sin\beta x) + C_{2}e^{\alpha x}(\cos\beta x - i\sin\beta x) \\
 & =e^{\alpha x}[(C_{1}+C_{2})\cos\beta x + i(C_{1}-C_{2})\sin\beta x] \\
 & = e^{\alpha x}(A\cos\beta x + B\sin\beta x)
\end{align}
$$
Where we set $A = C_{1}+C_{2}$, and $B = i(C_{1}-C_{2})$. 

For instance, consider the following example: 
$$
\begin{align}
y'' - 3y' + 4y  & =0  \\
\implies r^{2} -3r +4  & \implies r = \frac{3\pm \sqrt{ 9-16 }}{2}\\ \\
r  & = \frac{3}{2} \pm i\sqrt{ \frac{7}{2} }\\
 y & = e^{\frac{3}{2}x}\left( A\cos\left( \sqrt{ \frac{7}{2}x } \right) + B\sin\left( \sqrt{ \frac{7}{2}x } \right)x \right)
\end{align}
$$
## Solving for Constants
> [!caution] Note
> This section of the note was written on the Friday Lecture. 
### IVPs 
For this case, we provide the initial value for our two derivatives: 
$$
y(x_{0}) = y_{0}\\
y'(x_{0}) = y_{1}
$$
That is, the initial value, and slope of a function at some desired point. 
### BVPs (Boundary Value Problems) 
We are given two values at some certain points: 
$$
\begin{align}
y(x_{0}) = y_{0} \\
y(x_{1})=y_{1}
\end{align}
$$
Or
$$
\begin{align}
y'(x_{0}) =y_{0} \\
y'(x_{1})=y_{1}
\end{align}
$$
Note that unlike IVPs, BVPs may not always have solutions. 

Take the following
$$
\begin{align}
y'' + y' - 2y  & = 0 \\
y(0)  & =2 \\
y'(0)  & =5
\end{align}
$$
Solving for auxillary and our solution: 
$$
\begin{align}
r^{2} + r - 2 & =0 \\
r_{1}=1, r_{2} & =-2 \\
y &(x)=C_{1}e^{x} + C_{2}e^{-2x}
\end{align}
$$
Finding the derivative: 
$$
\begin{align}
y'(x) & = C_{1}e^{x}-2C_{2}e^{-2x}
\end{align}
$$
Plugging in our initial conditions: 
$$
\begin{align}
y(0) =C_{1}+C_{2} & = 2  \\
y'(0) = C_{1}-2C_{2} & =5
\end{align}
$$
Solving the system , then $C_{1}=3$, $C_{2}=-1$, thus: 
$$
y=3e^x - e^{-2x}
$$

Consider now the following system: 
$$
\begin{align}
y'' + 4y' + 5y  & =0  \\
y(0) & = 1, y\left( \frac{\pi}{2} \right)= 0
\end{align}
$$
Finding the auxiliary equation: 
$$
\begin{align}
r^{2} + 4r + 5  & = 0 \\
\implies r & = \frac{-4\pm \sqrt{ 16-4(5) }}{2} \implies r = -2\pm i \\
\beta & = \frac{\sqrt{4 }}{2} = 1 \\
\alpha & = -2
\end{align}
$$
Then our general solution is thus: 
$$
\begin{align}
y= e^{-2x}(A\cos(x) + B\sin(x))
\end{align}
$$
We now need to fit our boundary conditions: 
$$
\begin{align}
y(0) = 1(A\cos(1) + B\sin(0)) = A  & = 1 \\
y\left( \frac{\pi}{2} \right) =e^{-\pi}\left( A\cos\left( \frac{\pi}{2} \right) + B\sin(1) \right) =e^{-\pi}B & =0 \\
\implies B =0 \\
\implies y & =e^{-2x}(\cos(x))
\end{align}
$$

Consider now another boundary expression: 
$$
y(\pi)=0
$$
Then: 
$$
\begin{align}
y(0) = 1(A\cos(1) + B\sin(0)) = A  & = 1  \\
y(\pi)) = e^{-2\pi}(A(-1)+B(0)) = -Ae^{-2\pi} & =0 \\
\implies A & =0\land 1\dots
\end{align}
$$
Note that we don't have constraints to $B$, and $A = 0,1$ at the same time. Thus there exists no possible conditions where we can satisfy our following boundary conditions. 