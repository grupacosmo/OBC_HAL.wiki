# Contributing

## Environment preparation

### Install winget
Open _Microsoft Store_ and download _App Installer_.

### Install git
Run cmd.exe and run following command:
```powershell
winget install Git.Git
```

### Install GNU Arm Embedded Toolchain
```powershell
winget install Arm.GnuArmEmbeddedToolchain
```

### Install Docker
```powershell
winget install Docker.DockerDesktop
```

### STM32CubeMX
[Download here (ST account required)](https://www.st.com/content/my_st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-configurators-and-code-generators/stm32cubemx.license=1649253670598.product=STM32CubeMX-Win.version=6.5.0.html#get-software)

## How to run Docker

### Build
```bash
docker build --pull --rm -f "Dockerfile" -t obc2:latest "." <
```

### Run
```bash
docker run --rm -it --privileged -v "$(PWD):/home/OBC2" obc2:latest bash
```

## How to build project
From the root directory of the OBC2 repo:
```bash
mkdir build
cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE=../cmake/arm-gcc.cmake
cmake --build .
```