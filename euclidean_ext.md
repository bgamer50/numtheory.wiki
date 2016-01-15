# Extended Euclidean Algorithm - euclidean_ext
## Explanation
The extended Euclidean Algorithm adds an extra set of steps to the Euclidean Algorithm, and returns two numbers A and B in addition to the gcd such that gcd(a, b) = A * a + B * b.  These two numbers are often used to solve modular or diophantine equations.  Examples are below:

     euclidean_ext(41, 32)
     euclidean_ext(80, 22)
     euclidean_ext(4, 5)

> [1, -7, 9] [2, -3, 11] [1, -1, 1]