# Notation and conventions

- \(T^N=\mathbb R^N/\mathbb Z^N\): parameter torus. Coordinates \(t=(t_1,\dots,t_N)\in[0,1)^N\). **Distinct from** any spatial torus \(T^3\) used for supercells.
- \(N\in\mathbb Z^{N\times N}\): fixed antisymmetric integer matrix, \(N^\top=-N\).
- **Triangular gauge potential** \(A_\triangle=2\pi\sum_{i<j}N_{ij}\,t_i\,dt_j\).
- **Curvature** \(F=dA_\triangle=2\pi\sum_{i<j}N_{ij}\,dt_i\wedge dt_j\). Chern class \(c_1=[F/2\pi]\in H^2(T^N,\mathbb Z)\).
  Orientation: \(dt_i\wedge dt_j\) uses the standard orientation on \(T^N\); all \(\int F\) use this.
- **Multipliers** \(\chi^{(\triangle)}_n(t)=2\pi\sum_{i<j}N_{ij}n_it_j\), \(g^{(\triangle)}_n(t)=e^{i\chi^{(\triangle)}_n(t)}\), \(n\in\mathbb Z^N\).
- **Principal bundle** \(L_N=(\mathbb R^N\times U(1))/\!\sim\), \((t,u)\sim(t+n,\,g^{(\triangle)}_n(t)\,u)\).
- **Associated line bundle** \(E_{\rm gs}=L_N\times_\rho\mathbb C\) with \(\rho(e^{i\theta})=e^{i\theta}\); associated **frame bundle** \(S_{\rm gs}\).
- **Principal connection** \(\omega\) with local forms \(s_\alpha^*\omega=iA_\alpha\); curvature \(\Omega=d\omega=iF\); induced connection \(\nabla=d+iA_\alpha\) on \(E_{\rm gs}\).
- **Kato generator** \(H_{\rm Kato}=i\hbar[\dot P,P]\) for a norm-\(C^1\) rank‑1 projector \(P\); dot denotes \(d/ds\) for a path \(s\mapsto t(s)\in T^N\).
- **Gapped model** \(H(t)=\mathbf 1-2P(t)\) with ground band \(E_{\rm gs}|_t\).
- **Coarse-graining** map \(B:T^N\to T^{N'}\), \(t'=M^\top t\), \(M\in\mathbb Z^{N\times N'}\). Condition \(N\in\mathrm{Im}(\wedge^2 M)\).
- **Wilson loop** \(W(\gamma)=\exp\{i\oint_\gamma A\}\) and **Berry holonomy** \(\exp\{i\oint \mathcal A\}\).
- Lifts \(\tilde s_\alpha:U_\alpha\to\mathbb R^N\) supply local potentials \(A_\alpha=A_\triangle\circ\tilde s_\alpha\). On overlaps \(A_\beta=A_\alpha+d\theta_{\alpha\beta}\).

Notes:
- \(A\) always denotes a local potential \(A_\alpha\) pulled back via a chart lift.
- Principal connection \(\omega\) satisfies \(s_\alpha^*\omega=iA_\alpha\), curvature \(\Omega=d\omega=iF\).
- Isomorphism classes of principal \(U(1)\) bundles over \(T^N\) are classified by \(H^2(T^N,\mathbb Z)\cong \mathbb Z^{\binom{N}{2}}\) via \(c_1\).
- Terminology: a “good cover” means contractible finite intersections. In SNF, “unimodular” \(U,V\) have integer entries and determinant \(\pm1\); the “rank of \(M\)” is the number of nonzero diagonal entries in \(D\).
