# Android SDK Bubblewrap Image

Docker image for Android app builds with Android SDK command-line tools, Gradle, Node.js, and the Bubblewrap CLI.

The Android SDK packages installed in the image are listed in [packages.txt](./packages.txt). Update that file to change the installed SDK platforms and build-tools versions.

## Publishing

The GitHub Actions workflow publishes the image to `ghcr.io/zwsq/android-sdk-bubblewrap`:

- Pushes to the default branch publish the branch tag and `latest`.
- Git version tags publish the matching image tag. Release tags follow the
  installed Android Build Tools version in `packages.txt` (currently `36.1.0`).
- Pull requests build the image without publishing it.

Use a versioned tag such as `36.1.0` in downstream pipelines when you need a
stable toolchain; `latest` can change with each default-branch push.
