# Tests

rr cares about this so let's see if there's any counters for this.
Create different combinations of exclusive and non-exclusive loads and stores

* `test_lnsn`

    ```asm
    1460:       f9400283        ldr     x3, [x20]
    1464:       f9000282        str     x2, [x20]
    1468:       11000421        add     w1, w1, #0x1
    146c:       6b13003f        cmp     w1, w19
    1470:       54ffff81        b.ne    1460  // b.any
    ```

    Non trivial count per loop (ones [known from the branch tests](Branch-2022-03-31) are removed)
    |evt|ice|fire|
    |---|---|----|
    |100|0|0|
    |149|1|1|
    |150|1|1|
    |155|2|2|
    |179|0|0|
    |180|0|0|
    |237|2|2|

* `test_lnsx`

    ```asm
    1460:       f9400264        ldr     x4, [x19]
    1464:       c8037e62        stxr    w3, x2, [x19]
    1468:       11000421        add     w1, w1, #0x1
    146c:       6b14003f        cmp     w1, w20
    1470:       54ffff81        b.ne    1460  // b.any
    ```

    Non trivial count per loop (ones [known from the branch tests](Branch-2022-03-31) are removed)
    |evt|ice|fire|
    |---|---|----|
    |100|0|1|
    |149|1|1|
    |150|1|1|
    |155|2|2|
    |179|0|0|
    |180|1|1|
    |237|2|2|

* `test_lxsn`

    ```asm
    1460:       c85f7e83        ldxr    x3, [x20]
    1464:       f9000282        str     x2, [x20]
    1468:       11000421        add     w1, w1, #0x1
    146c:       6b13003f        cmp     w1, w19
    1470:       54ffff81        b.ne    1460  // b.any
    ```

    Non trivial count per loop (ones [known from the branch tests](Branch-2022-03-31) are removed)
    |evt|ice|fire|
    |---|---|----|
    |100|0|0|
    |149|1|1|
    |150|1|1|
    |155|2|2|
    |179|0|0|
    |180|0|0|
    |237|2|2|

* `test_lxsx`

    ```asm
    1460:       c85f7e64        ldxr    x4, [x19]
    1464:       c8037e62        stxr    w3, x2, [x19]
    1468:       11000421        add     w1, w1, #0x1
    146c:       6b14003f        cmp     w1, w20
    1470:       54ffff81        b.ne    1460  // b.any
    ```

    Non trivial count per loop (ones [known from the branch tests](Branch-2022-03-31) are removed)
    |evt|ice|fire|
    |---|---|----|
    |100|0|0|
    |149|1|1|
    |150|1|1|
    |155|2|2|
    |179|1|1|
    |180|0|0|
    |237|2|2|

# Analysis

`100` shows a different count on the firestorm when we issue a store exclusive without a matching load exclusive so I assume it may be due to the P core being confused by our code in some way.

`149`, `150`, `155` and `237` are all the same for all the tests so I assume they are for general memory access where `149` and `150` looks more like load/store count and `155`/`237` both looks like total memory access count.

`179` and `180` seems to be the interesting one. `179` seems like exclusive access success whereas `180` looks like exclusive access failed.