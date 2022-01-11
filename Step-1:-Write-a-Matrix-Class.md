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
As we'll see as we get further into writing this solver, it's often helpful to define more abstract matrices; ones that return 0.0 for every element or even 