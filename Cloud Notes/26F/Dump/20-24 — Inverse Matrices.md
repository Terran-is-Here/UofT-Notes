---
updated_at: 2026-12-01T17:33:09.987-05:00
edited_seconds: 1000
course: ESC103H1
tags:
  - ESC103H1
"Lecture #": 20
Lecture Date: 2026-11-24
Week:
---
Hub: [[ESC103 Hub]]
Previous: [[19,20 — Boundary Value Problems]] 
Next: Final Unit! No more note sets from here! 

> [!caution] Note
> This is an extended noteset for this topic. 
> This also continued from content in the previous lecture. 

--- 
# Lecture Notes (20) 
> Written on 11-23
## Linear Transformations / Linear Maps 
A Linear Transformation is defined as the following: 

> [!theorem] Linear Transformation
> A linear transformation which maps a vector (or a set of vectors) to another set of vectors: 
> $$T: \mathbb{R}^{m} \mapsto \mathbb{R}^{n}$$

A linear transformation has to satisfy the following: 
1. Addition is preserved: $$T(\vec{u}+\vec{v}) = T(\vec{u}) + T(\vec{v})$$
2. Scalar Multiplication is Preserved:$$T(k\vec{u}) = kT(\vec{u})$$
3. A zero vector remains a zero vector (origin is preserved):    $$T(\vec{0}) = \vec{0}$$
For instance, take the following examples: 

### Examples
For instance, take the following linear transformation: 
$$
\begin{align}
T: \mathbb{R}^{2} \mapsto \mathbb{R}^{2} \\
\end{align}
$$
Where $T$ represents rotating a vector by $90\degree$ in the counter clockwise direction. This is a linear transformation. Consider now the following linear transformation: 
$$
T: \mathbb{R}^{2} \mapsto \mathbb{R}^{2}, \begin{bmatrix}
x_{1}\\x_{2}
\end{bmatrix} \mapsto \begin{bmatrix}
x_{1} + x_{2} + 5\\2x_{2}
\end{bmatrix}
$$
Note that in this context, the $0$ vector is not preserved. 

Consider now the following linear transformation: 
$$
\begin{align}
T: \mathbb{R}^{n} \mapsto \mathbb{R}^{n}: \vec{x} \mapsto A\vec{x}
\end{align}
$$
Where this is some $nm$ matrix. Checking this: 

$$
\begin{align}
T(\vec{u}+\vec{v})  & = A(\vec{u} + \vec{v}) = A\vec{u} + A\vec{v} = T(\vec{u}) + T(\vec{v}) \tag{matrix distribution} \\
T(k\vec{u}) & = A(k\vec{u}) = kA(\vec{u}) = kT(\vec{u}) \\
T(\vec{0})  & = A \vec{0} = \vec{0}
\end{align}
$$
## Inverse Matricese
Thus, with all these parameters, then this shows that multiplying a vector by a matrix is actually a linear transformation in disguise: 

> [!ila] Important Idea
> Given some linear transformation, where: 
> $$T(\vec{u}) \mapsto \vec{w} = T\vec{u}$$
> We let the matrix $A$ be the standard matrix of $T$, then: 
> $$T(\vec{u}) \mapsto A\vec{u} = T\vec{u} = \vec{w}$$

The question then arises, can we have some $T^{-1}=Q$? Some inverse transformation, and thus some inverse of $A$, where this returns us back to $\vec{U}$? We need the following requirement: 

> [!theorem] Invertibility
> A linear transformation $R:\mathbb{R}^{n} \mapsto \mathbb{R}^{n}$ is invertible if there exists some linear transformation $Q$ such that: 
> $$Q(T(\vec{u})) = \vec{u} = T(Q(\vec{u}))$$
> If some $Q$ exists, then we note that $Q$ is the inverse of $T$, and $T$ is a inversible matrix, defined by the following notation: 
> $$Q = T^{-1}$$

Note that we also have the additional requirement for a linear transformation to be invertible; it must be: 
1. Injective: 
   If, for some vector $T(\vec{u}) \mapsto \vec{v}$, and for some $T(\vec{w}) \mapsto \vec{v}$, then $\vec{u}=\vec{w}$. In other words, if two vectors map to the same vector, then they must be the same vector. 
   
   Recall that we pragmatically already saw this in [[11 — A-CR Matrix Factorization]], such as $A\vec{x}=\vec{b}$, where solutions are unique if and only if $T(\vec{x})$ is injective 
2. Surjective: 
   For some linear transformation $T$, $T$ reaches all vectors in the target space, that is:$$\text{surjective}\iff T(\vec{a}):\mathbb{R}^{n} \mapsto \mathbb{R}^{n}$$
   Then this implies that this linear transformation reaches **all** of $\mathbb{R}^{n}$. Or, in the converse, a function is not surjective if it does not reach all of $\mathbb{R}^{n}$. 
   In terms of a geometric interpretation, then for some $A\vec{x}=\vec{b}$, the column space of $A$ with respects to the dimension $\mathbb{R}^{n}$ of $\vec{x}$, then the column space of $A$ does not reach all of $\mathbb{R}^{n}$. 

