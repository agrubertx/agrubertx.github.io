---
permalink: /
title: "About Me"
excerpt: "About me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---
<!-- ![image-center](/images/frontpage.jpg){: .align-center} -->
<!-- ![Alt Text](/files/gifs/knotFandB.gif) -->

<!-- ![image-left](/images/me.png){: width="400" } ![image-right](/files/gifs/knotFandB.gif){: width="300" } -->

<!-- ![image-left](/images/me_over_gorge.JPG){: width="280" } ![image-left](/images/me_w_sunglasses.JPG){: width="160" } ![image-left](/images/me.png){: width="320" } -->

<!-- ![image-left](/images/me_over_gorge.JPG){: width="280" } ![image-left](/images/me_in_Florence.jpg){: width="140" } ![image-left](/images/me.png){: width="320" } -->

![image-left](/images/me_over_gorge.JPG){: width="360" } ![image-left](/images/me_in_Florence.jpg){: width="182" } ![image-left](/images/me_w_sunglasses.JPG){: width="203" }

I am a mathematician interested in basic and applied research questions that arise in the contexts of geometric mechanics, data science, nonlinear PDEs, and scientific machine learning.
<!-- {: .notice--success} -->

Lately, my focus is primarily on developing structure-informed numerical methods for scientific applications.  Doing this generally involves identifying or reasoning about some abstract mathematical structure which is important for a particular physical phenomenon, formulating a smart discretization (based on, e.g., a finite element or artificial neural network backbone) which takes this structure into account, and writing mathematical software in Python or C++ which implements a proposed approach.  Over time, I've found that my preferred flavor of research problem leaves ample opportunity for geometric ideas, satisfying visuals, and punchy algebraic arguments which are characteristic of my personal style.

<details markdown="1"><summary><b>More about me</b></summary>
{: .notice--info}

