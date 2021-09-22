We need to maintain 3 status table: 1) Register file, 2) ROB and 3) functional units

For an instruction I, we define:

 * L: Latency of execution units
 * C: Completed clock
 * R: Retire clock

and the indices of this instruction:

 * i: i_th instruction in the program sequence
 * j: j_th instruction in the subset that uses the same FU

So when we consider calculating R for I, we use:

![f1]

![f2]



[f1]: https://chart.apis.google.com/chart?cht=tx&chl=C_i=\max(\max(C_{dep}),C_{j-1})%2BL_i
[f2]: https://chart.apis.google.com/chart?cht=tx&chl=R_i=\max(R_{i-1}%2Bk,C_i)