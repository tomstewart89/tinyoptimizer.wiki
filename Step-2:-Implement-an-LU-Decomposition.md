# How to Solve Systems of Linear Equations
Here's a problem you might have run across in a high school or undergraduate math class, solve for `x1`, `x2` and `x3` in the following:

![](https://user-images.githubusercontent.com/2457362/149852546-30e5e829-6841-420e-b384-ed315e8d1670.png)

Using matrix notation we can write this problem a bit more cleanly like so:

![](https://user-images.githubusercontent.com/2457362/149852789-ed6b3359-76e7-46c4-9a03-d8a22eee91de.png)

(where the `*` above represents that matrix multiplication operation we went through in [the previous page](https://github.com/tomstewart89/tinyoptimizer/wiki/Step-1:-Write-a-Matrix-Class#defining-some-matrix-operations)).

And if we define that first matrix as `A` and the vector on the right hand side of the `=` as `b` then we end up with a nice and tidy expression like so:

![linear equations](https://user-images.githubusercontent.com/2457362/149615229-f9fc3b43-628a-42f8-b9fd-da6f3f9c97e6.png)

In that math class you might have also learned that finding `x` in this situation is a simple matter of inverting the `A` matrix and premultiplying it by `b` like so:

![](https://user-images.githubusercontent.com/2457362/149615775-eedfbe23-4b0d-44c3-be90-5686fe7d36bb.png)

# How to Actually Solve Systems of Linear Equations ([ee4ab6f](https://github.com/tomstewart89/tinyoptimizer/commit/ee4ab6f5b6bb37ae44332f60d9dae64d432f4c17))

In practice though it's usually not necessary to calculate `A^-1` in order to solve for `x`. A much more efficient and numerically stable way to solve for `x` is to take an LU decomposition of `A` then solve for `x` using forward and back substitution.

## LU Decompositions

It's possible to decompose any (non-singular) matrix `A` into two sparse matrices (ones with lots of zeros); a lower triangular `L` and an upper triangular `U`:

![](https://user-images.githubusercontent.com/2457362/150122035-08321195-e96b-423d-a703-9c6e6df19d97.png)

The algorithm to do this is surprisingly not that complicated, but for the details I'll defer to Chapter 2.3.1 of [Numerical Recipes in C](http://numerical.recipes/book/book.html) (which is a great book by the way).

## Forward and Backsubstitution

You might be wondering what was the point of converting `A` into these triangular matrices; we now have two matrices to deal with and seemingly no closer to solving for `x`. As it turns out though, solving for `x` is now pretty easy thanks to the structure of `L` and `U`.

To begin, let's rewrite the system of equations using `L` and `U`:

![](https://user-images.githubusercontent.com/2457362/150640503-1ed20c51-9260-467f-b0cd-aa973d2f71b5.png)

Now for the moment let's introduce a new vector `y` to represent the product of `U` and `x` like so: 

![](https://user-images.githubusercontent.com/2457362/150640508-09bd7cf4-6642-4e04-99ff-cbde0910f8c7.png)

Which means we end up with the following nice and simple expression (albeit one that doesn't contain the `x` that we're looking for, but we'll get to that in a moment):

![](https://user-images.githubusercontent.com/2457362/150640509-32b48689-ca54-4edb-a165-0390fca464dc.png)

Now, let's solve for `y` in this expression.

* `y_1` is dead easy; we know that `l_11 * y_1 = b_1` so `y_1 = b_1 / l_11`. 
* for `y_2`, following the same logic (and given that we now know `y_1`), `l_21 * y_1 + l_22 * y_2 = b_2` so `y_2 = (b_2 - l_21 * y_1) / l_22`
* and so on for `y_3`

Now that we know `y` we can solve for `x` in almost the same way. Remember that we defined `y` as the product of `U` and `x` so:

![](https://user-images.githubusercontent.com/2457362/150640511-1686d024-5359-4c9a-b673-f3d99f2d1b47.png)

Which means we can solve for `x_3` just as easily as we solved for `y_1`; `u_33 * x_3 = y_3` therefore `x_3 = y_3 / u_33`. Similarly `x_2 = (y_2 - u_23 * x_3) / u_22`, and so on for `x_1`.

And that's it! We've solved for `x` without having to deal with matrix inverses at all. Fun fact though, if we wanted to find the inverse of `A` we can still take the LU decomposition and then use it to solve for `x = [1,0,0]` then `x = [0,1,0]` and finally `x = [0,0,1]` which would give us the first second and third columns of `A^-1` respectively.