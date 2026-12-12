---
updated_at: 2026-12-12T13:47:10.271-05:00
edited_seconds: 190
course:
tags:
"Lecture #": 0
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

---
# Anki Cards
What is the definition of Integrating by Parts?::$$\int u\,dv = uv-\int v\,du$$