# Lecture Notes (21) 
> Written on 11-30

## Inverse Transformation
Recall that Linear Transformations require themselves to be Injective and Surjective. Recall as well, that Linear Transformations are essentially Matrix Multiplication operations. 

As such, For some square Matrix $A$ ($n \times n$), we notate that $A$ is an invertible matrix $A^{-1}$, such that: 

$$
AA^{-1} =A^{-1}A= I
$$
That is, if given a system $A\vec{x}=\vec{b}$, then: 

$$
\begin{align}
A\vec{x}  & = \vec{b} \\
\cancel{ A^{-1}A }\vec{x} & = A^{-1}\vec{b}  & A^{-1}A = I\\
\vec{x}  & =A^{-1}\vec{b}
\end{align}
$$
That is: 
$$
\begin{align}
\vec{x}  & \underset{A}{\mapsto}\vec{B} \\
\vec{B} & \underset{A^{-1}}{\mapsto}\vec{x}
\end{align}
$$

Note that not all square matrices are invertible, $A$ is invertible if: 
1. $A$ must be in some $(n\times n)$ form of matrix. 
2. $A$ **must** be injective: 
   $T(x) = A\vec{x}$ must be injective ( that is, $A\vec{x}=\vec{b}$ has at most, one solution)
   Or in other words, all columns of $A$ are linearly independent. 
   That is, $\text{rank}(A) = n$ for some $n\times n$ matrix, and by extension, $\text{nullity}(A) =0 \implies \text{nullity}(A) = \vec{0}$. 
   As such, there are also no free variables present within our expression (that is, the associated GE-matrix is simply $I$). 
3. $A$ **must be** Surjective: 
   $A\vec{x} = \vec{b}$ is always consistent. 
   $A$'s column space is all of $\mathbb{R}^{n}$, that is $\text{rank}(A)=n$ as per above. 
   No $0$ rows in the RREF of $A$. 

Combining (2) and (3) together, then we find that, for some invertible matrix, the RREF has the following properties: 
1. Every Column has a leading one. 
2. No zero rows exist. 

As such, we find that: 
> The RREF of an invertible Matrix $A$ is the Identity Matrix. 
## Inverse Matrix Properties
If a matrix $A$ is invertible then: 
* $A$ must only have **one** inverse (or in other words, the inverse is unique). That is:
  If $B,C$ are inverses of $A$, then $BA = I, AC = I$. As such: 
  $$(BA)C = B(AC) \\ IC = IB \implies C=B$$
* The inverse of $AB$ is $B^{-1}A^{-1}$. 

Note that if we want to multiply this to obtain the Identity Matrix, then: 
$$
\begin{align}
(??)B^{-1}A^{-1}  & =(??) I &(??) = (AB) \\
(AB)B^{-1}A^{-1} & =ABI  \\
A(\cancel{ BB^{-1} })A^{-1} & = AB \\
AA^{-1} & = AB \\
I  & = AB \\
\implies (AB)^{-1} & = B^{-1}B^{-1}
\end{align}
$$
* Elementary Matrices are **invertible**. 

For instance, consider the following: 
$$
E = \begin{bmatrix}
1 & 0 & 0 \\
-5 & 1 & 0 \\
0 & 0 & 1
\end{bmatrix} \to r_{2}: r_{2}-5r_{1}
$$
Recall from [[12 — Elementary Row Operations]] that these indicate row operations, as such: to reverse this, we add $5r_{1}$ to $r_{2}$, that is: 
$$
E^{-1} = \begin{bmatrix}
1 & 0 & 0 \\
5 & 1 & 0 \\
0 & 0 & 1
\end{bmatrix}
$$
To show that they are inverses, then: 
$$
\begin{align}
\begin{bmatrix}
1 & 0 & 0 \\
-5 & 1 & 0 \\
0 & 0 & 1
\end{bmatrix} \begin{bmatrix}
1 & 0 & 0  \\
5 & 1 & 0  \\
0 & 0 & 1
\end{bmatrix} = \begin{bmatrix}
1 & 0 & 0 \\
-5 +5=0 & 1 & 0 \\
0 & 0 & 1
\end{bmatrix} = \begin{bmatrix}
1 & 0 & 0 \\
0 & 1 & 0 \\
0 & 0 & 1
\end{bmatrix}
\end{align}
$$

# Lecture Notes (22)
> Written on 12-01 (december, how queerious)

Recall that when we perform a linear transformation (or multiplying by a matrix), we denote that it is invertible if it is injective and surjective. 
* Or, in other words, RREF of an invertible matrix $A$ is the identity matrix. 
## Deriving The Inverse of a Matrix
We use Gaussian Elimination to find the inverse of a matrix. Recall that [[14 — Gaussian Elimination]] gives us: 
$$
\begin{align}
EA\vec{x} & = E\vec{b}
\end{align}
$$
Recall that we wanted to get this where $EA =I$, which was the goal of Gaussian Elimination (getting to RREF), thus $E=A^{-1}$ by definition. We can see this when: 

