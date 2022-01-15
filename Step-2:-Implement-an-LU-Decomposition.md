Have you ever come across a linear algebra problem that looks like this?

![linear equations](https://user-images.githubusercontent.com/2457362/149615229-f9fc3b43-628a-42f8-b9fd-da6f3f9c97e6.png)

That is to say, we want to find an `x` that when premultiplied with some known matrix `A` results in some known vector `b`.

Until pretty recently I was under the impression that to finding `x` in this situation is straightfoward; we just calculate the inverse of A and then multiply it with `b` like so:

![](https://user-images.githubusercontent.com/2457362/149615775-eedfbe23-4b0d-44c3-be90-5686fe7d36bb.png)

As it turns out though, from a computational perspective this is actually really inefficient idea and almost never how this is done in practice. If you're 