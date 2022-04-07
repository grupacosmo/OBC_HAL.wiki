# Contributing

## Environment preparation

### Install winget
Open _Microsoft Store_ and download _App Installer_.

### Install git
Run cmd.exe and run following command:
```
winget install Git.Git
```

### Install GNU Arm Embedded Toolchain
```
winget install Arm.GnuArmEmbeddedToolchain
```

### Install Docker
```
winget install Docker.DockerDesktop
```

### STM32CubeMX
[Download here (ST account required)](https://www.st.com/content/my_st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-configurators-and-code-generators/stm32cubemx.license=1649253670598.product=STM32CubeMX-Win.version=6.5.0.html#get-software)

## How to build
From the root directory of the OBC2 repo:
```
mkdir build
cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE=../cmake/arm-gcc.cmake
cmake --build .
```