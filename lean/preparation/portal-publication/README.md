# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős–Sárközy conjecture on a uniform upper-density gap for sumsets

## Original statement

    For every natural number $C$, does there exist a real $\varepsilon>0$ such that every set $A\subseteq\mathbb{N}$ satisfying $r_A(n)\le C$ for all $n\in\mathbb{N}$ has $\overline d(A+A)<1-\varepsilon$?

## Source or original work

    Paul Erdős, Some problems in number theory, combinatorics and combinatorial geometry, Mathematica Pannonica 5 (1994), no. 2, 261–269. Section 1.3, printed pp. 262–263.

## Definitions and assumptions

    Let $A\subseteq\mathbb{N}$ and write $A+A=\{a+b\mid a,b\in A\}$.
    
    The upper asymptotic density is taken over positive integer cutoffs $x$.
    
    $$\overline d(A+A)=\limsup_{x\to\infty}\frac{\#\{n\in A+A\mid n<x\}}{x}.$$
    
    The representation count uses ordered pairs and allows equal summands.
    
    $$r_A(n)=\#\{(a,b)\in A\times A\mid a+b=n\}.$$
