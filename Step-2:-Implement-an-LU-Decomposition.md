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

In practice though it's usually not necessary to calculate `A^-1` in order to solve for `x`. A much more efficient way to solve for `x` is to take an LU decomposition of `A` then solve for `x` using forward and back substitution.

## LU Decompositions

As it turns out, it's possible to decompose any (non-singular) matrix `A` into three sparse matrices (ones with lots of zeros); a permutation `P`, a lower triangular `L` and an upper triangular `U`:

![](https://user-images.githubusercontent.com/2457362/150444098-6d8c7fa7-b59a-4392-ac28-339bdb64b3b4.png)

The `P` matrix is kind of superficial; it's sometimes useful to rearrange the rows of `A` during the decomposition so `P` undoes that rearrangement to recover the original `A` from `L*U`. Note that the `P` in the image above is just one matrix

## Forward and Backsubstitution

