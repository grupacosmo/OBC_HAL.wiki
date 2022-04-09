# Environment preparation

## Install winget
Open _Microsoft Store_ and download _App Installer_.

## Install git
Run cmd.exe and run following command:
```powershell
winget install Git.Git
```

## Install Docker
1. Enable virtualization in BIOS (look for VDU or sth).
2. Run:
```powershell
winget install Docker.DockerDesktop
```
3. Log out
4. Download and install wsl patch from [here](https://docs.microsoft.com/en-us/windows/wsl/install-manual?msclkid=c6d66ce5b6a811ec9fb06c1ca3f6513d#step-4---download-the-linux-kernel-update-package)

## Install STM32CubeMX
[Download here (ST account required)](https://www.st.com/content/my_st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-configurators-and-code-generators/stm32cubemx.license=1649253670598.product=STM32CubeMX-Win.version=6.5.0.html#get-software)

# Using Docker
You can either build the container yourself or pull it from _Docker Hub_.

## Build
```bash
docker compose build obc2
```

## Pull
```bash
docker compose pull obc2
```

## Run
```bash
docker compose run obc2
```
## Exit
`ctrl+d`

# Building the project
From the root directory of the OBC2 repo:
```bash
script/build.sh
```