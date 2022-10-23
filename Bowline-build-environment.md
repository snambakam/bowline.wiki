We need a Linux Build environment for the Bowline build, which can be facilitated using one of the following methods:
1. Mariner Build VM
2. Ubuntu Build VM

I created my build hosts in Azure, using the instructions [here](https://github.com/snambakam/bowline/blob/main/docs/HOWTO-create-azure-build-host.md).

**Step 1: Create the build Host**

* Mariner Host
    * [Create Mariner Azure Host](https://github.com/snambakam/bowline/blob/main/scripts/az-create-mariner-vm.sh)
    * [List Mariner Azure Images](https://github.com/snambakam/bowline/blob/main/scripts/az-list-mariner-images.sh)
* Ubuntu Host
    * [Create Ubuntu Azure Host](https://github.com/snambakam/bowline/blob/main/scripts/az-create-ubuntu-vm.sh)
    * [List Ubuntu Azure Images](https://github.com/snambakam/bowline/blob/main/scripts/az-list-ubuntu-images.sh)

**Step 2: Prepare the build environment before the first build**

* Mariner Host
    * [Prepare Mariner build environment](https://github.com/snambakam/bowline/blob/main/scripts/az-prepare-mariner-build-env.sh)
* Ubuntu Host
    * [Prepare Mariner build environment on Ubuntu](https://github.com/snambakam/bowline/blob/main/scripts/az-prepare-ubuntu-build-env.sh)

## References
* [Script to help list available VM sizes in Azure](https://github.com/snambakam/bowline/blob/main/scripts/az-list-vm-sizes.sh)
