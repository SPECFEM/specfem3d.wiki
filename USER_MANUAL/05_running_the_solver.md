**Table of Contents**

-   [Running the Solver `xspecfem3D`](#running-the-solver-xspecfem3d)
-   [Note on the SPECFEM acoustic formulation](#note-on-the-specfem-acoustic-formulation)
    -   [About the potential formulation used in SPECFEM for purely acoustic waves (i.e. in the absence of gravity terms)](#about-the-potential-formulation-used-in-specfem-for-purely-acoustic-waves-ie-in-the-absence-of-gravity-terms)

Running the Solver `xspecfem3D`
===============================

Now that you have successfully generated the databases, you are ready to compile the solver. In the main directory, type

    make xspecfem3D

Please note that `xspecfem3D` must be called directly from the main directory, as most of the binaries of the package.

The solver needs three input files in the `DATA` directory to run:

<span>`Par_file`</span>  
the main parameter file which was discussed in detail in the previous Chapter [cha:Creating-Distributed-Databases],

<span>`CMTSOLUTION`</span> or <span>`FORCESOLUTION`</span>  
the earthquake source parameter file or the force source parameter file, and

<span>`STATIONS`</span>  
the stations file.

Most parameters in the `Par_file` should be set prior to running the databases generation. Only the following parameters may be changed after running `xgenerate_databases`:

-   the simulation type control parameters: `SIMULATION_TYPE` and `SAVE_FORWARD`

-   the time step parameters `NSTEP` and `DT`

-   the absorbing boundary control parameter `PML_CONDITIONS` on condition that the
    `PML_INSTEAD_OF_FREE_SURFACE` flag remains unmodified after running the databases generation.

-   the movie control parameters `MOVIE_SURFACE`, `MOVIE_VOLUME`, and `NTSTEPS_BETWEEN_FRAMES`

-   the ShakeMap option `CREATE_SHAKEMAP`

-   the output information parameters `MOVIE_TYPE`, `NTSTEP_BETWEEN_OUTPUT_INFO` and
    `NTSTEP_BETWEEN_OUTPUT_SEISMOS`

-   the `PRINT_SOURCE_TIME_FUNCTION` flags

Any other change to the `Par_file` implies rerunning both the database generator `xgenerate_databases` and the solver `xspecfem3D`.

For any particular earthquake, the `CMTSOLUTION` file that represents the point source may be obtained directly from the Harvard Centroid-Moment Tensor (CMT) web page . It looks like the example shown in Fig. [fig:CMTSOLUTION-file].

![`CMTSOLUTION` file based on the format from the Harvard CMT catalog. **M** is the moment tensor, \(M_{0}\)<span> </span>is the seismic moment, and \(M_{w}\) is the moment magnitude.<span data-label="fig:CMTSOLUTION-file"></span>](figures/Hollywood_CMT.jpg)
<div class="figcaption" style="text-align:justify;font-size:80%"><span style="color:#9A9A9A">Figure: `CMTSOLUTION` file based on the format from the Harvard CMT catalog. **M** is the moment tensor, \(M_{0}\)<span> </span>is the seismic moment, and \(M_{w}\) is the moment magnitude.<span data-label="fig:CMTSOLUTION-file"></span></span></div>

The `CMTSOLUTION` file should be edited in the following way:

-   Set the latitude or UTM \(x\) coordinate, longitude or UTM \(y\) coordinate, depth of the source (in km).

-   Set the `time shift` parameter equal to \(0.0\) (the solver will not run otherwise.) The time shift parameter would simply apply an overall time shift to the synthetics, something that can be done in the post-processing (see Section [sec:Process-data-and-syn]).

-   For point-source simulations (see finite sources, page ) we recommend setting the source half-duration parameter `half duration` equal to zero, which corresponds to simulating a step source-time function, i.e., a moment-rate function that is a delta function. If `half duration` is not set to zero, the code will use a Gaussian (i.e., a signal with a shape similar to a ‘smoothed triangle’, as explained in D. Komatitsch and Tromp (2002) and shown in Fig [fig:gauss.vs.triangle]) source-time function with half-width `half duration`. We prefer to run the solver with `half duration` set to zero and convolve the resulting synthetic seismograms in post-processing after the run, because this way it is easy to use a variety of source-time functions (see Section [sec:Process-data-and-syn]). D. Komatitsch and Tromp (2002) determined that the noise generated in the simulation by using a step source time function may be safely filtered out afterward based upon a convolution with the desired source time function and/or low-pass filtering. Use the serial code `convolve_source_timefunction.f90` and the script `convolve_source_timefunction.csh` for this purpose, or alternatively use signal-processing software packages such as SAC . Type

        make xconvolve_source_timefunction

    to compile the code and then set the parameter `hdur` in `convolve_source_timefunction.csh` to the desired half-duration.

-   The zero time of the simulation corresponds to the center of the triangle/Gaussian, or the centroid time of the earthquake. The start time of the simulation is \(t=-1.5*\texttt{half duration}\) (the 1.5 is to make sure the moment rate function is very close to zero when starting the simulation). To convert to absolute time \(t_{\mathrm{abs}}\), set

    \(t_{\mathrm{abs}}=t_{\mathrm{pde}}+\texttt{time shift}+t_{\mathrm{synthetic}}\)

    where \(t_{\mathrm{pde}}\) is the time given in the first line of the `CMTSOLUTION`, `time shift` is the corresponding value from the original `CMTSOLUTION` file and \(t_{\mathrm{synthetic}}\) is the time in the first column of the output seismogram.

![Comparison of the shape of a triangle and the Gaussian function actually used.<span data-label="fig:gauss.vs.triangle"></span>](figures/gauss_vs_triangle_mod.jpg)
<div class="figcaption" style="text-align:justify;font-size:80%"><span style="color:#9A9A9A">Figure: Comparison of the shape of a triangle and the Gaussian function actually used.<span data-label="fig:gauss.vs.triangle"></span></span></div>

If you know the earthquake source in strike/dip/rake format rather than in `CMTSOLUTION` format, use the C code `SPECFEM3D_GLOBE/utils/strike_dip_rake_to_CMTSOLUTION.c` to convert it. The conversion formulas are given for instance in Aki and Richards (1980). Note that the Aki and Richards (1980) convention is slightly different from the Harvard `CMTSOLUTION` convention (the sign of some components is different). The C code outputs both.

Centroid latitude and longitude should be provided in geographical coordinates. The code converts these coordinates to geocentric coordinates (Dahlen and Tromp 1998). Of course you may provide your own source representations by designing your own `CMTSOLUTION` file. Just make sure that the resulting file adheres to the Harvard CMT conventions (see Appendix [cha:Coordinates]). Note that the first line in the `CMTSOLUTION` file is the Preliminary Determination of Earthquakes (PDE) solution performed by the USGS NEIC, which is used as a seed for the Harvard CMT inversion. The PDE solution is based upon P waves and often gives the hypocenter of the earthquake, i.e., the rupture initiation point, whereas the CMT solution gives the ‘centroid location’, which is the location with dominant moment release. The PDE solution is not used by our software package but must be present anyway in the first line of the file.

[To-simulate-a]To simulate a kinematic rupture, i.e., a finite-source event, represented in terms of \(N_{\mathrm{sources}}\) point sources, provide a `CMTSOLUTION` file that has \(N_{\mathrm{sources}}\) entries, one for each subevent (i.e., concatenate \(N_{\mathrm{sources}}\) `CMTSOLUTION` files to a single `CMTSOLUTION` file). At least one entry (not necessarily the first) must have a zero `time shift`, and all the other entries must have non-negative `time shift`. Each subevent can have its own half duration, latitude, longitude, depth, and moment tensor (effectively, the local moment-density tensor).

Note that the zero in the synthetics does NOT represent the hypocentral time or centroid time in general, but the timing of the *center* of the source triangle with zero `time shift` (Fig [fig:source<sub>t</sub>iming]).

Although it is convenient to think of each source as a triangle, in the simulation they are actually Gaussians (as they have better frequency characteristics). The relationship between the triangle and the gaussian used is shown in Fig [fig:gauss.vs.triangle]. For finite fault simulations it is usually not advisable to use a zero half duration and convolve afterwards, since the half duration is generally fixed by the finite fault model.

The `FORCESOLUTION` file should be edited in the following way:

-   Set the `time shift` parameter equal to \(0.0\) (the solver will not run otherwise.) The time shift parameter would simply apply an overall time shift to the synthetics, something that can be done in the post-processing (see Section [sec:Process-data-and-syn]).

-   Set the `f0` parameter (the dominant frequency) of the Ricker source time function when <span>`USE_RICKER_TIME_FUNCTION`</span> is turned on in the main parameter file <span>`Par_file`</span>. In case that the solver uses a (pseudo) Dirac delta source time function to represent a force point source, a very short duration of five time steps is automatically set by default.

-   Set the latitude or UTM \(x\) coordinate, longitude or UTM \(y\) coordinate, depth of the source (in km).

-   Set the magnitude of the force source.

-   Set the components of a (non-unitary) direction vector for the force source in the East/North/Vertical basis (see Appendix A for the orientation of the reference frame).

Where necessary, set a `FORCESOLUTION` file in the same way you configure a `CMTSOLUTION` file with \(N_{\mathrm{sources}}\) entries, one for each subevent (i.e., concatenate \(N_{\mathrm{sources}}\) `FORCESOLUTION` files to a single `FORCESOLUTION` file). At least one entry (not necessarily the first) must have a zero `time shift`, and all the other entries must have non-negative `time shift`. Each subevent can have its own half latitude, longitude, depth, `half duration` and force parameters.

![Example of timing for three sources. The center of the first source triangle is defined to be time zero. Note that this is NOT in general the hypocentral time, or the start time of the source (marked as tstart). The parameter `time shift` in the `CMTSOLUTION` file would be t1(=0), t2, t3 in this case, and the parameter `half duration` would be hdur1, hdur2, hdur3 for the sources 1, 2, 3 respectively.](figures/source_timing.jpg)
<div class="figcaption" style="text-align:justify;font-size:80%"><span style="color:#9A9A9A">Figure: Example of timing for three sources. The center of the first source triangle is defined to be time zero. Note that this is NOT in general the hypocentral time, or the start time of the source (marked as tstart). The parameter `time shift` in the `CMTSOLUTION` file would be t1(=0), t2, t3 in this case, and the parameter `half duration` would be hdur1, hdur2, hdur3 for the sources 1, 2, 3 respectively.</span></div>

<span>[fig:source<sub>t</sub>iming] </span>

The solver can calculate seismograms at any number of stations for basically the same numerical cost, so the user is encouraged to include as many stations as conceivably useful in the `STATIONS` file, which looks like this:

![Sample `STATIONS` file. Station latitude and longitude should be provided in geographical coordinates. The width of the station label should be no more than 32 characters (see `MAX_LENGTH_STATION_NAME` in the `constants.h` file), and the network label should be no more than 8 characters (see `MAX_LENGTH_NETWORK_NAME` in the `constants.h` file).<span data-label="fig:Sample-STATIONS-file."></span>](figures/STATIONS_basin_explained.jpg)
<div class="figcaption" style="text-align:justify;font-size:80%"><span style="color:#9A9A9A">Figure: Sample `STATIONS` file. Station latitude and longitude should be provided in geographical coordinates. The width of the station label should be no more than 32 characters (see `MAX_LENGTH_STATION_NAME` in the `constants.h` file), and the network label should be no more than 8 characters (see `MAX_LENGTH_NETWORK_NAME` in the `constants.h` file).<span data-label="fig:Sample-STATIONS-file."></span></span></div>

Each line represents one station in the following format:

    Station Network Latitude(degrees) Longitude(degrees) Elevation(m) burial(m)

The solver `xspecfem3D` filters the list of stations in file `DATA/STATIONS` to exclude stations that are not located within the region given in the `Par_file` (between `LATITUDE_MIN` and `LATITUDE_MAX` and between `LONGITUDE_MIN` and `LONGITUDE_MAX`). The filtered file is called `DATA/STATIONS_FILTERED`.

Solver output is provided in the `OUTPUT_FILES` directory in the `output_solver.txt` file. Output can be directed to the screen instead by uncommenting a line in `constants.h`:

    ! uncomment this to write messages to the screen
    ! integer, parameter :: IMAIN = ISTANDARD_OUTPUT

On PC clusters the seismogram files are generally written to the local disks (the path `LOCAL_PATH` in the `Par_file`) and need to be gathered at the end of the simulation.

While the solver is running, its progress may be tracked by monitoring the ‘`timestamp*`’ files in the `OUTPUT_FILES/` directory. These tiny files look something like this:

    Time step #          10000
    Time:     108.4890      seconds
    Elapsed time in seconds =    1153.28696703911
    Elapsed time in hh:mm:ss =     0 h 19 m 13 s
    Mean elapsed time per time step in seconds =     0.115328696703911
    Max norm displacement vector U in all slices (m) =     1.0789589E-02

The `timestamp*` files provide the `Mean elapsed time per time step in seconds`, which may be used to assess performance on various machines (assuming you are the only user on a node), as well as the `Max norm displacement vector U in all slices (m)`. If something is wrong with the model, the mesh, or the source, you will see the code become unstable through exponentially growing values of the displacement and fluid potential with time, and ultimately the run will be terminated by the program. You can control the rate at which the timestamp files are written based upon the parameter `NTSTEP_BETWEEN_OUTPUT_INFO` in the `Par_file`.

Having set the `Par_file` parameters, and having provided the `CMTSOLUTION` (or the `FORCESOLUTION`) and `STATIONS` files, you are now ready to launch the solver! This is most easily accomplished based upon the `go_solver` script (See Chapter [cha:Scheduler] for information about running through a scheduler, e.g., LSF). You may need to edit the last command at the end of the script that invokes the `mpirun` command. The `runall` script compiles and runs both `xgenerate_databases` and `xspecfem3D` in sequence. This is a safe approach that ensures using the correct combination of distributed database output and solver input.

It is important to realize that the CPU and memory requirements of the solver are closely tied to choices about attenuation (`ATTENUATION`) and the nature of the model (i.e., isotropic models are cheaper than anisotropic models). We encourage you to run a variety of simulations with various flags turned on or off to develop a sense for what is involved.

For the same model, one can rerun the solver for different events by simply changing the `CMTSOLUTION` or `FORCESOLUTION` file, or for different stations by changing the `STATIONS` file. There is no need to rerun the `xgenerate_databases` executable. Of course it is best to include as many stations as possible, since this does not add to the cost of the simulation.

We have also added the ability to run several calculations (several earthquakes) in an embarrassingly-parallel fashion from within the same run; this can be useful when using a very large supercomputer to compute many earthquakes in a catalog, in which case it can be better from a batch job submission point of view to start fewer and much larger jobs, each of them computing several earthquakes in parallel. To turn that option on, set parameter `NUMBER_OF_SIMULTANEOUS_RUNS` to a value greater than 1 in file setup/constants.h.in before configuring and compiling the code. When that option is on, of course the number of processor cores used to start the code in the batch system must be a multiple of `NUMBER_OF_SIMULTANEOUS_RUNS`, all the individual runs must use the same number of processor cores, which as usual is `NPROC` in the input file `DATA/Par_file`, and thus the total number of processor cores to request from the batch system should be `NUMBER_OF_SIMULTANEOUS_RUNS \times NPROC`. All the runs to perform must be placed in directories called `run0001`, `run0002`, `run0003` and so on (with exactly four digits) and you must create a link from the root directory of the code to the first copy of the executable programs by typing `ln -s run0001/bin bin`.

Note on the SPECFEM acoustic formulation
========================================

<span>Note from Quentin Brissaud, Dimitri Komatitsch and Raphaël Garcia, October 2015,with feedback from Jeroen Tromp and from Emmanuel Chaljub</span>

About the potential formulation used in SPECFEM for purely acoustic waves (i.e. in the absence of gravity terms)
----------------------------------------------------------------------------------------------------------------

In SPECFEM, when considering purely acoustic waves (neglecting gravity acceleration and viscosity) in fluid regions one uses a potential formulation to represent the “density times displacement” perturbation (Emmanuel Chaljub et al. 2007): \[\rho \mathbf{u} = \nabla \chi
\label{potential}\] where \(\mathbf{u}\) is the displacement perturbation, \(\rho\) the background density and \(\chi\) is the scalar potential.
This formulation has several great advantages: it reduces the number of unknowns from three to one, and it also automatically removes artefacts in finite-element methods (FEM) caused by the displacement formulation (Hamdi, Ousset, and Verchery 1978). This is crucial since it is the main reason for which a displacement formulation cannot be used in fluid regions in a FEM. It also permits acoustic-elastic coupling based on a non-iterative time scheme (E. Chaljub and Valette 2004). Displacement is then: u = grad(Chi) / rho, velocity is then: v = grad(Chi\_dot) / rho (Chi\_dot being the time derivative of Chi) and pressure is: p = - Chi\_dot\_dot (Chi\_dot\_dot being the time second derivative of Chi). First-order acoustic-acoustic discontinuities are also handled automatically because pressure is continuous at such an interface, therefore Chi\_dot\_dot is continuous, therefore Chi is also continuous, which is consistent with the spectral-element basis functions and with the assembling process. This is the reason why a simple displacement potential u = grad(Chi) would not work because it would be discontinuous at such an interface and would therefore not be consistent with the basis functions. And first-order acoustic-acoustic discontinuities are used routinely in several domains, e.g. in the oil industry when dealing with geological models as acoustic only (no S waves), or in ocean acoustics when considering the ocean bottom as fluid (again, no S waves).

However, this formulation indirectly assumes that the density is spatially constant, or locally slowly varying (e.g. inside a given spectral element), because acoustic displacements must be irrotational. Since we know that \(\nabla \times \mathbf{u}\) must be equal to zero we can see that when density has strong local variations, equation ([potential]) is not valid any more. Indeed, taking the rotational of \[\begin{aligned}
\nabla \times (\rho \mathbf{u}) &=& \nabla\times\nabla \chi \, ,\end{aligned}\] since the curl of a gradient is always zero i.e. for any scalar \(\chi\), \( \nabla\times\nabla \chi = \mathbf{0}\), we get \[\begin{aligned}
\nabla\rho\times\mathbf{u} + \rho\nabla\times\mathbf{u} &=& \mathbf{0}\\
\nabla\times\mathbf{u}&=&-(1/\rho)\nabla\rho\times\mathbf{u}\end{aligned}\] Then, one notices that in the case of strong density gradients the rotational of \(\mathbf{u}\) is no longer zero. Thus, the potential formulation is no more valid. It is valid only when \((1/\rho)\nabla\rho\times\mathbf{u}\) can be considered negligible, i.e. when both the gradient of density and the value of displacement are small, or if the displacement is parallel or quasi-parallel to the gradient of density, in which case their rotational is also close to zero.

Another approach exists for acoustic waves, based on a displacement potential instead of on a potential of \(\rho \mathbf{u}\): \[\mathbf{u} = \nabla \chi \, ,\] which correctly gives \(\nabla\times\mathbf{u} = \mathbf{0}\). But in this case the gradient of density is neglected in the Eulerian momentum equation in order to identify gradient terms. Indeed, from the Eulerian momentum equation for inviscid acoustic waves only \[\begin{aligned}
\rho\partial_t^2\mathbf{u} &=& -\nabla p\\
\nabla (\partial_t^2\chi)&=& -(1/\rho)\nabla p \, .\end{aligned}\] When \(\nabla\rho \gg \mathbf{0}\) strictly speaking one cannot identify \(\partial_t^2\chi\) with \(p\).

A solution to this could be to work with pressure as the scalar unknown (Godin (2011), equation 23), or even better with the time integral (the primitive) of pressure (see e.g. Everstine (1981)); this was the approach that was originally implemented in SPECFEM until 10 years ago or so, but E. Chaljub and Valette (2004) showed that switching to a displacement potential or to a potential of \(\rho \mathbf{u}\) enables one to couple the fluid and solid regions without iterating on the coupling condition in the time scheme, thus resulting in much easier and cheaper implementation; since at that time SPECFEM users were not studying media with strong local variations of density (in solid Earth geophysics such large local variations in fluid regions never happen), the SPECFEM developers permanently switched to such a displacement-based potential formulation. However, for media with strong local variations of density in a fluid region we should reconsider the issue and consider trying the pressure-based formulation again to see if there is a way of using it without having to numerically iterate on the fluid-solid matching condition.

Another possibility, suggested by Emmanuel Chaljub, would be to use two potentials instead of a single one (see Section 2.4 of Emmanuel Chaljub et al. (2007)).

Cases in which this can be problematic may include e.g. upper atmosphere studies: the density there is very small but displacements can become very large; in 1D atmosphere models \(\frac{\nabla \rho}{\rho}\) is approximately constant and equal to -1/H, where H is the scaling height, which leads to \(\frac{\nabla \rho}{\rho} \simeq\) 3.42\*1e-5, i.e. very small; however displacements there can be large and thus it is not clear if \((1/\rho)\nabla\rho\times\mathbf{u}\) can be considered negligible there.

Note that it is only when gravity is off that there is potentially a problem. More details on the case with gravity can be found in E. Chaljub and Valette (2004) (in particular in their Figure 2 and Section 2.1) and in D. Komatitsch, Tsuboi, and Tromp (2005). As summarized by Jeroen Tromp, note that in the presence of gravity and rotation we do not assume that density is constant in the fluid (see Section 3.3 in D. Komatitsch, Tsuboi, and Tromp (2005)). Instead, we assume that the fluid is stably stratified, i.e., that the Brunt-Väisälä frequency vanishes. Only in the step leading to eqns. (35) and (36) in D. Komatitsch, Tsuboi, and Tromp (2005) do we make the Cowling approximation (Cowling (1941)) and set the Brunt-Väisälä frequency equal to zero. If we make the Cowling approximation, assume the core is stably stratified, and ignore rotation, then we obtain eqn. (41). In that case the displacement is the gradient of a potential (not density times the gradient of a potential). More generally, the displacement is given by eqn. (28). The results with and without rotation (always assuming stable stratification), are implemented in SPECFEM3D\_GLOBE.

The question for regional simulations, e.g., in an ocean layer, is whether or not we should incorporate gravity in the analysis, and whether or not we can assume that, on the time scales of seismic waves, the ocean is stably stratified.

Note that one cannot have density gradients coming out of nowhere, i.e., in principle one cannot ignore gravity. In practice, density gradients are controlled by the Brunt-Väisälä frequency, be it in the oceans or the outer core. If we assume stable stratification, then we are naturally led to (35) and (36) in D. Komatitsch, Tsuboi, and Tromp (2005), or (41) in the absence of rotation. Jeroen Tromp thinks we either need to assume \(N^2=0\) or \(N^2>0\), since when \(N^2<0\) the fluid will overturn. SPECFEM3D/SPECFEM3D\_GLOBE currently implement the \(N^2=0\) case, so the question is whether we need to worry about the case \(N^2>0\). The latter corresponds to eqns. (33) and (34) in Komatitsch et al. (2007) (with phi=0 in the Cowling approximation).

Regarding always including the effect of gravity in order to avoid this issue, one (important) exception could be the oil industry case when they use P waves only, in which case they do not include gravity and their spatially-varying density is just rho taken from the elastic model... These days they mostly run fully elastic simulations instead? (although some groups still often uses the acoustic approximation for large inverse problems); that’s also true in ocean acoustics because the approximation often made is to consider the solid ocean bottom as fluid (no S waves, again just taking rho and cp from the elastic model).

So, as summarized by Jeroen, the question is whether we can safely assume \(N^2=0\) as we currently do, or whether we also need to consider the case \(N^2>0\).

References
----------

Aki, K., and P. G. Richards. 1980. *Quantitative Seismology, Theory and Methods*. San Francisco, USA: W. H. Freeman.

Chaljub, E., and B. Valette. 2004. “Spectral Element Modelling of Three-Dimensional Wave Propagation in a Self-Gravitating Earth with an Arbitrarily Stratified Outer Core.” *Geophys. J. Int.* 158: 131–41.

Chaljub, Emmanuel, Dimitri Komatitsch, Jean Pierre Vilotte, Yann Capdeville, Bernard Valette, and Gaetano Festa. 2007. “Spectral Element Analysis in Seismology.” In *Advances in Wave Propagation in Heterogeneous Media*, edited by Ru-Shan Wu and Valérie Maupin, 48:365–419. Advances in Geophysics. Elsevier - Academic Press, London, UK.

Cowling, T. G. 1941. “The Non-Radial Oscillations of Polytropic Stars.” *Mon. Not. Roy. Astron. Soc.* 101: 369–73.

Dahlen, F. A., and J. Tromp. 1998. *Theoretical Global Seismology*. Princeton, New-Jersey, USA: Princeton University Press.

Everstine, G. C. 1981. “A Symmetric Potential Formulation for Fluid-Structure Interaction.” *ASME J. Sound Vib.* 79 (1): 157–60.

Godin, O. A. 2011. “An Exact Wave Equation for Sound in Inhomogeneous, Moving, and Non-Stationary Fluids.” In *Proceedings of the OCEANS 2011 Conference*, 1–5.

Hamdi, M. A., Y. Ousset, and G. Verchery. 1978. “A Displacement Method for the Analysis of Vibrations of Coupled Fluid-Structure Systems.” *Int. J. Numer. Methods Eng.* 13: 139–50.

Komatitsch, D., and J. Tromp. 2002. “Spectral-Element Simulations of Global Seismic Wave Propagation-I. Validation.” *Geophys. J. Int.* 149 (2): 390–412. doi:[10.1046/j.1365-246X.2002.01653.x](http://dx.doi.org/10.1046/j.1365-246X.2002.01653.x).

Komatitsch, D., S. Tsuboi, and J. Tromp. 2005. “The Spectral-Element Method in Seismology.” In *Seismic Earth: Array Analysis of Broadband Seismograms*, edited by Alan Levander and Guust Nolet, 157:205–28. Geophysical Monograph. American Geophysical Union.

-----
> This documentation has been automatically generated by [pandoc](http://www.pandoc.org)
> based on the User manual (LaTeX version) in folder doc/USER_MANUAL/

