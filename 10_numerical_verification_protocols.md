# Numerical verification protocols

1. **Discretize \(T^N\)** on a mesh and tabulate local frames \(e_\alpha\). Build \(A_\alpha\) and \(F\) by finite differences; verify Stokes on each cell.
2. **Wilson/Berry matching.** Compute \(\exp(i\oint_\gamma A)\) around mesh loops; compare with \(\exp(i\iint_\Sigma F)\) over the spanned faces. Require numerical tolerance, e.g. \(|\exp(i\oint_\gamma A)-\exp(i\iint_\Sigma F)|<10^{-8}|\), with consistent face orientation and mesh refinement until convergence.
3. **Kato transport.** Set \(\hbar=1\) for numerics. Integrate \(i\hbar\dot U=H_{\rm Kato}U\) along sample paths with step control; confirm \(\langle\psi|\dot\psi\rangle=0\) and holonomy matches 1–2. Use \(H_{\rm Kato}\); an adiabatic test can be done with \(H(t)=\mathbf 1-2P(t)\) and slow \(t(s)\).
4. **Coarse‑graining.** For integer \(M\) satisfying the SNF test, verify \(B^*(F')=F\) numerically and check local potentials up to exact forms.
