**1. Core of G4Linac_MT**

The development of full functionalities of G4Linac_MT code has been achieved by taken into account four software:
* Monte Carlo Geant4 version 10.5, used as Monte Carlo physics modeling tool.
* Package ROOT-C++, used for  simulation data analysis. 
* HDF5C++ scientific library, used for developing a new format of phase space data file based on HDF5 file format. 
* Valgrind debugging tool, used to detected run errors and to resolve segmentation fault.

G4Linac_MT components have been coded by using three programming languages:
* Java: Used to provide a user-friendly GUI interface make the work with G4Linac_MT code more easy.
* C++: Used for development this Geant4-based code.
* Linux scripts: Used to make a connection between Java-based application and C++ code.

**2. Description of supported Data formats**

**a. H5Phase-Space data format**

h5PhaseSpace is a new phase space file format based on HDF5 C++ scientific library, it stores meaningful data related to all particles reaching a defined Z-coordinate of a plane crossed by a linac beam. I have developed the first version of this new phase space file format since 2015 and it has been successfully worked only in a sequential mode. Today, a new version has been taken place which can be safety worked in a multi-threaded Geant4-based code and has a ability  to  safety auto-merge all phase space files produced by different working threads  into a single one file. Regarding its architecture, the h5PhaseSpace data are written in two file formats:
h5PhaseSpace_name.h5 an hdf5-based file which keeps all information about simulation input parameters and recorded particles including: the number of simulated histories (origin events), particle kinetic energy, particle statistical weight, particle PDGE code, particle position, and particle momentum direction. It also stores a set of Monte Carlo simulation information include the number of active events, event identification of a set of particles created at the same Geant4 event, the number of these particles, the number of original histories and the Z-coordinate of a defined h5PhaseSpace plane.

h5PhaseSpace_name.summary: an ASCII text file generated at the end of simulation and has an extension of ".summary". It stores meaningful statistical data about a given Monte Carlo simulation, including number of simulated histories, number of working threads, percent of active events, energy and weight of all recorded particles, percent of each particle type, Z-coordinate of h5PhaseSpace plane, CPU time spent by a Monte Carlo simulation and the date of creation of an h5PhaseSpace file. It should be noted here, that all of these data are self-explanatory. 

The content of  h5PhaseSpace_name.summary may look like this:

