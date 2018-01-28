It appears that before building Torch7, one needs to install cwrap.

```
git clone https://github.com/torch/cwrap.git
cd cwrap
mkdir build
cd build
cmake -DLUADIR=/Software/ravi/lua -DCMAKE_BUILD_TYPE=Debug ..
```
Following doesn't work:

```
cmake .. -DCMAKE_TOOLCHAIN_FILE=C:/work/vcpkg/scripts/buildsystems/vcpkg.cmake -DCMAKE_BUILD_TYPE=Debug -DLUA=/Software/ravi/bin/ravi.exe -DLUALIB=/Software/ravi/lib/libravinojit.dll -DLUA_BINDIR=/Software/ravi/bin -DLUA_INCDIR=/Software/ravi/include/ravi -DLUA_LIBDIR=/Software/ravi/bin -DLUADIR=/Software/ravi/lua -DLIBDIR=/Software/ravi/lib -DCMAKE_INSTALL_PREFIX=/Sofware/torch7 
```

See https://raw.githubusercontent.com/torch/distro/master/CMakeLists.txt
