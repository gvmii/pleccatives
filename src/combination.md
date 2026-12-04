# The Combination Function
Given $(\star_1,x_1),(\star_2,x_2)\in\mathbb{R}^|$, we define for $\star_1=\star_2$: 
    $$(\star_1,x_1)\circledcirc(\star_2,x_2):=(\star_1,x_1+x_2)$$
    And for $\star_1\neq\star_2$:
    $$(\star_1,x_1)\circledcirc(\star_2,x_2):=\begin{cases}
        (\star_1,|x_1-x_2|)&x_1>x_2\\
        0&x_1=x_2\\
        (\star_2,|x_1-x_2|)&x_1<x_2
    \end{cases}$$
    We also define $0\circledcirc(\star,x):=(\star,x)=:(\star,x)\circledcirc0$ for $(\star,x)\in\mathbb{R}^|$ and $0\circledcirc0:=0$.

TODO: plain english definition

The **Combination Function** replaces the operators of **Add**, **Subtract**, and **Pleccate**.
All operands of the **Combination Function** in an expression using it must be made into 2-tuples (or pairs) before use.

