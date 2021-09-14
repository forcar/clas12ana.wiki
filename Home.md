# **ECAna**  

### Purpose: Analysis and timeline monitoring of PCAL/EC calibration. 
#### Usage: `ecana <analysis tab>` 
#### Build Requirements: Maven and Java JDK 1.8 or greater installed. 

### Quick start
First, cd to your home root directory and create a directory `CLAS12ANA` to store local histograms and a directory `clas12` to store the git repo.  Then clone the repo: 
```tcsh
cd $HOME
mkdir CLAS12ANA
mkdir clas12
cd clas12
git clone git@github.com:forcar/clas12ana.git
cp -pR ~/clas12/clas12ana/files ~/CLAS12ANA
````
If you want to test the application immediately without rebuilding, edit your .login or .cshrc and add the following alias:
````tcsh
alias ecana <path to root dir>/clas12/clas12ana/bin/ecana
````
To rebuild the application follow these steps:
````tcsh
cd clas12ana
./updatemvn
./build.sh
````
If the build is successful a new jar will be located in `lib/clas12ana-3.0-jar-with-dependencies.jar`
### Running ECAna

Currently ECAna is launched with a single argument specifying the analysis tab to be loaded, for example:
`````tcsh
ecana ECpi0
`````
Below are the currently available analysis tabs
*  #### [ECsf](https://github.com/forcar/clas12ana/blob/master/src/main/java/org/clas/analysis/ECsf.java): Electron sampling fraction
*  #### [ECmip](https://github.com/forcar/clas12ana/blob/master/src/main/java/org/clas/analysis/ECmip.java): Minimum ionizing tracks (pions or cosmic muons)
*  #### [ECpi0](https://github.com/forcar/clas12ana/blob/master/src/main/java/org/clas/analysis/ECpi0.java): Two-photon decays of pizero mesons
*  #### [ECt](https://github.com/forcar/clas12ana/blob/master/src/main/java/org/clas/analysis/ECt.java): Timing calibration
*  #### [ECperf](https://github.com/forcar/clas12ana/blob/master/src/main/java/org/clas/analysis/ECperf.java): Overall ECAL performance studies

Data structures are created from HIPO banks in the Event class.  These structures use the Particle class as a container to associate REC::Calorimeter and ECAL::clusters elements with REC::Particle elements.

*  #### [Event](https://github.com/forcar/clas12ana/blob/master/src/main/java/org/clas/tools/Event.java): Associates PID with ECAL elements.
 