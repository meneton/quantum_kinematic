# Coarse‑graining and the algebraic criterion

Let \(B:T^N\to T^{N'}\), \(t'=M^\top t\) with \(M\in\mathbb Z^{N\times N'}\). Then
\[
B^*(F')=F \quad\Longleftrightarrow\quad N=MN'M^\top\ \text{for some integer skew }N'.
\]
Equivalently \(N\in\mathrm{Im}(\wedge^2 M)\).

**Smith‑normal‑form test.** With \(M=UDV\) (unimodular \(U,V\), diagonal \(D=\mathrm{diag}(d_1,\dots,d_r,0,\dots)\)),
\[
\tilde N:=U^\top N U\ \text{satisfies}\quad \tilde N_{i\alpha}=0\ (1\le i\le r<\alpha\le N),\quad d_i d_j\mid \tilde N_{ij}\ (1\le i<j\le r).
\]
Then \(N'=(V^\top \tilde N_{1:r,1:r} V)/(d_i d_j)\) is integer and skew. Local potentials satisfy \(B^*(A'_\beta)=A_\alpha+d\lambda_{\alpha\beta}\).

Curvature equality \(B^*(F')=F\) implies local potentials satisfy
\[
B^*(A'_\beta)=A_\alpha+d\lambda_{\alpha\beta}
\]
with consistent overlaps.