![example_content_h5phasespace_summary_file](https://user-images.githubusercontent.com/9360802/50452957-32b2b500-0935-11e9-80d0-e8703977e746.png)


**b. DosimetricData data format**

DosimetricData is a Linux binary file has an extension of ".dose" and keeps all information regarding phantom data and dosimetric data, including phantom dimensions and position, number of voxels along x, y and z axis, voxelized phantom dimensions along x, y and z axis, number of events recorded in each voxel, absorbed dose value in a voxel and associated relative standard deviation (RSD) value. At the end of a dose calculation, these useful information are retrieved from all working threads and are merged automatically in one DosimetricData file having a name of phase space file, after that, they are dumped to an ASCII text file which can be furthermore analyzed. The DosimetricData file can be used as an input parameter for G4Linac_DataAnalysis module in order to produce histograms of a set of dosimetric functions including, percentage depth dose (PDD), cross-beam profile, in-plane beam profile, two-dimensional dose heat map along  x, y or z axis. The content of  DosimetricData ASCII text file may look like this:

![screenshot from 2018-11-10 10_49_22](https://user-images.githubusercontent.com/9360802/50453014-b5d40b00-0935-11e9-9f25-79b5aa5794d7.png)


**3. Modules of G4Linac_MT**

**a. G4Linac_Head**

This module can be used to construct a Geant4 model of a linac treatment head and requires only two input files which are based on script language. Go more in depth, material and geometry of a linac head can be coded in an easy way, this by using geometry script language, provided by Geant4  simulation toolkit, and are saved into a text file having an extension of  “ .geom”. Whereas, all other input parameters including type of primary particle, its coordinates, its number, its kinetic energy, its direction, phase space name and position, particle cut productions, variance reduction techniques, enabling or not photo-neutron reaction, path to the file describing linac head , number of the working threads, enabling run multiple or single primary particle configuration, all of them, are defined in a single Geant4-based macro file having an extension of “ .run”. In order to reduce enormous CPU time involved by a Monte Carlo physics problem, G4Linac_Head module allows one to safely start a Monte Carlo simulation of linac head in a multi-threading event-level mode. Indeed, at at the end of each thread-run a h5PhaseSpace file is created, after that, at the end of a master-run  all h5PhaseSpace files are automatically merged in order to produce a single file, this is done, without user intervention. This code is the only one which uses a new phase space file format based on a HDF5 file format and so called h5PhaseSpace. Regarding variance reduction technique, the module uses the technique called BREMSPE in order to enhance the number of bremsstrahlung photons reaching a phases space plane, which was developed in our previous work, and uses also another technique based on Geant4 stacking mechanism and so called GAMMATHEC which kill all bremsstrahlung photons leaving X-Ray target with an angle greater than the defined threshold.


**b. G4Linac_DoseCal**

This module can simulate dose depositions either in a homogeneous or heterogeneous water phantom. It can be used also for studding the dose contribution of the neutron produced in linac head to the phantom. Go more into program details, phantom is voxelized, a parallel world was used to score doses deposited in each voxel. In order to perform Monte Carlo dose calculations, this module takes as an inputs only two files namely h5PhaseSpace file contains phase space data created by the G4Linac_Head module and a Geant4 macro file contains a set of simulation parameters, including number of simulated events, threads number, voxelized phantom dimensions and positions, number of voxels along x,y and z axis, particle recycling or splitting factor if is it activated, cut production values, path to the file describing phantom data, the kinetic energy particle tracking threshold if stacking mechanism is activated, gantry total rotation angle if gantry rotating is enabled, collimator rotation angle is collimator rotating is enabled, particle step max if defined. G4Linac_DoseCal module has the capability to run multiple simulations at the same time; thanks to  multi-threading capabilities of Geant4 code. With the aim to reduce RAM memory usage,  all working threads access a single  h5PhaseSpace file at the same time. At the end of a Monte Carlo simulation, this module merges all DosimetricData files  in a single binary file that can be next analyzed by the G4Linac_DataAnalysis module. This module has the capability to execute multi-configuration of dose calculation input files which can lead to save a lot of coding by a hand and achieve a more automated tasks. The below figure show the  adopted mechanism of reading phase space data by each thread.


![image](https://user-images.githubusercontent.com/9360802/50453047-f2a00200-0935-11e9-90c8-b1837d861cc9.png)

**c. G4Linac_DataAnalysis**

This module can be used for data analysis as plotting of  a set histograms and getting statistics about the number of a type of particle created in each component of linac head. The analyzed data can be either h5PhaseSpace data or either DosimetricData. Taking  h5PhaseSpace data, this tool can be used to plot histograms of eleven physics quantities: photon energy spectrum, electron energy spectrum, neutron energy spectrum, photon angular distribution, electron angular distribution, photon spatial bi-distribution, electron spatial bi-distribution, particle spatial bi-distribution,  photon spatial bi-distribution in function of its kinetic energy, electron spatial bi-distribution in function of its kinetic energy,  particle spatial bi-distribution in function of its kinetic energy. Thanks to this module, we can easily count the number of a particular particle originally created in each component of a linac head, user can have access to these information by consulting files ending with a suffix of  ".sim" located in “outputs /analysis” folder.

Regarding DosimetricData data, this tool can be used to plot histograms of nine physics quantities: percentage depth dose, percentage depth dose RSD, cross-beam profile, cross-beam  profile RSD, in-plane  profile, in-plane  profile RSD,  two-dimensional dose heat map along x,  two-dimensional dose heat map along  y  and two-dimensional dose heat map along z.

**4. G4Linac_GUI Java-based application**

In order to make the modeling of a linac using G4Linac_MT code more rapid and flexible, a user-friendly Java-based graphical user interface application has been developed under Netbeans IDE 8. This application executes in background all required simulation processes for validating a linac, this without user intervention; as the creation, the compilation and the run of each module of G4Linac_MT are not directly handled by the users, so they are transparent to them, this can save a lot of time required for executing these processes by a hand and can also reduce coding mistakes. In addition, the Java application contains a set of graphical components allow ones to automatically insert almost of the code required for modeling materials and geometries, this is done by simple clicking on buttons. Debugging process of each G4Linac_MT module is also handled by this Java application, thanks to a useful integrated profiling tool as Valgrind, which helps user to find and resolve bugs which may appear during the execution of G4Linac_MT modules. Visualizing 3D model of a linac head and phantom are also implicitly handled by this Java application. The description of a linac head or a phantom can be made easily, thanks to a tool called GeomModeling, which allows one to rapidly model linac head or phantom, without making mistakes when coding and the time required for coding by hand is reduced because almost of required code will be automatically generated, user need only to set values of attributes of each element in the script. The Java-based application encapsulates also an useful tool for dose comparisons in which dose calculations are based on gamma index method. Below figures show, respectively, the main window of G4Linac_Head, G4Linac_DoseCal, G4Linac_DataAnalysis, GeomModeling and Gamma Index calculator tools.
![image](https://user-images.githubusercontent.com/9360802/50453096-2418cd80-0936-11e9-83c3-638241d9c66c.png)
![image](https://user-images.githubusercontent.com/9360802/50453097-2418cd80-0936-11e9-8355-ad17537677ad.png)
![image](https://user-images.githubusercontent.com/9360802/50453105-309d2600-0936-11e9-81cf-7528aeffa40f.png)
![image](https://user-images.githubusercontent.com/9360802/50453109-3561da00-0936-11e9-88bd-b7e8bf7aee3b.png)
![image](https://user-images.githubusercontent.com/9360802/50453116-414d9c00-0936-11e9-9e8c-bed172a2f3d5.png)



