#Multiplicative Inverse Modulo m - mult_inv
##Explanation
A multiplicative inverse or a number a modulo m is the number whose product with a is congruent to 1 modulo m.  For instance, the multiplicative inverse of 5 mod 17 is 7, since 5 * 7 = 35 ≡ 1 (mod 17).  mult_inv uses the Extended Euclidean Algorithm for its calculations.  Keep in mind that a and m must be coprime, or mult_inv will return an erroneous value.  [[coprime_check|coprime_check]] should be tested before calling mult_inv.  Examples are below:

     mult_inv(5, 7)
     mult_inv(8, 25)
     mult_inv(7, 62)

> 3 -3 9