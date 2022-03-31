# Tests

The following tests are written to have predictable branches of different kinds.

* `test_br_call`

    * 1 unconditional branch
    * 1 taken conditional branch
    * 1 call
    * 1 ret

    ```asm
    1458:       94000002        bl      1460 <L_func340>
    145c:       14000002        b       1464 <L_target340>
    0000000000001460 <L_func340>:
    1460:       d65f03c0        ret
    0000000000001464 <L_target340>:
    1464:       11000421        add     w1, w1, #0x1
    1468:       6b13003f        cmp     w1, w19
    146c:       54ffff61        b.ne    1458  // b.any
    ```

    Non trivial count per loop (result on icestorm identical to firestorm)
    |evt|count|
    |---|-----|
    |141|4|
    |142|1|
    |143|1|
    |144|4|
    |147|0|
    |148|1|
    |151|2|
    |159|1|
    |239|1|

* `test_br_call_noret`

    * 1 taken conditional branch
    * 1 call

    ```asm
    1458:       94000001        bl      145c <L_func340>
    000000000000145c <L_func340>:
    145c:       11000421        add     w1, w1, #0x1
    1460:       6b13003f        cmp     w1, w19
    1464:       54ffffa1        b.ne    1458  // b.any
    ```

    Non trivial count per loop (result on icestorm identical to firestorm)
    |evt|count|
    |---|-----|
    |141|2|
    |142|1|
    |143|0|
    |144|2|
    |147|0|
    |148|1|
    |151|2|
    |159|1|
    |239|1|

* `test_br_indirect`

    * 1 taken conditional
    * 1 indirect (branch to register)
    * 1 call
    * 1 ret

    ```asm
    1488:       11000442        add     w2, w2, #0x1
    148c:       97ffff75        bl      1260 <_ZL6kernelv>
    1490:       6b13005f        cmp     w2, w19
    1494:       54ffffa1        b.ne    1488  // b.any

    0000000000001260 <_ZL6kernelv>:
    1260:       90000000        adrp    x0, 1000 <main+0x200>
    1264:       90000001        adrp    x1, 1000 <main+0x200>
    1268:       910a1000        add     x0, x0, #0x284
    126c:       9109d021        add     x1, x1, #0x274
    1270:       d61f0000        br      x0
    1274:       d0000081        adrp    x1, 13000 <memcpy@GLIBC_2.17>
    1278:       b940e420        ldr     w0, [x1, #228]
    127c:       11000400        add     w0, w0, #0x1
    1280:       b900e420        str     w0, [x1, #228]
    1284:       d65f03c0        ret
    ```

    Non trivial count per loop (result on icestorm identical to firestorm)
    |evt|count|
    |---|-----|
    |141|4|
    |142|1|
    |143|1|
    |144|4|
    |147|1|
    |148|1|
    |151|6|
    |159|1|
    |239|5|

* `test_br_nottaken`

    * 1 not taken conditional
    * 1 taken conditional

    ```asm
    1460:       eb02007f        cmp     x3, x2
    1464:       54000020        b.eq    1468 <L_target348>  // b.none
    0000000000001468 <L_target348>:
    1468:       11000421        add     w1, w1, #0x1
    146c:       6b13003f        cmp     w1, w19
    1470:       54ffff81        b.ne    1460  // b.any
    ```

    Non trivial count per loop (result on icestorm identical to firestorm)
    |evt|count|
    |---|-----|
    |141|2|
    |142|0|
    |143|0|
    |144|1|
    |147|0|
    |148|2|
    |151|3|
    |159|2|
    |239|1|

