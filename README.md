# RUStream: update files

The RUStream TV app reads `latest.json` from this repository, checks its signature (`latest.sig`, RSA with SHA-256) and downloads the interface archive named there.
Files here are produced by the build script. Do not edit them by hand: the app rejects anything whose signature does not match.
