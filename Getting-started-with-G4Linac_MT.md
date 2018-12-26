1. **Getting G4Linac_MT**

G4Linac_MT it hosted on GitHub and it can be obtained freely from the following link:

> https://github.com/EL-Bakkali-Jaafar/G4Linac_MT/releases/download/v1.6.0/G4Linac_MT_v1_r6.tar.gz

by clicking on “clone or download” button, anyone can get a copy of G4Linac_MT code. The compressed file should be unzipped, then user may see some folders as are showed in the below figure.

![image](https://user-images.githubusercontent.com/9360802/50453230-0e57d800-0937-11e9-9935-f19f27fc077d.png)


G4Linac_MT has been tested in Ubuntu 16, but it should work with other Linux Distribution as well. G4Linac_MT  has been tested on a Lenovo Workstation having the following characteristics: Intel ® Xenon(R) CPU W3690 @ 3.47  GHZ x 12, OS TYPE : 64 bit Ubuntu 16.04 LTS.


**2. Prerequisite softwares and libraries**

G4Linac_MT was built on the top of the Geant4.10.05 code, so users must have it installed in their operating systems. Geant4.10.05 can be downloaded from the following link:

> http://geant4-data.web.cern.ch/geant4-data/releases/geant4.10.05.tar.gz

Users must also download all require data and must follow Geant4 installation guide and compile Geant4 by using cmake tool (version 3.13) , this is assured, by putting this command into Linux terminal:
>cmake  -DGEANT4_BUILD_MULTITHREADED=ON -DGEANT4_USE_SYSTEM_EXPAT=OFF -DGEANT4_USE_QT=ON -DGEANT4_USE_OPENGL_X11=ON -DCMAKE_INSTALL_PREFIX=/home/user/Geant4/geant4.10.05-install /home/user/Geant4/geant4.10.05
> 
It should be noted here, that, for a custom installation of data files, the mandatory ones are as follows:
* G4NEUTRONXS1.4
>  data files for evaluated neutron cross-sections on natural composition of elements.
* G4EMLOW7.3
> data files for low energy electromagnetic processes.
* G4PhotonEvaporation5.2
 > data files for photon evaporation. 
* G4SAIDDATA1.1
> data files from evaluated cross-sections in SAID data-base.
* G4ABLA3.1
> data files for nuclear shell effects in INCL/ABLA hadronic mode.
* G4NEUTRONHPDATA
> Neutron data files with thermal cross-sections.
* G4ENSDFSTATE2.2
> data files for nuclides properties.
> 

G4Linac_MT also requires ROOT data analysis framework (version 6.14.06) to plot histograms, which can be downloaded from:
> https://root.cern.ch/download/root_v6.14.06.source.tar.gz

This tool must be configured, compiled and finally installed by following ROOT installation guide.

G4Linac_MT uses  HDF5 C++ API for writing and reading h5PhaseSpace files that are based on HDF5 file format. The hdf5 can be downloaded from this link:

> https://support.hdfgroup.org/ftp/HDF5/current/src/hdf5-1.10.4.tar

Then, user must configure this tool as follows:

> ./configure --enable-cxx--enable-unsupported --enable-threadsafe --prefix=/opt/hdf5 

After that this tool must be compiled (by typing make) and finally installed (by typing sudo make install).

G4Linac_MT uses Valgrind debugging tool in order to find and resolve bugs which may appear during the execution of G4Linac_MT modules.  Valgrind can be downloaded by typing on Linux terminal the following command:

> sudo apt-get install valgrind 

**3. Linking G4Linac_MT  to the previous installation of Geant4**

G4Linac_MT don't require any installation, instead that it need to be configured, this by double clicking on "g4linac_gui.jar" Java-based application and by choosing from principal menu the element «Settings → Setup G4Linac_GUI».  A small Java form will be appeared as we can see in the below figure. User must set the path to the Geant4 installation, the path to G4Linac_MT main folder, the path to hdf5 scientific library and optionally the path to the Valgrind profiling tool.

![screenshot from 2018-12-26 19-44-20](https://user-images.githubusercontent.com/9360802/50454277-5fb79580-093e-11e9-8a09-3250514f3692.png)


It should be noted here, that G4Linac_GUI is a Java-based application and require Java 8 Runtime to be appropriately worked. 


