# Environment preparation

## Install winget
Open _Microsoft Store_ and download _App Installer_.

## Install git
Run cmd.exe and run following command:
```powershell
winget install Git.Git
```

## Install GNU Arm Embedded Toolchain
```powershell
winget install Arm.GnuArmEmbeddedToolchain
```

## Install Docker
1. Enable virtualization in BIOS (look for VDU or sth).
2. Run:
```powershell
winget install Docker.DockerDesktop
```
3. Log out
4. Download and install wsl patch from [here](https://docs.microsoft.com/en-us/windows/wsl/install-manual?msclkid=c6d66ce5b6a811ec9fb06c1ca3f6513d#step-4---download-the-linux-kernel-update-package)

## STM32CubeMX
[Download here (ST account required)](https://www.st.com/content/my_st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-configurators-and-code-generators/stm32cubemx.license=1649253670598.product=STM32CubeMX-Win.version=6.5.0.html#get-software)

# How to run Docker

## Build
```bash
docker build --pull --rm -f "Dockerfile" -t obc2:latest "." <
```

## Run
```bash
docker run --rm -it --privileged -v "$(PWD):/home/OBC2" obc2:latest bash
```

# How to build project
From the root directory of the OBC2 repo:
```bash
mkdir build
cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE=../cmake/arm-gcc.cmake
cmake --build .
```