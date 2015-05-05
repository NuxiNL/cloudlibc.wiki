Nuxi CloudABI uses Clang as its C/C++ compiler. GNU Binutils is used for linking. This article describes how these two packages can be built to target CloudABI. Both packages can be installed independently. They share no compile-time dependencies.

# Clang

Clang supports CloudABI as of SVN revision 233299. Clang 3.7 shall be the first release to include CloudABI support by default. Clang can be installed as follows:

```sh
# Check out the LLVM and Clang sources.
svn co http://llvm.org/svn/llvm-project/llvm/trunk llvm
svn co http://llvm.org/svn/llvm-project/cfe/trunk llvm/tools/clang

# Build LLVM and Clang.
mkdir build
cd build
cmake ../llvm \
    -DLLVM_TARGETS_TO_BUILD=X86 \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=/usr/local/cloudabi
make -j6

# Install Clang. Create symbolic links for compiler binaries. 
sudo make install
sudo ln -s clang /usr/local/cloudabi/bin/x86_64-unknown-cloudabi-cc
sudo ln -s clang++ /usr/local/cloudabi/bin/x86_64-unknown-cloudabi-c++
```

Once finished, the `x86_64-unknown-cloudabi-cc` and `x86_64-unknown-cloudabi-c++` tools can be used to build C and C++ code, respectively. The regular `clang` and `clang++` tools should not be used, as they target the host operating system instead.

# GNU Binutils

GNU Binutils supports CloudABI out of the box as of 2015-03-31. GNU Binutils can be built and installed as follows:

```sh
# Check out the GNU Binutils sources.
git clone git://sourceware.org/git/binutils-gdb.git

# Build GNU Binutils.
mkdir build
cd build
../binutils-gdb/configure \
    --target=x86_64-unknown-cloudabi \
    --prefix=/usr/local/cloudabi \
    --disable-gdb \
    --disable-nls \
    --disable-werror
make -j6  # Or 'gmake -j6' on FreeBSD.

# Install GNU Binutils.
sudo make install
```