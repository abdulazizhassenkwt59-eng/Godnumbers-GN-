# GN₀ (GodNumber Zero) & GodNum(n) Specification

## 1. Overview
**GN₀ (GodNumber Zero)** is a formal, post-transfinite cardinal threshold defined via higher-order set-theoretic reflection within a fixed axiomatic extension of ZFC. To ensure strict mathematical well-definedness, all invalid or empty definitions default to $0$, and valid finite projections evaluate to a unique natural number $k \in \mathbb{N}$.

---

## 2. Axiomatic Framework & Definition of GN₀
Let $T = \text{ZFC} + \text{I0}$ (or a fixed reflection-complete large cardinal theory assumed consistent), and let $V_\alpha$ denote the Von Neumann cumulative hierarchy up to ordinal $\alpha$.

$$\text{GN}_0 \equiv \min \left\{ \kappa \;\middle|\; V_\kappa \prec_{\Sigma_n} V \text{ for all } n < \omega,\; \kappa \text{ is } \kappa\text{-supercompact} \right\}$$

* **Transfinite Position:** $\text{GN}_0$ exceeds $\omega$, all computable ordinals ($\omega_1^{\text{CK}}$), uncountable cardinals ($\aleph_\alpha$), and standard inaccessible/Mahlo hierarchies.
* **Reflection Invariant:** $\text{GN}_0$ is the least cardinal $\kappa$ whose rank-initial segment $V_\kappa$ forms an elementary substructure of $V$ across all $\Sigma_n$ formulas ($n < \omega$).

---

## 3. Transfinite Hierarchy (GN_α)
Define the explicit reflection step operator $\mathcal{R}(\gamma)$ for any cardinal $\gamma$:

$$\mathcal{R}(\gamma) \equiv \min \left\{ \lambda > \gamma \;\middle|\; V_\lambda \prec_{\Sigma_n} V \text{ for all } n < \omega,\; \gamma \in V_\lambda,\; \text{and } \lambda \text{ is } \lambda\text{-supercompact} \right\}$$

The hierarchy $\text{GN}_\alpha$ is defined by transfinite recursion on ordinal $\alpha$:
* **Base Case:** $\text{GN}_0$ as defined in Section 2.
* **Successor Step:** $\text{GN}_{\alpha+1} = \mathcal{R}(\text{GN}_\alpha)$.
* **Limit Step:** For any limit ordinal $\lambda$, $\text{GN}_\lambda = \sup \{ \text{GN}_\beta \mid \beta < \lambda \}$, provided the supremum preserves the reflection condition; otherwise $\text{GN}_\lambda = \mathcal{R}\left(\sup \{ \text{GN}_\beta \mid \beta < \lambda \}\right)$.

---

## 4. Finite Googological Projection: GodNum(n)
Let $\mathcal{L}_T$ be the formal first-order language of set theory $\{\in\}$ augmented with a constant symbol $\mathbf{c}_0$ interpreted as $\text{GN}_0$. Let $\text{Form}_n(\mathcal{L}_T)$ be the finite set of well-formed formulas $\phi(x)$ with one free variable and symbol length at most $n$.

Define the valid definable set $S_n$:

$$S_n = \left\{ k \in \mathbb{N} \;\middle|\; \exists \phi \in \text{Form}_n(\mathcal{L}_T) \text{ such that } T \vdash \exists! x \, \phi(x) \text{ and } T \vdash \phi(\underline{k}) \right\}$$

where $\underline{k}$ is the standard numeral for $k$. The finite googological function $\text{GodNum}(n)$ is total over $\mathbb{N}$:

$$\text{GodNum}(n) = \begin{cases} \max(S_n) & \text{if } S_n \neq \varnothing \\ 0 & \text{if } S_n = \varnothing \end{cases}$$

**Canonical Constant:** $\text{GN}_0^{\text{fin}} \equiv \text{GodNum}(10^{100})$.

---

## 5. Edge-Case Resolution

| Case | Condition | Output | Rationale |
| :--- | :--- | :--- | :--- |
| **Zero-symbol input** | $n = 0 \implies \text{Form}_0(\mathcal{L}_T) = \varnothing$ | $0$ | $S_0 = \varnothing$; defaults cleanly to $0$ |
| **Empty index set** | $\sup \{ \text{GN}_\beta \mid \beta \in \varnothing \}$ | $0$ | Standard set-theoretic supremum of the empty set |
| **Self-referential formula** | $\phi(x)$ attempts to quantify over truth in $\mathcal{L}_T$ | Excluded from $S_n$ | Tarski's undefinability theorem prevents formalization in $\mathcal{L}_T$, preserving totality |
