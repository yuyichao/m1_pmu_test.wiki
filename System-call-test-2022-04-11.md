rr seems to care about using a branch counter that is insensitive to syscalls and exceptions so let's run some tests to see if how the branch counters responds to syscalls and if there's any counters that count syscalls.

I tested with both a gettid and a clock_gettime (both using `syscall(SYS_...)`). I also disabled plt so that the function call to `syscall` is a single indirect jump instead of an direct jump followed by an indirect one.

The syscall seems to be causing a count of `3` on event `107` on both firestorm and icestorm. Not really sure where the `3` comes from.... Other than the syscall, each loop contains one `blr`, one `ret` and one taken conditional branch. The values per loop iteration are,

* `141` (total branch): `4`, seems to be counting syscall or sysreturn.
* `142` (call): `1`
* `143` (ret): `1`
* `144` (branch taken): `3`, seems to be excluding syscall and sysreturn.
* `147` (indirect branch): `1`
* `148`/`159` (conditional branch): `2`!!! Not sure where this comes from, there should be only one conditional branch. Did it count one in kernel?