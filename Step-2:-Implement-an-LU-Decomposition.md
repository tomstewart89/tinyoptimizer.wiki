Here's a problem you might have run across in a high school or undergraduate maths class, solve for `x1`, `x2` and `x3` in the following:

![](https://user-images.githubusercontent.com/2457362/149852546-30e5e829-6841-420e-b384-ed315e8d1670.png)

Using matrix notation we can write this problem a bit more cleanly like so:

![](https://user-images.githubusercontent.com/2457362/149852789-ed6b3359-76e7-46c4-9a03-d8a22eee91de.png)

(where the `*` above represents that matrix multiplication operation we went through in [the previous page](https://github.com/tomstewart89/tinyoptimizer/wiki/Step-1:-Write-a-Matrix-Class#defining-some-matrix-operations)).

And if we define that first matrix as `A` and the vector on the right hand side of the `=` as `b` then we end up with a nice and tidy expression like so:

![linear equations](https://user-images.githubusercontent.com/2457362/149615229-f9fc3b43-628a-42f8-b9fd-da6f3f9c97e6.png)

In that high school maths class you might have learned that finding `x` in this situation is a simple matter of inverting the `A` matrix and premultiplying it by `b`:

Until pretty recently I was under the impression that to finding `x` in this situation is straightfoward; we just calculate the inverse of A and then multiply it with `b` like so:

![](https://user-images.githubusercontent.com/2457362/149615775-eedfbe23-4b0d-44c3-be90-5686fe7d36bb.png)

As it turns out though, from a computational perspective this is actually really inefficient idea and almost never how this is done in practice. If you're 