# papers
# YaoKai Bian's Preprint Papers

How much can we learn about a domain from the way distances behave near its boundary? The five papers below explore this question through distance estimates, geometric constructions, and extension problems. All five papers are joint work.

**Authors** · Ti Ren Huang and Bian Yao Kai

A useful starting point is the **quasihyperbolic metric**. It measures the cost of travelling inside a domain by weighting each short step by the reciprocal of the distance to the boundary. A step taken twice as close to the boundary costs twice as much. The first two papers show how this simple rule detects both the shape of an ellipsoid and the geometry of a highly irregular plane curve.

Each title links to the full PDF. Expand **中文简介** for a summary in Chinese.

## 1. [Half-space comparison for the quasihyperbolic metric](https://github.com/bianyaokai0322/papers/blob/main/half-space-quasihyperbolic/HalfSpace_Revised_en%281%29.pdf)

In a half-space, the quasihyperbolic distance between two points depends only on their Euclidean separation and their distances to the boundary. When does the same formula give an upper bound in another domain?

We prove that **a local test gives a global bound**. If the comparison holds in a neighborhood of every interior point, it holds for every pair of points in the domain and forces the domain to be convex. Convexity alone does not suffice. An ellipsoid satisfies the comparison exactly when the ratio of its longest to its shortest semiaxis is at most $\sqrt{3}$.

<details>
<summary>中文简介</summary>

在半空间中，只要知道两点之间的欧氏距离以及两点各自到边界的距离，就能算出它们的拟双曲距离。换成一般区域，这个公式什么时候仍能给出上界？

我们证明，只需在每个内点的某个邻域内验证这一不等式，就能推出它对全域任意两点成立，并且该区域必为凸域。反过来，凸性还不够。以椭球为例，比较不等式成立的充要条件是最长半轴与最短半轴之比不超过 $\sqrt{3}$。

</details>

## 2. [Sharp Linear Growth of the Quasihyperbolic Metric and Jordan Curves of Positive Area](https://github.com/bianyaokai0322/papers/blob/main/sharp-linear-jordan-positive-area/Jordan_Strengthened_en%281%29.pdf)

A simple closed curve can have positive area. Can it enclose a domain in which the quasihyperbolic distance is still controlled by the separation of the two points relative to their boundary distances?

We construct such a bounded Jordan domain, answering Vuorinen’s **Problem 5.5**. The construction gives an exact growth law. For every sufficiently large relative distance $T$, the supremum of the quasihyperbolic distances among pairs with that relative distance is exactly $T$, although no pair attains it. Outside the same curve, the distances for pairs of relative distance at most $T$ remain bounded exactly when $T\leq 2$.

<details>
<summary>中文简介</summary>

一条简单闭曲线可以具有正面积。它围成的区域能否同时满足这样的要求：只要控制两点的相对距离，就能控制它们的拟双曲距离？

我们构造了一个满足要求的有界 $\varphi$-一致 Jordan 域，回答了 Vuorinen 的问题 5.5。对每个充分大的 $T$，在相对距离等于 $T$ 的所有点对中，拟双曲距离的上确界恰为 $T$，却没有点对能取到它。同一条曲线的外部呈现不同的现象。相对距离不超过 $T$ 的点对具有一致有界的拟双曲距离，当且仅当 $T\leq 2$。

</details>

## 3. [Removable sets for solid mappings in Banach spaces](https://github.com/bianyaokai0322/papers/blob/main/removable-solid-mappings-banach/Q12_Revised_en%281%29.pdf)

Suppose a mapping and its inverse are uniformly continuous in the quasihyperbolic metrics. If the mapping is defined off a closed set, when can we fill in the missing values and retain this property?

For mappings without poles, every closed line segment inside a domain is removable in dimension at least three. In infinite dimensions, even a closed subspace of codimension two can fail to be removable. We give a bi-Lipschitz counterexample in the unit ball of $\ell^2$. More generally, for a closed affine subspace of codimension at least two meeting a domain in an infinite-dimensional Hilbert space, **removability is equivalent to having strictly smaller Hilbert dimension than the ambient space**. These results address Väisälä’s **Problem 12**.

<details>
<summary>中文简介</summary>

设映射及其逆映射在拟双曲度量下都一致连续。如果映射原先只定义在去掉某个闭集的区域上，何时可以补回这个闭集，并保留上述性质？

对于无极点的这类映射，在维数至少为三的 Banach 空间中，域内的任意闭线段都可去。但在 $\ell^2$ 的单位球中，我们构造了一个双 Lipschitz 反例，说明余维为二的闭子空间也可能不可去。进一步，在无限维 Hilbert 空间中，若闭仿射子空间与域相交且余维至少为二，则其在域内的部分可去，当且仅当该子空间的 Hilbert 维数严格小于整个空间的 Hilbert 维数。

</details>

## 4. [Convexity Radii of Apollonian Balls and Boundary Regularity](https://github.com/bianyaokai0322/papers/blob/main/convexity-apollonian-balls-regularity/Apollonian_SixSections_en%281%29.pdf)

