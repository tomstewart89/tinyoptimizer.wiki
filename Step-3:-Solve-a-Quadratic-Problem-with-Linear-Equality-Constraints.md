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

If we generalize and denote that matrix above as `Q` and the vector as `c` then we arrive at the top half of the problem definition at the top of this page.

## ... with Linear Equality Constraints

Equality constraints are, as the name suggests, qualifications that we put on the optimization problem to say that in the process of 

# Our First Optimization

At this point you might be thinking that this problem formulation is oddly specific and a strange choice for the very first thing to try to optimize. As it turns out though, its first and second derivatives lend themselves very nicely to optimization and ultimately it boils down to solving a system of linear equations!

Before we get into all that though, let's go over what constitutes optimality in this case and for that we need to talk about lagrange multipliers and the KKT conditions.