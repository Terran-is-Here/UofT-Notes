---
updated_at: 2026-12-03T14:09:25.757-05:00
edited_seconds: 700
course: ESC194H1
tags:
  - ESC194H1
"Lecture #": 34
Lecture Date: 2026-11-30
Week:
---
Hub: [[ESC194 Hub]]
Previous: [[33 — Linear Equations]]
Next:
> [!quote] Recommended Reading 
> Stewart Section 5, (???), [[25 — Inverse Functions]]
--- 
# Lecture Notes
Complex Numbers form quite an integral part in terms of how we solve Second Order Differential Equations. 
## The Complex Number System
Recall from [[02 — The Real Number System]], that from CORA, we wanted to include all solutions to algebraic numbers: 
$$
x^{2} = 2 \implies x = \sqrt{ 2 }
$$
Where this led to us including the irrational numbers into the real number system, that is to allow solutions to these values to exist. However, we do not actually have solutions to systems like these: 
$$
x^{2 } =-1
$$
We actually need to solve this kind of problem when we have to deal with second order differential equations. We need to extend our field into the Complex Numbers. To solve with the problem above, we define a new kind of value: The Imaginary Number: 

> [!theorem] Complex Unit 
> We define the unit $i$ as our complex unit, where: 
> $$i^{2} = -1$$

As such, from here, we define the field of complex numbers as the following: 
$$
z = a+ib
$$
Where $a,b \in \mathbb{R}$, we notate the complex numbers as $\mathbb{C}$, that is $z\in \mathbb{C}$. 
* We define $a$ as the *real* part of our complex number,
* We define $i$ as the imaginary part of our complex number
That is: 
$$
\begin{align}
 & \iff z  =a+bi \\
 & \implies \mathrm{Re}(z) = a \\
 & \implies \mathrm{Im}(z) = b
\end{align}
$$
We normally exhibit these in terms of a plane, where we have the imaginary axis vertically, and the real axis horizontally. That is $\mathbb{R} \to x, \mathbb{I} \to y$, or more specifically, for some complex number $z$, $x\to \mathrm{Re}(z), y\to \mathrm{Im}(z)$. For instance: 
* $(1,1) = 1 + i$  
* $-\frac{3}{2}, \frac{1}{2} = -\frac{3}{2}, \frac{1}{2}i$

We also have the following important values: 
$$
\begin{align}
0 & = 0 + 0i  & \text{(the origin)}\\
1  & = 1 + 0i  & (\text{unit vector in the reals})\\
i & = 0 + 1i  & (\text{unit vector in the imaginary})
\end{align}
$$
The plane formed by complex numbers is notated as the complex plane, notated as the following: 
$$
C = \{ a+ib: a,b \in \mathbb{R} \}
$$

### Polar Representation
We can also express our complex number in a polar representation. Note that for some polar number $z=a + bi$, we can also notate it as the angular and magnitude component of a vector leading to that point. These terms actually have specific names: 

 > [!theorem] Modulus 
 > The Modulus of some complex number $z = a + bi$ is represented as the following: 
 > $$|z| = |a+ib| = \sqrt{ a^{2} + b^{2} }$$
 > In other words, it's basically Pythagorean Theorem as per usual, but **specifically** the real components of a complex number. 
 
 > [!theorem] Argument
 > The Argument of some complex number $z=a+bi$ is represented as the following: 
 > $$\text{arg}(z) $$
 > Where this represents the angle made with the real axis. 
 
 Note that the argument is **not unique**. We can always go around a circle to point, such as: 
$$
\text{arg}(z) = \theta \implies \text{arg}(z) = \theta + 2k\pi, k\in \mathbb{Z}
$$
As such: 
$$
\begin{align}
|z|\cos(\text{arg}(z))  & = \mathrm{Re}(z) = a \\
|z|\sin(\text{arg}(z))  & = \mathrm{Im}(z) = b \\
|z|\tan(\text{arg}(z))   & = \frac{\mathrm{Im}(z)}{\mathrm{Re}(z)} = \frac{b}{a} \iff a\neq0
\end{align}
$$

We normally notate $|z| = r$, or essentially some radius, then: 
$$
r = |z| = \sqrt{ a^{2} + b^{2} }
$$
From this, we can construct our polar representation as the following: 
$$
\begin{align}
z & = a+bi \\
\implies z & = r\cos \theta + ir\sin\theta & r\cos\theta = a, r\sin\theta = b
\end{align}
$$


