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

### Installing from repository

This project uses Github Actions together with Github pages to host two Pacman repositories ready to be used. This is the preferred installation method as it exports all the media files and gamelist details.

1. **Open a Terminal**

   Access the Batocera terminal either locally or via SSH in same domestic network:  
   ```bash
   ssh root@batocera.local
   ```
   
   or

   ```bash
   ssh root@<your_batocera_local_domestic_ip>
   ```

2. **Add the Custom Repository**

   There are currently two repositories being hosted:
   
   - x86_64 packages are released in https://ramraiders.github.io/batocode-arcade/x86_64
   - aarch64 packages are released in https://ramraiders.github.io/batocode-arcade/aarch64

   If you are unsure about your system architecture run `uname -m` to find out.

   Edit the local Pacman config file `/userdata/system/pacman/pacman.conf` and add the following lines, using the correct repo server **for your architecture**:

   ```bash
   [batocode-arcade]
   SigLevel = Optional TrustAll
   Server = https://ramraiders.github.io/batocode-arcade/<$arch>
   ```

   for **x86_64** replace the last line with:

   ```bash
   Server = https://ramraiders.github.io/batocode-arcade/x86_64
   ```

   for **aarch64** replace the last line with:

   ```bash
   Server = https://ramraiders.github.io/batocode-arcade/aarch64
   ```
     

3. **Update the Package Database**

   Refresh the package list to include the new repo:
   ```bash
   pacman -Sy
   ```

4. **Check if the repo is listed**

   Run the following command and check if the package is found:

   ```bash
   pacman -Sl batocode-arcade
   ```

5. **Install BatoCode-Arcade**

   Use Pacman to install the package:
   ```bash
   pacman -S ports-batocode-arcade
   ```

### Installing manually
 Extract the released tar.gz file inside batocera's /userdata/roms/ports. Update your gamelist from the start menu and it should work right away. Additionally you should add the batocode-arcade.sh.key file that contains some basic key mappings to /userdata/roms/ports. And the images/video to their correspondent folder. You will then be able to edit the game metadata manually or by editing the gamelist.xml file.


### Running in another Linux distributions

Just go with the compiled code from a release and give it a try!


### Gamelist.xml

Installing from the repo will append the following info automatically. If you installed manually, you can just copy it here and append in `/userdata/roms/ports/gamelist.xml` inside the root tag:

```bash
<game>
	<path>./batocode-arcade.sh</path>
	<name>BatoCode Arcade</name>
	<desc>BatoCode Arcade is a streamlined Linux desktop client purpose-built to transform your MakeCode Arcade games into a seamless kiosk-style experience.
		Designed for plug-and-play simplicity, it launches your exported games in fullscreen, sandbox-free Electron environments — perfect for arcades, exhibits, classrooms, and embedded devices like Raspberry Pi.
		Whether you are showcasing a single game or building a curated collection, BatoCode Arcade offers a focused, distraction-free launcher optimized for gamepad or minimal input navigation.
		Pair it with Batocera to bring your MakeCode creations to life on real arcade hardware.</desc>
	<image>./images/batocode-arcade-image.png</image>
	<video>./videos/batocode-arcade-video.mp4</video>
	<marquee>./images/batocode-arcade-marquee.png</marquee>
	<thumbnail>./images/batocode-arcade-thumb.png</thumbnail>
	<fanart>./images/batocode-arcade-fanart.png</fanart>
	<rating>5</rating>
	<releasedate>20250527T230525</releasedate>
	<developer>RAM Raiders</developer>
	<publisher>RAM Raiders</publisher>
	<genre>Various</genre>
	<arcadesystemname>Microsoft Make Code Arcade Kiosk</arcadesystemname>
	<players>1-4</players>
	<kidgame>true</kidgame>
	<lang>en</lang>
	<region>World</region>
</game>
```

### Pad to key

If you installed from the repo this is already installed, else you'll need to add it create it in `/userdata/roms/ports/batocode-arcade.sh.keys`, feel free to add more shortcuts if you feel useful.

Currently, this file exists here only to map the exit app action using `Hotkey+start` buttons that by default is (Alt + F4) and the app reload combo that uses `Hotkey+east`, performing a window reload.

```bash
{
  "actions_player1": [
    {
      "trigger": [
        "hotkey",
        "start"
      ],
      "type": "key",
      "target": [
        "KEY_LEFTALT",
        "KEY_F4"
      ]
    },
{
      "trigger": [
        "a",
        "hotkey"
      ],
      "type": "key",
      "target": [
        "KEY_LEFTSHIFT",
        "KEY_F5"
      ]
    }
  ]
}
```


### Updating
 From the repository run 

```bash
pacman -Sy
```

to update the pacman db

and then
```bash
pacman -S ports-batocode-arcade
```

### Uninstalling

If you installed this project from the repo, just run:

```bash
packman -R ports-batocode-arcade
```


## Usage

In Batocera you'll find the project inside the Ports system folder. Just select it and it will start right away.

### Creating your games

To create your own games, you must do so using an internet browser and access the official [Microsoft Makecode Arcade](https://arcade.makecode.com/) website. There are plenty of tutorials in there. Check them out.

<img width="1438" alt="image" src="https://github.com/user-attachments/assets/642dcf65-1378-4c2a-a1e6-e4646ddf8b5a" />


### Adding games

You can add any shared games to the platform. Access your own or any community games in a browser, inside the game editor you must press the share button. 

<img width="303" alt="image" src="https://github.com/user-attachments/assets/3f503fde-66be-4d64-848a-4ac842d6d1a6" />

Then the share option will be displayed.

<img width="952" alt="image" src="https://github.com/user-attachments/assets/2900e50a-becc-46f5-b0b9-c35321d04557" />

Click share

<img width="950" alt="image" src="https://github.com/user-attachments/assets/8aa301c5-79ed-4c7f-9df5-d037417dbe0b" />


And then click the option with a joystick action named kiosk. It will open an input field for you to add a code.

Then in your Batocode-Arcade app select the **add game** option.

<img width="1434" alt="image" src="https://github.com/user-attachments/assets/64ee2bd8-6960-41e7-8da5-ea0640926e66" />

A qrcode and a text code will be displayed. 

<img width="1434" alt="image" src="https://github.com/user-attachments/assets/d09e2672-2672-4d41-a83b-d7f472894e9c" />

Grab the text code and put it in the previous mentioned input field. Your game will be add right away.
Navigate inside the app and you should find your new game added. Have fun!


## Building

If you want to build the project locally from source:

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


### Building a distribution

  To create the distributable package run:

  ```bash
    npm run dist
  ```

This will produce the build files in the `dist` directory.

### Building with GitHub Actions

This project includes a GitHub Actions workflow that automatically:

- Builds Linux releases on Ubuntu runners for arm64 and x64
- Packages the app builds as tar.gz
- Builds one pacman package per arch
- Creates a GitHub release
- Uploads the built artifacts and a helper launch script (`run-makocera.sh`) to the release assets
- Uploads the packman releases to github pages
- Github page will serve the two packman repositories

To trigger the build and release workflow, simply push a new git tag matching `v*`.