$$
\begin{align}
AA^{-1}  & =I \\
E_{1}AA^{-1} & =E_{1}I \\
 & \vdots \\
E_{k}E_{k-1}\dots E_{2}E_{1}AA^{-1} & = E_{k}E_{k-1}\dots E_{2}E_{1}I
\end{align}
$$
Where get this system into the RREF, recalling that if $A$ is invertible, then $R_{0} A =I = EA$, thus we have: 
$$
A^{-1} = E_{k}E_{k-1}\dots E_{2}E_{1}I
$$
Or in other words: 
$$
A^{-1} = E_{k}E_{k-1}\dots E_{2}E_{1}
$$
### Example
For instance, for a 2x2 matrix: 
$$
\begin{align}


\left[\begin{array}{cc|cc}
 a & b & 1 & 0 \\
 c & d & 0 & 1
\end{array} \right] & R_{2}: R_{2} - \frac{c}{a}r_{1} \\
\left[\begin{array}{cc|cc}
 a & b & 1 & 0 \\
 0 & d-\frac{bc}{a} & -\frac{c}{a} & 1
\end{array} \right] \\
\left[\begin{array}{cc|cc}
a & b & 1 & 0 \\
0 & \frac{ad-bc}{a} & -\frac{c}{a} & 1  
\end{array} \right] & \iff ad-bc = 0, \text{A is not invertible} 
\end{align}
$$
> Note that for our matrix $A$, where $A=\begin{bmatrix}a & b\\c & d\end{bmatrix}$, then it is not invertible if $\det \begin{bmatrix}a & b \\c & d\end{bmatrix} = ad-bc = 0 \implies$ this matrix is not invertible. Continuing our row reduction, then: 

$$
\begin{align}
\left[\begin{array}{cc|cc}
 a & b & 1 & 0 \\
 0 & \frac{ad-bc}{a} & -\frac{c}{a} & 1
\end{array} \right] & R_{2}: R_{2} * \frac{a}{ad-bc} \\
\left[\begin{array}{cc|cc}
 a & b & 1 & 0 \\
 0 & 1 & -\frac{c}{ab-bc} & \frac{a}{ad-bc}
\end{array} \right] & R_{1}: R_{1} - bR_{2} \\
\left[\begin{array}{cc|cc}
 a & 0 & 1+\frac{bc}{ab-bc}  & -\frac{ba}{ad-bc} \\
 0 & 1 & -\frac{c}{ab-bc} & \frac{a}{ad-bc}
\end{array} \right] & R_{1}: \frac{R_{1}}{a} \\
\left[\begin{array}{cc|cc}
 1 & 0 & \frac{d}{ab-bc} & -\frac{ab}{ad-bc} \\
 0 & 1 & -\frac{c}{ad-bc} & \frac{a}{ad-bc}
\end{array} \right]
\end{align}
$$
Or in other words: 
$$
A = \begin{bmatrix}
a & b\\c & d
\end{bmatrix}
$$
Then it's inverse is defined my
$$
A^{-1} = \frac{1}{ad-bc} \begin{bmatrix}
d & -b\\-c & a
\end{bmatrix}
$$
Or: 
$$
A = \begin{bmatrix}
a & b\\c & d
\end{bmatrix} \implies A^{-1} =\frac{1}{\det A}\begin{bmatrix}
a & -b\\-c & a
\end{bmatrix}
$$
> [!ila] Note
> For an invertible matrix $A$, we can represent it as: 
> $$A^{-1} = E_{k}E_{k-1}\dots E_{2}E_{1}$$

From the idea above, then: 
$$
A = (A^{-1})^{-1} = (E_{k}E_{k-1}\dots E_{2}E_{1})^{-1}
$$
Or, recalling our properties from earlier: 
$$
=E_{k}^{-1}E_{k-1}^{-1}\dots E_{2}^{-1}E_{1}^{-1}
$$
Noting that these are also elementary matrices, where the implication is simply having the operation occur in the reverse order. With this, we get the set of Inverse Matrix Theorems: 
## Inverse Matrix Theorem
For some square $n\times n$ matrix $A$, $A$ is invertible if: 
1. $A\vec{x}=\vec{b}$ has only one unique solution to $\vec{x} \to \vec{b}$. 
2. $A\vec{x}=\vec{0}$ has only one unique solution, where $\vec{x}=\vec{0}$. 
3. $A\vec{x}=\vec{b}$ is always consistent.
   Note that this only really becomes equivalent to our above statements in the general case if and only if $A$ is a square matrix. 
4. the RREF of $A$ is $I_{n}$, that is an identity matrix of size $n\times n$. 
5. $A$ is expressible as a product of elementary matrices. 
