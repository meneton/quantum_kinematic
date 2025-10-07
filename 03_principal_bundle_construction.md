# Principal bundle \(L_N\) by strict triangular descent

**Definition 3.1 (Triangular gauge).** On \(\mathbb R^N\) set
\[
A_\triangle(t)=2\pi\sum_{i<j}N_{ij}\,t_i\,dt_j,\quad F=dA_\triangle=2\pi\sum_{i<j}N_{ij}\,dt_i\wedge dt_j.
\]

**Lemma 3.2 (Automorphy).** For \(n\in\mathbb Z^N\),
\[
A_\triangle(t+n)=A_\triangle(t)+d\chi^{(\triangle)}_n(t),\quad
\chi^{(\triangle)}_n(t)=2\pi\sum_{i<j}N_{ij}n_it_j.
\]

**Lemma 3.3 (Strict cocycle).** \(g^{(\triangle)}_n(t)=e^{i\chi^{(\triangle)}_n(t)}\) obeys
\[
g^{(\triangle)}_{n+m}(t)=g^{(\triangle)}_n(t+m)\,g^{(\triangle)}_m(t),
\]
since \(\chi^{(\triangle)}_{n+m}-\chi^{(\triangle)}_n(\cdot+m)-\chi^{(\triangle)}_m\in2\pi\mathbb Z\).

**Definition 3.4 (Principal bundle).** Define
\[
L_N=(\mathbb R^N\times U(1))/\!\sim,\qquad (t,u)\sim\big(t+n,\,g^{(\triangle)}_n(t)\,u\big).
\]
The right \(U(1)\) action is \((t,u)\cdot h=(t,uh)\). The descended connection has curvature \(F\).

Let \(\omega\) denote the descended principal connection with \(s_\alpha^*\omega=iA_\alpha\) and \(\Omega=d\omega=iF\). The \(\mathbb Z^N\) action is free and proper, so the quotient is a smooth principal right \(U(1)\) bundle.

**Remark 3.5 (Local potentials).** \(A_\triangle\) is not a global 1‑form on \(T^N\); use local lifts \(\tilde s_\alpha\). For a good cover \(\{U_\alpha\}\) with lifts \(\tilde s_\alpha:U_\alpha\to\mathbb R^N\), set \(A_\alpha:=A_\triangle\circ\tilde s_\alpha\). On overlaps \(A_\beta=A_\alpha+d\theta_{\alpha\beta}\) with \(g_{\alpha\beta}=e^{i\theta_{\alpha\beta}}\).
