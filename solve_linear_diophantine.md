# Linear Diophantine Equation Solver - solve_linear_diophantine
## Explanation
A Linear Diophantine Equation is an equation of the form a*x + b*y = c.  It has a solution if and only if gcd(a, b) divides c. (c ≡ 0 (mod gcd(a, b))  These equations are solved using the Extended Euclidean Algorithm.  If there is no solution, None is returned.  For instance, 5x + 6y = 9 has a solution since gcd(5, 6) = 1, and 1 * 9 = 9.  By using the Extended Euclidean Algorithm on 5 and 6, -1 and 1 are returned as x' and y'; multiplying by (9 / 1) results in x = -9 and y = 9.  However, this is not the only solution to the equation.  There are infinitely many solutions of the form x = -9 + 6t, y = 9 - 5t.  The coefficients of t are determined by the second coefficient and -1 times the first coefficient, both divided by the gcd, respectively.  The returned list form is [x, xC, y, yC].  Examples are below:

     solve_linear_diophantine(5, 6, 9)
     solve_linear_diophantine(7, 3, 21)
     solve_linear_diophantine(6, 3, 18)
     solve_linear_diophantine(5, 10, 11)
> [9, 6, 9, -5] [21, 3, -42, -7] [0, 1, 6, -2] None