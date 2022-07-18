install prerequisites:
```
 sudo apt install -y cmake
 sudo apt install -y build-essential autoconf libtool pkg-config
```
cloning GRPC:

```
 git clone --recurse-submodules -b v1.46.3 --depth 1 --shallow-submodules https://github.com/grpc/grpc
```
Build and install gRPC and Protocol Buffers 
```
cd grpc
mkdir -p cmake/build
pushd cmake/build
cmake -DgRPC_INSTALL=ON \
      -DgRPC_BUILD_TESTS=OFF \
      -DCMAKE_INSTALL_PREFIX=$MY_INSTALL_DIR \
      ../..
make -j
make install
popd
```

ref:

[grpc quickstart guid](https://grpc.io/docs/languages/cpp/quickstart/)
