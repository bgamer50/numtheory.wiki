# Greatest Common Divisor - gcd
## Explanation
gcd is the Greatest Common Divisor function based on the Euclidean Algorithm, the oldest known algorithm in the world.  When given distinct natural numbers m and n, the gcd function will return the greatest natural number that divides both m and n.  The gcd function has numerous applications and is used in several other functions in the library.  The gcd function in this library is optimized to save both time and memory by returning only the Greatest Common Divisor.  It does not return any intermediate values.

## Usage
Use the gcd function by giving two Python integers or C longs as arguments.

     gcd(5, 4)
     gcd(102, 20)
     gcd(9, 3)
Result:
> 1 2 3