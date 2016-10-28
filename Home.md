COLLADA2GLTF is an open-source command-line tool written in C++ to converter COLLADA to glTF.

![](imgs/COLLADA2GLTF.png)

To get started, download the binary or build from source.

## Binaries

Download compiled binaries from the [Releases page](https://github.com/KhronosGroup/COLLADA2GLTF/releases).

## Building from Source

#### Clone the glTF repo
```
git clone --recurse-submodules https://github.com/KhronosGroup/COLLADA2GLTF.git
```

##### Windows

* Install [CMake](http://cmake.org/cmake/resources/software.html)
* `cd COLLADA2GLTF`
* `cmake CMakeLists.txt`

open `COLLADA2GLTF.sln` and build the default startup project, `ALL_BUILD`.

##### Mac OSX

* Install Xcode
* Install dependencies with [brew](http://mxcl.github.com/homebrew/):
  * If you don't have brew: `ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"`
  * `brew install cmake pkgconfig pcre libpng` (*)
* `cd COLLADA2GLTF`
* `cmake -G Xcode`

> (*) if the PNG package is not found, the workaround is:
> * Download the the *.tar.gz install from [libpng](http://www.libpng.org/pub/png/libpng.html)
> ```
> ./configure
> make check
> sudo make install
> ```

open `COLLADA2GLTF.xcodeproj` and build, or if you installed xcode command line tools you can also build in the terminal: `xcodebuild -target collada2gltf`

##### Linux

> cmake 2.8.9+ required

* `cd COLLADA2GLTF`
* `cmake .`
* `make`

C++11 must be enabled, thus GCC 4.7 is required.

As an example, for Unbuntu please check [this](http://askubuntu.com/questions/113291/how-do-i-install-gcc-4-7) and [this]( http://charette.no-ip.com:81/programming/2011-12-24_GCCv47/)

> Depending on your distribution you may have to install some libs.  
> As an exemple, here are the dependencies reported by ldd on Unbuntu 12.04  
> * linux-vdso.so.1 =>  (0x00007fffa81fe000)  
> * libpng12.so.0 => /lib/x86_64-linux-gnu/libpng12.so.0 (0x00007f72580b7000)  
> * librt.so.1 => /lib/x86_64-linux-gnu/librt.so.1 (0x00007f7257eaf000)  
> * libxml2.so.2 => /usr/lib/x86_64-linux-gnu/libxml2.so.2 (0x00007f7257b52000)  
> * libpcre.so.3 => /lib/x86_64-linux-gnu/libpcre.so.3 (0x00007f7257915000)  
> * libstdc++.so.6 => /usr/lib/x86_64-linux-gnu/libstdc++.so.6 (0x00007f7257615000)  
> * libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007f7257318000)  
> * libgcc_s.so.1 => /lib/x86_64-linux-gnu/libgcc_s.so.1 (0x00007f7257102000)  
> * libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f7256d42000)  
> * libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007f7256b24000)  
> * libz.so.1 => /lib/x86_64-linux-gnu/libz.so.1 (0x00007f725690d000)  
> * libdl.so.2 => /lib/x86_64-linux-gnu/libdl.so.2 (0x00007f7256709000)  
> * /lib64/ld-linux-x86-64.so.2 (0x00007f72582e7000)  

## Limitations

See [Converter Limitations](converter-limitations)
