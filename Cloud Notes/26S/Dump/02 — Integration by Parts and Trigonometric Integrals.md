---
updated_at: 2026-12-26T11:47:50.483-05:00
edited_seconds: 570
course: ESC195S1
tags:
  - ESC195S1
"Lecture #": 2
Lecture Date: 2026-12-12
Week:
cards-deck: 26S::ESC195
---
Hub: [[ESC195 Hub]]
Previous: [[01 — Review]]
Next:
> [!quote] Recommended Reading 
> Stewart Section 7.1, 7.2

--- 
# Lecture Notes

---
# Pre-Lecture Notes
## Integration By Parts
One of the core parts of the integration techniques that we will learn in this course, is that each differentiation rule discussed has a corresponding integration rule. Consider now the following expression: 
$$
L(x) = f(x)g(x)
$$
Recalling that when we differentiate this, we find that: 
$$
\begin{align}
[f(x)g(x)]' & = f'(x)g(x) +f(x)g'(x)
\end{align}
$$
As is expected with the chain rule! As such, we find that: 
$$
\begin{align}
\int[f(x)g(x)]' \,dx  & =\int[f'(x)g(x)]\,dx+\int f(x)g'(x)\,dx \\
f(x)g(x) & = \int f'(x)g(x)\,dx + \int f(x)g'(x) \\
\implies \int f(x)g'(x) \,dx& = f(x)g(x) - \int f'(x)g(x) \tag{1}\,dx
\end{align}
$$
Expression $(1)$ here is what we define as the definition of Integrating By Parts. Using alternative notation: 
* Let $u=f(x)$, $g=v$, then $du=f'(x)\,dx$ and $dv=g'(x)\,dx$, thus: 
$$
\implies \int u\,dv = uv - \int v\,du
$$
This is what we define as the *formula* for integrating by parts: 
> [!theorem] Integration By Parts
> $$\int u\,dv = uv - \int v\,du$$
> Where $u,v$ are functions, and $du = u'\,dx$ and $dv=v'\,dx$

In terms of actually applying this, given some expression: 
$$
\int f(x)g(x)\,dx
$$
Can we express $g(x)$ as the derivative of some other function? That is can we express $g(x) = w'(x)$, then: 
$$
\int f(x)g(x) = \int f(x)w'(x) = f(x)w(x) -\int w(x)f'(x)\,dx
$$
Note that the problem on the right side may also result in the additional use of another application of the Integration by Parts formula. 
### Examples
Consider the following expression: 
$$
\int x\sin x\,dx
$$
Recall that we want to express this as some $\int f(x)g'(x)\,dx$, thus we set that: 
* $dg = \sin(x)\,dx \implies g = -\cos(x)$ 
* $u = x\implies du=dx$
Then we can rewrite this expression as the following: 
$$
\begin{align}
\int x\sin x\,dx  & = \int x\,dg \\
\int x\,dg & = x(-\cos(x)) - \int-\cos(x)\,dx \\
 & =-x\cos(x)+\sin(x) + C
\end{align}
$$

Consider now the following expression: 
$$
\int x^{2}e^{x}\,dx
$$
Noting that we can express $f'(x) = e^{x} \iff f(x)  =e^{x}$, then using the integration by parts formula: 
$$
\begin{align}
\int x^{2}e^{x} \,dx = x^{2}e^{x} - \int 2xe^{x}\,dx
\end{align}
$$
Noting as well now that to integrate the expression on the right, we have that if we set $f'(x) = e^{x} \iff f(x) = e^{x}$, then: 
$$
\begin{align}
\int x^{2}e^{x}\,dx  & = x^{2}e^{x}-\int 2xe^{x}\,dx & f'(x) = e^{x} \implies f(x) = e^{x} \\
\int x^{2}e^{x}\,dx & = x^{2}e^{x} - \left[ 2xe^{x} - \int 2e^{x}\,dx \right]  & \int 2e^{x}\,dx = 2e^{x}  +C_{1}\\
\int x^{2}e^{x}\,dx & = x^{2}e^{x} - 2xe^{x }+ 2e^{x} + -2C_{1} \\
 & = e^{x}(x^{2}-2x+2)  +C & C = -2C_{1}
\end{align}
$$

Consider now as well the following expression: 
$$
\int e^{x}\sin x\,dx
$$
Considering that if we set $f'(x) = \sin(x) \implies f(x) = -\cos(x)$, then: 
$$
\begin{align}
\int e^{x}\sin(x)\,dx  & = -e^{x}\cos(x) - \int e^{x}(-\cos(x))\,dx \\
 \int e^{x}\sin(x)\,dx& =-e^{x}\cos(x) + \int e^{x}\cos(x)\,dx
\end{align}
$$
Note that if we perform the same operation again on the right side, we find that: 
$$
\begin{align}
\int e^{x}\cos(x)\,dx & = e^{x}\sin(x) - \int e^{x}\sin(x)\,  & \iff \cos(x) = f'(x) \implies \sin(x)=f(x)
\end{align}
$$
Resubstituting this into our expression, then: 
$$
\begin{align}
\int e^{x}\sin(x)\,dx & = -e^{x}\cos(x) + e^{x}\sin(x) - \int e^{x}\sin(x) \\
2\int e^{x}\sin(x)\,dx & = -e^{x}(\cos(x) - \sin(x)) \\
\int e^{x}\sin(x)\,dx & = -\frac{1}{2}e^{x}(\cos(x)-\sin(x)) \\
 & = \frac{e^{x}}{2}[\sin(x)-\cos(x)]
\end{align}
$$
Note what occurred with this expression though. The cyclodifferentiable nature of our trigonometric functions often results in the application of Integration By Parts *returning* the same expressions for integration by parts. 
## Integration By Parts + Definite Integrals 
Recall from [[20 — The Fundamental Theorem of Calculus]] that we had the following definition for how a definite integral could be evaluated: 
$$
\int_{a}^{b}f(x)\,dx = F(b)-F(a) = \left. F(x)\right|_{a}^{b}
$$
Recall as well that we defined integration by parts by the following: 
$$
\begin{align}
[f(x)g(x)]' & = f(x)g'(x) + f'(x)g(x) \\
\int [f(x)g(x)]' \,dx& = \int f(x)g'(x)\,dx + \int f'(x)g(x)\,dx \\
f(x)g(x)-\int f(x)g'(x)\,dx & \, = \int f'(x)g(x)\,dx \\
\int f'(x)g(x) & = f(x)g(x) - \int f(x)g'(x)\,dx
\end{align}
$$
Note that in terms of a definite integral, and noting that if we are integrating with the same bounds for all expressions, thus we find the following expression for Integrating by Parts with respects to an interval: 
$$
\int_{a}^{b}[f(x)g(x)]' \,dx = \left. f(x)g(x)\right|_{a}^{b} - \int_{a}^{b}g(x)f'(x)\,dx
$$
Note that the notation $\left. f(x)g(x)\right|_{a}^{b} = f(b)g(b)-  f(a)g(a)$; where the vertical bar asks us to evaluate and take the difference of our function within that interval. 



---
# Anki Cards
What is the definition of Integrating by Parts?::$$\int u\,dv = uv-\int v\,du$$
