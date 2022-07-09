## Project Structure

To get a better understanding on how to build your own project, the following
page is a good starting point:

- <https://docs.sel4.systems/projects/buildsystem/incorporating.html>

The project structure of this repository is mainly influenced by the following
repositories:

- <https://github.com/seL4/sel4test-manifest>
- <https://github.com/seL4/camkes-manifest>
- <https://github.com/seL4/sel4-tutorials-manifest>

This repository features the following layout:

```bash
src/main/
|__ kernel/
|__ projects/
|   |__ my_projects/    # directory featuring my applications
|   |__ ...other libraries...
|__ tools/
|__ easy-settings.cmake
|__ griddle
|__ init-build.sh
```

## Build files

In the top-level directory there are the following build files:

- `griddle`: not important for this project
- `easy-settings.cmake`: Symbolic link to the `easy-settings.cmake` file in
  `src/main/projects/my_projects`
- `init-build.sh`: Symbolic link to the default `init-build.sh` script in
  `src/main/tools/cmake-tool/init-build.sh`. This file determines based on the
  `easy-settings.cmake` in which directory the build process should be started,
  i.e. `src/main/projects/my_projects`.
