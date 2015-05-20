**Table of Contents**

-   [Doing tomography, i.e., updating the model based on the sensitivity kernels obtained](#doing-tomography-ie-updating-the-model-based-on-the-sensitivity-kernels-obtained)
    -   [Tomographic full waveform inversion (FWI) / imaging using the sensitivity kernels obtained](#tomographic-full-waveform-inversion-fwi--imaging-using-the-sensitivity-kernels-obtained)
        -   [Principle](#principle)
        -   [Computation of the gradient based on the adjoint method](#computation-of-the-gradient-based-on-the-adjoint-method)
    -   [OLD VERSION OF THE SECTION, WILL SOON BE IMPROVED AND ENRICHED](#old-version-of-the-section-will-soon-be-improved-and-enriched)

Doing tomography, i.e., updating the model based on the sensitivity kernels obtained
====================================================================================

UNDER CONSTRUCTION (April 2015). Will be added around June 2015.

Tomographic full waveform inversion (FWI) / imaging using the sensitivity kernels obtained
------------------------------------------------------------------------------------------

One of the fundamental reasons for computing sensitivity kernels (Section [sec:Adjoint-simulation-finite]) is to use them within a tomographic inversion, i.e., perform imaging. In other words, use recorded seismograms, make measurements with synthetic seismograms, and use the misfit between the two to iteratively improve the model described by (at least) \(V_{{\rm p}}\), \(V_{{\rm s}}\), and \(\rho\) as a function of space.

As explained for instance in Monteiller et al. (2015), full waveform inversion means that one considers the observed seismograms (possibly filtered) as the basic observables that one wants to fit. One thus searches for the model that minimizes the mean squared difference between observed and synthetic seismograms. In other words, the goal is to find a structural model that can explain a larger portion of seismological records, and not simply the phase of a few seismic arrivals.

Whatever misfit function you use for the tomographic inversion (you can find several examples in J. Tromp, Komatitsch, and Liu (2008) and J. Tromp, Tape, and Liu (2005)), you will weight the sensitivity kernels with measurements. Furthermore, you will use as many measurements (stations, components, time windows) as possible per event; hence, we call these composite kernels “event kernels”, which are volumetric fields representing the gradient of the misfit function with respect to one of the variables (\(V_{{\rm s}}\)). The basic features of an adjoint-based tomographic inversion were illustrated in J. Tromp, Komatitsch, and Liu (2008) and Tape, Liu, and Tromp (2007) using a conjugate-gradient algorithm. Other, more powerful techniques such as the Limited-Memory Broyden-Fletcher-Goldfarb-Shanno (L-BFGS) method can now be used, as illustrated for instance in Monteiller et al. (2015).

### Principle

We want to minimize the classical waveform misfit function: \[\chi \left( \boldm \right) = \sum_{s=1}^N\sum_{r=1}^M \int_0^T \frac{1}{2} \|\boldu(\boldx_r, \boldx_s; t) - \boldd(\boldx_r, \boldx_s; t)\| ^{2} \, dt .
\label{misfit}\] This functional quantifies the \(L^2\) difference between the observed waveforms \(\boldd(\boldx_r, \boldx_s; t)\) at receivers \(\boldx_r\), \(r = 1, ..., M\) produced by sources at \(\boldx_s\), \(s=1,...,N\), and the corresponding synthetic seismograms \(\boldu(\boldx_r, \boldx_s; t)\) computed in model \(\boldm\). While this misfit function is indeed classical, it is worth mentioning that in the case of noisy real data other norms could be used, since in the oil industry for instance it is known that the \(L^1\) norm (Crase et al. (1990; Brossier, Operto, and Virieux 2010)), hybrid \(L^1-L^2\) norms (Bube and Langan (1997)), Hubert norm (Ha, Chung, and Shin (2009)), Student-t distribution (Aravkin, Leeuwen, and Herrmann (2011; Jeong et al. 2015)) etc... can be more robust that the \(L^2\) norm used here in the context of synthetic data with no noise. In the vicinity of \(\boldm\), the misfit function can be expanded into a Taylor series: \[\chi(\boldm+ \delta\boldm) \approx \chi(\boldm)+\boldg(\boldm)\cdot\delta\boldm
+\delta\boldm\cdot\mathbf{H}(\boldm)\cdot\delta\boldm \, ,
\label{local_misfit}\] where \(\boldg(\boldm)\) is the gradient of the waveform misfit function: \[\boldg(\boldm) = \frac{\partial\chi(\boldm)}{\partial\boldm} \, ,\] and \(\mathbf{H}(\boldm)\) the Hessian: \[\mathbf{H}(\boldm) = \frac{\partial^2\chi(\boldm)}{\partial\boldm^2} \, .\] In the following, for simplicity the dependence of the gradient and Hessian on the model will be implicitly assumed and omitted in the notations. The nearest minimum of \(\chi\) in ([local<sub>m</sub>isfit]) with respect to the model perturbation \(\delta \boldm\) is reached for \[\delta \boldm = -\mathbf{H}^{-1} \cdot \boldg \, .
\label{Newton}\] The local minimum of ([misfit]) is thus given by perturbing the model in the direction of the gradient preconditioned by the inverse Hessian.

### Computation of the gradient based on the adjoint method

A direct method to compute the gradient is to take the derivative of ([misfit]) with respect to model parameters: \[\frac{\partial\chi(\boldm)}{\partial\boldm} = -\sum_{s=1}^N\sum_{r=1}^M \int_0^T
\frac{\partial \boldu(\boldx_r, \boldx_s; t)}{\partial\boldm}\cdot\left[\boldu(\boldx_r, \boldx_s; t) - \boldd(\boldx_r, \boldx_s; t)\right] \, dt \, .
\label{calc_gradient}\] This equation can be reformulated as the matrix-vector product: \[\boldg = -\mathbf{J}^* \cdot \delta \mathbf{d} \, ,
\label{Jacobian}\] where \(\mathbf{J}^*\) is the adjoint of the Jacobian matrix of the forward problem that contains the Fréchet derivatives of the data with respect to model parameters, and \(\delta \mathbf{d}\) is the vector that contains the data residuals. The determination of \(\mathbf{J}\) would require computing the Fréchet derivatives for each time step in the time window considered and for all the source-station pairs, which is completely prohibitive on current supercomputers (let us note that this situation may change one day). However, it is possible to obtain this gradient without computing the Jacobian matrix explicitly. The approach to determine the gradient without computing the Fréchet derivatives was introduced in nonlinear optimization by Chavent (1974) working with J. L. Lions, and later applied to seismic exploration problems by Bamberger, Chavent, and Lailly (1977), Bamberger et al. (1982), Lailly (1983) and Tarantola (1984). The idea is to resort to the adjoint state, which corresponds to the wavefield emitted and back-propagated from the receivers J. Tromp, Tape, and Liu (e.g., 2005; J. Tromp, Komatitsch, and Liu 2008; Plessix 2006; Fichtner, Bunge, and Igel 2006).

Let us give an outline of the theory to compute the gradient based on the adjoint method, and refer the reader to e.g. J. Tromp, Tape, and Liu (2005) and J. Tromp, Komatitsch, and Liu (2008) for further details. The perturbation of the misfit function can be expressed as: \[\delta \chi (\boldm) = \sum_{s=1}^N\sum_{r=1}^M \int_0^T \left[\boldu(\boldx_r, \boldx_s; t) - \boldd(\boldx_r, \boldx_s; t)\right]\cdot \delta
\boldu(\boldx_r, \boldx_s; t) \, dt \, ,
\label{dchi}\] where \(\delta\boldu\) is the perturbation of displacement given by the first-order Born approximation Hudson (e.g., 1977): \[\begin{aligned}
\delta \boldu (\boldx_r, \boldx_s; t) & = & -\int_0^t \int_V
\left[\delta\rho(\boldx)\mathbf{G}(\boldx_r,\boldx;t-t')\cdot\partial^2_{t'}\boldu(\boldx,\boldx_s;t') \right. \nonumber \\
& + & \left. \nabla \mathbf{G}(\boldx_r,\boldx;t-t'):\delta \boldc(\boldx): \nabla\boldu(\boldx;t') \right] \, d^3\boldx \, dt' \, .
\label{Born}\end{aligned}\] In this expression, \(\mathbf{G}\) is the Green’s tensor, \(\delta\rho\) the perturbation of density, \(\delta c\) the perturbation of the fourth-order elasticity tensor, and a colon denotes a double tensor contraction operation. Inserting ([Born]) into ([dchi]) we obtain \[\begin{aligned}
\delta \chi (\boldm) & = & -\sum_{s=1}^N\sum_{r=1}^M \int_0^T \left[\boldu(\boldx_r, \boldx_s; t) - \boldd(\boldx_r, \boldx_s; t)\right] \int_0^t \int_V
\left[\delta\rho(\boldx)\mathbf{G}(\boldx_r,\boldx;t-t')\cdot\partial^2_{t'}\boldu(\boldx,\boldx_s;t') \right. \nonumber \\
& + & \left. \nabla \mathbf{G}(\boldx_r,\boldx;t-t'):\delta \boldc(\boldx):\nabla\boldu(\boldx,t') \right] \, d^3\boldx \, dt' \, dt \,.\end{aligned}\] Defining the waveform adjoint source for each source \(\boldx_s\) \[\boldf^\dagger(\boldx,\boldx_s;t) = \sum_{r=1}^M  \left[\boldu(\boldx_r, \boldx_s; T-t) - \boldd(\boldx_r, \boldx_s; T-t)\right] \delta(\boldx-\boldx_r) \, ,\] and the corresponding adjoint wavefield \[\boldu^\dagger(\boldx,\boldx_s;t) = \int_0^{t'}\int_V\mathbf{G}(\boldx,\boldx';t'-t)\cdot\boldf^\dagger(\boldx',\boldx_s;t)\, d^3\boldx' \, dt \, ,\] the perturbation of the misfit function may be expressed as: \[\begin{aligned}
\delta\chi(\boldm) & = & - \sum_{s=1}^N\nonumber \int_V \int_0^T \left[\delta\rho \, \boldu^\dagger(\boldx,\boldx_s;T-t)\cdot
\partial^2_{t}\boldu(\boldx,\boldx_s;t) \right. \nonumber \\
& +  & \left. \nabla\boldu^\dagger(\boldx,\boldx_s;T-t):\delta \boldc: \nabla \boldu(\boldx,\boldx_s;t) \right] \, d^3\boldx \, dt \, .
\label{dchi2}\end{aligned}\] At this point, we make some assumptions on the nature of the elasticity tensor. A general fourth-order elasticity tensor is described by 21 elastic parameters, a very large number that makes its complete characterization way beyond the reach of any tomographic approach. For the time being, let us thus consider isotropic elasticity tensors, described by the two Lamé parameters \(\lambda\) and \(\mu\): \[c_{ijkl} = \lambda \delta_{ij}\delta_{kl}+\mu(\delta_{ik}\delta_{jl}+\delta_{il}\delta_{jk}) \, .\] In this case, ([dchi2]) can be written as: \[\begin{aligned}
\delta\chi(\boldm) & = & - \sum_{s=1}^N\nonumber \int_V \left[ K_\rho(\boldx,\boldx_s)\delta\ln\rho(\boldx)
+K_\lambda(\boldx,\boldx_s)\delta\ln\lambda(\boldx) \right. \nonumber \\
& + & \left. K_\mu(\boldx,\boldx_s)\delta\ln\mu(\boldx)\right] \, d^3\boldx \, ,
\label{dchi2_1}\end{aligned}\] where ln() is the natural logarithm and where the Fréchet derivatives with respect to the density and Lamé parameters are given by: \[\begin{aligned}
K_\rho(\boldx,\boldx_s) & = & - \int_0^T \rho(\boldx) \boldu^\dagger(\boldx,\boldx_s;T-t)\cdot \partial^2_{t}\boldu(\boldx,\boldx_s;t) \, dt \\
K_\lambda(\boldx,\boldx_s) & = & - \int_0^T \lambda(\boldx) \nabla\cdot\boldu^\dagger(\boldx,\boldx_s;T-t) \nabla\cdot\boldu(\boldx,\boldx_s;t) \, dt \\
K_\mu(\boldx,\boldx_s) & = & -2 \int_0^T \mu(\boldx) (\boldx) \nabla\boldu^\dagger(\boldx,\boldx_s;T-t) :\nabla\boldu(\boldx,\boldx_s;t)\, dt \, .\end{aligned}\] Since the propagation of seismic waves mainly depends on compressional wave speed \(\alpha\) and shear wave speed \(\beta\), but also because these seismic velocities are easier to interpret, tomographic models are usually described based on these two parameters. With this new parametrisation, the perturbation of the misfit function may be written as: \[\begin{aligned}
\delta\chi(\boldm) & = & - \sum_{s=1}^N\nonumber \int_V \left[ K'_\rho(\boldx,\boldx_s)\delta\ln\rho(\boldx)
+K'_\alpha(\boldx,\boldx_s)\delta\ln\alpha(\boldx) \right. \nonumber \\
& + & \left. K'_\beta(\boldx,\boldx_s)\delta\ln\beta(\boldx)\right] \, d^3\boldx \, ,\end{aligned}\] where \[\begin{aligned}
K'_\rho(\boldx,\boldx_s) & = &  K_\rho(\boldx,\boldx_s)+K_\lambda(\boldx,\boldx_s)+K_\mu(\boldx,\boldx_s) \\
K'_\alpha(\boldx,\boldx_s) & = &  2 \left(\frac{\lambda+2\mu}{\lambda}\right) K_\lambda(\boldx,\boldx_s) \\
K'_\beta(\boldx,\boldx_s) & = & 2 K_\mu -\frac{4\mu}{\lambda} K_\lambda (\boldx,\boldx_s) \, .\end{aligned}\]

As can be seen from these expressions, the principle of the adjoint-state method is to correlate two wavefields: the direct (i.e. forward) field that propagates from the source to the receivers, and the adjoint field that propagates from all the receivers backward in time. The same approach can be followed for any type of seismic observable (phase, amplitude, envelope, time series...), provided the appropriate adjoint source is used J. Tromp, Tape, and Liu (2005; J. Tromp, Komatitsch, and Liu 2008). For example, for the cross-correlated traveltime of a seismic phase, the adjoint source is defined as the velocity of that synthetic phase weighted by the travel-time residual.

Computing the gradient based on the adjoint-state method requires performing two simulations per source (forward and adjoint fields) regardless of the type of observable. However, to define the adjoint field one must know the adjoint source, and that source is computed from the results of the forward simulation. One must therefore perform the forward simulation before the adjoint simulation. A straightforward solution for time-domain methods would be to store the whole forward field to disk at each time step during the forward run and then read it back during the adjoint simulation to calculate the interaction of these two fields. In 2-D this is feasible but in the 3-D case for very short seismic periods and without lossy compression, downsampling, or a large amount of disk or memory checkpointing Fichtner et al. (e.g., 2009; Rubio Dalmau et al. 2014; Cyr, Shadid, and Wildey 2015) the amount of disk storage required would currently be too large. However let us note again that this situation will change in the future. In the mean time, a standard possible solution is to perform three simulations per source J. Tromp, Komatitsch, and Liu (2008; Peter et al. 2011), i.e., perform the forward calculation twice, once to compute the adjoint sources and once again at the same time as the adjoint simulation to correlate the two fields and sum their interaction on the fly over all the time steps. Doing so for an elastic Earth, one only needs a small amount of disk storage to store the last time step of the forward run, which is then used as an initial condition to redo the forward run backwards, as well as the field on the outer edges of the mesh for each time steps in order to be able to undo the absorbing boundary conditions.

OLD VERSION OF THE SECTION, WILL SOON BE IMPROVED AND ENRICHED
--------------------------------------------------------------

There are dozens of versions of gradient-based inversion algorithms that could alternatively be used. The tomographic inversion of Tape et al. (2009; Tape et al. 2010) used SPECFEM3D Cartesian as well as several additional components which are also stored on the CIG svn server, described next.

The directory containing external utilities for tomographic inversion using SPECFEM3D Cartesian (or other packages that evaluate misfit functions and gradients) is in directory `utils/ADJOINT_TOMOGRAPHY_TOOLS/`:

    flexwin/     -- FLEXWIN algorithm for automated picking of time windows
    measure_adj/ -- reads FLEXWIN output file and makes measurements,
                    with the option for computing adjoint sources
    iterate_adj/ -- various tools for iterative inversion
                    (requires pre-computed "event kernels")

This directory also contains a brief `README` file indicating the role of the three subdirectories, `flexwin` (A. Maggi et al. 2009), `measure_adj`, and `iterate_adj`. The components for making the model update are there; however, there are no explicit rules for computing the model update, just as with any optimization problem. There are options for computing a conjugate gradient step, as well as a source subspace projection step.

The best single file to read is probably: `ADJOINT_TOMO/iterate_adj/cluster/README`.

References
----------

Aravkin, Aleksandr, Tristan van Leeuwen, and Felix Herrmann. 2011. “Robust Full-Waveform Inversion Using the Student’s \(t\)-Distribution.” In *SEG Technical Program Expanded Abstracts 2011*, 2669–73. doi:[10.1.1.220.8145](http://dx.doi.org/10.1.1.220.8145).

Bamberger, A., G. Chavent, and P. Lailly. 1977. “Une Application de La Théorie Du Contrôle À Un Problème Inverse Sismique.” *Ann. Geophys.* 33: 183–200.

Bamberger, A., G. Chavent, Ch. Hemons, and P. Lailly. 1982. “Inversion of Normal Incidence Seismograms.” *Geophysics* 47 (5): 757–70.

Brossier, Romain, Stéphane Operto, and Jean Virieux. 2010. “Which Data Residual Norm for Robust Elastic Frequency-Domain Full Waveform Inversion?” *Geophysics* 75 (3): R37–46. doi:[10.1190/1.3379323](http://dx.doi.org/10.1190/1.3379323).

Bube, Kenneth P., and Robert T. Langan. 1997. “Hybrid \(L_1/L_2\) Minimization with Applications to Tomography.” *Geophysics* 62 (4): 1183–95. doi:[10.1190/1.1444219](http://dx.doi.org/10.1190/1.1444219).

Chavent, G. 1974. “Identification of Parameter Distributed Systems.” In. American Society of Mechanical Engineers.

Crase, E., A. Pica, M. Noble, J. McDonald, and A. Tarantola. 1990. “Robust Elastic Non-Linear Waveform Inversion: Application to Real Data.” *Geophysics* 55: 527–38.

Cyr, E. C., J. N. Shadid, and T. Wildey. 2015. “Towards Efficient Backward-in-Time Adjoint Computations Using Data Compression Techniques.” *Comput. Meth. Appl. Mech. Eng.* 288: 24–44. doi:[10.1016/j.cma.2014.12.001](http://dx.doi.org/10.1016/j.cma.2014.12.001).

Fichtner, A., H.-P. Bunge, and H. Igel. 2006. “The Adjoint Method in Seismology: I. Theory.” *Phys. Earth Planet. In.* 157 (1-2): 86–104. doi:[http://dx.doi.org/10.1016/j.pepi.2006.03.016](http://dx.doi.org/http://dx.doi.org/10.1016/j.pepi.2006.03.016).

Fichtner, A., B. L. N. Kennett, H. Igel, and H. P. Bunge. 2009. “Full Seismic Waveform Tomography for Upper-Mantle Structure in the Australasian Region Using Adjoint Methods.” *Geophys. J. Int.* 179 (3): 1703–25.

Ha, Taeyoung, Wookeen Chung, and Changsoo Shin. 2009. “Waveform Inversion Using a Back-Propagation Algorithm and a Huber Function Norm.” *Geophysics* 74 (3): R15–24. doi:[10.1190/1.3112572](http://dx.doi.org/10.1190/1.3112572).

Hudson, J. A. 1977. “Scattered Waves in the Coda of P.” *J. Geophys. Res.* 43: 359–74.

Jeong, Woodon, Minji Kang, Shinwoong Kim, Dong-Joo Min, and Won-Ki Kim. 2015. “Full Waveform Inversion Using Student’s \(t\) Distribution: A Numerical Study for Elastic Waveform Inversion and Simultaneous-Source Method.” *Pure Appl. Geophys.*, 1–19. doi:[10.1007/s00024-014-1020-7](http://dx.doi.org/10.1007/s00024-014-1020-7).

Lailly, P. 1983. “The Seismic Inverse Problem as a Sequence of Before-Stack Migrations.” In *Proceedings of the Conference on Inverse Scattering, Theory and Application Expanded Abstracts*, edited by J. B. Bednar, R. Redner, E. Robinson, and A. Weglein, 206–20. Philadelphia, PA, USA: Society of Industrial; Applied Mathematics.

Maggi, A., C. Tape, M. Chen, D. Chao, and J. Tromp. 2009. “An Automated Time-Window Selection Algorithm for Seismic Tomography.” *Geophys. J. Int.* 178: 257–81.

Monteiller, Vadim, Sébastien Chevrot, Dimitri Komatitsch, and Yi Wang. 2015. “Three-Dimensional Full Waveform Inversion of Short-Period Teleseismic Wavefields Based Upon the SEM-DSM Hybrid Method.” *Geophys. J. Int.*

Peter, Daniel, Dimitri Komatitsch, Yang Luo, Roland Martin, Nicolas <span>Le Goff</span>, Emanuele Casarotti, Pieyre <span>Le Loher</span>, et al. 2011. “Forward and Adjoint Simulations of Seismic Wave Propagation on Fully Unstructured Hexahedral Meshes.” *Geophys. J. Int.* 186 (2): 721–39. doi:[10.1111/j.1365-246X.2011.05044.x](http://dx.doi.org/10.1111/j.1365-246X.2011.05044.x).

Plessix, R. E. 2006. “A Review of the Adjoint-State Method for Computing the Gradient of a Functional with Geophysical Applications.” *Geophys. J. Int.* 167 (2): 495–503.

Rubio Dalmau, F., M. Hanzich, J. de la Puente, and N. Gutiérrez. 2014. “Lossy Data Compression with DCT Transforms.” In *Proceedings of the EAGE Workshop on High Performance Computing for Upstream*, HPC30. Chania, Crete, Greece. doi:[10.3997/2214-4609.20141939](http://dx.doi.org/10.3997/2214-4609.20141939).

Tape, Carl, Qinya Liu, and Jeroen Tromp. 2007. “Finite-Frequency Tomography Using Adjoint Methods - Methodology and Examples Using Membrane Surface Waves.” *Geophys. J. Int.* 168 (3): 1105–29. doi:[10.1111/j.1365-246X.2006.03191.x](http://dx.doi.org/10.1111/j.1365-246X.2006.03191.x).

Tape, Carl, Qinya Liu, Alessia Maggi, and Jeroen Tromp. 2009. “Adjoint Tomography of the Southern California Crust.” *Science* 325: 988–92.

———. 2010. “Seismic Tomography of the Southern California Crust Based on Spectral-Element and Adjoint Methods.” *Geophys. J. Int.* 180: 433–62.

Tarantola, A. 1984. “Inversion of Seismic Reflection Data in the Acoustic Approximation.” *Geophysics* 49: 1259–66.

Tromp, Jeroen, Dimitri Komatitsch, and Qinya Liu. 2008. “Spectral-Element and Adjoint Methods in Seismology.” *Communications in Computational Physics* 3 (1): 1–32.

Tromp, Jeroen, Carl Tape, and Qinya Liu. 2005. “Seismic Tomography, Adjoint Methods, Time Reversal and Banana-Doughnut Kernels.” *Geophys. J. Int.* 160 (1): 195–216. doi:[10.1111/j.1365-246X.2004.02453.x](http://dx.doi.org/10.1111/j.1365-246X.2004.02453.x).

-----
> This documentation has been automatically generated by [pandoc](http://www.pandoc.org)
> based on the User manual (LaTeX version) in folder doc/USER_MANUAL/

