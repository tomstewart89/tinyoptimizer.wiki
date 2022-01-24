Now that we can represent matrices in code and use them to solve systems of linear equations, we're finally ready to optimize something!

Specifically, that something is a quadratic problem with linear equality constraints:

![](https://user-images.githubusercontent.com/2457362/150706181-58dd2074-8832-48aa-943e-ce91695fdb58.png)

To better understand the anatomy of one of these problems, let's look at a concrete example. Here's one with three decision variables (i.e. `x` has three elements) and two equality constraints:

![](https://user-images.githubusercontent.com/2457362/150705863-0a3ccd5a-4b41-44ee-a5b9-8d0c264a18c8.png)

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
