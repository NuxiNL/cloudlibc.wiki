It is strongly advised that the following libraries are also installed. These libraries are needed to make all C and C++ language features work. The libraries have to be built and installed in the order given below.

# libc++

TODO(edje): Finish upstreaming all of the patches needed to build libc++.

The first library that can be built and installed is libc++, which provides an implementation of the C++ Standard Library.

```sh
# Check out the libc++ and libc++abi sources.
svn co http://llvm.org/svn/llvm-project/libcxx/trunk libcxx
svn co http://llvm.org/svn/llvm-project/libcxxabi/trunk libcxxabi

# Build libc++.
mkdir build
cd build
cmake ../libcxx \
    -DCMAKE_INSTALL_PREFIX:PATH=/usr/local/cloudabi/x86_64-unknown-cloudabi \
    -DCMAKE_C_COMPILER=/usr/local/cloudabi/bin/x86_64-unknown-cloudabi-cc \
    -DCMAKE_CXX_COMPILER=/usr/local/cloudabi/bin/x86_64-unknown-cloudabi-c++ \
    -DLIBCXX_ENABLE_SHARED=OFF \
    -DLIBCXX_CXX_ABI=libcxxabi \
    -DLIBCXX_CXX_ABI_INCLUDE_PATHS=`pwd`/../libcxxabi/include
make

# Install libc++.
sudo make install
```

# libc++abi

After installing libc++, we can build libc++abi. libc++abi implements low-level intrinsics that are needed to make C++ language features such as run-time type information and exception handling work. libc++ supports CloudABI out of the box as of SVN revision 233676.

```sh
# Check out the libc++ and libc++abi sources.
svn co http://llvm.org/svn/llvm-project/libcxx/trunk libcxx
svn co http://llvm.org/svn/llvm-project/libcxxabi/trunk libcxxabi

# Build libc++abi.
cd libcxxabi
cmake \
    -DLLVM_CONFIG=/usr/local/cloudabi/bin/llvm-config \
    -DCMAKE_INSTALL_PREFIX:PATH=/usr/local/cloudabi/x86_64-unknown-cloudabi \
    -DCMAKE_C_COMPILER=/usr/local/cloudabi/bin/x86_64-unknown-cloudabi-cc \
    -DCMAKE_CXX_COMPILER=/usr/local/cloudabi/bin/x86_64-unknown-cloudabi-c++ \
    -DLIBCXXABI_ENABLE_SHARED=OFF \
    -DLIBCXXABI_LIBCXX_INCLUDES=`pwd`/../libcxx/include
make

# Install libc++abi.
sudo make install
sudo ln -s c++/v1/__cxxabi_config.h /usr/local/cloudabi/x86_64-unknown-cloudabi/include
```

# compiler-rt

We can now install the compiler-rt library. compiler-rt provides implementations for all of the C language intrinsics functions, such as fallbacks for mathematical operations that are not supported by the CPU.

```sh
# Check out the compiler-rt sources.
svn co http://llvm.org/svn/llvm-project/compiler-rt/trunk compiler-rt

# Build compiler-rt.
mkdir build
cd build
cmake ../compiler-rt \
    -DCMAKE_INSTALL_PREFIX:PATH=/usr/local/cloudabi/x86_64-unknown-cloudabi \
    -DCMAKE_C_COMPILER=/usr/local/cloudabi/bin/x86_64-unknown-cloudabi-cc \
    -DCMAKE_CXX_COMPILER=/usr/local/cloudabi/bin/x86_64-unknown-cloudabi-c++ \
    -DCMAKE_SYSTEM_NAME=CloudABI
make

# Install compiler-rt.
sudo make install
sudo ln -sf cloudabi/libclang_rt.builtins-x86_64.a \
    /usr/local/cloudabi/x86_64-unknown-cloudabi/lib/libcompiler_rt.a
```

# libunwind

Finally we can install libunwind. libunwind implements a stack unwinder, needed to perform C++ exception handling.

```sh
# Check out the libunwind and libc++abi sources.
svn co http://llvm.org/svn/llvm-project/libunwind/trunk libunwind
svn co http://llvm.org/svn/llvm-project/libcxxabi/trunk libcxxabi

# Build libunwind.
mkdir build
cd build
cmake ../libunwind \
    -DLLVM_CONFIG=/usr/local/cloudabi/bin/llvm-config \
    -DCMAKE_INSTALL_PREFIX:PATH=/usr/local/cloudabi/x86_64-unknown-cloudabi \
    -DCMAKE_C_COMPILER=/usr/local/cloudabi/bin/x86_64-unknown-cloudabi-cc \
    -DCMAKE_CXX_COMPILER=/usr/local/cloudabi/bin/x86_64-unknown-cloudabi-c++ \
    -DLIBCXXABI_ENABLE_SHARED=OFF
make

# Install libunwind.
sudo make install
```