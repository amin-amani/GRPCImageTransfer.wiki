install prerequisites:

update cmake jetson nano 3.10 to 3.19 

```

sudo apt install -y libssl-dev openssl1.0
sudo apt install -y qt5-default

wget -c --show-progress https://github.com/Kitware/CMake/releases/download/v3.19.1/cmake-3.19.1.tar.gz
tar xvf cmake-3.19.1.tar.gz
mkdir cmake-3.19.1-build
cd cmake-3.19.1-build
cmake -DBUILD_QtDialog=ON -DQT_QMAKE_EXECUTABLE=/usr/lib/qt5/bin/qmake ../cmake-3.19.1

make -j $(nproc)
sudo make install
cmake --version
cd ..
```
update for PC if needed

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
