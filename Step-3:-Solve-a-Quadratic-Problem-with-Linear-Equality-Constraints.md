# Quadratic Problems with Linear Equality Constraints

Now that we can represent matrices in code and use them to solve systems of linear equations, we're finally ready to optimize something!

Specifically, that something is one of these problems:

![](https://user-images.githubusercontent.com/2457362/150706181-58dd2074-8832-48aa-943e-ce91695fdb58.png)

If this expression makes perfect sense to you then [skip ahead]()! If not then let's break this down a bit.

First off, here's an example of a quadratic problem:



 a quadratic problem with linear equality constraints. That's kind of a mouthful so let's break this down:

* A quadratic function that takes a vector `x` and returns something to the effect of `x[1]^2 + `the sum of any combination of `k* x[i]` * `x[j]` and `l * x[i]` where `k` / `l` are any multipliers you like and `i` / `j` are any indices of `x`.
* Linear equality constraints means that 

## Solving Quadratic Problems with Linear Equality Constraints

At this point you might be thinking that this problem formulation is oddly specific and a strange choice for the very first thing to try to optimize. As it turns out though, its structure happens to lend itself quite nicely to optimizing and ultimately boils down to solving a system of linear equations!

Before we get into all that though, let's go over what constitutes optimality in this case and for that we need to talk about the KKT conditions (insert obligatory explanation of why they're not just called the KT conditions here) 

In any optimization problem we 

What this means is that we want to find the values for some set of decision variables (that we'll refer to as `x`) that minimizes a quadratic function of those variables.

 A quadratic problem means that the function to be minimized can contain the first or second powers of any of the decision variables   , which can be written like so:


There's a fair bit going on in that short expression so let's look at a concrete example to better . Here's one with three decision variables (i.e. `x` has three elements) and two equality constraints: break it down a bit before we think about solving it.


To better understand the anatomy of one of these problems, 

![](https://user-images.githubusercontent.com/2457362/150705863-0a3ccd5a-4b41-44ee-a5b9-8d0c264a18c8.png)

And if we expand out all the matrix multiplications we'll end up with:

(Note that the `^T`s here represent )

At this point you might be thinking that this is an oddly specific problem set up 
That expression might be a bit too compact to  




In other words, we want to minimize a cost function that contains any combination of the elements of `x` multiplied by  element of `x` multiplied by any other element of `x` plus any element of `x`. For example here's one:



At this point you might be wondering:

* Why have we chosen this one specific problem set up to optimise?

* This seems pretty niche, do we actually encounter many problems like this in practice?



\\minimize \begin{bmatrix}
x_1 & x_2 & x_3
\end{bmatrix}

\begin{bmatrix}
2 & -2  & -3 \\ 
5 & 0 & 3 \\ 
1 & 1 & 0
\end{bmatrix}
\begin{bmatrix}
x_1 \\ 
x_2 \\ 
x_3
\end{bmatrix}

+ \begin{bmatrix}
2 & -2  & -3 \\ 
5 & 0 & 3 \\ 
1 & 1 & 0
\end{bmatrix}
\begin{bmatrix}
x_1 \\ 
x_2 \\ 
x_3
\end{bmatrix}

\\
\\
\\ subject\ to \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \

\begin{bmatrix}
2 & -2  & -3 \\ 
5 & 0 & 3 \\ 
1 & 1 & 0
\end{bmatrix}
\begin{bmatrix}
x_1 \\ 
x_2 \\ 
x_3
\end{bmatrix} = \begin{bmatrix}
3 \\ 
4 \\ 
5
\end{bmatrix}
