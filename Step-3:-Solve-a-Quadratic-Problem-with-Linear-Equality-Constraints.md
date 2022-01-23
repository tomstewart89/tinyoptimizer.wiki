Now that we can represent matrices in code and use them to solve systems of linear equations, we're finally ready to optimize something!

Specifically, that something is a quadratic problem with linear equality constraints:

![](https://user-images.githubusercontent.com/2457362/150670985-ad100c55-4a0d-4bae-95f3-15b44a0a4880.png)

To make that a bit more concrete, here's an example of such a problem:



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
