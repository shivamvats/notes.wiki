
C++
====

1. Never use ``using namespace foo`` directive. Period.

2. **Return Value Optimization:** If a function returns an object of a class and that returned object is assigned to a new variable in the calling function, the compiler performs RVO and does not copy the object twice. Instead it passes the address of the object to the calling function under the hood. However, the called function must only be creating and returning a single object of that particular class.

3. **std::move(foo):** Marks ``foo`` as a temporary and when the constructor is called, the original object is left in an undefined state::

    std::vector<int> foo = {1, 2, 3, 4};
    std::vector<int> bar = std::move(foo);

4. **Conversion Constructor:** It is a single-parameter constructor that is declared without the keyword ``explicit``. The compiler uses the constructor to convert objects of the type of the first parameter to the type of the conversion constructor's class.