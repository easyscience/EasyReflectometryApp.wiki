# Protocol
To release a new version of the code the following should be executed:
1. Decide the new release nr `x.y.z` (fx. `1.7.2`)
2. Make a `pre-release` branch from `develop` to prepare the release
    - Use release version in `pyproject.toml`
    - Use release version `INSTALLATION.md` for public homepage to point to released version
    - Use release version in `CHANGELOG.md`
3. Make a PR for `pre-release` -> `main`, merge with **SQUASH** strategy to form single commit
4. After merge
    - Make sure the `macos-windows-build` pipeline was successful
    - Make sure the `linux-build` pipeline was successful
    - Tag commit to be consistent with version number `vx.y.z` (fx. `v1.7.2`)
5. Run the tests described on: https://github.com/easyScience/EasyReflectometryApp/wiki/Testing-in-Hand
6. Delete `pre-release`
7. Merge `main` into `develop`
    - Increase patch version and reintroduce non release naming in `pyproject.toml` (fx. `1.7.3-dev`)
    - Add entry for the next release in `CHANGELOG.md`
8. On GitHub create a new release in hand (SHOULD BE AUTOMATED)
    - From action `Build Snap Image for Ubuntu Linux` download artifact, 1 zip file
    - From action `Build Executable for MacOS and Windows` download artifacts, 2 zip files
    - Extract 3 zip files and upload to the tagged release using the following naming:
       - `EasyReflectometry_macOS_x86-64_<tag>.zip` (fx. `EasyReflectometry_macOS_x86-64_v1.7.2.zip`)
       - `EasyReflectometry_Windows_x86-32_<tag>.exe` (fx. `EasyReflectometry_Windows_x86-32_v1.7.2.exe`)
       - `easyreflectometry_<tag>_amd64.snap` (fx. `easyreflectometry_v1.7.2_amd64.snap`)

9. Update repo for public webpage: https://github.com/easyScience/EasyReflectometryWww

# What happens
Push to any branch triggers:
1. A build and publish pipeline
    - `macos-windows-build.yml`
    - Produce artifacts for Windows and Mac-OS
    - For `main`
      - Upload offline artifacts to GitHub
      - Upload online artifacts to FTP server
2. A build and publish pipeline
    - `linux-build.yml`
    - Produce artifact for Linux
    - Upload artifact to snapcraft
       - For `development` branch the artifact goes to `beta`
       - For `main` branch the artifact is goes to `stable`

Push to `main` triggers:
1. The dev documentation build pipeline
   - `documentation-build.yml`
   - Produce the sphinx documentation 
   - Push the produced documentation to `gh-pages` branch


Inspired by: https://github.com/easyScience/easyDiffractionApp/discussions/247
