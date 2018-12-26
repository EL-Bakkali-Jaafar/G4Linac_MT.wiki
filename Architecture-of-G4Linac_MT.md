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

![example of a content of h5PhaseSpace summary file](/home/jaafar/g4work/G4Linac_MT_v1_r6/doc/figures/ee.png)
