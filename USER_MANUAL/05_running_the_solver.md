**Table of Contents**

-   [Running the Solver `xspecfem3D`](#running-the-solver-xspecfem3d)

Running the Solver `xspecfem3D`
===============================

Now that you have successfully generated the databases, you are ready to compile the solver. In the main directory, type

<span>make xspecfem3D</span>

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

-   the ShakeMapoption `CREATE_SHAKEMAP`

-   the output information parameters `MOVIE_TYPE`, `NTSTEP_BETWEEN_OUTPUT_INFO` and `NTSTEP_BETWEEN_OUTPUT_`
    `SEISMOS`

-   the `PRINT_SOURCE_TIME_FUNCTION` flags

Any other change to the `Par_file` implies rerunning both the database generator `xgenerate_databases` and the solver `xspecfem3D`.

For any particular earthquake, the `CMTSOLUTION` file that represents the point source may be obtained directly from the Harvard Centroid-Moment Tensor (CMT) web page . It looks like the example shown in Fig. [fig:CMTSOLUTION-file].

<span>![`CMTSOLUTION` file based on the format from the Harvard CMT catalog. **M** is the moment tensor, \(M_{0}\)<span> </span>is the seismic moment, and \(M_{w}\) is the moment magnitude.<span data-label="fig:CMTSOLUTION-file"></span>](figures/Hollywood_CMT.pdf "fig:") <div class="figcaption" style="text-align:justify;font-size:80%"><span style="color:#9A9A9A">Figure: `CMTSOLUTION` file based on the format from the Harvard CMT catalog. **M** is the moment tensor, \(M_{0}\)<span> </span>is the seismic moment, and \(M_{w}\) is the moment magnitude.<span data-label="fig:CMTSOLUTION-file"></span></span></div> </span>

The `CMTSOLUTION` file should be edited in the following way:

-   Set the latitude or UTM \(x\) coordinate, longitude or UTM \(y\) coordinate, depth of the source (in km).

-   Set the `time shift` parameter equal to \(0.0\) (the solver will not run otherwise.) The time shift parameter would simply apply an overall time shift to the synthetics, something that can be done in the post-processing (see Section [sec:Process-data-and-syn]).

-   For point-source simulations (see finite sources, page ) we recommend setting the source half-duration parameter `half duration` equal to zero, which corresponds to simulating a step source-time function, i.e., a moment-rate function that is a delta function. If `half duration` is not set to zero, the code will use a Gaussian (i.e., a signal with a shape similar to a ‘smoothed triangle’, as explained in Komatitsch and Tromp (2002) and shown in Fig [fig:gauss.vs.triangle]) source-time function with half-width `half duration`. We prefer to run the solver with `half duration` set to zero and convolve the resulting synthetic seismograms in post-processing after the run, because this way it is easy to use a variety of source-time functions (see Section [sec:Process-data-and-syn]). Komatitsch and Tromp (2002) determined that the noise generated in the simulation by using a step source time function may be safely filtered out afterward based upon a convolution with the desired source time function and/or low-pass filtering. Use the serial code `convolve_source_timefunction.f90` and the script `convolve_source_timefunction.csh` for this purpose, or alternatively use signal-processing software packages such as SAC . Type

    <span>make xconvolve\_source\_timefunction</span>

    to compile the code and then set the parameter `hdur` in `convolve_source_timefunction.csh` to the desired half-duration.

-   The zero time of the simulation corresponds to the center of the triangle/Gaussian, or the centroid time of the earthquake. The start time of the simulation is \(t=-1.5*\texttt{half duration}\) (the 1.5 is to make sure the moment rate function is very close to zero when starting the simulation). To convert to absolute time \(t_{\mathrm{abs}}\), set

    \(t_{\mathrm{abs}}=t_{\mathrm{pde}}+\texttt{time shift}+t_{\mathrm{synthetic}}\)

    where \(t_{\mathrm{pde}}\) is the time given in the first line of the `CMTSOLUTION`, `time shift` is the corresponding value from the original `CMTSOLUTION` file and \(t_{\mathrm{synthetic}}\) is the time in the first column of the output seismogram.

![Comparison of the shape of a triangle and the Gaussian function actually used.<span data-label="fig:gauss.vs.triangle"></span>](figures/gauss_vs_triangle_mod.pdf)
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

<span>![Example of timing for three sources. The center of the first source triangle is defined to be time zero. Note that this is NOT in general the hypocentral time, or the start time of the source (marked as tstart). The parameter `time shift` in the `CMTSOLUTION` file would be t1(=0), t2, t3 in this case, and the parameter `half duration` would be hdur1, hdur2, hdur3 for the sources 1, 2, 3 respectively.](figures/source_timing.pdf "fig:") <div class="figcaption" style="text-align:justify;font-size:80%"><span style="color:#9A9A9A">Figure: Example of timing for three sources. The center of the first source triangle is defined to be time zero. Note that this is NOT in general the hypocentral time, or the start time of the source (marked as tstart). The parameter `time shift` in the `CMTSOLUTION` file would be t1(=0), t2, t3 in this case, and the parameter `half duration` would be hdur1, hdur2, hdur3 for the sources 1, 2, 3 respectively.</span></div> </span>

<span>[fig:source<sub>t</sub>iming] </span>

The solver can calculate seismograms at any number of stations for basically the same numerical cost, so the user is encouraged to include as many stations as conceivably useful in the `STATIONS` file, which looks like this:

<span>![Sample `STATIONS` file. Station latitude and longitude should be provided in geographical coordinates. The width of the station label should be no more than 32 characters (see `MAX_LENGTH_STATION_NAME` in the `constants.h` file), and the network label should be no more than 8 characters (see `MAX_LENGTH_NETWORK_NAME` in the `constants.h` file).](figures/STATIONS_basin_explained.pdf "fig:") <div class="figcaption" style="text-align:justify;font-size:80%"><span style="color:#9A9A9A">Figure: Sample `STATIONS` file. Station latitude and longitude should be provided in geographical coordinates. The width of the station label should be no more than 32 characters (see `MAX_LENGTH_STATION_NAME` in the `constants.h` file), and the network label should be no more than 8 characters (see `MAX_LENGTH_NETWORK_NAME` in the `constants.h` file).</span></div> </span>

[fig:Sample-STATIONS-file.]

Each line represents one station in the following format:

<span>Station Network Latitude (degrees) Longitude (degrees) Elevation (m) burial (m) </span>

The solver `xspecfem3D` filters the list of stations in file `DATA/STATIONS` to exclude stations that are not located within the region given in the `Par_file` (between `LATITUDE_MIN` and `LATITUDE_MAX` and between `LONGITUDE_MIN` and `LONGITUDE_MAX`). The filtered file is called `DATA/STATIONS_FILTERED`.

Solver output is provided in the `OUTPUT_FILES` directory in the `output_solver.txt` file. Output can be directed to the screen instead by uncommenting a line in `constants.h`:

! uncomment this to write messages to the screen

! integer, parameter :: IMAIN = ISTANDARD\_OUTPUT

On PC clusters the seismogram files are generally written to the local disks (the path `LOCAL_PATH` in the `Par_file`) and need to be gathered at the end of the simulation.

While the solver is running, its progress may be tracked by monitoring the \``timestamp*`<span>’ files in the </span>
<span> </span>`OUTPUT_FILES`<span> directory. These tiny files look something like this:</span>

Time step \# 10000

Time: 108.4890 seconds

Elapsed time in seconds = 1153.28696703911

Elapsed time in hh:mm:ss = 0 h 19 m 13 s

Mean elapsed time per time step in seconds = 0.115328696703911

Max norm displacement vector U in all slices (m) = 1.0789589E-02

The `timestamp*`<span> files provide the </span>`Mean elapsed time per time step in seconds`<span>, which may be used to assess performance on various machines (assuming you are the only user on a node), as well as the </span>`Max norm displacement vector U in all slices (m)`<span>. If something is wrong with the model, the mesh, or the source, you will see the code become unstable through exponentially growing values of the displacement and fluid potential with time, and ultimately the run will be terminated by the program. You can control the rate at which the timestamp files are written based upon the parameter </span>`NTSTEP_BETWEEN_OUTPUT_INFO`<span> in the </span>`Par_file`<span>.</span>

Having set the `Par_file` parameters, and having provided the `CMTSOLUTION` (or the `FORCESOLUTION`) and `STATIONS` files, you are now ready to launch the solver! This is most easily accomplished based upon the `go_solver` script (See Chapter [cha:Scheduler] for information about running through a scheduler, e.g., LSF). You may need to edit the last command at the end of the script that invokes the `mpirun` command. The `runall` script compiles and runs both `xgenerate_databases` and `xspecfem3D` in sequence. This is a safe approach that ensures using the correct combination of distributed database output and solver input.

It is important to realize that the CPU and memory requirements of the solver are closely tied to choices about attenuation (`ATTENUATION`) and the nature of the model (i.e., isotropic models are cheaper than anisotropic models). We encourage you to run a variety of simulations with various flags turned on or off to develop a sense for what is involved.

For the same model, one can rerun the solver for different events by simply changing the `CMTSOLUTION` or `FORCESOLUTION` file, or for different stations by changing the `STATIONS` file. There is no need to rerun the `xgenerate_databases` executable. Of course it is best to include as many stations as possible, since this does not add to the cost of the simulation.

We have also added the ability to run several calculations (several earthquakes) in an embarrassingly-parallel fashion from within the same run; this can be useful when using a very large supercomputer to compute many earthquakes in a catalog, in which case it can be better from a batch job submission point of view to start fewer and much larger jobs, each of them computing several earthquakes in parallel. To turn that option on, set parameter `NUMBER_OF_SIMULTANEOUS_RUNS` to a value greater than 1 in file setup/constants.h.in before configuring and compiling the code. When that option is on, of course the number of processor cores used to start the code in the batch system must be a multiple of `NUMBER_OF_SIMULTANEOUS_RUNS`, all the individual runs must use the same number of processor cores, which as usual is `NPROC` in the input file `DATA/Par_file`, and thus the total number of processor cores to request from the batch system should be `NUMBER_OF_SIMULTANEOUS_RUNS \times NPROC`. All the runs to perform must be placed in directories called `run0001`, `run0002`, `run0003` and so on (with exactly four digits) and you must create a link from the root directory of the code to the first copy of the executable programs by typing `ln -s run0001/bin bin`.

References
----------

Aki, K., and P. G. Richards. 1980. *Quantitative Seismology, Theory and Methods*. San Francisco, USA: W. H. Freeman.

Dahlen, F. A., and J. Tromp. 1998. *Theoretical Global Seismology*. Princeton, New-Jersey, USA: Princeton University Press.

Komatitsch, D., and J. Tromp. 2002. “Spectral-Element Simulations of Global Seismic Wave Propagation-I. Validation.” *Geophys. J. Int.* 149 (2): 390–412. doi:[10.1046/j.1365-246X.2002.01653.x](http://dx.doi.org/10.1046/j.1365-246X.2002.01653.x).

-----
> This documentation has been automatically generated by [pandoc](http://www.pandoc.org)
> based on the User manual (LaTeX version) in folder doc/USER_MANUAL/

