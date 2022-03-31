Welcome to the m1_pmu_test wiki!

# General data processing methods
For each test, I run it for 1, 100, 10000 and 1000000 loops and repeat 1000 times.
The mean and variance of the count for each loop count is computed and fits to the loop count as a linear function. This allow us to identify the stable vs unstable counters as well as the count per loop.
