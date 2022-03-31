# Tests

Following the [exclusive load/store test](Exclusive-load-store-2022-03-31) here are some tests for normal load and stores

* `test_store`

    ```asm
    1460:       b9000041        str     w1, [x2]
    1464:       11000421        add     w1, w1, #0x1
    1468:       6b13003f        cmp     w1, w19
    146c:       54ffffa1        b.ne    1460  // b.any
    ```

    Non-trivial stable count per loop
    |evt|count|
    |---|-----|
    |141|1|
    |144|1|
    |148|1|
    |149|1|
    |150|0|
    |151|2|
    |155|1|
    |159|1|
    |237|1|
    |239|1|

* `test_load`

    ```asm
    1460:       b9400043        ldr     w3, [x2]
    1464:       11000421        add     w1, w1, #0x1
    1468:       6b13003f        cmp     w1, w19
    146c:       54ffffa1        b.ne    1460  // b.any
    ```

    Non-trivial stable count per loop
    |evt|count|
    |---|-----|
    |141|1|
    |144|1|
    |148|1|
    |149|1|
    |150|0|
    |151|2|
    |155|1|
    |159|1|
    |237|1|
    |239|1|

# Analysis

Seems like `150` is store count and `149` is load count. All other number are consistent with current conclusion.