In the Euclidean unit ball, every Apollonian metric ball is a Euclidean ball. If we perturb the boundary slightly, must sufficiently small Apollonian balls remain convex?

We show that **the answer depends on boundary regularity**. In every dimension $n\geq 2$, we construct strictly starlike domains whose boundaries converge to a sphere in $C^{1,\beta}$ for every $0<\beta<1$. Yet every Apollonian ball centered on a fixed open line segment is nonconvex, however small its radius. This answers Vuorinen’s **Problem 6.6** for the Apollonian metric. In contrast, every bounded $C^{1,1}$ domain admits a positive convexity radius that works for all centers.

<details>
<summary>中文简介</summary>

在欧氏单位球内，Apollonian 度量球都是欧氏球。如果把单位球的边界稍作扰动，半径足够小的 Apollonian 球是否仍然是凸的？

我们在每个 $n\geq 2$ 的维数中构造了一族严格星形域。对任意 $0<\beta<1$，其边界都在 $C^{1,\beta}$ 意义下趋于球面。然而，只要球心位于一条固定的开线段上，无论半径多小，所得 Apollonian 球都不凸。这否定回答了 Vuorinen 问题 6.6 中关于 Apollonian 度量的部分。当边界达到 $C^{1,1}$ 正则性时，每个有界域都存在一个适用于所有球心的一致正凸性半径。

</details>

## 5. [Two questions of Väisälä on relative quasimöbius mappings](https://github.com/bianyaokai0322/papers/blob/main/vaisala-relative-quasimobius/Vaisala_Uniform_Domains_en%281%29.pdf)

A uniform domain allows any two points to be joined by a reasonably short curve that stays away from the boundary except near its endpoints. Väisälä asked whether controlling cross ratios relative to the boundary suffices to preserve uniform domains and, more generally, natural domains.

We answer both questions negatively in **every infinite-dimensional real Banach space**. We construct a homeomorphism between the closures of two bounded domains that satisfies the required boundary control but sends a uniform domain onto a nonnatural domain of infinite inner diameter. Thus even in a bounded image, there is no common upper bound on the length needed to connect two points. Preservation of either class characterizes finite dimensionality. In finite dimensions, for fixed source uniformity and a fixed linear control function, the optimal uniformity bound for the image grows exponentially with dimension.

<details>
<summary>中文简介</summary>

在一致域中，任意两点都能用一条长度受控、且在远离端点时与边界保持适当距离的曲线连接。Väisälä 问，如果只对涉及边界点的交比施加相对拟 Möbius 控制，映射是否仍能保持一致域和自然域？

我们在每个无限维实 Banach 空间中都构造了反例。两个有界域的闭包之间存在满足上述条件的同胚，将一致域映成内直径无限的非自然域。换言之，像域虽然有界，连接某些点对所需的路径长度却可以任意大。我们进一步证明，这两类域中任意一类的保持性都刻画了空间的有限维性。即使在有限维情形，固定原域的一致性常数和线性控制函数后，像域一致性常数的最优上界也随维数呈指数增长。

</details>
<h2>6. <a href="./h-type-torsion/gradient-identity.pdf">A Pointwise Gradient Identity for Torsion Functions on Groups of Heisenberg Type</a></h2>

Garofalo and Vassilev proved that, under a prescribed boundary condition on the horizontal gradient, the torsion function satisfies an integral identity. In **Problem 2**, they asked whether the two quantities whose integrals agree must also coincide at every point inside the domain.

We give a **negative answer** for every $p<2$ sufficiently close to $2$. In certain complex and quaternionic Heisenberg groups, we construct smooth bounded domains whose torsion functions satisfy the prescribed boundary condition. The difference between the two sides of the proposed identity changes sign inside the domain, even though its integral is zero. We also classify all bounded domains satisfying $\Omega=(\overline{\Omega})^\circ$ on which the pointwise identity holds. For $p\ne 2$, these are precisely the gauge balls centered on the vertical axis. For $p=2$, all additional examples arise from orthogonal decompositions of the horizontal layer into two invariant subspaces of equal dimension.

<details>
<summary>中文简介</summary>

Garofalo 和 Vassilev 证明，在给定的水平梯度边界条件下，扭转函数满足一个积分恒等式。他们在问题 2 中进一步问，既然两个量在整个域上的积分相等，它们在域内每一点的取值是否也相等？

当 $p<2$ 且充分接近 $2$ 时，我们给出了否定回答。我们在某些复 Heisenberg 群和四元数 Heisenberg 群中构造了光滑有界域，其扭转函数满足给定的边界条件。然而，所提出的恒等式两端之差在域内既取正值，也取负值，积分却恰好为零。我们进一步对满足 $\Omega=(\overline{\Omega})^\circ$ 且逐点恒等式成立的有界域作了完整分类。当 $p\ne 2$ 时，这些域恰好是以竖直轴上的点为中心的规范球。当 $p=2$ 时，其余所有例子均可由水平层的两个等维不变子空间的正交分解得到。

</details>

---
---

These preprints are provided in PDF format for academic reference. Please do not redistribute the manuscripts without the authors’ permission.
