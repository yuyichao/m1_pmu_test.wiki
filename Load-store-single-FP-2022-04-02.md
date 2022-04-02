# Tests

Single register load/store to complement the pair load/store.

* `test_load_fp32`

    ```asm
    1460:       bd400040        ldr     s0, [x2]
    1464:       11000421        add     w1, w1, #0x1
    1468:       6b13003f        cmp     w1, w19
    146c:       54ffffa1        b.ne    1460  // b.any
    ```

* `test_load_fp64`

    ```asm
    1460:       fd400040        ldr     d0, [x2]
    1464:       11000421        add     w1, w1, #0x1
    1468:       6b13003f        cmp     w1, w19
    146c:       54ffffa1        b.ne    1460  // b.any
    ```

* `test_load_fp128`

    ```asm
    1460:       3dc00040        ldr     q0, [x2]
    1464:       11000421        add     w1, w1, #0x1
    1468:       6b13003f        cmp     w1, w19
    146c:       54ffffa1        b.ne    1460  // b.any
    ```

* `test_store_fp32`

    ```asm
    1460:       bd000040        str     s0, [x2]
    1464:       11000421        add     w1, w1, #0x1
    1468:       6b13003f        cmp     w1, w19
    146c:       54ffffa1        b.ne    1460 <_Z8perf_runIRZ4mainEUliE_ElOT_iii.constprop.0+0xa0>  // b.any
    ```

* `test_store_fp64`

    ```asm
    1460:       fd000040        str     d0, [x2]
    1464:       11000421        add     w1, w1, #0x1
    1468:       6b13003f        cmp     w1, w19
    146c:       54ffffa1        b.ne    1460 <_Z8perf_runIRZ4mainEUliE_ElOT_iii.constprop.0+0xa0>  // b.any
    ```

* `test_store_fp128`

    ```asm
    1460:       3d800040        str     q0, [x2]
    1464:       11000421        add     w1, w1, #0x1
    1468:       6b13003f        cmp     w1, w19
    146c:       54ffffa1        b.ne    1460  // b.any
    ```

# Analysis

None of these seem to generate anything non-trivial for `237` and `238` (all cause 1 for `237` and 0 for `238`).
None of these seem to generate anything on `84`, `87`, `91`, `103`, `126` or `129` either.
