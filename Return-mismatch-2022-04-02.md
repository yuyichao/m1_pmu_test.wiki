Trying to see if having mismatch between call and return causes any differences.

* `test_br_call2`

    ```asm
    1458:       94000002        bl      1460 <L_func340>
    000000000000145c <L_ret340>:
    145c:       14000002        b       1464 <L_target340>
    0000000000001460 <L_func340>:
    1460:       d65f03c0        ret
    0000000000001464 <L_target340>:
    1464:       94000002        bl      146c <L_func2_340>
    0000000000001468 <L_ret2_340>:
    1468:       14000002        b       1470 <L_target2_340>
    000000000000146c <L_func2_340>:
    146c:       d65f03c0        ret
    0000000000001470 <L_target2_340>:
    1470:       11000421        add     w1, w1, #0x1
    1474:       6b13003f        cmp     w1, w19
    1478:       54ffff01        b.ne    1458  // b.any
    ```

* `test_br_call2_noret`

    ```asm
    1458:       94000002        bl      1460 <L_func340>
    000000000000145c <L_ret340>:
    145c:       14000002        b       1464 <L_target340>
    0000000000001460 <L_func340>:
    1460:       17ffffff        b       145c <L_ret340>
    0000000000001464 <L_target340>:
    1464:       94000002        bl      146c <L_func2_340>
    0000000000001468 <L_ret2_340>:
    1468:       14000002        b       1470 <L_target2_340>
    000000000000146c <L_func2_340>:
    146c:       d65f03c0        ret
    0000000000001470 <L_target2_340>:
    1470:       11000421        add     w1, w1, #0x1
    1474:       6b13003f        cmp     w1, w19
    1478:       54ffff01        b.ne    1458  // b.any
    ```

The control flow between the two version should be exactly the same, with the only difference being the return from the first "function" done with a branch or a `ret`.

It seems that the CPU is smart enough to figure out everything since there's no difference in performance even when the loop runs only once.
