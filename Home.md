Welcome to the bowline wiki!

The bowline repository is an example of a Derivative build of [CBL-Mariner](https://github.com/microsoft/CBL-Mariner).

It uses the CBL-Mariner toolkit to create RPM packages that conform to the CBL-Mariner Linux distribution. It also uses the toolkit to create an ISO image.

## How to build?

1. [Create a Build Host and prepare the build environment](https://github.com/snambakam/bowline/wiki/Bowline-build-environment)
2. Login (through SSH) to the build host and clone the bowline repository
3. Execute the build.sh script with the relevant arguments

  * To build packages, run "sudo ./build.sh -p"
  * To build the ISO, run "sudo ./build.sh -i"

## References

* [Mariner Toolkit](https://github.com/microsoft/CBL-Mariner/tree/main/toolkit/docs)