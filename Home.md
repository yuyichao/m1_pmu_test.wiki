Welcome to the m1_pmu_test wiki!

# General data processing methods
For each test, I run it for 1, 100, 10000 and 1000000 loops and repeat 1000 times.
The mean and variance of the count for each loop count is computed and fits to the loop count as a linear function. This allow us to identify the stable vs unstable counters as well as the count per loop.

# Results so far

|evt|name|note|
|---|----|----|
|1|total instruction most of the time|reads higher values on firestorm in some cases and counts 2 for `ldp wn` instructions|
|100|??|1 when exclusive store without exclusive load on firestorm, 0 on icestorm|
|140|total instruction||
|141|total branch||
|142|call|`bl` and `blr`|
|143|`ret`|
|144|branch taken||
|147|indirect branch|`br` and `blr`|
|148|cond branch?|same with 159 so far|
|149|total gp reg load instructions||
|150|total gp reg store instructions||
|151|count of certain instructions?|`add`, `cmp`, `adrp`|
|152|total fp reg load instructions||
|153|total fp reg store instructions||
|155|total memory access instructions||
|159|cond branch?|same with 148 so far|
|179|exclusive access/cas success||
|180|exclusive access/cas failed||
|197|branch condition miss?|also 205|
|198|branch target miss?|also 206|
|203|total branch miss||
|205|branch condition miss?|also 197|
|206|branch target miss?|also 198|
|237|count of certain memory access instructions?|gp reg memory access, single fp memory access, 2 for `stp` and `ldp` of 128bit fp element, 1 for `stp` of 32/64bits fp element, 2 on icestorm, 1 on firestorm for `ldp` of 32/64bits fp element|
|238|count of certain fp memory access instructions?|`stp` of 32/64bits fp element, (firestorm only:) `ldp` of 32/64bits fp element|
|239|count of certain instructions?|`add`, `adrp`|
