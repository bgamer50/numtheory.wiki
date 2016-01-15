#Chinese Remainder Theorem - crt_decompose & crt_reconstruct

##Explanation
The Chinese Remainder Theorem creates a method of constructing a system of modular equations a gives an algorithm to solve them.  Given an integer n and any number of moduli, a system of modular equations can be constructed as is exhibited in the following problem:

> A general in ancient China has amassed a large number of soldiers from across the empire.  Because the treasury is low on money, he wants to buy the exact amount of equipment for the soldiers and no more.  But the army is so large that it stretches beyond the horizon.  The general cannot count the number of soldiers for there are far too many.  Arranging them in rows and multiplying is hard because there are simply too many rows to count.  But this general knows the Chinese Remainder Theorem.  He tells the soldiers to line up in rows of 500 and records that the final row has only 3 soldiers.  Then he tells them to line up in rows of 501 and records that the final row has 4 soldiers.  Finally, he tells them to line up in rows of 503 and records that the final row has 17 soldiers.  Note that 501, 502, and 503 are coprime.  The Chinese Remainder will not work unless this is the case.
>The general has effectively constructed a modular equation system:

     x ≡ 3 (mod 500)
     x ≡ 4 (mod 501)
     x ≡ 17 (mod 503)

> The general will now use these equations in conjunction with the algorithm described by the Chinese Remainder Theorem.  He must solve 3 modular equations:

     Let N = 500 * 501 * 503
     Let N_1 = N/500; N_2 = N/501; N_3 = N/503
     N_1 * x_1 ≡ 1 (mod 500)
     N_2 * x_2 ≡ 1 (mod 501)
     N_3 * x_3 ≡ 1 (mod 503)

> These equations are trivial to solve by determining multiplicative inverses.  The general, now that he has x_1, x_2, and x_3, will now solve the system of equations as follows.

     d ≡ (3 * x_1 * N_1) + (4 * x_2 * N_2) + (17 * x_3 * N_3) (mod N) where 3, 4, 17 were the original equivalences.

> d is equivalent to the number of soldiers modulo 500 * 501 * 503 = 126,001,500.  Since it is unlikely that there are actually 126 million soldiers in the general's army, they have the exact number of soldiers.

##crt_decompose
crt_decompose(i, mods) encodes an integer i using the moduli contained in mods.  For example:

     crt_decompose(10, [3, 4])
     crt_decompose(21, [2, 5, 11])
     crt_decompose(30, [11, 19, 23])

> [1, 2] [1, 1, 10] [8, 11, 7]

##crt_reconstruct
crt_reconstruct(eq, mods) takes an encoding eq and returns a number equivalent to the encoded integer modulo the product of the integers in mods.  For example:

     crt_reconstruct([1, 2], [3, 4])
     crt_reconstruct([1, 1, 10], [2, 5, 11])
     crt_reconstruct([8, 11, 7], [11, 19, 23])

> -2 -89 -4777

Using positive_residue on the returned integers gives 10, 21, and 30 as expected.  crt_reconstruct does not convert to the least positive residue.