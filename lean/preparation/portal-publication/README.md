# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Cigler’s Conjecture 4 on polynomiality for odd Catalan convolution powers

## Original statement

    For every integer $k\ge1$, every integer residue $0\le j\le 2k$, and every integer shift $m$, does there exist a polynomial $P_{k,m,j}\in\mathbb Q[X]$ satisfying the following identity?
    
    $$
    P_{k,m,j}(n)=(-1)^{nk}D_{2k+1,m}\bigl((2k+1)n+j\bigr)
    \qquad(n\in\mathbb Z_{\ge0}).
    $$

## Source or original work

    Johann Cigler, Some experimental observations about Hankel determinants of convolution powers of Catalan numbers, arXiv:2308.07642v2 (2023), DOI 10.48550/arXiv.2308.07642. §2, Conjecture 4, hypotheses on p. 3 and odd-power equation (17) and polynomiality on p. 4. Definitions (1)–(3) are on p. 1.

## Definitions and assumptions

    For an integer $r\ge1$, let $C_{r,t}$ be the coefficient of degree $t$ in the $r$th power of the Catalan generating function, extended by zero at negative indices. Equation (1) gives its values.
    
    $$
    C_{r,t}=\begin{cases}
    \dfrac{r}{2t+r}\binom{2t+r}{t},&t\ge0,\\
    0,&t<0.
    \end{cases}
    $$
    
    For $m\in\mathbb Z$ and $N\in\mathbb Z_{\ge0}$, define the shifted Hankel determinant by
    
    $$
    D_{r,m}(N)=\det\bigl(C_{r,i+j+m}\bigr)_{0\le i,j<N},
    \qquad D_{r,m}(0)=1.
    $$
    
    The polynomial may be zero. A single polynomial must work for all $n\ge0$ at each fixed $(k,m,j)$.
