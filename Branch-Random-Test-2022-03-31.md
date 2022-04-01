# Tests

* `test_br_randomize` / `test_br_regular`

    ```asm
    1120:       39c00041        ldrsb   w1, [x2]
    1124:       34000041        cbz     w1, 112c
    1128:       d503201f        nop
    112c:       91000442        add     x2, x2, #0x1
    1130:       eb03005f        cmp     x2, x3
    1134:       54ffff61        b.ne    1120  // b.any
    ```

    The array accessed by `x2` is either regular (sorted) or randomized. In either case, half of the element would be `0` and the other half `1` so the total number of branch taken is the same between the two. 

    Expected branch miss is 0 for the regular loop and 0.5 per iteration for the randomized version.

* `test_br_tgt_randomize` / `test_br_tgt_regular`

    ```asm
    0000000000000e70 <Lloop_899>:
    e70:       39c00003        ldrsb   w3, [x0]
    e74:       8b030843        add     x3, x2, x3, lsl #2
    e78:       d61f0060        br      x3
    0000000000000e7c <Ltarget0_899>:
    e7c:       d503201f        nop
    e80:       d503201f        nop
    e84:       d503201f        nop
    e88:       d503201f        nop
    e8c:       d503201f        nop
    e90:       d503201f        nop
    e94:       d503201f        nop
    e98:       91000400        add     x0, x0, #0x1
    e9c:       eb01001f        cmp     x0, x1
    ea0:       54fffe81        b.ne    e70 <Lloop_899>  // b.any
    ```

    The array accessed by `x0` is either regular (sorted) or randomized. In either case, it contains 1/8 of 0 to 7. 

    Expected branch target miss is 0 for the regular loop and 0.125 per iteration for the randomized version.

# Analysis
Based on the ones that shows different per-iteration values between the regular and randomized versions, it seems that counters `197`, `198`, `203`, `205`, `206` are most likely related to branch prediction.

All 5 seems to be recording some kind of prediction misses.

* `203` matches the expected total branch miss count.
* `198` and `206` matches the expected branch target miss count.
* `197` and `205` matches the expected branch condition miss count.

From the non-trivial-per-loop counters that didn't change between the two, both `1` and `140` seems to be consistent with total instructions count.