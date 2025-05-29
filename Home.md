## About

<img src="https://raw.githubusercontent.com/RAMRaiders/batocode-arcade/main/pkgbuild/images/batocode-arcade-image.png" alt="BatoCode-Arcade  preview image" width="800"/>

**BatoCode-Arcade** is a lightweight Linux desktop client designed to give your [MakeCode Arcade](https://arcade.makecode.com/) games a true arcade feel. It runs your exported games in fullscreen, sandbox-free Electron environments — ideal for arcades, exhibits, classrooms, or embedded setups like the Raspberry Pi.

Whether you’re showcasing a single title or curating a full game library, BatoCode-Arcade provides a distraction-free, gamepad-friendly launcher that keeps the focus on play. Best of all, it now runs on [Batocera Linux](https://batocera.org/), letting you experience your creations on authentic arcade hardware.


### The Story Behind It

A long time ago, in a galaxy not so far away… I decided to build a small arcade cabinet for my son. The idea was to let him experience the magic of retro gaming and learn how video games have evolved over time. What started as a simple project had a surprisingly big impact on him — it sparked a deep curiosity. Before long, he was researching vintage consoles, classic home computers, and legendary games from past decades.

I was honestly amazed when I heard him chatting with his school friends about the Odyssey 2 and the original Game Boy. His interest kept growing, and eventually, it shifted toward understanding how games are made. That’s when he discovered Microsoft MakeCode Arcade, a platform that lets beginners create games using drag-and-drop code blocks.

He started building his own games and testing them in the small preview window built into the editor. One day, he asked me: “Can we run my games on the arcade cabinet?” That simple question kicked off the next chapter of our project. After some digging, I realized MakeCode Arcade exports were only supported on Windows — not ideal, since our cabinet runs on Linux.

So, I rolled up my sleeves and built a custom wrapper app that would let his MakeCode Arcade games run smoothly on our Linux arcade setup. And that’s how BatoCode-Arcade was born — turning curiosity into creation, and code into something truly playable.


## Installing in Batocera Linux OS

The easiest way to install **BatoCode-Arcade** on Batocera is by using the custom Pacman repository hosted by this project.

### 🔧 Steps:

1. **Open a Terminal**

   Access the Batocera terminal either locally or via SSH:  
   ```bash
   ssh root@batocera.local
   ```
2. **Add the Custom Repository**

   Append the correct repository for your system architecture:
   ```bash
   arch=$(uname -m); grep -q "\[batocode-arcade\]" /userdata/system/pacman/pacman.conf || echo -e "\n[batocode-arcade]\nSigLevel = Optional TrustAll\nServer = https://ramraiders.github.io/batocode-arcade/repo-db-$arch" >> /userdata/system/pacman/pacman.conf
   ```
3. **Update the Package Database**

   Refresh the package list to include the new repo:
   ```bash
   pacman -Sy
   ```
5. **Install BatoCode-Arcade**

Use Pacman to install the package:
```bash
pacman -S ports-batocode-arcade
```


- fsf
  asfas

## Usage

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

