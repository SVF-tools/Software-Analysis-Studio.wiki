## Wrong Working Directory
If you have the error message in the following image, make sure VSCode is working under the correct folder. Click `File` -> `Open Folder...`, then open `/home/SVF-tools/Software-Analysis-Studio`.

[[https://raw.githubusercontent.com/charles32110/svfpic/main/44681631013851_.pic.jpg|width=600px]]


## Apple silicon Macs
Apple silicon is supported by the ARM64 image. Pull `svftools/software-analysis-studio:latest-arm64` and create the container with the GDB permissions shown on the [installation page](https://github.com/SVF-tools/Software-Analysis-Studio/wiki/Installation-of-Docker,-VSCode-and-its-extensions#12-pull-the-pre-built-image-in-docker-hub).

You can also [build from scratch](https://github.com/SVF-tools/Software-Analysis-Studio/wiki/Building-Teaching-Software-Analysis-Repo-from-scratch) if you prefer to use your own tools instead of Docker and VSCode.

## No rule to make target `.../MacOSX11.0.sdk/usr/lib/libcurses.tbd`
- Download [MacOSX11.3.sdk](https://github.com/phracker/MacOSX-SDKs/tree/master/MacOSX11.3.sdk) and put it under the directory `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/`
- Create a soft link: 
  ```sh
  sudo ln -s /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX11.3.sdk
  ```

## VSCode Error "Unable to open 'raise.c'"
If everything else is working otherwise, you can ignore this. During source-level debugging, VSCode is looking for some source for some library code that is executed along with your program but while the compiled library is available, the source is not.

We should be able to trust these system libraries and so we don't need to debug them for the rest of the world. :)

## Squiggly Lines
1) In the settings, set the C_Cpp Intelli Sense Engine field to Default (search for C_Cpp.intelliSenseEngine).
2) In `.vscode/c_cpp_properties.json`, set `"compilerPath": "/usr/bin/g++"` and remove any fixed `intelliSenseMode` value so the extension can detect the container architecture automatically.


## Update and reload the latest docker image 
Pull the appropriate image for your machine:

```sh
# x86_64
docker pull svftools/software-analysis-studio:latest

# Apple silicon / ARM64
docker pull svftools/software-analysis-studio:latest-arm64
```

Pulling an image does not update an existing container. Back up any files stored only inside the old container, remove that container, and create a new one using the commands on the [installation page](https://github.com/SVF-tools/Software-Analysis-Studio/wiki/Installation-of-Docker,-VSCode-and-its-extensions#12-pull-the-pre-built-image-in-docker-hub).
