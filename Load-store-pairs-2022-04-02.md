# Tests

See if different kinds of load/store are counted differently. Mainly focusing on the stable counters for now.

* `test_load_pair`

    ```asm
    1460:       a9401043        ldp     x3, x4, [x2]
    1464:       11000421        add     w1, w1, #0x1
    1468:       6b13003f        cmp     w1, w19
    146c:       54ffffa1        b.ne    1460  // b.any
    ```

* `test_load_pair32`

    ```asm
    1460:       29401043        ldp     w3, w4, [x2]
    1464:       11000421        add     w1, w1, #0x1
    1468:       6b13003f        cmp     w1, w19
    146c:       54ffffa1        b.ne    1460  // b.any
    ```

* `test_store_pair`

    ```asm
    1460:       a9001043        stp     x3, x4, [x2]
    1464:       11000421        add     w1, w1, #0x1
    1468:       6b13003f        cmp     w1, w19
    146c:       54ffffa1        b.ne    1460  // b.any
    ```

* `test_store_pair32`

    ```asm
    1460:       29001043        stp     w3, w4, [x2]
    1464:       11000421        add     w1, w1, #0x1
    1468:       6b13003f        cmp     w1, w19
    146c:       54ffffa1        b.ne    1460  // b.any
    ```

* `test_load_pair_fp32`

    ```asm
    1460:       2d400440        ldp     s0, s1, [x2]
    1464:       11000421        add     w1, w1, #0x1
    1468:       6b13003f        cmp     w1, w19
    146c:       54ffffa1        b.ne    1460  // b.any
    ```

* `test_load_pair_fp64`

    ```asm
    1460:       6d400440        ldp     d0, d1, [x2]
    1464:       11000421        add     w1, w1, #0x1
    1468:       6b13003f        cmp     w1, w19
    146c:       54ffffa1        b.ne    1460  // b.any
    ```

* `test_load_pair_fp128`

    ```asm
    1460:       ad400440        ldp     q0, q1, [x2]
    1464:       11000421        add     w1, w1, #0x1
    1468:       6b13003f        cmp     w1, w19
    146c:       54ffffa1        b.ne    1460  // b.any
    ```

* `test_store_pair_fp32`

    ```asm
    1460:       2d000440        stp     s0, s1, [x2]
    1464:       11000421        add     w1, w1, #0x1
    1468:       6b13003f        cmp     w1, w19
    146c:       54ffffa1        b.ne    1460  // b.any
    ```

* `test_store_pair_fp64`

    ```asm
    1460:       6d000440        stp     d0, d1, [x2]
    1464:       11000421        add     w1, w1, #0x1
    1468:       6b13003f        cmp     w1, w19
    146c:       54ffffa1        b.ne    1460  // b.any
    ```

* `test_store_pair_fp128`

    ```asm
    1460:       ad000440        stp     q0, q1, [x2]
    1464:       11000421        add     w1, w1, #0x1
    1468:       6b13003f        cmp     w1, w19
    146c:       54ffffa1        b.ne    1460  // b.any
    ```

# Analysis

Load/store pair counts as one in `149`, `150`, `155`, `237`.

`149` and `150` does not count floating point memory access instructions. `155` does.

Instead `152` is counting floating point loads and `153` is counting floating point stores. (Need to verify with single register store/load).

`237` and `238` is likely also counting some u-arch dependent properties.

On icestorm:
* `ldp` of all sizes and `stp` of 128bit element size counts as 2 for `237` and 0 for `238`.
* `stp` of 32bit and 64bit element size counts as 1 for `237` and `238` each.

On firestorm:
* `ldp` and `stp` of 128bit element size counts as 2 for `237` and 0 for `238`.
* `ldp` and `stp` of 32bit and 64bit element size counts as 1 for `237` and `238` each.


For counts with less stable values

`103` so far only shows non-zero value from pair gp store on firestorm. The value has significant fluctuation and average to ~0.15-0.18 for both 32bit and 64bit register pair stores.

There are a few other counters that has only shown non-zero values for `stp` on 32/64bit fp elements.

|evt|`stp sn/dn` icestorm|`stp sn/dn` firestorm|note|
|---|--------------------|---------------------|----|
|84|1|1|large variance on firestorm|
|87|1|1||
|91|4|8|large variance on firestorm|
|126|1|1||
|129|2|2||

It also seems that `test_load_pair32` is the only one where `1` is different from `140`. In this case, `140` is still consistent with the total number of instructions (4) whereas `1` has a value of 5 instead for both types of cores.

As an aside, on the firestorm, the fixed count for `1` seems to be consistently higher `1` higher than that for icestorm suggesting that there are some other conditions that may cause a difference between the two cores...