This can be seen in the following examples: 
$$
\begin{align}
|2|  & = z &  \text{arg}(2) &  = 0 \\
|1 + i| & = \sqrt{ 2 } &  arg(1+i)  & = \frac{\pi}{4} \\
|i| & = 1 & arg(i) & = \frac{\pi}{2} \\
|-\sqrt{ 3 } + i|  & =\sqrt{ 2 } & arg(-\sqrt{ 3 } + i) & = \frac{5\pi}{6}
\end{align}
$$
### Complex Conjugates 
We define the Conjugate as reflecting the sign of our function across the real axis: 
$$
\begin{align}
z  & = a + bi \\
\bar{z} & = a-bi
\end{align}
$$
Where we notate a conjugate symbolically by the addition of a bar over a variable being applied. This can be seen in the following examples: 
$$
\begin{align}
z   = 2-3i  & \implies \bar{z} = 2+3i \\
z  = 2 &  \implies \bar{z} = 2 \\
z=-3i & \implies \bar{z} = 3i
\end{align}
$$
## Complex Arithmetic 
Consider the two following complex numbers: 
$$
\begin{align}
z = a+bi, w = c+di
\end{align}
$$
We notate the following operations: 
$$
\begin{align}
z + w  & = (a+c) + (b+d)i & \text{add real \& imaginary} \\
z - w & = (a-c) + (b-d)i
\end{align}
$$
Since $\mathbb{R} \subset \mathbb{C}$, $\mathbb{C}$ follows the same properties that we have in the [[02 — The Real Number System]] in terms of fundamental properties: 
$$
\begin{align}
z + w  & = w + z \\
(z_{1} + z_{2}) + z_3  & = z_{1} + (z_{2} +z_{3})
\end{align}
$$
Our Triangle Inequality also pops up: 
$$
|z_{1} \pm z_{2}| \leq \left| z_{1}\right| + \left|  z_{2}\right|
$$
We also notate that Conjugates also follow the properties above: 
$$
\overline{z + w} = \bar{z} + \bar{w}
$$
> For instance: 

$$
\begin{align}
(2+3i) + (4-5i)  & = 6-2i \\
\overline{(2+3i)} + \overline{(4-5i)}  & =(2-3i) +(4+5i) = 6+2i = \overline{(6-2i)}
\end{align}
$$
### Products & Multiplication
The product of two complex numbers can be expressed as the following: 
$$
(a +bi)(c+di) = (ac-bd) - i(ad+bc)$$
This is simply binomial multiplication as previously, although you just need to be careful in terms of the $i^{2} = -1$ property showing up as per usual. 

Note however that if we multiply a complex number with it's conjugate: 
$$
\begin{align}
(a+bi)(a-bi)  & = a^{2} + iab - iab - i^{2}b^{2} \\
 & =a^{2} + b^{2} = |z|^{2}
\end{align}
$$
Or in other words, we get the Modulus squared of a complex number, if we multiply it with it's conjugate. We also note that this operation also follows our fundamental rules from earlier: 

$$
\begin{align}
z_{1}z_{2}  & = z_{2}z_{1} \\
(z_{1}z_{2})z_{3} & = z_{1}(z_{2}z_{3}) \\
z_{1}(z_{2}+z_{3}) & = z_{1}z_{2} + z_{1}z_{3}
\end{align}
$$
We also have that: 
$$
\overline{z_{1}z_{2}} = \bar{z_{1}}\bar{z_{2}}
$$
The one above can be seen as the following: 

$$
\begin{align}
\overline{(a+ib)(c+id)} & = \overline{(a+ib)} \overline{(c+id)} \\
\overline{(ac-bd) + i(ad+bc)}  & =  (a-ib)(c-id)\\
(ac-bd) - i(ad+bc) & =(ac-bd) - i(ad+bc)
\end{align}
$$
#### Extending to Polar
If we extend this to our polar numbers, we find that: 

$$
\begin{align}
z_{1}  & = r_{1}(\cos\theta + i\sin\theta) \\
r_{2} & = r_{2}(\cos \phi + i\sin \phi)
\end{align}
$$
Where: 
$$
\begin{align}
r_{1}  & = \left| z_{1}\right| & \theta & =  \text{arg}(z_{1}) \\
r_{2} & = \left| z_{2}\right| & \phi & = \text{arg}(z_{2})
\end{align}
$$
Then: 
$$
\begin{align}
z_{1}z_{2}  & = r_{1}r_{2} (\cos\theta + i\sin\theta)(\cos \phi + i\sin \phi) \\
 & =r_{1}r_{2}[(\cos\theta \cos \phi - \sin\theta \sin \phi) + i(\sin\theta \cos \phi + \cos\theta \sin \phi)] \\
 & =r_{1}r_{2}[\cos(\theta + \phi) + i\sin(\theta+\phi)]
