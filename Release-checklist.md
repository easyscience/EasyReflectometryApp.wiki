# Protocol
To release a new version of the code the following should be executed:
1. Make a `pre-release` branch from `develop` to prepare the release
    - Remove any non release naming in `pyproject.toml`
    - Remove any non release naming in `INSTALLATION.md` for public homepage to point to released version
    - Eventual other corrections
2. Make a PR for `pre-release` -> `main`, merge with **SQUASH** strategy to form single commit
3. After merge
    - Make sure the `build_executable` pipeline was successful
    - Make sure the `snapcraft` pipeline was successful
    - Tag commit to be consistent with version number `vx.y.z` (fx. `v1.7.2`)
4. Delete `pre-release`
5. Merge `main` into `develop`
    - Reintroduce non release naming in `pyproject.toml`
    - Reintroduce non release naming in `INSTALLATION.md` for public homepage to point to released version
6. On GitHub create a new release in hand

# What happens
Push to any branch triggers:
1. A build and publish pipeline
    - `build_executable.yml`
    - Produce artifacts for Windows and Mac-OS
    - Upload artifacts to FTP server
2. A build and publish pipeline
    - `snapcraft.yml`
    - Produce artifact for Linux
    - Upload artifact to snapcraft
       - For `development` branch the artifact goes to `beta`
       - For `main` branch the artifact is goes to `stable`

Push to `main` triggers:
1. The documentation build and deploy pipeline
   - `documentation_build.yml`
   - Produce the sphinx documentation 
   - Push the produced documentation to `gh-pages` branch



