Welcome to the node-serialport-omega2 wiki!

* Read [this](http://community.onion.io/topic/1298/omega2-cross-compiler-and-kernel-sources/5) and [this](https://wiki.onion.io/Tutorials/Cross-Compile) and [this](https://github.com/netbeast/docs/wiki/Cross-Compile-NPM-modules)
* Get Ubuntu 14.04 VM
* install build tools
* cross compile - tools + toolchain (takes ~ 1hr + 10GB disk space)
* npm install build from source

```
$ apt-get install -y subversion build-essential libncurses5-dev zlib1g-dev gawk flex quilt git-core unzip libssl-dev
$ git clone git@github.com:WereCatf/source.git werecatf
$ cd werecatf/
$ ./scripts/feeds update -a
$ make tools/install 
$ make toolchain/install 
$ cd ../mytest
$ curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.26.1/install.sh | bash
$ nvm install 4.4.5 32
$ export CC="/home/ubuntu/compile/werecatf/staging_dir/toolchain-mipsel_24kc_gcc-5.4.0_musl-1.1.16/bin/mipsel-openwrt-linux-gcc"
$ export CXX="/home/ubuntu/compile/werecatf/staging_dir/toolchain-mipsel_24kc_gcc-5.4.0_musl-1.1.16/bin/mipsel-openwrt-linux-g++"
$ export STAGING_DIR="/home/ubuntu/compile/werecatf/staging_dir"
$ npm install --target_arch=mipsel --build-from-source serialport@3.0.0 -v
```