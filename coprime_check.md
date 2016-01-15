##Explanation
coprime_check(list) is a simple function that returns True if all integers in the list are coprime, and false if any two integers in the list are not coprime.  For two numbers to be coprime, they must not share any factors, other than 1.  For example:

     coprime_check([2, 3, 4, 5])
     coprime_check([3, 5, 7, 8])
     coprime_check([5, 10, 21, 37])
     coprime_check([5, 11, 21, 37])

> False True False True