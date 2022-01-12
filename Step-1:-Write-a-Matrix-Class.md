Most non-linear solvers boil down to repeatedly solving systems of linear equations; and this one is no exception. So first things first, let's define a class to represent a 2D matrix. Just to be clear that's one of these guys:

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/4f03a5c1ff09295360da147e291ca230abd25015)

If you like templates, then your first run at implementing such a class might look something like this:

```cpp
template <int Rows, int Cols>
class Matrix
{
   public:
    std::array<double, Rows * Cols> storage;

    double& operator()(int i, int j = 0) { return storage[i * Cols + j]; 
}
```
Which is a pretty good start, using just that simple definition we can instantiate matrices of arbitrary sizes and access their elements like so:
```cpp
Matrix<3,5> M;
M(0,3) = 500.0;
```
As we'll see as we get further into writing this solver, it's often helpful to define more abstract matrices; for example ones that return 0.0 for every element or even ones that represent a [view](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.view.html) into a larger matrix. For that reason it'd be nice for that `operator()` above to be [polymorphic](https://en.wikipedia.org/wiki/Polymorphism_(computer_science)) i.e. to above to define matrices that behave differently when  `operator()` is called but nonetheless still have the look and feel of the matrix we defined above.

One straightforward way to do that is to use a `virtual` function but a more fun ([type 2 fun](https://www.rei.com/blog/climb/fun-scale)) approach is to use an idiom called the [Curiously Recurring Template Pattern](https://en.wikipedia.org/wiki/Curiously_recurring_template_pattern) (CRTP). CRTP let's use define polymorphic functions that are resolved at compile time which cuts down the overhead .