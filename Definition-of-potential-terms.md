> We have a different understanding of terms or whatever, which creates a huge communication overhead. Thus, I started creating this wiki page and started our documentation.
> Chao on 17 Oct 2022

## Table of Contents
- [Fixed-Point Data](#Fixed-Point-Data)
- [ ] Transformation?
- [ ] Evaluator?


## Fixed-Point Data
From our previous publications, our fixed-point definition contains two numbers, `x` and `y`, in the form of `(x,y)`. While **x** is the number of fractional bits (representing numbers < 1), **y** is the bits' total width. For example, with the configuration of `(8,12)`, `8` defines the smallest distance between two representable fixed-point data, which is 0.0039. And the other 4 bits (4=12-8) are applied for the integer part, which means -2 to 3. Thus, the maximum representable fixed point number is `2.9961`, while the minimum number is `-3.9961`.

*Note that the number of **0.0039** involves a rounding error.*