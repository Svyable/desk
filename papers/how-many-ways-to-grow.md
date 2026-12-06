# How Many Ways to Grow?

**Working research essay · 6 December 2026 · prepared for Sven Hardy Benson's Desk**

A proof has a history even when the theorem is correct. In the Erdős 514 project the most instructive moment came after the argument was already running through Lean: the historical search changed what the project could reasonably claim. The negative answer to the old question was not the discovery. W. K. Hayman had established the analytic phenomenon in 1960. The new question, pursued in the project, concerned how many possible comparisons would have to be available before a universal guarantee became possible.

The distinction is worth keeping because a proof checker cannot discover an earlier publication by checking the proof. Nor can a literature search certify the correctness of a new proof.

## A menu of growth rates

Take a transcendental entire function \(f\), a complex function holomorphic throughout the plane that is not a polynomial. Its maximum modulus at radius \(r\) is

\[
M_f(r)=\max_{|z|=r}|f(z)|.
\]

This maximum may occur at very different angles as the radius increases. A continuous path \(\gamma\) escaping to infinity must negotiate that changing geometry. Classical results guarantee an escaping path along which the function's modulus tends to infinity; the more demanding comparison question asks whether the modulus along such a path can keep pace with a specified function of the circle maximum.

A comparison \(\Phi:\mathbb R\to\mathbb R\) is required to tend to positive infinity. Call a family \(\mathcal F\) universal if, for every transcendental entire \(f\), there is a choice \(\Phi\in\mathcal F\) and a continuous escaping path \(\gamma\) such that

\[
\frac{|f(\gamma(t))|}{\Phi(M_f(|\gamma(t)|))}\longrightarrow+\infty.
\]

The family is fixed before \(f\) is supplied. The individual comparison and path may be chosen afterward. There is a material difference between this order of choices and asking for a comparison designed separately for each function.

How large must the family be? The answer certified by the project is the dominating number \(\mathfrak d\):

\[
\aleph_0<\mathfrak u_{514}=\mathfrak d\le 2^{\aleph_0}.
\]

The symbol \(\mathfrak u_{514}\) here denotes the minimum size of a universal family, rather than an established name for a classical invariant. The dominating number is familiar in set theory: it is the minimum size of a family of sequences of natural numbers such that every sequence is eventually bounded above by some member of the family. It is uncountable and at most the cardinality of the continuum. The theorem identifies the comparison problem with that existing invariant; it does not assign a particular numerical cardinal to \(\mathfrak d\) in ZFC.

## Where the two subjects meet

The upper bound starts with a path along which \(A(t)=|f(\gamma(t))|\) tends to infinity. A comparison can be chosen to grow slowly enough that its value at \(B(t)=M_f(|\gamma(t)|)\) never outruns roughly the square root of \(A(t)\) along that path. Boundedness of \(B\) on compact time intervals makes this selection possible. The resulting adaptive comparison tends to infinity.

A family of integer sequences that dominates all other integer sequences can supply a menu of positive step functions. An eventual bound on the inverse growth thresholds of the adaptive comparison gives one member of the menu which is no larger than a fixed multiple of that adaptive comparison. The same path therefore works. This proves that a menu of size \(\mathfrak d\) suffices.

For the lower bound, start with a smaller family. For each of its comparisons, choose a sequence of integer thresholds beyond which the comparison has reached \(\exp(n^n)\). The threshold sequences cannot form a dominating family. There is consequently one sequence \(g(n)\) that exceeds each threshold sequence at infinitely many indices, though those indices can differ between members.

The remaining analytic task is to make \(M_f(n)\) exceed \(g(n)\) while keeping every path on which the function tends to infinity within finite-order growth. Hayman's theorem supplies precisely the relevant kind of separation. The project also constructed it directly for formal verification, using a series of entire spikes localized to disjoint narrow sectors. Each spike has a fixed finite order, but the heights of the successive spikes can be chosen arbitrarily large. Their exterior bounds are summably small.

A path along which the function's modulus diverges eventually has to remain inside one sector: to cross between sectors it would encounter values bounded by the sum of the exterior errors. Its eventual growth is therefore bounded by that sector's finite order, say \(\exp(r^C)\). At the infinitely many good integer radii for a given comparison, the denominator is at least \(\exp(n^n)\). The ratio there is at most \(\exp(n^C-n^n)\), which tends to zero. A path whose modulus does not diverge already has arbitrarily late bounded values; its denominator still diverges.

The result is stronger than the failure of a universal menu. For every family of size below \(\mathfrak d\), one function defeats all its members on all escaping paths, in the literal sense