\end{align}
$$
Then: 
$$
\begin{align}
\text{arg}(z_{1}z_{2})  & = \text{arg}(z_{1}) + \text{arg}(z_{2}) \implies \text{arg}(z_{1}z_{2}) = \theta + \phi
\end{align}
$$
Note that this takes a similar form to how we defined our Logarithmic functions, where a function of a product can be broken up as the sum of the functions. 

# Lecture Notes (2)
 > [!caution] Note
 > From here, this was written on 12-03. 

 Consider now if we had a larger prod
 



---
# Pre-Lecture Notes
> [!caution] Note
> This section was (primarily) written out of my own memory pertaining to the world of Complex Numbers, thus lending to quite a surface level field of the field of $\mathbb{C}$. 

## Imaginary Numbers
Consider the following expression: 
$$
2x^{2} - 2x + 1 = 0
$$
The solutions for this can be given by the quadratic formula: 
$$
\frac{4 \pm \sqrt{ 4 - 4*2*1 }}{4} = \frac{4\pm \sqrt{ -4 }}{4}
$$
The question then arises, $\sqrt{ -4 }$, what does this equal to? Recall from inverse functions that: 
$$
\begin{align}
f(x)  & = x^{2} & \mathbb{R}\mapsto[0,\infty) \\
f^{-1}(x)  & =\sqrt{ x } & [0,\infty) \mapsto \mathbb{R}
\end{align}
$$
Our square root function inherently by itself does not have the idea of a negative number within it's inherent domain. In fact, it's not even part of it's domain at all $\forall \mathbb{R}$. We can see this intuitively, as the square root asks us "what number to square which gives us the thing we're square rooting", and all squares in $\mathbb{R}$ inherently result in positive numbers.

We have to expand our domain past the real number system by introducing the concept of the imaginary number: 

> [!theorem] Imaginary Number
> We define the symbol $i$ as having the following properties: 
> $$i^{2}=-1$$
> Thus:
> $$\sqrt{ -1 }=i$$
> We define the range of numbers which are some multiple of $i$ as being within the set of Imaginary Numbers:
> $$c = ni \implies c\in \mathbb{I}$$

We also now expand this, to define the set of Complex Numbers: 
> [!theorem] Complex Number
> We define a complex number as the following: 
> $$a+bi$$
> Where $a$ is some real number, and $b$ is some multiple of an imaginary number. In other words, $a\in \mathbb{R}$, $b\in \mathbb{I}$. This number is part of the set of Complex Numbers, composed of numbers of this same form, and are notated as being members of the set $\mathbb{C}$. 
> > We can also alternatively notate this as an ordered pair: 
> > $$(a,b)$$
> > Where $a$ corresponds to our real coefficient, and $b$ corresponds to our imaginary component. 
> 
> We also note that $\mathbb{R} \subset \mathbb{C}$, as well as $\mathbb{I}\in \mathbb{C}$. In other words, the real and imaginary numbers are subsets of the set of complex numbers. 

Considering now our earlier expressions: 
$$
\begin{align}
f(x)  & = x^{2} & \mathbb{R}\mapsto[0,\infty) \\
f^{-1}(x)  & =\sqrt{ x } & [0,\infty) \mapsto \mathbb{R}
\end{align}
$$
If we let $x\in \mathbb{C}$, we note that this function would map to *all* of $\mathbb{R}$ (well i mean, it would map to $\mathbb{C}$ too, but would be restricted to real-numbered coefficients): 
$$
\begin{align}
f(x)  & = x^{2} & \mathbb{C}\mapsto \mathbb{C} \\
f^{-1}(x)  & =\sqrt{ x } & \mathbb{C} \mapsto \mathbb{C}
\end{align}
$$
In this case, using our above definitions, then our solutions to $2x^{2}-2x+1=0$ are: 
$$
x=\frac{4\pm2i}{4} = 1 \pm 0.5i, x\in \mathbb{C}
$$
## The Complex Plane