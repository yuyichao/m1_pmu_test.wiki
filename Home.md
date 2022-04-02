Welcome to the m1_pmu_test wiki!

# General data processing methods
For each test, I run it for 1, 100, 10000 and 1000000 loops and repeat 1000 times.
The mean and variance of the count for each loop count is computed and fits to the loop count as a linear function. This allow us to identify the stable vs unstable counters as well as the count per loop.

# Results so far

|evt|name|note|
|---|----|----|
|1|total instruction?|also 140|
|100|??|1 when exclusive store without exclusive load on firestorm, 0 on icestorm|
|140|total instruction?|also 1|
|141|total branch||
|142|call|`bl` and `blr`|
|143|`ret`|
|144|branch taken||
|147|indirect branch|`br` and `blr`|
|148|cond branch?|same with 159 so far|
|149|total gp reg load instructions||
|150|total gp reg store instructions||
|151|count of certain instructions?|`add`, `cmp`, `adrp`|
|155|total memory access instructions?|same with 237 so far|
|159|cond branch?|same with 148 so far|
|179|exclusive access success||
|180|exclusive access failed||
|197|branch condition miss?|also 205|
|198|branch target miss?|also 206|
|203|total branch miss||
|205|branch condition miss?|also 197|
|206|branch target miss?|also 198|
|237|total memory access instructions?|same with 155 so far|
|239|count of certain instructions?|`add`, `adrp`|