* `test_br_taken`

    * 2 taken conditional

    ```asm
    1458:       eb02005f        cmp     x2, x2
    145c:       54000020        b.eq    1460 <L_target347>  // b.none
    0000000000001460 <L_target347>:
    1460:       11000421        add     w1, w1, #0x1
    1464:       6b13003f        cmp     w1, w19
    1468:       54ffff81        b.ne    1458  // b.any
    ```

    Non trivial count per loop (result on icestorm identical to firestorm)
    |evt|count|
    |---|-----|
    |141|2|
    |142|0|
    |143|0|
    |144|2|
    |147|0|
    |148|2|
    |151|3|
    |159|2|
    |239|1|

* `test_br_uncond`

    * 1 unconditional
    * 1 taken conditional

    ```asm
    1458:       14000001        b       145c <L_target340>
    000000000000145c <L_target340>:
    145c:       11000421        add     w1, w1, #0x1
    1460:       6b13003f        cmp     w1, w19
    1464:       54ffffa1        b.ne    1458  // b.any
    ```

    Non trivial count per loop (result on icestorm identical to firestorm)
    |evt|count|
    |---|-----|
    |141|2|
    |142|0|
    |143|0|
    |144|2|
    |147|0|
    |148|1|
    |151|2|
    |159|1|
    |239|1|

The following tests aren't written for branches but may be use to identify irrelevant counters

* `test_lnsn`

    * 1 taken conditional

    ```asm
    1460:       f9400283        ldr     x3, [x20]
    1464:       f9000282        str     x2, [x20]
    1468:       11000421        add     w1, w1, #0x1
    146c:       6b13003f        cmp     w1, w19
    1470:       54ffff81        b.ne    1460  // b.any
    ```

    Non trivial count per loop (result on icestorm identical to firestorm, also only ones that are non-trivial for the branch tests)
    |evt|count|
    |---|-----|
    |141|1|
    |142|0|
    |143|0|
    |144|1|
    |147|0|
    |148|1|
    |151|2|
    |159|1|
    |239|1|

* `test_lnsx`

    * 1 taken conditional

    ```asm
    1460:       f9400264        ldr     x4, [x19]
    1464:       c8037e62        stxr    w3, x2, [x19]
    1468:       11000421        add     w1, w1, #0x1
    146c:       6b14003f        cmp     w1, w20
    1470:       54ffff81        b.ne    1460  // b.any
    ```

    Non trivial count per loop (result on icestorm identical to firestorm, also only ones that are non-trivial for the branch tests)
    |evt|count|
    |---|-----|
    |141|1|
    |142|0|
    |143|0|
    |144|1|
    |147|0|
    |148|1|
    |151|2|
    |159|1|
    |239|1|

* `test_lxsn`

    * 1 taken conditional

    ```asm
    1460:       c85f7e83        ldxr    x3, [x20]
    1464:       f9000282        str     x2, [x20]
    1468:       11000421        add     w1, w1, #0x1
    146c:       6b13003f        cmp     w1, w19
    1470:       54ffff81        b.ne    1460  // b.any
    ```

    Non trivial count per loop (result on icestorm identical to firestorm, also only ones that are non-trivial for the branch tests)
    |evt|count|
    |---|-----|
    |141|1|
    |142|0|
    |143|0|
    |144|1|
    |147|0|
    |148|1|
    |151|2|
    |159|1|
    |239|1|

* `test_lxsx`

    * 1 taken conditional

    ```asm
    1460:       c85f7e64        ldxr    x4, [x19]
    1464:       c8037e62        stxr    w3, x2, [x19]
    1468:       11000421        add     w1, w1, #0x1
    146c:       6b14003f        cmp     w1, w20
    1470:       54ffff81        b.ne    1460  // b.any
    ```

    Non trivial count per loop (result on icestorm identical to firestorm, also only ones that are non-trivial for the branch tests)
    |evt|count|
    |---|-----|
    |141|1|
    |142|0|
    |143|0|
    |144|1|
    |147|0|
    |148|1|
    |151|2|
    |159|1|
    |239|1|


# Analysis

Comparing `test_br_taken` and `test_br_nottaken` it seems that `144` is a branch taken count. Assuming there's a total count of branches, only `141` is consistent with it.
