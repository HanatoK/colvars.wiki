This is a brief introduction about how to build NAMD with the latest Colvars development version.

## Download Colvars

You can download Colvars from the official repository (https://github.com/Colvars/colvars/) or my fork (https://github.com/HanatoK/colvars/). My repository includes a few enhancements, such as the `reweightamd` bias module that can on-the-fly collect the bias potentials if you are using the accelerated molecular dynamics (aMD) from NAMD. You can follow these steps to download colvars and switch to a specific branch:

1. Clone the code: `git clone https://github.com/HanatoK/colvars.git`.
2. (Optional) Switch to aMD branch: `git checkout amdreweighting` if you want to try the on-the-fly reweighting of aMD.

## Update Colvars in NAMD

You can find the tarball of latest NAMD source code at https://www.ks.uiuc.edu/Development/Download/download.cgi?PackageName=NAMD . An alternative way to download the source is cloning the code from its git repository by running `git clone https://charm.cs.illinois.edu/gerrit/namd`.

After extracting the tarball or cloning the NAMD source code, you need to manually update the Colvars bundled with it by entering the NAMD source code directory and running `<colvars_source_code_dir>/update-colvars-code.sh ./`. `<colvars_source_code_dir>` is where the Colvars source code locates.

## Configure and compile NAMD

A better guide of compiling NAMD is documented at the `Compiling NAMD` section of `notes.txt` in the tarball of NAMD. Here is just a short and modified protocol of compilation:

1. Extract the tarball of CHAMM++ by running `tar xvf charm-6.10.1.tar` under the NAMD source directory. You may need to download CHARMM++ (https://charm.cs.illinois.edu/software) separately if you clone NAMD by git.
2. Enter the CHARMM++ source directory and run: `./build charm++ multicore-linux-x86_64 --with-production -j4`. This will compile the CHARMM++ that is suitable for single-node running. You may refer to `notes.txt` mentioned above if you need a multi-replicas version of it.
3. Download TCL and FFTW libraries as documented in `notes.txt`. You can search "Download and install TCL and FFTW libraries" and jump to the related section.
4. Go back to the root directory of NAMD and configure NAMD with `/config Linux-x86_64-g++ --charm-arch multicore-linux-x86_64 --with-cuda --cuda-prefix /usr/local/cuda/`. This will generate a directory named `Linux-x86_64-g++`. You may modify the parameter for `--cuda-prefix` if your cuda installation is not under `/usr/local/cuda`.
5. Run `make depends`. This is a critical step since you have updated Colvars, which generally requires to regenerate the dependencies of headers.
6. Build NAMD by `make -jN`, where `N` is the number of your CPU threads.

## Compilation requirements for latest NAMD and Colvars

Recently NAMD, CHARM++ (>= 6.10) and Colvars have turned to C++11 for efficient developing, so all the compilations above would require C++11 compatible compilers. As far as I know, GCC versions later than 4.8 are C++11 compliant. You can check the version by running `g++ -v` and compare it with the table of compiler supports of C++11 on cppreference (https://en.cppreference.com/w/cpp/11).