A differential geometer by training, I received my PhD from Texas Tech University under the guidance of <a href="http://www.math.ttu.edu/~mtoda/">Magdalena Toda</a>, with co-advisors <a href="http://www.math.ttu.edu/~eaulisa/">Eugenio Aulisa</a> and <a href="https://www.math.uci.edu/~hungtt1/">Hung Tran</a>. At this time, I applied techniques from Riemannian geometry, variational calculus, and differential topology to study functionals involving surface curvature, with the ultimate goal of understanding their extrema. Moreover, I was (and still am) interested in understanding the possible immersions of a given topological space inside another, including what configurations are "preferred" (usually energy-minimizing) in this case.  I also spent quite a bit of time thinking about the computational modeling of geometric objects, sparking a standing interest in computer graphics which can be seen in the various simulation videos found on the <a href="/gallery/">Gallery</a> page.
<br><br>
Catalyzed by an NSF internship at Oak Ridge National Lab (featured [here!](https://orise.orau.gov/nsf-msgi/profiles/gruber.html)) toward the end of graduate school where I worked with <a href="https://sites.google.com/site/robertbridgeshomepage/">Robert Bridges</a>, I became involved post-PhD in scientific algorithm development for dimension reduction, function approximation, and the reduced-order modeling of PDEs.  This led to a postdoctoral appointment with <a href="https://people.sc.fsu.edu/~mgunzburger/">Max Gunzburger</a> at FSU working on data-driven strategies for predictive tasks related to ocean modeling.  At the same time as my application-driven interests were shifting, my purer "side project" work also moved in the direction of rigidity results for geometric objects constrained by curvature conditions.  Now, I maintain active interests in several areas of mathematics, computer science, and engineering.
<br><br>
Broad research keywords which tend to interest me include: geometric mechanics, variational principles, structure-preservation, reduced-order modeling, scientific machine learning, harmonic maps, surface immersions, and integrability problems.
{: .notice--info}

<!-- A more detailed description of my interests can be found in my <a href="/files/Research_Statement.pdf">academic research statement</a> (current as of 9/21). -->

<!-- Lately, my focus is primarily on developing structure-informed numerical methods for scientific applications.  Doing this generally involves identifying/reasoning about some abstract mathematical structure which is important for a particular phenomenon, formulating a smart discretization (based on e.g. a finite element or artificial neural network backbone) which takes this structure into account, and writing mathematical software in Python or C++ which implements the proposed discretization.  Over time, I've found that my preferred "flavor" of research problem creates ample opportunity for algebraic reasoning, flashy visuals, and short "punchy" arguments which are characteristic of my personal style.

<br><br> -->

</details>


![image-right](/files/gifs/knotFandB.gif){: .align-right}{: width="200" } <br><br> Below are some coarse categories containing (some of) my work. Some have their own page for further reading.  (This part of the website is a work-in-progress.) <br><br>


Structure-Preserving Model Reduction
-----
<img src="/images/GCNN_recon2.png" style="max-height: 220px; max-width: 100%; margin-bottom: 10px">

<details markdown="1"><summary><b>Projects</b></summary>
{: .notice}

### Learning Long-Term Stable Operator Inference Reduced-Order Models of Fluid Flows through Online Spatial Filtering  [Preprint](https://arxiv.org/abs/2609.14812#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/efr_channel_flow.png" style="max-height: 250px; max-width: 250px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** This paper introduces an online evolve--filter--relax (EFR) strategy for long-term stability of Operator Inference (OpInf) reduced-order models (ROMs) of complex fluid flow simulations. The main novelty of the new EFR-OpInf strategy is the use of online (i.e., at the learned ROM online evaluation level) spatial filtering inspired from large eddy simulation to significantly improve long-term stability and predictive performance of standard OpInf. Furthermore, the EFR-OpInf strategy reduces, and in some cases even eliminates, the need for standard $$L^2$$ regularization, while providing physical interpretability for the OpInf hyperparameters. The EFR-OpInf framework is modular, readily integrated into existing OpInf workflows, and accommodates a user-selected ROM filtering strategy. We demonstrate the EFR-OpInf's effectiveness using a fully non-intrusive projection-based ROM filter, a ROM differential filter, and a hybrid projection-differential ROM filter. The new EFR-OpInf models are evaluated on a high-Péclet-number convection--diffusion--reaction problem that embeds the variation in one parameter and two unsteady Navier--Stokes problems that focus on predictions beyond a training horizon: a transitional two-dimensional flow past a cylinder and a three-dimensional turbulent minimal channel flow. Across these three scenarios, EFR-OpInf can reduce prediction errors by up to an order of magnitude relative to standard OpInf. Moreover, EFR-OpInf remains stable over long prediction horizons in cases where standard OpInf diverges. Depending on the ROM filter used, EFR-OpInf's computational cost is comparable to that of standard OpInf.
<br><br>
(Joint with [Ian Moore](https://irmoore.github.io/), [Ping-Hsuan Tsai](https://ping-hsuan.github.io), [Ionuţ Farcaş](https://math.vt.edu/people/faculty/farcas-ionut-gabriel.html), Christopher Wentland, [Irina Tezaur](https://www.sandia.gov/-ikalash/staff/irina-tezaur-clone/), and [Traian Iliescu](https://math.vt.edu/people/faculty/iliescu-traian.html).)
{: .notice--info}

### Structure-Aware Tensorial Model Reduction  [Preprint](https://arxiv.org/abs/2604.26280#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/tensorial_heat.png" style="max-height: 250px; max-width: 250px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** This work investigates a two-stage method for constructing projection-based reduced-order models (ROMs) of parameterized partial differential equations (PDEs). Based on established tensorial ROM methodology, the proposed approach reduces dimensionality offline by encoding solution snapshots using a multi-linear Tucker factorization, so that a reduced basis which varies nonlinearly with PDE parameters can be rapidly constructed online and used in a Galerkin ROM. Two novel extensions of this strategy, tailored to the cases of structured PDEs and sparse parameter sampling, are presented: the construction of reduced bases orthonormalized with respect to a general discrete inner product, and the interpolation of encoded states via radial basis functions. Basic representation and ROM error estimates are presented demonstrating the validity of these modifications, and the approach is challenged on state-linear examples where monolithic-basis ROMs are known to struggle, including a realistic instance of Maxwell's equations in 3D. Results suggest that the proposed nonlinear basis ROM can effectively mitigate linear restrictions on Kolmogorov $$n$$-width while improving upon previous tensorial ROM technology, particularly in the highly nonlinear and data-limited regimes characteristic of practical use cases.
<br><br>
(Joint with [Arjun Vijaywargiya](https://arjunveejay.notion.site/Arjun-Vijaywargiya-4f155526b32e4b0a97b7f5dad4c89dde) and [Eric C. Cyr](https://www.sandia.gov/ccr/staff/eric-christopher-cyr/).)
{: .notice--info}

### NN-OpInf: An Operator Inference Approach Using Structure-Preserving Composable Neural Networks  [Preprint](https://arxiv.org/abs/2603.08488#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/nnopinf_torsion.png" style="max-height: 250px; max-width: 250px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** We propose neural network operator inference (NN-OpInf): a structure-preserving, composable, and minimally restrictive operator inference framework for the non-intrusive reduced-order modeling of dynamical systems. The approach learns latent dynamics from snapshot data, enforcing local operator structure such as skew-symmetry, (semi-)positive definiteness, and gradient preservation, while also reflecting complex dynamics by supporting additive compositions of heterogeneous operators. We present practical training strategies and analyze computational costs relative to linear and quadratic polynomial OpInf (P-OpInf). Numerical experiments across several nonlinear and parametric problems demonstrate improved accuracy, stability, and robustness over P-OpInf and prior NN-ROM formulations, particularly when the dynamics are not well represented by polynomial models. These results suggest that NN-OpInf can serve as an effective drop-in replacement for P-OpInf when the dynamics to be modeled contain non-polynomial nonlinearities, offering potential gains in accuracy and out-of-distribution performance at the expense of higher training computational costs and a more difficult, non-convex learning problem.
<br><br>
(Joint with [Eric Parish](https://ericparish.netlify.app), [Patrick Blonigan](https://www.sandia.gov/-pblonig/), and [Irina Tezaur](https://www.sandia.gov/-ikalash/staff/irina-tezaur-clone/).)
{: .notice--info}

### Tensor Parametric Hamiltonian Operator Inference  [Preprint](https://arxiv.org/abs/2502.10888#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/tensor_wave.png" style="max-height: 250px; max-width: 250px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** This work presents a tensor-based approach to constructing data-driven reduced-order models corresponding to semi-discrete partial differential equations with canonical Hamiltonian structure. By expressing parameter-varying operators with affine dependence as contractions of a generalized parameter vector against a constant tensor, this method leverages the operator inference framework to capture parametric dependence in the learned reduced-order model via the solution to a convex, least-squares optimization problem. This leads to a concise and straightforward implementation which compactifies previous parametric operator inference approaches and directly extends to learning parametric operators with symmetry constraints, a key feature required for constructing structure-preserving surrogates of Hamiltonian systems. The proposed approach is demonstrated on both a (non-Hamiltonian) heat equation with variable diffusion coefficient as well as a Hamiltonian wave equation with variable wave speed.
<br><br>
(Joint with [Arjun Vijaywargiya](https://arjunveejay.notion.site/Arjun-Vijaywargiya-4f155526b32e4b0a97b7f5dad4c89dde) and [Shane A. McQuarrie](https://github.com/shanemcq18).)
{: .notice--info}

### Variationally Consistent Hamiltonian Model Reduction  [Preprint](https://arxiv.org/abs/2404.15315#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/PlateTrajectoriesT005.png" style="max-height: 300px; max-width: 300px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** Though ubiquitous as first-principles models for conservative phenomena, Hamiltonian systems present numerous challenges for model reduction even in relatively simple, linear cases. Here, we present a method for the projection-based model reduction of canonical Hamiltonian systems that is variationally consistent for any choice of linear reduced basis: Hamiltonian models project to Hamiltonian models. Applicable in both intrusive and nonintrusive settings, the proposed method is energy-conserving and symplectic, with error provably decomposable into a data projection term and a term measuring deviation from canonical form. Examples from linear elasticity with realistic material parameters are used to demonstrate the advantages of a variationally consistent approach, highlighting the steady convergence exhibited by consistent models where previous methods reliant on inconsistent techniques or specially designed bases exhibit unacceptably large errors.
<br><br>
(Joint with [Irina Tezaur](https://www.sandia.gov/-ikalash/staff/irina-tezaur-clone/).)
{: .notice--info}

### Canonical and Noncanonical Hamiltonian Operator Inference  [Preprint](https://arxiv.org/abs/2304.06262#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/hamopinf_BBMsoln.png" style="max-height: 250px; max-width: 250px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** A method for the nonintrusive and structure-preserving model reduction of canonical and noncanonical Hamiltonian systems is presented.    Based on the idea of operator inference, this technique is provably convergent and reduces to a straightforward linear solve given snapshot data and gray-box knowledge of the system Hamiltonian.  Examples involving several hyperbolic partial differential equations show that the proposed method yields reduced models which, in addition to being accurate and stable with respect to the addition of basis modes, preserve conserved quantities well outside the range of their training data.
<br><br>
(Joint with [Irina Tezaur](https://www.sandia.gov/-ikalash/staff/irina-tezaur-clone/).)
{: .notice--info}

### Energetically Consistent Model Reduction for Metriplectic Systems  [Preprint](https://arxiv.org/abs/2204.08049#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/gas_containers_FOMs.png" style="max-height: 250px; max-width: 250px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** The metriplectic formalism is useful for describing complete dynamical systems which conserve energy and produce entropy.  This creates challenges for model reduction, as the elimination of high-frequency information will generally not preserve the metriplectic structure which governs long-term stability of the system.  Based on proper orthogonal decomposition, a provably convergent metriplectic reduced-order model is formulated which is guaranteed to maintain the algebraic structure necessary for energy conservation and entropy formation.  Numerical results on benchmark problems show that the proposed method is remarkably stable, leading to improved accuracy over long time scales at a moderate increase in cost over naive methods.  
<br>
(Joint with [Max Gunzburger](https://people.sc.fsu.edu/~mgunzburger/), [Lili Ju](https://people.math.sc.edu/ju/), and [Zhu Wang](https://people.math.sc.edu/wangzhu/).)
{: .notice--info}

### Comparing Neural Architectures for Reduced-Order Modeling  [Preprint](https://arxiv.org/abs/2110.03442#){: .btn .btn--info .btn--small}{: .align-right} [Read More](/autoencoder-rom/){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/gcnnRom.png" style="max-height: 250px; max-width: 250px; margin-right: 16px" align=left>  **Abstract:** The popularity of deep convolutional autoencoders (CAEs) has engendered new and effective reduced-order models (ROMs) for the simulation of large-scale dynamical systems.  Despite this, it is still unknown whether deep CAEs provide superior performance over established linear techniques or other network-based methods in all modeling scenarios.  To elucidate this, the effect of autoencoder architecture on its associated ROM is studied through the comparison of deep CAEs against two alternatives: a simple fully connected autoencoder, and a novel graph convolutional autoencoder.  Through benchmark experiments, it is shown that the superior autoencoder architecture for a given ROM application is highly dependent on the size of the latent space and the structure of the snapshot data, with the proposed architecture demonstrating benefits on data with irregular connectivity when the latent space is sufficiently large.
<br><br>
(Joint with [Max Gunzburger](https://people.sc.fsu.edu/~mgunzburger/), [Lili Ju](https://people.math.sc.edu/ju/), and [Zhu Wang](https://people.math.sc.edu/wangzhu/).)<br>
{: .notice--info}

</details>


Structure-Preserving Machine Learning for Dynamical Systems
-----
<img src="/images/sec_ohta_kawasaki.png" style="max-height: 220px; max-width: 100%; margin-bottom: 10px">

<details markdown="1"><summary><b>Projects</b></summary>
{: .notice}

### Flexible and Stable Dynamics Discovery with Onsager's Variational Principle  [Preprint](https://arxiv.org/abs/2606.24106#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/ovp_illustration.png" style="max-height: 250px; max-width: 250px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** Variational principles specify the dynamics of a physical system via the extremization of associated functional data. Onsager's variational principle (OVP), which characterizes dissipation-dominated phenomena such as phase separation, admits an unconditionally energy-stable time discretization through the minimization of a Rayleighan functional combining free energy and dissipative effects. The present work considers the case where one or more parts of this functional are empirically approximated or otherwise uncertain. To address this, a novel variational discretization of OVP is introduced which recovers previous work as a special case, and a learning problem is formulated which identifies uncertain terms in the free energy and dissipation potential from observable data. It is shown that the resulting OVP-based models connect directly to previous work in terms of proximal methods, Sobolev and Wasserstein gradient flows, while remaining provably energy-stable under arbitrarily long rollouts. The approach is illustrated on examples including Allen-Cahn, Fokker-Planck, and Cahn-Hilliard system models, where the effects of bulk free-energy densities, nonlocal potentials, and nonstandard boundary conditions are effectively learned with model classes consisting of polynomials, shallow neural networks, and spectral convolution kernels.
<br><br>
(Joint with [Ritoban Roy-Chowdhury](https://ritobanrc.github.io), [Irina Tezaur](https://www.sandia.gov/-ikalash/staff/irina-tezaur-clone/), and [Nathan M. Urban](https://www.bnl.gov/staff/nurban).)
{: .notice--info}

### Meta-Learning Structure-Preserving Dynamics  [Preprint](https://arxiv.org/abs/2508.11205#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/metalearn_latent.png" style="max-height: 300px; max-width: 300px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** Structure-preserving approaches to dynamics discovery have demonstrated great potential for modeling physical systems due to their use of strong inductive biases, which enforce key features such as conservation laws and dissipative behavior. However, these models are typically trained on a per-configuration basis, requiring explicit knowledge of system parameters and costly retraining when these parameters vary. While meta-learning provides a potential remedy, optimization-based approaches can suffer from limited generalizability. Motivated by recent advances in modulation-based learning aimed at mitigating these drawbacks, we systematically investigate the use of modulation techniques in learning conservative dynamical systems. We study a range of existing modulation strategies alongside newly proposed variants, integrating them into a Hamiltonian learning framework without requiring an explicit system parameterization. Through extensive experiments on benchmark problems, we demonstrate that modulation-based meta-learning enables accurate few-shot adaptation, achieving robust generalization across parameter space without compromising the conservation of key invariants responsible for the dynamics.
<br><br>
(Joint with Cheng Jing, Uvini Balasuriya Mudiyanselage, [Woojin Cho](https://woojin-cho.github.io), Minju Jo, and [Kookjin Lee](https://scai.engineering.asu.edu/faculty/kookjin-lee/).)
{: .notice--info}

### Thermodynamically Consistent Latent Dynamics Identification for Parametric Systems  [Preprint](https://arxiv.org/abs/2506.08475#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/tlasdi_schematic.png" style="max-height: 250px; max-width: 250px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** We propose an efficient thermodynamics-informed latent space dynamics identification (tLaSDI) framework for the reduced-order modeling of parametric nonlinear dynamical systems. This framework integrates autoencoders for dimensionality reduction with newly developed parametric GENERIC formalism-informed neural networks (pGFINNs), which enable efficient learning of parametric latent dynamics while preserving key thermodynamic principles such as free energy conservation and entropy generation across the parameter space. To further enhance model performance, a physics-informed active learning strategy is incorporated, leveraging a greedy, residual-based error indicator to adaptively sample informative training data, outperforming uniform sampling at equivalent computational cost. Numerical experiments on the Burgers' equation and the 1D/1V Vlasov-Poisson equation demonstrate that the proposed method achieves up to 3,528x speed-up with 1-3% relative errors, and significant reduction in training (50-90%) and inference (57-61%) cost. Moreover, the learned latent space dynamics reveal the underlying thermodynamic behavior of the system, offering valuable insights into the physical-space dynamics.
<br><br>
(Joint with Xiaolong He, [Yeonjong Shin](https://math.sciences.ncsu.edu/people/yshin8), Sohyeon Jung, [Kookjin Lee](https://scai.engineering.asu.edu/faculty/kookjin-lee/), and [Youngsoo Choi](https://people.llnl.gov/choi15).)
{: .notice--info}

### Efficiently Parameterized Neural Metriplectic Systems  [Preprint](https://arxiv.org/abs/2405.16305#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/metriplectic_diagram.png" style="max-height: 250px; max-width: 250px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** Metriplectic systems are learned from data in a way that scales quadratically in both the size of the state and the rank of the metriplectic data. Besides being provably energy conserving and entropy stable, the proposed approach comes with approximation results demonstrating its ability to accurately learn metriplectic dynamics from data as well as an error estimate indicating its potential for generalization to unseen timescales when approximation error is low. Examples are provided which illustrate performance in the presence of both full state information as well as when entropic variables are unknown, confirming that the proposed approach exhibits superior accuracy and scalability without compromising on model expressivity.
<br><br>
(Joint with [Kookjin Lee](https://scai.engineering.asu.edu/faculty/kookjin-lee/), [Haksoo Lim](https://openreview.net/profile?id=~Haksoo_Lim1), [Noseong Park](https://sites.google.com/view/noseong), and [Nathaniel Trask](https://scholar.google.com/citations?user=6iLMZkwAAAAJ&hl=en).)
{: .notice--info}

### Reversible and Irreversible Bracket-Based Dynamics for Deep Graph Neural Networks  [Preprint](https://arxiv.org/abs/2305.15616#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/GNN-architecture-diagram-v2.png" style="max-height: 300px; max-width: 300px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** Recent works have shown that physics-inspired architectures allow the training of deep graph neural networks (GNNs) without oversmoothing. The role of these physics is unclear, however, with successful examples of both reversible (e.g., Hamiltonian) and irreversible (e.g., diffusion) phenomena producing comparable results despite diametrically opposed mechanisms, and further complications arising due to empirical departures from mathematical theory. This work presents a series of novel GNN architectures based upon structure-preserving bracket-based dynamical systems, which are provably guaranteed to either conserve energy or generate positive dissipation with increasing depth.  It is shown that the theoretically principled framework employed here allows for inherently explainable constructions, which contextualize departures from theory in current architectures and better elucidate the roles of reversibility and irreversibility in network performance
<br><br>
(Joint with [Kookjin Lee](https://scai.engineering.asu.edu/faculty/kookjin-lee/) and [Nathaniel Trask](https://scholar.google.com/citations?user=6iLMZkwAAAAJ&hl=en).)
{: .notice--info}

</details>


Differential Geometry and Geometric Mechanics
-----
<img src="/images/sec_vakonomic_vortices.png" style="max-height: 220px; max-width: 100%; margin-bottom: 10px">

<details markdown="1"><summary><b>Projects</b></summary>
{: .notice}

<details markdown="1"><summary><b>Rigidity Results for Immersed Submanifolds</b></summary>
{: .notice}

<img src="/images/Willmore-Hopf-5-1.jpeg" style="max-height: 225px; max-width: 225px; margin-right: 16px" align=left>  Many practical problems involving shape deformation can be understood in the context of "allowable" mappings between Riemannian spaces.  When these mappings are constrained by natural geometric conditions on e.g. curvature, their existence is governed by overdetermined PDEs which are difficult to approach using classical analytic techniques.  These projects establish characterization results in my preferred style for certain classes of mappings which I have encountered in applications.
<br>
(Hopf torus courtesy of [Álvaro Pámpano](https://alvaropampano.github.io/).)
<br clear="left"><br>

### Planar Immersions with Prescribed Curl and Jacobian Determinant are Unique  [Preprint](https://arxiv.org/abs/2107.13707#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/phiJphi.png" style="max-height: 225px; max-width: 250px; margin-right: 16px" align=left>  **Abstract:** We prove that immersions of planar domains are uniquely specified by their Jacobian determinant, curl function, and boundary values. This settles the two-dimensional version of an outstanding conjecture related to a particular grid generation method in computer graphics. <br><br><br>
{: .notice--info}

### Parallel Codazzi Tensors with Submanifold Applications  [Preprint](https://arxiv.org/abs/2004.03103#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/equations.png" style="max-height: 225px; max-width: 250px; margin-right: 16px" align=left>  **Abstract:** A decomposition theorem is established for a class of closed Riemannian submanifolds immersed in a space form of constant sectional curvature. In particular, it is shown that if $$M$$ has nonnegative sectional curvature and admits a Codazzi tensor with “parallel mean curvature”, then $$M$$ is locally isometric to a direct product of irreducible factors determined by the spectrum of that tensor. This decomposition is global when $$M$$ is simply connected, and generalizes what is known for immersed submanifolds with parallel mean curvature vector.
{: .notice--info}

</details>

<details markdown="1"><summary><b>Quaternionic Surface Theory for Graphics and Meshing</b></summary>
{: .notice}

<img src="/images/torus_dots.png" style="max-height: 275px; max-width: 325px; margin-right: 16px" align=left>  Just as classical complex analysis facilitates study of the conformal geometry of planar domains, the rich algebraic structure of the quaternions enables a useful framework for describing the conformal geometry of surfaces in Euclidean space.  These projects develop and use quaternionic surface theory for graphics and meshing applications.
<br clear="left"><br>

### Quasiconformal Mappings with Surface Domains [Preprint](/files/preprints/QC_paper.pdf){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/torus_checkerboard.png" style="max-height: 225px; max-width: 225px; margin-right: 16px" align=left> **Abstract:** Quasiconformal mappings from surfaces immersed in Euclidean space are discussed for the purposes of computing dilatation-optimal surface meshes with prescribed connectivity and Dirichlet boundary data.  In particular, a quaternionic formulation of quasiconformality is proposed which leads to a linear algorithm for computing least-squares quasiconformal maps from surfaces given as extrinsic mesh data.  This facilitates an iterative procedure which computes optimal quasiconformal mappings with optional constraints on surface area and extrinsic geometry.  Based on the established Quasiconformal Iteration method, the proposed algorithm produces high quality surface mappings which correctly capture boundary information while eliminating undesirable folds which appear during least-squares conformal mapping procedures.
<br><br>
(Joint with [Eugenio Aulisa](http://www.math.ttu.edu/~eaulisa/).)
{: .notice--info}

### Modeling the p-Willmore Flow of Surfaces  [Here](https://dl.acm.org/doi/10.1145/3369387?cid=99659571076){: .btn .btn--info .btn--small}{: .align-right} [Read More](/surfaceFlow/){: .btn .btn--info .btn--small}{: .align-right} 
<img src="/images/cows.png" style="max-height: 225px; max-width: 225px; margin-right: 16px" align=left>  **Abstract:** The unsigned p-Willmore functional generalizes important geometric functionals which measure the area and Willmore energy of immersed surfaces.  Presently, techniques of Dziuk are adapted to compute the first variation of this functional as a weak-form system of equations, which are subsequently used to develop a model for the p-Willmore flow of closed surfaces in $$\mathbb{R}^3$$.  This model is amenable to constraints on surface area and enclosed volume, and is shown to decrease the p-Willmore energy monotonically.  In addition, a penalty-based regularization procedure is formulated to prevent artificial mesh degeneration along the flow; inspired by a conformality condition derived by Kamberov et al., this procedure encourages angle-preservation in a closed and oriented surface immersion as it evolves.  Following this, a finite-element discretization of both procedures is discussed, an algorithm for running the flow is given, and an application to mesh editing is presented.
<br><br>
(Joint with [Eugenio Aulisa](http://www.math.ttu.edu/~eaulisa/).)
{: .notice--info}

</details>

<details markdown="1"><summary><b>Curvature Functionals and p-Willmore Energy</b></summary>
{: .notice}

<img src="/images/dogs.png" style="max-height: 225px; max-width: 325px; margin-right: 16px" align=left> Functionals involving surface curvature are widely used as models for elastic phenomena, and their critical points are frequently representative of physically relevant structures such as biomembranes or material interfaces.  These projects involve a variational characterization of curvature functionals and their critical surfaces, both from a general perspective and in multiple specific cases of interest.
<br clear="left"><br>

### Instability of Closed $$p$$-Elastic Curves in $$\mathcal{S}^2$$  [Preprint](https://arxiv.org/abs/2209.11597#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/spherical_curve_3-5.png" style="max-height: 180px; max-width: 180px; margin-right: 16px" align=left> **Abstract:** For $$p \in \mathbb{R}$$, we show that non-circular closed p-elastic curves in $$\mathbb{S}^2$$ exist only when $$p=2$$, in which case they are classical elastic curves, or when $$p\in(0,1)$$. In the latter case, we prove that for every pair of relatively prime natural numbers $$n$$ and $$m$$ satisfying $$m<2n<2\sqrt{m}$$, there exists a closed spherical $$p$$-elastic curve with non-constant curvature which winds around a pole $$n$$ times and closes up in m periods of its curvature. Further, we show that all closed spherical $$p$$-elastic curves for $$p\in(0,1)$$ are unstable as critical points of the p-elastic energy.
<br><br>
(Joint with [Magdalena Toda](http://www.math.ttu.edu/~mtoda/) and [Álvaro Pámpano](https://alvaropampano.github.io/).)
{: .notice--info}

### On p-Willmore Disks with Boundary Energies  [Preprint](https://arxiv.org/abs/2110.14778#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/bubble.png" style="max-height: 180px; max-width: 180px; margin-right: 16px" align=left> **Abstract:** We consider an energy functional on surface immersions which includes contributions from both boundary and interior. Inspired by physical examples, the boundary is modeled as the center line of a generalized Kirchhoff elastic rod, while the interior term is arbitrarily dependent on the mean curvature and linearly dependent on the Gaussian curvature. We study equilibrium configurations for this energy in general among topological disks, as well as specifically for the class of examples known as p-Willmore energies.
<br><br>
(Joint with [Magdalena Toda](http://www.math.ttu.edu/~mtoda/) and [Álvaro Pámpano](https://alvaropampano.github.io/).)
{: .notice--info}

### Regarding the Euler-Plateau Problem with Elastic Modulus  [Preprint](https://arxiv.org/abs/2010.00149#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/elastic_modulus.png" style="max-height: 180px; max-width: 180px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** We study equilibrium configurations for the Euler-Plateau energy with elastic modulus, which couples an energy functional of Euler-Plateau type with a total curvature term often present in models for the free energy of biomembranes. It is shown that the potential minimizers of this energy are highly dependent on the choice of physical rigidity parameters, and that the area of critical surfaces can be computed entirely from their boundary data. When the elastic modulus does not vanish, it is shown that axially symmetric critical immersions and critical immersions of disk type are necessarily planar domains bounded by area-constrained elasticae. The cases of topological genus zero with multiple boundary components and unrestricted genus with control on the geodesic torsion are also discussed, and sufficient conditions are given which establish the same conclusion in these cases.
<br><br>
(Joint with [Magdalena Toda](http://www.math.ttu.edu/~mtoda/) and [Álvaro Pámpano](https://alvaropampano.github.io/).)
{: .notice--info}

### Stationary Surfaces with Boundaries  [Preprint](https://arxiv.org/abs/1912.07103#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/sswb_visual2.png" style="max-height: 225px; max-width: 225px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** This article investigates stationary surfaces with boundaries, which arise as the critical points of functionals dependent on curvature. Precisely, a generalized "bending energy" functional $$\mathcal{W}$$ is considered which involves a Lagrangian that is symmetric in the principal curvatures. The first variation of $$\mathcal{W}$$ is computed, and a stress tensor is extracted whose divergence quantifies deviation from $$\mathcal{W}$$-criticality. Boundary-value problems are then examined, and a characterization of free-boundary $$\mathcal{W}$$-surfaces with rotational symmetry is given for scaling-invariant $$\mathcal{W}$$-functionals. In case the functional is not scaling-invariant, certain boundary-to-interior consequences are discussed. Finally, some applications to the conformal Willmore energy and the p-Willmore energy of surfaces are presented.
<br><br>
(Joint with [Magdalena Toda](http://www.math.ttu.edu/~mtoda/) and [Hung Tran](https://www.math.uci.edu/~hungtt1/).)
{: .notice--info}

### On the Variation of Curvature Functionals in a Space Form with Applications to a Generalized Willmore Energy  [Preprint](https://arxiv.org/abs/1905.01759#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/variationfig.png" style="max-height: 200px; max-width: 200px; margin-right: 16px" align=left>  **Abstract:** Functionals involving surface curvature are important across a range of scientific disciplines, and their extrema are representative of physically meaningful objects such as atomic lattices and biomembranes. Inspired in particular by the relationship of the Willmore energy to lipid bilayers, we consider a general functional depending on a surface and a symmetric combination of its principal curvatures, provided the surface is immersed in a 3-D space form. We compute the first and second variations of this functional, leading to expressions given entirely in terms of the surface fundamental forms. We then apply the stability criteria afforded by our calculations to a generalization of the Willmore functional, proving a result regarding the stability of spheres.
<br><br>
(Joint with [Magdalena Toda](http://www.math.ttu.edu/~mtoda/) and [Hung Tran](https://www.math.uci.edu/~hungtt1/).)
{: .notice--info}

### Curvature Functionals and p-Willmore Energy  [Here](https://ttu-ir.tdl.org/handle/2346/85351#){: .btn .btn--info .btn--small}{: .align-right} [Read More](/cf/){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/virus_end.png" style="max-height: 225px; max-width: 225px; margin-right: 16px" align=left>  My PhD thesis, which investigates many aspects of general curvature functionals in the abstract, and applies some of them to the particular case of the p-Willmore energy. 
<br><br>
**Abstract:** Functionals involving surface curvature are frequently
encountered when modeling the behavior of important biological structures such
as lipid membranes. To better understand these objects, we consider a general
functional on surface immersions which is dependent on the surface mean and
Gauss curvatures. Variations of this functional are presented, and stability
criteria are given in terms of basic geometric invariants coming from the surface
fundamental forms. These results are then applied to a particular curvature
functional which generalizes the Willmore energy, and a nonexistence result is
presented. A constrained minimization problem is then considered, leading to
a stability result involving round spheres. Further study is done on a generalization of the Willmore flow of surfaces in $\mathbb{R}^3$ -- a geometric tool known for its aesthetic beauty. In particular, two finite-element formulations of this problem are presented: one which is applicable to surfaces presented graphically, and the other which models closed immersed (possibly self-intersecting) surfaces and is amenable to constraints on surface area and enclosed volume. It is shown in both cases that the energy decreases along the flow. Moreover, stability and consistency results are obtained in the closed surface model, and examples of the implementation are discussed. Inspired by conformal geometry, a post-processing procedure is also presented, which ensures that a given surface mesh remains nearly conformal along the Willmore flow despite its initial regularity. This abolishes the mesh degeneration that usually accompanies position-based surface flows, and leads to a robust model that can accommodate variable time steps as well as surface genera.
{: .notice--info}

</details>

<details markdown="1"><summary><b>Geometric Mechanics</b></summary>
{: .notice}

### Vakonomic Fluids  [Preprint](https://arxiv.org/abs/2607.18312#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/vakonomic_variations.png" style="max-height: 300px; max-width: 300px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** We introduce a novel discretization of the incompressible Euler equations based on their interpretation as geodesic equations on the Lie group of volume-preserving diffeomorphisms. It is well known that encoding diffeomorphisms and their infinitesimal generators through a discretized Koopman representation places a nonholonomic constraint on discrete velocities, for which there is no consensus on a variational treatment. We show that taking the vakonomic perspective, as opposed to the usual perspective of Lagrange--d'Alembert, yields discrete fluid trajectories that remain geodesics on a (sub-)Riemannian manifold. In particular, the resulting vakonomic dynamics are Lie--Poisson and their solutions admit a discrete relabeling symmetry, leading to machine-precision satisfaction of Casimir invariants along with a discrete analogue of Kelvin's Circulation Theorem. Using an efficient momentum map representation based on low-rank Clebsch variables, we show that these vakonomic fluids behave stably and consistently even at low grid resolutions, leading to increased robustness and physical realism in the long term.
<br><br>
(Joint with [Ritoban Roy-Chowdhury](https://ritobanrc.github.io), [Mohammad Sina Nabizadeh](https://sinabiz.github.io), [Oliver Gross](https://olligross.github.io), and [Albert Chern](https://cseweb.ucsd.edu/~alchern/).)
{: .notice--info}

</details>

</details>


Nonlinear Dimension Reduction and Function Approximation
-----
<img src="/images/sec_prnn_levelsets.png" style="max-height: 220px; max-width: 100%; margin-bottom: 10px">

<details markdown="1"><summary><b>Projects</b></summary>
{: .notice}

### Pseudo-Reversible Neural Networks  [Preprint](https://arxiv.org/abs/2112.01438#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/prnn.png" style="max-height: 250px; max-width: 250px; margin-right: 16px" align=left>  **Abstract:** Due to the curse of dimensionality and limitations on training data, approximating high-dimensional functions is a very challenging task even for powerful deep neural networks. Inspired by the Nonlinear Level set Learning (NLL) method that uses the reversible residual network (RevNet), in this paper we propose a new method for function approximation called Dimension Reduction via Learning Level Sets (DRiLLS). Our method contains two major components: one is the pseudo-reversible neural network (PRNN) module that effectively transforms high-dimensional input variables to low-dimensional active variables, and the other is the synthesized regression module for approximating function values based on the transformed data in the low-dimensional space.  Extensive experimental results demonstrate that DRiLLS outperforms both the NLL and Active Subspace methods, especially when the target function possesses critical points in the interior of its input domain.
<br><br>
(Joint with [Lili Ju](https://people.math.sc.edu/ju/), [Yuankai Teng](https://slooowtyk.github.io/), [Zhu Wang](https://people.math.sc.edu/wangzhu/), and [Guannan Zhang](https://sites.google.com/view/guannan-zhang/home).)
{: .notice--info}

### Learning the Structure of Level Sets from Sparse Data  [Preprint](https://arxiv.org/abs/2104.14072#){: .btn .btn--info .btn--small}{: .align-right} [Read More](/nll/){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/levset_cartoon.png" style="max-height: 250px; width: 250px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** A dimension reduction method based on the ``Nonlinear Level set Learning'' (NLL) approach is presented for the pointwise prediction of functions which have been sparsely sampled.  Leveraging geometric information provided by the Implicit Function Theorem, the proposed algorithm effectively reduces the input dimension to the theoretical lower bound with minor accuracy loss, providing a one-dimensional representation of the function which can be used for regression and sensitivity analysis.  Experiments and applications are presented which compare this modified NLL with the original NLL and the Active Subspaces (AS) method.  While accommodating sparse input data, the proposed algorithm is shown to train quickly and provide a much more accurate and informative reduction than either AS or the original NLL on two example functions with high-dimensional domains, as well as two state-dependent quantities depending on the solutions to parametric differential equations. 
<br><br>
(Joint with [Max Gunzburger](https://people.sc.fsu.edu/~mgunzburger/), [Lili Ju](https://people.math.sc.edu/ju/), [Yuankai Teng](https://slooowtyk.github.io/), and [Zhu Wang](https://people.math.sc.edu/wangzhu/).)
{: .notice--info}

### Active Manifolds: Geometric Data Analysis for Dimension Reduction  [Here](http://proceedings.mlr.press/v97/bridges19a/bridges19a.pdf){: .btn .btn--info .btn--small}{: .align-right} [Read More.](/am/){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/AMstuff.png" style="max-height: 300px; max-width: 300px; margin-right: 16px" align=left>  **Abstract:** We present an approach to analyze $$C^1(\mathbb{R}^m)$$ functions that addresses limitations present in the Active Subspaces (AS) method of Constantine et al.  Under appropriate hypotheses, our Active Manifolds (AM) method identifies a 1-D curve in the domain (the active manifold) on which nearly all values of the unknown function are attained, and which can be exploited for approximation or analysis, especially when $$m$$ is large (high-dimensional input space).  We provide theorems justifying our AM technique and an algorithm permitting functional approximation and sensitivity analysis. 
Using accessible, low-dimensional functions as initial examples, we show AM reduces approximation error by an order of magnitude compared to AS, at the expense of more computation.  Following this, we revisit the sensitivity analysis by Glaws et al. who apply AS to analyze a magnetohydrodynamic power generator model, and compare the performance of AM on the same data.  Our analysis provides detailed information not captured by AS, exhibiting the influence of each parameter individually along an active manifold.  Overall, AM represents a novel technique for analyzing functional models with benefits including: reducing $$m$$-dimensional analysis to a 1-D analogue, permitting more accurate regression than AS (at more computational expense), enabling more informative sensitivity analysis, and granting accessible visualizations (2-D plots) of parameter sensitivity along the AM. 
<br><br>
(Joint with [Robert Bridges](https://sites.google.com/site/robertbridgeshomepage/), [Christopher Felder](https://www.math.wustl.edu/~cfelder/), and [Miki Verma](https://scholar.google.com/citations?user=1jUa6nwAAAAJ&hl=en).) <br>
{: .notice--info}

</details>


Mathematical Foundations of Deep Learning
-----
<img src="/images/sec_attention.png" style="max-height: 220px; max-width: 100%; margin-bottom: 10px">

<details markdown="1"><summary><b>Projects</b></summary>
{: .notice}

### A Normal Form for Softmax Attention
<img src="/images/normal_form_coords.png" style="max-height: 300px; max-width: 300px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** We show that every softmax attention head admits a unique three-term normal form with interpretable components. An inspired choice of gauge in the score function clearly separates geometric and topological contributions, including a metric term which is the complement of a Laplacian in a head-induced geometry, a 1-cochain whose circulation encodes the area of token triangles, and a rank-one offset that biases the keys independently of the queries. This enables a precise characterization of when softmax attention is purely diffusive and when differently represented discrete Laplacian operators are the same. Applying the proposed normal form shows that softmax attention generically implements a quasilinear advection-diffusion equation satisfying a discrete maximum principle, guaranteeing stable information propagation regardless of its weights. Additional analysis shows that the metric and circulation terms in the normal form determine a guaranteed rate at which a softmax head mixes tokens, while the remaining offset term bounds the amount of attention that each key can receive. Ultimately, this leads to a reinterpretation of observed phenomena related to attention sinks and oversmoothing that may be useful for understanding deep attention networks.
<br><br>
(Joint with Cheng Jing, [Yixuan He](https://search.asu.edu/profile/5144530), and [Kookjin Lee](https://scai.engineering.asu.edu/faculty/kookjin-lee/).)
{: .notice--info}

### Deriving Transformer Architectures from Implicit Multinomial Regression  [Preprint](https://arxiv.org/abs/2509.04653#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/transformer_evolution.png" style="max-height: 300px; max-width: 300px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** While attention has been empirically shown to improve model performance, it lacks a rigorous mathematical justification. This short paper establishes a novel connection between attention mechanisms and multinomial regression. Specifically, we show that in a fixed multinomial regression setting, optimizing over latent features yields solutions that align with the dynamics induced on features by attention blocks. In other words, the evolution of representations through a transformer can be interpreted as a trajectory that recovers the optimal features for classification.
<br><br>
(Joint with [Jonas A. Actor](https://jonasactor.github.io) and [Eric C. Cyr](https://www.sandia.gov/ccr/staff/eric-christopher-cyr/).)
{: .notice--info}

### Rethinking Privacy in Neural Networks through Continuous-Time Dynamics  [Preprint](https://arxiv.org/abs/2501.06686#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/nsde_privacy.png" style="max-height: 250px; max-width: 250px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** In this work, we study the feasibility of using neural ordinary differential equations (NODEs) to model systems with intrinsic privacy properties. Unlike conventional feedforward neural networks, which have unlimited expressivity and can represent arbitrary mappings between inputs and outputs, NODEs constrain their learning to the solution of a system of differential equations. We first examine whether this constraint reduces memorization and, consequently, the membership inference risks associated with NODEs. We conduct a comprehensive evaluation of NODEs under membership inference attacks and show that they exhibit twice the resistance compared to conventional models such as ResNets. By analyzing the variance in membership risks across different NODE models, we find that their limited expressivity leads to reduced overfitting to the training data. We then demonstrate, both theoretically and empirically, that membership inference risks can be further mitigated by utilizing a stochastic variant of NODEs: neural stochastic differential equations (NSDEs). We show that NSDEs are differentially-private (DP) learners that provide the same provable privacy guarantees as DPSGD, the de-facto mechanism for training private models. NSDEs are also effective in mitigating membership inference attacks, achieving risk levels comparable to private models trained with DP-SGD while offering an improved privacyutility trade-off. Moreover, we propose a drop-in-replacement strategy that efficiently integrates NSDEs into conventional feedforward architectures to enhance their privacy.
<br><br>
(Joint with [Sanghyun Hong](https://sanghyun-hong.com), Fan Wu, [Jayoung Kim](https://sites.google.com/view/jayoungk/), [Noseong Park](https://sites.google.com/view/noseong), and [Kookjin Lee](https://scai.engineering.asu.edu/faculty/kookjin-lee/).)
{: .notice--info}

</details>


Domain Decomposition and Hybrid FOM–ROM Coupling
-----
<img src="/images/sec_humboldt_inputs.png" style="max-height: 220px; max-width: 100%; margin-bottom: 10px">

<details markdown="1"><summary><b>Projects</b></summary>
{: .notice}

### Adaptive Hybrid Coupling with Operator Inference, the Overlapping Schwarz Alternating Method and Reinforcement Learning  [Preprint](https://arxiv.org/abs/2609.17837#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/adaptive_dd_rl.png" style="max-height: 250px; max-width: 250px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** Hybrid domain decomposition methods provide a flexible framework for coupling full order models (FOMs) and reduced order models (ROMs), but typically assume the model assigned to each subdomain is fixed throughout a simulation. This is limiting for transient problems in which localized features propagate through the domain and the regions requiring high-fidelity resolution change over time. We introduce a reinforcement learning (RL)-based approach for online adaptation of FOM-ROM models coupled via the overlapping Schwarz alternating method (O-SAM), an iterative domain decomposition method that solves subdomain-local problems while exchanging solution information through transmission boundary conditions on overlapping interfaces. Deep Q-networks (DQNs) are trained offline to select among subdomain-local FOMs and pre-trained Operator Inference (OpInf) ROMs using a reward balancing accuracy, cost, and model-switching frequency. Once trained, the policies are deployed predictively on problem instances not seen during training, without requiring a reference FOM solution. We demonstrate the approach on two examples: a 1D advection-diffusion problem with a moving front, and a 3D linear elastic wave propagation problem implemented in the Norma.jl solid mechanics code. For the advection-diffusion benchmark, the learned policy dynamically allocates high-fidelity resolution as the front propagates and outperforms static FOM/ROM assignments; letting the agent also adapt the domain decomposition provides no further benefit. For the elastic wave benchmark, learned policies for two and three subdomain decompositions track the propagating wave by assigning FOMs to subdomains containing the wave and ROMs elsewhere, as expected. Our results demonstrate the potential of RL to enable predictive online adaptation of model fidelity within Schwarz-based hybrid simulations.
<br><br>
(Joint with Trishit Mondal and [Irina Tezaur](https://www.sandia.gov/-ikalash/staff/irina-tezaur-clone/).)
{: .notice--info}

### Domain-Decomposed Graph Neural Network Surrogate Modeling for Ice Sheets  [Preprint](https://arxiv.org/abs/2512.01888#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/ddgnn_partition.png" style="max-height: 250px; max-width: 250px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** Accurate yet efficient surrogate models are essential for large-scale simulations of partial differential equations (PDEs), particularly for uncertainty quantification (UQ) tasks that demand hundreds or thousands of evaluations. We develop a physics-inspired graph neural network (GNN) surrogate that operates directly on unstructured meshes and leverages the flexibility of graph attention. To improve both training efficiency and generalization properties of the model, we introduce a domain decomposition (DD) strategy that partitions the mesh into subdomains, trains local GNN surrogates in parallel, and aggregates their predictions. We then employ transfer learning to fine-tune models across subdomains, accelerating training and improving accuracy in data-limited settings. Applied to ice sheet simulations, our approach accurately predicts full-field velocities on high-resolution meshes, substantially reduces training time relative to training a single global surrogate model, and provides a ripe foundation for UQ objectives. Our results demonstrate that graph-based DD, combined with transfer learning, provides a scalable and reliable pathway for training GNN surrogates on massive PDE-governed systems, with broad potential for application beyond ice sheet dynamics.
<br><br>
(Joint with [Adrienne M. Propp](https://profiles.stanford.edu/adrienne-propp), [Mauro Perego](https://www.sandia.gov/ccr/staff/mauro-perego/), [Eric C. Cyr](https://www.sandia.gov/ccr/staff/eric-christopher-cyr/), [Amanda Howard](https://www.pnnl.gov/people/amanda-howard), [Alexander Heinlein](https://searhein.github.io/), [Panos Stinis](https://www.pnnl.gov/people/panos-stinis), and [Daniel Tartakovsky](https://profiles.stanford.edu/daniel-tartakovsky).)
{: .notice--info}

### Hybrid Coupling with Operator Inference and the Overlapping Schwarz Alternating Method  [Preprint](https://arxiv.org/abs/2511.20687#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/bolted_joint.png" style="max-height: 300px; max-width: 300px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** This paper presents a novel hybrid approach for coupling subdomain-local non-intrusive Operator Inference (OpInf) reduced order models (ROMs) with each other and with subdomain-local high-fidelity full order models (FOMs) with using the overlapping Schwarz alternating method (O-SAM). The proposed methodology addresses significant challenges in multiscale modeling and simulation, particularly the long runtime and complex mesh generation requirements associated with traditional high-fidelity simulations. By leveraging the flexibility of O-SAM, we enable the seamless integration of disparate models, meshes, and time integration schemes, enhancing computational efficiency while maintaining high accuracy. Our approach is demonstrated through a series of numerical experiments on complex three-dimensional (3D) solid dynamics problems, showcasing speedups of up to 106x compared to conventional FOM-FOM couplings. This work paves the way for more efficient simulation workflows in engineering applications, with potential extensions to a wide range of partial differential equations.
<br><br>
(Joint with [Irina Tezaur](https://www.sandia.gov/-ikalash/staff/irina-tezaur-clone/), [Eric Parish](https://ericparish.netlify.app), [Ian Moore](https://irmoore.github.io/), Christopher Wentland, and [Alejandro Mota](https://www.sandia.gov/people/staff/alejandro-mota/).)
{: .notice--info}

### Domain Decomposition-Based Coupling of High-Fidelity Finite Element and Reduced Order Operator Inference Models Using the Schwarz Alternating Method  [Preprint](https://arxiv.org/abs/2510.05350#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/opinf_fe_schwarz.png" style="max-height: 250px; max-width: 250px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** We propose a novel hybrid domain decomposition method that couples sub-domain-local high-fidelity finite element (FE) models with reduced order models (ROMs) using the Schwarz alternating method. By integrating the noninstrusive Operator Inference (OpInf) ROM, our approach accelerates the Schwarz process while allowing for geometry and mesh flexibility. We demonstrate the effectiveness of the new OpInf-FE method on a convection-dominated convection-diffusion-reaction problem, achieving stable and accurate predictive solutions while improving the ROM training process.
<br><br>
(Joint with [Ian Moore](https://irmoore.github.io/), Christopher Wentland, and [Irina Tezaur](https://www.sandia.gov/-ikalash/staff/irina-tezaur-clone/).)
{: .notice--info}

</details>


Multifidelity Uncertainty Quantification
-----
<img src="/images/sec_mpas_gyre.png" style="max-height: 220px; max-width: 100%; margin-bottom: 10px">

<details markdown="1"><summary><b>Projects</b></summary>
{: .notice}

### Advancements in Reduced Order Model-Based Multifidelity Uncertainty Quantification for High-Speed Flows  [Here](https://arc.aiaa.org/doi/10.2514/6.2026-1614){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/hifire_momentum.png" style="max-height: 300px; max-width: 300px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** This work investigates the efficiency and utility of the reduced-basis method for creating lower-fidelity approximations, such as projection-based reduced-order models (ROMs), within a multifidelity (MF) uncertainty propagation framework. Building on previous work, we present an offline workflow, where the ROMs in the MF ensemble are pre-trained, and an online/hybrid workflow, where the ROMs are trained as part of the MF resource allocation problem. For this latter case, we propose a novel algorithm that uses data-driven surrogates to aid in solving a resource optimization combining training and sampling costs. Related to online ROM training, we also consider the general model tuning problem, involving the determination of optimal ROM hyper-parameters within a bi-level tuning workflow, enhancing the performance of a combined ROM and full-order model (FOM) ensemble in minimizing MF estimator variance. Finally, we also provide results for surrogate-based MF approaches based on polynomial chaos, which can provide additional statistical quantities like densities and Sobol’ indices. While the approaches presented in this work are general in nature, demonstrations focus on high-speed flows; in particular, on a forward propagation problem for the HIFiRE-1 test vehicle, in which the turbulence coefficients of the Reynolds-averaged Navier Stokes (RANS) model are assumed to be uncertain.
<br><br>
(Joint with [Gianluca Geraci](https://www.sandia.gov/ccr/staff/gianluca-geraci/), [Patrick J. Blonigan](https://www.sandia.gov/-pblonig/), [Eric Parish](https://ericparish.netlify.app), and [Michael Eldred](https://www.sandia.gov/ccr/?p=2909).)
{: .notice--info}

### Multifidelity Monte Carlo Estimation for Efficient Uncertainty Quantification in Climate-Related Modeling  [Preprint](https://egusphere.copernicus.org/preprints/2022/egusphere-2022-797/){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/ice_mfmc.png" style="max-height: 250px; max-width: 250px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** Uncertainties in an output of interest that depends on the solution of a complex system (e.g., of partial differential equations with random inputs) are often, if not nearly ubiquitously, determined in practice using Monte Carlo (MC) estimation.  While simple to implement, MC estimation fails to provide reliable information about statistical quantities (such as the expected value of the output of interest) in application settings such as climate modeling for which obtaining a single realization of the output of interest is a costly endeavor.  Specifically, the dilemma encountered is that many samples of the output of interest have to be collected in order to obtain an MC estimator having sufficient accuracy; so many, in fact, that the available computational budget is not large enough to effect the number of samples needed. To circumvent this dilemma, we consider using multifidelity Monte Carlo (MFMC) estimation which leverages the use of less costly and less accurate surrogate models (such as coarser grids, reduced-order models, simplified physics, interpolants, etc.) to achieve, for the same computational budget, higher accuracy compared to that obtained by an MC estimator or, looking at it another way, an MFMC estimator obtains the same accuracy as the MC estimator at lower computational cost.  The key to the efficacy of MFMC estimation is the fact that most of the required computational budget is loaded onto the less costly surrogate models, so that very few samples are taken of the more expensive model of interest.  We first provide a more detailed discussion about the need to consider an alternate to MC estimation for uncertainty quantification.  Subsequently, we present a review, in an abstract setting, of the MFMC approach along with its application to three climate-related benchmark problems as a proof-of-concept exercise.
<br><br>
(Joint with [Max Gunzburger](https://people.sc.fsu.edu/~mgunzburger/), [Lili Ju](https://people.math.sc.edu/ju/), [Rihui Lan](https://scholar.google.com/citations?user=qkMD9tsAAAAJ&hl=en), and [Zhu Wang](https://people.math.sc.edu/wangzhu/).)
{: .notice--info}

### A Multifidelity Monte Carlo Method for Realistic Computational Budgets  [Preprint](http://arxiv.org/abs/2206.07572#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/mfmc_alg_pic.png" style="max-height: 250px; max-width: 250px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** A method for the multifidelity Monte Carlo (MFMC) estimation of statistical quantities is proposed which is applicable to computational budgets of any size.  Based on a sequence of optimization problems each with a globally minimizing closed-form solution, this method extends the usability of a well known MFMC algorithm, recovering it when the computational budget is large enough. Theoretical results verify that the proposed approach is at least as optimal as its namesake and retains the benefits of multifidelity estimation with minimal assumptions on the budget or amount of available data, providing a notable reduction in variance over simple Monte Carlo estimation.
<br><br>
(Joint with [Max Gunzburger](https://people.sc.fsu.edu/~mgunzburger/), [Lili Ju](https://people.math.sc.edu/ju/), and [Zhu Wang](https://people.math.sc.edu/wangzhu/).)
{: .notice--info}

</details>


Neural and Mesh-Free PDE Solvers
-----
<img src="/images/sec_pdepfn_swe.png" style="max-height: 220px; max-width: 100%; margin-bottom: 10px">

<details markdown="1"><summary><b>Projects</b></summary>
{: .notice}

### PDE-PFN: Prior-Data Fitted Neural PDE Solver  [Preprint](https://arxiv.org/abs/2610.13334#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/pdepfn_workflow.png" style="max-height: 300px; max-width: 300px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** Motivated by the success of large language models (LLMs) with broad generalizability and robustness to noisy or unreliable pre-training data, we explore in-context prediction of PDE solution fields using approximate pre-training data. In addition, inspired by the posterior predictive mean-based inference mechanism of the in-context learning in prior-data fitted networks (PFNs), we propose PDE-PFN, a prior-data fitted neural solver that approximates the posterior predictive mean of PDE solutions via in-context learning. PDE-PFN builds on a PFN architecture with self- and cross-attention mechanisms of Transformer and is pre-trained on noisy approximate solutions generated by physics-informed neural networks, serving as diverse but not necessarily exact priors. Through experiments on a range of two-dimensional PDEs, we demonstrate that PDE-PFN achieves empirical generalization across heterogeneous equations, robustness under noisy priors, and zero-gradient-update in-context inference capability. PDE-PFN achieves competitive or improved predictive accuracy relative to the evaluated baselines while supporting flexible context and query representations.
<br><br>
(Joint with Jaehyeon Park, Mingu Kang, Dongseok Lee, [Woojin Cho](https://woojin-cho.github.io), [Kookjin Lee](https://scai.engineering.asu.edu/faculty/kookjin-lee/), [Youngjoon Hong](https://www.youngjoonhong.com/), and [Noseong Park](https://sites.google.com/view/noseong).)
{: .notice--info}

### Gaussian Variational Schemes on Bounded and Unbounded Domains  [Preprint](https://arxiv.org/abs/2410.06219#){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/grbf_scheme.png" style="max-height: 300px; max-width: 300px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** A machine-learnable variational scheme using Gaussian radial basis functions (GRBFs) is presented and used to approximate linear problems on bounded and unbounded domains. In contrast to standard mesh-free methods, which use GRBFs to discretize strong-form differential equations, this work exploits the relationship between integrals of GRBFs, their derivatives, and polynomial moments to produce exact quadrature formulae which enable weak-form expressions. Combined with trainable GRBF means and covariances, this leads to a flexible, generalized Galerkin variational framework which is applied in the infinite-domain setting where the scheme is conforming, as well as the bounded-domain setting where it is not. Error rates for the proposed GRBF scheme are derived in each case, and examples are presented demonstrating utility of this approach as a surrogate modeling technique.
<br><br>
(Joint with [Jonas A. Actor](https://jonasactor.github.io), [Eric C. Cyr](https://www.sandia.gov/ccr/staff/eric-christopher-cyr/), and [Nathaniel Trask](https://scholar.google.com/citations?user=6iLMZkwAAAAJ&hl=en).)
{: .notice--info}

### Can We Pre-Train ICL-Based SFMs for the Zero-Shot Inference of the 1D CDR Problem with Noisy Data?  [Here](https://openreview.net/forum?id=RQkG40b1Tw){: .btn .btn--info .btn--small}{: .align-right}
<img src="/images/icl_sfm_schematic.png" style="max-height: 300px; max-width: 300px; margin-right: 16px; margin-bottom: 10px" align=left>  **Abstract:** Recent advancements in scientific machine learning have begun to explore the potential of scientific foundation models (SFMs). Inspired by the in-context learning (ICL) framework of large language models (LLMs), we leverage prior data and pre-training techniques to construct our SFM. It has been demonstrated that ICL in LLMs can perform Bayesian inference, resulting in strong generalization capabilities. Furthermore, LLMs do not exhibit intrinsic inductive bias; rather, they inherit bias from the prior data, as confirmed experimentally. Building upon these insights, our methodology is structured as follows: (i) we collect prior data in the form of solutions of partial differential equations (PDEs) constructed by an arbitrary linear combination of mathematical dictionaries, (ii) we utilize Transformer architectures with self-attention and cross-attention mechanisms to predict PDE solutions without knowledge of the governing equations in a zero-shot setting, and (iii) we provide experimental evidence on the one dimensional convection-diffusion-reaction equation, which demonstrate that pre-training remains robust even with noisy prior data, with only marginal impacts on test accuracy. Notably, this finding opens the path to pre-training SFMs with realistic, low-cost data instead of, or in conjunction with, numerical high-cost data. These results support the conjecture that SFMs can improve in a manner similar to LLMs, where it is nearly impossible to fully clean the vast set of sentences crawled from the Internet.
<br><br>
(Joint with Mingu Kang, Dongseok Lee, [Woojin Cho](https://woojin-cho.github.io), [Kookjin Lee](https://scai.engineering.asu.edu/faculty/kookjin-lee/), [Nathaniel Trask](https://scholar.google.com/citations?user=6iLMZkwAAAAJ&hl=en), [Youngjoon Hong](https://www.youngjoonhong.com/), and [Noseong Park](https://sites.google.com/view/noseong).)
{: .notice--info}

</details>
