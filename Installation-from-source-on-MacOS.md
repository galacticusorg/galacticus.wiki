**Note that these installation instructions are still in beta-testing. They have been tested on MacOS Catalina. Please report success or failure to [Andrew Benson](mailto:abenson@carnegiescience.edu).**

## Install Xcode Command Line Tools

If you don't already have the Xcode command line tools installed, install them now:

```
xcode-select --install
```

## Install GCC

A very recent GCC is required to build Galacticus. The following will install version 11.2.0 with an `-11.2` suffix on the executables to avoid possible conflict with other installations of GCC on your system. Note that compilation will take a long time.
```
curl -L https://ftpmirror.gnu.org/gcc/gcc-11.2.0/gcc-11.2.0.tar.xz | tar xf -url -L
cd gcc-11.2.0
./contrib/download_prerequisites
cd ..
mdkir gcc-build
cd gcc-build
../gcc-11.2.0/configure --prefix=/usr/local/gcc-11.2.0 \
          --enable-checking=release \
          --enable-languages=c,c++,fortran \
          --disable-multilib \
          --with-sysroot=/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk \
          --program-suffix=-11.2
make -j2
sudo make -j2 install
export PATH=/usr/local/gcc-11.2.0/bin:$PATH
```

## Install GSL

```
curl ftp://ftp.gnu.org/gnu/gsl/gsl-2.6.tar.gz --output gsl-2.6.tar.gz
tar xvfz gsl-2.6.tar.gz
cd gsl-2.6
CC=gcc-11.2 ./configure --prefix=/usr/local
make -j2
sudo make install 
```

## Install HDF5

```
curl https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.8/hdf5-1.8.20/src/hdf5-1.8.20.tar.gz --output hdf5-1.8.20.tar.gz
tar -vxzf hdf5-1.8.20.tar.gz 
cd hdf5-1.8.20 
CC=gcc-11.2 CXX=g++-11.2 FC=gfortran-11.2 ./configure --prefix=/usr/local --enable-fortran --enable-production 
make -j2
sudo make install
```

## Install FoX

```
curl -L https://github.com/andreww/fox/archive/refs/tags/4.1.0.tar.gz --output FoX-4.1.0.tar.gz
tar xvfz FoX-4.1.0.tar.gz
cd fox-4.1.0
FC=gfortran-11.2 ./configure --prefix=/usr/local
make -j3
sudo make install
```

## Install FFTW3

```
curl -L ftp://ftp.fftw.org/pub/fftw/fftw-3.3.4.tar.gz --output fftw-3.3.4.tar.gz
tar xvfz fftw-3.3.4.tar.gz
cd fftw-3.3.4
F77=gfortran-11.2 CC=gcc-11.2 ./configure --prefix=/usr/local
make -j4
sudo make install
```

## Install ANN

```
curl -L http://www.cs.umd.edu/~mount/ANN/Files/1.1.2/ann_1.1.2.tar.gz --output ann_1.1.2.tar.gz
tar xvfz ann_1.1.2.tar.gz
cd ann_1.1.2
sed -E -i~ s/"C\+\+ = g\+\+"/"C\+\+ = g\+\+\-11\.2"/ Make-config
make macosx-g++
sudo cp bin/* /usr/local/bin/.
sudo cp lib/* /usr/local/lib/.
sudo cp -R include/* /usr/local/include/.
```

## Install MacPorts

If you don't already have [MacPorts](https://www.macports.org/install.php) installed, download and install it.+
	
## Install guile

```
sudo port install guile18
```	
	
## Install libmatheval

```
curl -L https://github.com/galacticusorg/libmatheval/releases/download/latest/libmatheval-1.1.12.tar.gz --output libmatheval-1.1.12.tar.gz
tar xvfz libmatheval-1.1.12.tar.gz
cd libmatheval-1.1.12
CC=gcc-11.2 ./configure --prefix=/usr/local
make -j4
sudo make install
```

## Install CPAN

During this, and all subsequent Perl module installs, accept all defaults (you can just press `enter` at each prompt):
```
sudo perl -MCPAN -e shell
sudo perl -MCPAN  -e 'install Bundle::CPAN'
```	

## Install various Perl modules

If the command reports something like:
```
Can't locate object method "install" via package "Cwd" at -e line 1.
```
just ignore it - it means you already have the package installed.

```
export CFLAGS=-I/Library/Developer/CommandLineTools/SDKs/MacOSX10.15.sdk/System/Library/Perl/5.18/darwin-thread-multi-2level/CORE
sudo perl -MCPAN -e 'install Cwd'
sudo perl -MCPAN -e 'install Data::Dumper'
sudo perl -MCPAN -e 'install File::Copy'
sudo perl -MCPAN -e 'install File::Which'
sudo perl -MCPAN -e 'force("install","NestedMap")'
sudo perl -MCPAN -e 'force("install","Scalar::Util")'
sudo perl -MCPAN -e 'force("install","Term::ANSIColor")'
sudo perl -MCPAN -e 'force("install","Text::Table")'
sudo perl -MCPAN -e 'force("install","ExtUtils::ParseXS")'
sudo perl -MCPAN -e 'install Path::Tiny'
sudo perl -MCPAN -e 'install PkgConfig'
sudo perl -MCPAN -e 'install Alien::Base::Wrapper'
sudo perl -MCPAN -e 'force("install","Alien::Libxml2")'
sudo perl -MCPAN -e 'install XML::LibXML::SAX'
sudo perl -MCPAN -e 'force("install","XML::SAX::ParserFactory")'
sudo perl -MCPAN -e 'force("install","XML::Validator::Schema")'
sudo perl -MCPAN -e 'force("install","Text::Template")'
sudo perl -MCPAN -e 'force("install","List::Uniq")'
sudo perl -MCPAN -e 'force("install","IO::Util")'
sudo perl -MCPAN -e 'force("install","Class::Util")'
sudo perl -MCPAN -e 'force("install","CGI::Builder")'
sudo perl -MCPAN -e 'force("install","Simple")'
sudo perl -MCPAN -e 'force("install","Readonly")'
sudo perl -MCPAN -e 'force("install","File::Slurp")'
sudo perl -MCPAN -e 'force("install","XML::Simple")'
sudo perl -MCPAN -e 'force("install","List::MoreUtils")'
sudo perl -MCPAN -e 'force("install","Clone")'
sudo perl -MCPAN -e 'force("install","IO::Scalar")'
sudo perl -MCPAN -e 'force("install","Regexp::Common")'
sudo perl -MCPAN -e 'install LaTeX::Encode'
sudo perl -MCPAN -e 'install Sub::Identify'
```

## Install Galacticus

```
git clone https://github.com/galacticusorg/galacticus.github
cd galacticus
export GALACTICUS_EXEC_PATH=`pwd`
export FCCOMPILER=gfortran-11.2
export CCOMPILER=gcc-11.2
export CPPCOMPILER=g++-11.2
export GALACTICUS_FCFLAGS="-fintrinsic-modules-path /usr/local/include -L/usr/local/lib -L/opt/local/lib"
export GALACTICUS_CFLAGS="-I/usr/local/include -I/opt/local/include"
export GALACTICUS_CPPFLAGS="-I/usr/local/include -I/opt/local/include"
make -j2 Galacticus.exe
```

## Finally

Follow the instructions to download run-time [datasets](https://github.com/galacticusorg/galacticus/wiki#installing-using-a-pre-compiled-binary) used by Galacticus. You may want to set the above environment variable exports in your `~/.zhsenv` so they are set automatically.
