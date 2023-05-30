This document will walk you through the necessary steps to set up the modding environment for Age of Pirates.

## Step 1: installing Visual Studio Code

- Download and install Visual Studio Code: <https://code.visualstudio.com/>
- Run VSCode, then press `Ctrl + Shift + X` to go to the "Extensions" tab.
- Install the following extensions (use the search bar):
  - Git History
  - Git Blame

## Step 2: creating a GitHub account

- Create a GitHub account: <https://github.com/signup>
- DM me on Discord (`AlistairJah#3499`) so I can add you as a Collaborator.

## Step 3: installing Git

- Download and install Git: <https://git-scm.com/download/win>
  > ℹ️ During the installation, it is highly recommended to choose `Visual Studio Code` as the default editor.
  >
  > As for the rest of the setup, simply choose the default options.

## Step 4: cloning the repository

Download and execute the [aop-clone script](https://cdn.discordapp.com/attachments/1020666201992609862/1113076076613226516/aop-clone.cmd). The script will automate the process of cloning the repository and setting up the necessary configurations.

Here's the source code if you don't want to download anything:
<details>
  <summary>Reveal the source code</summary>

```bat
@echo off

goto :main

:showError
echo Error: %1
set /p retry=Do you want to try again? (Y/N): 
if /i "%retry%"=="Y" (
    cls
    goto :main
) else (
    exit /b
)

:main
echo Enter your GitHub username:
set /p name=
if "%name%" == "" (
    call :showError "Username cannot be empty."
)

echo Enter your GitHub email:
echo Note: if you don't want anyone to know your email, you can use the email created by GitHub for you, it should look like xxxxxxxxx+yourusername@users.noreply.github.com
echo You can find it at https://github.com/settings/emails in the "Primary email address" section.
set /p email=
if "%email%" == "" (
    call :showError "Email cannot be empty."
)

echo Enter the path to your local mods folder:
echo (should be like C:\Users\Your Name\Games\Age of Empires 3 DE\XXXXXXXXXXXXXXXXX\mods\local)
set /p path=
if "%path%" == "" (
    call :showError "Path cannot be empty."
)
if not exist "%path%" (
    call :showError "The specified path does not exist."
)

cd "%path%"

if exist "age-of-pirates" (
    call :showError "'age-of-pirates' already exists in the specified path."
)

git config --global user.name "%name%"
git config --global user.email "%email%"

git clone https://github.com/thinotmandresy/age-of-pirates.git
if errorlevel 1 (
    call :showError "Failed to clone the repository."
)

cd age-of-pirates
code .

```

</details>
