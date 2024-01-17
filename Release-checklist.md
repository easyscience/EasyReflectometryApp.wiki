# Protocol
To release a new version of the code the following should be executed:
1. Make a `pre-release` branch from `develop` to prepare the release
    - Remove any non release naming in `pyproject.toml`
    - Remove any non release naming in `INSTALLATION.md` for public homepage to point to released version
    - Eventual other corrections
2. Make a PR for `pre-release` -> `main`, merge with **SQUASH** strategy to form single commit
3. After merge
    - Make sure the `publish` pipeline was successful
    - Tag commit to be consistent with version number `vx.y.z` (fx. `v1.7.2`)
4. Delete `pre-release`
5. Merge `main` into `develop`
6. On GitHub create a new release in hand

# What happens
Push to any branch triggers:
1. A build pipeline
    - `build_executable.yml`
    - Produce artifacts for Windows and Mac-OS
    - Upload artifacts to FTP server

Push to any branch triggers:
1. A build pipeline
    - `build_executable.yml`
    - Produce artifacts for Windows and Mac-OS
    - Upload artifacts to FTP server
2. A publish pipeline
    - `snapcraft.yml`
    - Produce artifact for Linux
    - Upload artifact to snapcraft
       - For `development` branch the artifact goes to `beta`
       - For `main` branch the artifact is goes to `stable`

Push to  `main` triggers:
2. The documentation pipeline
   - `documentation-deploy.yml`
   - This produces the sphinx documentation and push it to `gh-pages` branch



