# Quadratic Problems with Linear Equality Constraints

Now that we can represent matrices in code and use them to solve systems of linear equations, we're finally ready to optimize something!

Specifically, that `something` is one of these problems:

![](https://user-images.githubusercontent.com/2457362/150706181-58dd2074-8832-48aa-943e-ce91695fdb58.png)

If this expression makes perfect sense to you then [skip ahead](https://github.com/tomstewart89/tinyoptimizer/wiki/Step-3:-Solve-a-Quadratic-Problem-with-Linear-Equality-Constraints#solving-quadratic-problems-with-linear-equality-constraints)! If not then let's break this down a bit.

## Quadratic Problems

First off, here's an example of a quadratic function:

![](https://user-images.githubusercontent.com/2457362/150784258-8fcfa147-bd38-45b0-8719-beb5507f466a.png)

The things to note here are:
* The output is a scalar (which we want to minimise)
* That output is made up of the sum of the elements of `x` multiplied with each other or with some constant
* The input is one or more variables `x_1` ... `x_n` (which we want to solve for)

Just as with the equations on the previous page, we can turn this expression into a much more lovely, compact one using matrix notation:

![](https://user-images.githubusercontent.com/2457362/150914503-7a4da036-b334-427a-add5-7cdb895d580d.png)

Note that the terms involving two elements of `x` multiplied together are gathered up into that matrix on the left and the rest are collected in the vector on the right. Note that we technically could add a constant to this function, but it won't change the optimal `x` so we needn't bother.

If we generalize and denote that matrix above as `Q` and the vector as `c` then we arrive at the top half of the problem definition at the top of this page:

![](https://user-images.githubusercontent.com/2457362/151467403-6e7b604c-43d5-44ff-9f07-221c277bee75.png)

## ... with Linear Equality Constraints

Constraints are, as the name suggests, rules that we place on the values of `x` while we attempt the minimize the cost function. In this case we're dealing with linear equality constraints (as opposed to non-linear and/or inequality constraints that we'll look at later) which means that some linear combination of the terms in `x` should add up to equal some constant. For example:

![](https://user-images.githubusercontent.com/2457362/151085392-2660e83d-9186-41b7-a068-6745895d69ac.png)

We can impose multiple constraints so long as together they don't rule out every possible value for `x`, so let's add another:

![](https://user-images.githubusercontent.com/2457362/151085841-9385e9ce-909a-4c78-8a60-5015bc243a7b.png)

And as usual we can use matrix notation to express this more nicely:

![](https://user-images.githubusercontent.com/2457362/151086185-76c0cefa-fea9-4865-bc7c-98e41db65d15.png)

And if we denote the matrix on the left as `A` and the vector on the right side of the equality as `b` then we end up with the bottom half of the problem definition at the top of this page.

Note that for reasons that we'll see in a moment, it's more convenient to move `b` to the left side of the equality and now the whole function (that we'll denote `h`) just needs to equal zero:

![](https://user-images.githubusercontent.com/2457362/151467389-e6a7a440-2c79-4da7-b605-bab65cff55bf.png)

# Our First Optimization

At this point you might be thinking that this problem formulation is oddly specific and a strange choice for the very first thing to try to optimize. As it turns out though, optimizing this particular problem boils down to solving a system of linear equations! Before we get into all that though, we have to talk about Lagrange multipliers.

## Lagrange Multipliers

In short, the method of Lagrange multipliers allows us to convert a constrained optimization problem (like the one above) into an unconstrained one. There's a bunch of good ways to solve unconstrained optimization problems so from there we can use gradient descent (more on that later) or even just directly solve for the values of `x` for which the cost function has a gradient of zero.

To do that we need to form what's called the Lagrangian which looks like this:

![](https://user-images.githubusercontent.com/2457362/151469850-f0fb12ea-122e-41d5-be9c-ceff0776ff23.png)

And for the case of a `Quadratic Problem with Linear Equality Constraints` the lagrangian looks like this:

![](https://user-images.githubusercontent.com/2457362/151486765-22bc9503-08f3-45cf-a212-5d749845c090.png)

If we consider a problem with 3 decision varaiables and 2 constraints then we can expand this matrix notation like so:



Honestly, lagrange multipliers baffled me for quite a while,  


>>> minimize(f,[0,0,0], constraints=cons)
     fun: 1.9198249300845838
     jac: array([-5.35984564,  0.22478998, 13.40336096])
 message: 'Optimization terminated successfully.'
    nfev: 31
     nit: 6
    njev: 6
  status: 0
 success: True
       x: array([-1.55042012,  1.68366947, -1.02016805])
>>> 





\mathcal{L}(x,\lambda) = 
\begin{bmatrix}
x_1 & x_2 & x_3 
\end{bmatrix}
\begin{bmatrix}
q_{11} & q_{12} & q_{13}\\ 
q_{21} & q_{22} & q_{23}\\
q_{31} & q_{32} & q_{33}
\end{bmatrix}
\begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix} +
\begin{bmatrix} c_1 & c_2 & c_3 \end{bmatrix}
\begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix}
\begin{bmatrix} \lambda_1 & \lambda_2 \end{bmatrix}

({}\begin{bmatrix}
a_{11} & a_{12} & a_{13}\\ 
a_{21} & a_{22} & a_{23}
\end{bmatrix}
\begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix} -
\begin{bmatrix} b_1 \\ b_2 \end{bmatrix})
