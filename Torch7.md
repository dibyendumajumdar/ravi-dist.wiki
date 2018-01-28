It appears that before building Torch7, one needs to install cwrap.

```
git clone https://github.com/torch/cwrap.git
cd cwrap
mkdir build
cd build
cmake -DLUADIR=/Software/ravi/lua -DCMAKE_BUILD_TYPE=Debug ..
```

