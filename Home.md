
# BatoCode-Arcade


<img src="https://raw.githubusercontent.com/RAMRaiders/batocode-arcade/main/pkgbuild/images/batocode-arcade-marquee.png" alt="BatoCode-Arcade Logo" width="550"/>


---


BatoCode-Arcade is a streamlined Linux desktop client purpose-built to transform your [MakeCode Arcade](https://arcade.makecode.com/) games into a seamless kiosk-style experience. It launches your exported games in fullscreen, sandbox-free Electron environments — perfect for arcades, exhibits, classrooms, and embedded devices like Raspberry Pi. Whether you’re showcasing a single game or building a curated collection, BatoCode-Arcade offers a focused, distraction-free launcher optimized for gamepad or minimal input navigation. Run it in your [Batocera Linux](https://batocera.org/) and bring your creations to life on real arcade hardware.

## How to install it

## How to use it

## Building

MakOcera is an Electron-based application designed to launch MakeCode Arcade games in fullscreen kiosk mode, optimized for running on Batocera gaming systems. It is basically just a packaged Chromium browser loading the Makecode Kiosk public web page.

### From source

1. Clone this repository:
  ```bash
    git clone git@github.com:RAMRaiders/batocode-arcade.git
    cd batocode-arcade
  ```

2. Install dependencies:
  Install project dependencies with:
  ```bash
    npm ci
  ```

  This command installs all necessary packages exactly as specified in the lockfile, ideal for reproducible builds.


### Running Locally

  To run the application locally (requires Electron):
  ```bash
    npm start
  ```

  This command will launch the Electron app opening the Makecode Arcade kiosk URL in fullscreen kiosk mode.


### Building for Linux

  To create distributable packages for Linux (AppImage and tar.gz), run:

  ```bash
    npm run dist
  ```

This will produce the build files in the `dist` directory.

### Building with GitHub Actions

This project includes a GitHub Actions workflow that automatically:

- Builds Linux releases on Ubuntu runners when pushing a tag starting with `v` (e.g., v1.0.0)  
- Packages the app as AppImage and tar.gz  
- Creates a GitHub release  
- Uploads the built artifacts and a helper launch script (`run-makocera.sh`) to the release assets  

To trigger the build and release workflow, simply push a new git tag matching `v*`.

