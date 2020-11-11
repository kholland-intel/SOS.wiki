# Getting Started Guide
## Build Sandia-OpenSHMEM (SOS) Libraries 

* This project utilizes the [GNU Autotools](https://www.gnu.org/software/automake/manual/html_node/Autotools-Introduction.html) build system to generate SOS’s Makefiles, and which will determine where the installation files are built.  
  * If you are downloading a [release](https://github.com/kholland-intel/SOS/releases), the configure file which generates the Makefiles will already be available. 
  * If you’re [[cloning SOS|Clone Sandia-OpenSHMEM Repository]] you’ll need to generate a configure file using Autotools: 
    * The GNU Autotools packages can be installed with the Linux package manager. For example, on Ubuntu this can be done by executing the following 
    command: `$ apt install automake autoconf libtool`
* To maintain a more organized build area, it may be useful to maintain a separate build and install directory. Here are the steps to do so for each of the three libraries you must build: 
```
$ cd <top-level-of-repo>
$ mkdir build install
$ cd build
$ ../configure --prefix=<path-to-install-dir> …<other-options>…
$ make
$ make install
```
* The configure options required for building can be found under the subheadings for how to SOS and each of its dependencies. 