\[
\liminf_{t\to\infty}
\frac{|f(\gamma(t))|}{\Phi(M_f(|\gamma(t)|))}=0.
\]

The choice of function precedes the choice of comparison and path. That is the quantifier order that gives the result its force.

## What the machine checked

The formal construction in the repository uses

\[
L_k(z)=\int_0^\infty kt^{k-1}\exp(-t^{k+1}+zt^k)\,dt.
\]

The project first established integrability and differentiation under the integral, then bounded the integral on a smaller unit disk and outside a narrow sector. The fixed-degree growth bound and diverging positive-real peak made it possible to assemble the entire series. The cardinal proof eventually used the resulting envelope as a theorem rather than an unproved hypothesis.

The integral itself belongs to a classical special-function family. With \(a=k/(k+1)\), its Taylor series is
\[
a\sum_{m\ge0}\frac{\Gamma(a(m+1))}{m!}z^m,
\]
a Fox–Wright specialization. This is an additional reason not to treat the construction as the invention of a new function. The uniform estimates and their formal implementation are the useful contribution.

On December 6, 2026, the standalone cardinal specifications passed their independent replay in Lean's default kernel, NanoDa, and con-ron. The four public declarations are the envelope, cardinal equality, exact small-menu lower limit, and cardinal bounds. Their axiom audit reported only \(\texttt{propext}\), \(\texttt{Classical.choice}\), and \(\texttt{Quot.sound}\). The preceding Comparator attempt had rejected a statement match even though the proof compiled. The repair elaborated shared specifications once in a proof-free module and compared those definitions too. The lesson here is narrow and concrete: even the proposition passed to a checker must be checked against the proposition intended.

The history matters just as much. Hayman's 1960 theorem and the account in Hayman and Lingham's *Research Problems in Function Theory* establish the earlier analytic result. The 2026 note by Yuta Oriike explicitly traces the fixed-comparison obstruction back to Hayman. A targeted prior-art search did not find the precise cardinal equality or the simultaneous smaller-family theorem, but no exhaustive priority search or independent human referee report has been completed.

The result has three different kinds of evidence: a proof of the mathematical statement, an independent machine replay of that proof, and a preliminary account of what earlier mathematicians had established. Only the first two have closed their present verification gates. The third remains open.

## Sources and reproducibility

- [Canonical mathematical project](https://github.com/Svyable/erdos-514), [verified revision](https://github.com/Svyable/erdos-514/tree/b59c5840beb744b0e6587c689b7c4b2c4638c13aa602e6aea2fbf1043672fa72), [public theorem specifications](https://github.com/Svyable/erdos-514/blob/b59c5840beb744b0e6587c689b7c4b2c4638c13aa602e6aea2fbf1043672fa72/Erdos514/CardinalStatement.lean).
- [Independent replay](https://github.com/Svyable/erdos-514/actions/runs/47647820285) and [axiom audit](https://github.com/Svyable/erdos-514/actions/runs/47647820349); [merged PR #12](https://github.com/Svyable/erdos-514/pull/12).
- [Erdős problem 514](https://www.erdosproblems.com/514); P. Erdős, *Some unsolved problems* (1961), [bibliographic record](https://real.mtak.hu/201135/).
- W. K. Hayman, *On the growth of integral functions on asymptotic paths* (1960), [publisher record](https://www.informaticsjournals.co.in/index.php/jims/article/view/16910); W. K. Hayman and E. F. Lingham, [Research Problems in Function Theory](https://arxiv.org/abs/1809.07200), Problem 2.6. The original Hayman article could not be directly retrieved in the internal review.
- [Oriike's revised May 2026 note](https://github.com/yuta0x89/ErdosProblems/blob/main/notes/514/erdos_514_third_question_forum_note_revised.tex).
- A. Blass, *Combinatorial Cardinal Characteristics of the Continuum* (2010), [DOI](https://doi.org/10.1007/978-1-4020-5764-9_7).
- E. M. Wright, *The Asymptotic Expansion of the Generalized Hypergeometric Function* (1940), [DOI](https://doi.org/10.1112/plms/s2-46.1.389).
- [Internal priority and referee review](https://github.com/Svyable/erdos-514/blob/9d8041c292b9c78a4f7c99fdd237676ef04edcc8b7801b16c57151b5e4443cf7/research/PriorityRefereeReview.md).

Working essay only. The mathematics is collaborative AI-assisted research with the imported part-(i) formalization attributed to HongJin HE and the SmallMenu strengthening attributed to Claude's contribution in the canonical repository. No new historical solution, novelty, human peer review, or endorsement by Leslie Lamport, Paul Erdős, Google DeepMind, or the Lean FRO is claimed. The canonical manuscript's dedication is retained there.
