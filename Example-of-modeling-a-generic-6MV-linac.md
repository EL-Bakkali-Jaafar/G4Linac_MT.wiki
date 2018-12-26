**1. Dose simulation in a water phantom irradiated by a generic 6MV linac Mono field**

In this example we are going to show the capabilities of the G4Linac_MT code to create a rapid model of a generic 6 MV linac operating at photon mode, this by calculating dosimetric functions of a cubic water phantom of 40 x 40 x 40 cm³  irradiated by a generic 6 MV linac photon beam. The modeled linac is assembled by the following components: tungsten X-Ray target, primary collimator, flattening filter and four jaws.

![image](https://user-images.githubusercontent.com/9360802/50454578-61825880-0940-11e9-8579-489be01987cc.png)

The specifications of this generic linac is described in a script file called «generic_6MV_linac.geom» located in «G4Linac_MT_v1_r6/inputs/linac» directory. Whereas the description of a cubic water phantom is in a file located in «    G4Linac_MT_v1_r6/inputs/linac/phantom.geom ».                                                                                         

Whole simulation of this generic 6MV linac is performed in three steps :
1. Modeling linac head and obtaining phase space file at 100 cm from X-Ray target, this thereby using G4Linac_Head GUI module.
2. Using phase space file previously created as input parameter for dose calculation handled by G4Linac_Dosecal GUI module, simulation output is a binary file contains dosimetric data. 
3. Using produced dosimetric data file or phase space file as an input for plotting histograms of a set of dosimetric functions as percentage depth dose, cross-beam profile and dose heat map along a defined axis or a set of particle physics quantities as energy spectrum and two dimensional distribution. 

Here we give a set of parameters used to construct a phase space file with the help of  G4Linac_Head GUI module.

> Number Of Events Per Thread: 746548<br /> Number Of Threads: 11<br />H5PhaseSpace ZStop: 100 cm<br />H5PhaseSpace Name: LinacX6<br /> Path to the GeomFromText File: ~/G4Linac_MT_v1_r6/inputs/head/Linac_X6.geom <br />Enable BRESMPE vrt: true<br />Splitting number for BRESMPE: 80<br />Enable GAMMATHEC vrt: false<br />Primary particle type: e-<br />Primary particle direction: 0 0 1<br />Primary particle position: 0 0 -50  cm <br />Primary particle position (m,s): 0 cm, 0.05 cm <br />Particle kinetic energy (m,s): 6 MeV, 0 MeV



After simulation, the code create a phase space file storing about 2 millions of particles. The content of  an associated summary ASCII file , may look as this :

>  #=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#<br />
G4LINAC_MT version 1.6: an open-source Geant4-based application for Medical Linear Accelerator<br />
 Developed by Dr.Jaafar EL Bakkali, Assistant Prof. of Nuclear Physics, ERSSM, Rabat, Morocco,  03/11/ 2018<br />
 Webpage :https://github.com/EL-Bakkali-Jaafar/G4Linac_MT<br />
#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=#=<br />
    @DATE_OF_FILE_CREATION: Fri Nov  9 10:09:42 2018<br />
    @ELAPSED_TIME: 2370.68 seconds.<br />
    @PHASE_SPACE_NAME: LinacX6.h5<br />
    @NUMBER OF THREADS: 11<br />
    @Z_STOP: 1000 mm.<br />
    @REDUCTION VARIANCE TECHNIQUE: BREMSPE<br />
    @SPLIT NUMBER: 80<br />
    @TOTAL_NUMBER_OF_SIMULATED_HISTORIES: 8212028<br />
    @TOTAL_NUMBER_OF_ACTIVE_EVENTS: 882483<br />
    @ACTIVE_EVENTS_PERCENT: 10.7462 %<br />
    @TOTAL_NUMBER_OF_PARTICLES : 2005706<br />
    @TOTAL_NUMBER_OF_PARTICLES_PER_SECONDE : 846<br />
    @TOTAL_NUMBER_OF_PHOTONS: 1999530<br />
    @TOTAL_NUMBER_OF_ELECTRONS: 5988<br />
    @TOTAL_NUMBER_OF_POSITRONS: 188<br />
    @PHOTONS_PERCENT: 99.6921 %<br />
    @ELECTRONS_PERCENT: 0.298548 %<br />
    @POSITRONS_PERCENT: 0.00937326 %<br />
    @PHOTONS_MAX_ENERGY: 5.99628 MeV<br />
    @PHOTONS_MIN_ENERGY: 0.00602997 MeV<br />
    @PHOTONS_MEAN_ENERGY: 1.40607 MeV<br />
    @ELECTRONS_MAX_ENERGY: 5.32821 MeV<br />
    @ELECTRONS_MIN_ENERGY: 0.00107924 MeV<br />
    @ELECTRONS_MEAN_ENERGY: 1.18852 MeV<br />
    @POSITRONS_MAX_ENERGY: 4.07363 MeV<br />
    @POSITRONS_MIN_ENERGY: 0.161689 MeV<br />
    @POSITRONS_MEAN_ENERGY: 1.58307 MeV<br />
    @PHOTONS_MAX_WEIGHT: 1 <br />
    @PHOTONS_MIN_WEIGHT: 0.0125<br />
    @PHOTONS_MEAN_WEIGHT: 0.0123432<br />
    @ELECTRONS_MAX_WEIGHT: 0.0125 <br />
    @ELECTRONS_MIN_WEIGHT: 0.0125<br />
    @ELECTRONS_MEAN_WEIGHT: 0.0125<br />
    @POSITRONS_MAX_WEIGHT: 0.0125 <br />
    @POSITRONS_MIN_WEIGHT: 0.0125<br />
    @POSITRONS_MEAN_WEIGHT: 0.0125<br />


With the help of G4Linac_DataAnalysis GUI , we produce :<br />
**a 6MV Bremsstrahlung photon energy spectrum**<br />


![image](https://user-images.githubusercontent.com/9360802/50455178-46194c80-0944-11e9-99b8-c9152c7cea55.png) <br />


**a 6MV Bremsstrahlung photon spatial bi-distribution**<br />
![image](https://user-images.githubusercontent.com/9360802/50455233-998b9a80-0944-11e9-8326-db587448ff82.png)<br />

**a 6MV bremsstrahlung Photon angular distribution**<br />

![image](https://user-images.githubusercontent.com/9360802/50455256-bb851d00-0944-11e9-9cd0-fb81297801b3.png)<br />

Always with the help of G4Linac_DataAnalysis GUI, user also can get statistics about particle type created in each linac component. This, by clicking on the following button<br /> ![image](https://user-images.githubusercontent.com/9360802/50455376-80371e00-0945-11e9-9f74-b83b6fe54851.png)

> G4LINAC_DATA_ANALYSIS-> NUMBER OF ELECTRONS  CREATED IN EACH LINAC COMPONENT<br />
  1041 WERE CREATED IN: FLATTENING_FILTER<br />
  167 WERE CREATED IN: JAWS_X1<br />
  176 WERE CREATED IN: JAWS_X2<br />
  249 WERE CREATED IN: JAWS_Y1<br />
  212 WERE CREATED IN: JAWS_Y2<br />
  35 WERE CREATED IN: MONITOR<br />
  18 WERE CREATED IN: PRIMARY_COLLIMATOR_0<br />
  1 WERE CREATED IN: PRIMARY_COLLIMATOR_1<br />
  15 WERE CREATED IN: TARGET<br />
  4074 WERE CREATED IN: WORLD<br />
G4LINAC_DATA_ANALYSIS-> NUMBER OF PHOTONS  CREATED IN EACH LINAC COMPONENT<br />
  1172 WERE CREATED IN: FLATTENING_FILTER<br />
  885 WERE CREATED IN: JAWS_X1<br />
  899 WERE CREATED IN: JAWS_X2<br />
  1119 WERE CREATED IN: JAWS_Y1<br />
  1161 WERE CREATED IN: JAWS_Y2<br />
  3124 WERE CREATED IN: PRIMARY_COLLIMATOR_0<br />
  1 WERE CREATED IN: PRIMARY_COLLIMATOR_1<br />
  1991118 WERE CREATED IN: TARGET<br />
  51 WERE CREATED IN: WORLD<br />
G4LINAC_DATA_ANALYSIS-> NUMBER OF POSITRONS  CREATED IN EACH LINAC COMPONENT<br />
  38 WERE CREATED IN: FLATTENING_FILTER<br />
  20 WERE CREATED IN: JAWS_X1<br />
  28 WERE CREATED IN: JAWS_X2<br />
  33 WERE CREATED IN: JAWS_Y1<br />
  32 WERE CREATED IN: JAWS_Y2<br />
  2 WERE CREATED IN: MONITOR<br />
  2 WERE CREATED IN: PRIMARY_COLLIMATOR_0<br />
  1 WERE CREATED IN: TARGET<br />
  32 WERE CREATED IN: WORLD<br />

To get dosimetric functions as percentage depth dose and cross-beam profile, user should use G4Linac_DoseCal GUI, the parameters show be like these:<br />

> H5PhaseSpace Name~/G4Linac_MT_v1_r6/linac/Phsp/11.4-0.5-0.5/linacX6.h5<br />
ZSTOP  0 cm<br />
Voxelized Phantom Size Along X 20 cm<br />
Voxelized Phantom Size Along Y 20 cm<br />
Voxelized Phantom Size Along Z 20 cm<br />
number Of Voxels Along X 40<br />
number Of Voxels Along Y 40<br />
number Of Voxels Along Z 40<br />
Generator Flag 2<br />
Particle recycling/splitting Number 20<br />
NumberOf Events Per Thread 100000<br />
Number Of Threads 11<br />
Gamma, e- and e+ cut  1 mm<br />
Read Out Geometry center Pos 0 0 12.5 cm<br />
Path to the phantom geom file ~/G4Linac_MT_v1_r6/inputs/phantom/phantom.geom<br />
After Ending  the dose calculation with the G4Linac_DoseCal GUI module, G4Linac_MT code will produce a DosimetricData file which can be processed by  G4Linac_DataAnalysis tool.<br />
Examples of produced dosimetric functions curves and heat maps are shown below:<br />

**Percentage Depth Dose (PDD)**<br />

![image](https://user-images.githubusercontent.com/9360802/50455688-abbb0800-0947-11e9-87a1-d11315c752c7.png):<br />

**Profile along X axis <br />**
![image](https://user-images.githubusercontent.com/9360802/50455732-eb81ef80-0947-11e9-8ef2-b9d784ae808e.png)<br />


**2D Dose heat map along z axis <br />**

![image](https://user-images.githubusercontent.com/9360802/50455779-2b48d700-0948-11e9-9c9c-a854758090e0.png)<br />


**2D Dose heat map along y axis <br />**

![image](https://user-images.githubusercontent.com/9360802/50455866-ac07d300-0948-11e9-869d-285b0f2e4dd7.png)<br />


**2D Dose heat map along x axis <br />**


![image](https://user-images.githubusercontent.com/9360802/50455811-56332b00-0948-11e9-9642-de4d1c251cd9.png)






