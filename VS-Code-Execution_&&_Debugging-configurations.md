# VS Code build and debugging configuration

Software-Analysis-Studio already provides the current VS Code configuration files:

- [`tasks.json`](https://github.com/SVF-tools/Software-Analysis-Studio/blob/main/.vscode/tasks.json) configures the Debug build using the sibling `SVF` directory.
- [`launch.json`](https://github.com/SVF-tools/Software-Analysis-Studio/blob/main/.vscode/launch.json) uses `bin/hello` as the default debugging target.

Open `/home/SVF-tools/Software-Analysis-Studio` in VSCode. Press `F5` to build and debug HelloWorld. When working on an assignment, change the `"program"` and `"args"` fields as described on the assignment's Wiki page.

If you built SVF or Software-Analysis-Studio in a different directory layout, update the paths in `.vscode/tasks.json`. For a complete setup guide, see:

- [Installation of Docker, VSCode and its extensions](https://github.com/SVF-tools/Software-Analysis-Studio/wiki/Installation-of-Docker,-VSCode-and-its-extensions)
- [Building Software-Analysis-Studio from scratch](https://github.com/SVF-tools/Software-Analysis-Studio/wiki/Building-Teaching-Software-Analysis-Repo-from-scratch)
