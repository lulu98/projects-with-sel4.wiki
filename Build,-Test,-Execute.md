# Build, Test, Execute

## Build

Sample applications for this project are located at `src/main/projects/my_project/apps` and can be invoked with the `-DCAMKES_APP` compiler flag. If you want to build the `hello-world` application in `src/main/projects/my_projects/apps/hello-world` for the `zynq7000` platform, execute the following commands:

```bash
mkdir build
cd build
../init-build.sh -DPLATFORM=zynq7000 -DCAMKES_APP=hello-world
ninja
```

### Running on real HW

After letting `ninja` build the application for a platform, you can find the
binary image in the `build/images` directory. This image can be copied on a
micro-SD card and will be loaded and executed by the FSBL and SSBL.

### Simulation in QEMU

If you do not have access to the real hardware, you can add the `-DSIMULATION=ON`
compiler flag and then simulate the built image in QEMU:

```bash
mkdir build
cd build
../init-build.sh -DPLATFORM=x86_64 -DSIMULATION=ON -DCAMKES_APP=hello-world
ninja
./simulate
```


## Test

## Execute