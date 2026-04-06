# Introduction

It's getting harder and harder to keep on top of all the chaos of subscription services, and in many cases, the quality of those services is poor enough to make one consider "other options".

This is a setup guide for how to create your own Plex + Sonarr + Radarr + NZBGet media hub.

Here is what each of those do, together they make for a very comfortable downloading, streaming, and searching experience for "acquiring" all the content you want to watch.

- Plex
  - This is the "Netflix library" of your media service.
  - Searches all your downloaded files and provides an app/web experience that lets you easily search, find, watch, or track your favourite TV shows and movies.
- Sonarr
  - This is a service that lets you easily search for TV shows so that they will automatically download onto your server so Plex can find them
  - Keeps track of what you've previously downloaded with easy search functionality
- Radarr
  - This is a service that lets you easily search for Movies so they will automatically download onto your server so Plex can find them
  - Keeps track of what you've previously downloaded with easy search functionality
- NZBGet
  - This is "newsnet" downloader that both Sonarr and Radarr tell to download files from the "news network" onto your server
  - After they're downloaded, they're moved into the TV shows or Movies folder on your Plex server so you can watch them

Note: "service" in this context does not mean a subscription service to something like Netflix or Amazon Prime. You will be literally hosting this "service" on a computer you own (the "server") in all of the above cases. Everything you are doing here is run locally, on your own devices, by you, for you.

## What you will need

- A computer that can stay on 24/7
  - This is going to be your "media server"
    - This can be an old laptop or old desktop computer (just try not to go "too" old, less than 8 years, please)
  - Recommend a stable internet connect for the server
    - Plugging the server in via ethernet is a good idea
    - Wifi will likely produce sub-optimal results
  - Enough storage to hold your movies and TV shows
    - People often start with a small 1 TB (terabyte) server to see if running Plex is for them
      - An affordable USB hard drive like this would probably work fine to get started
        - https://www.amazon.ca/WESTERN-Elements-Portable-External-WDBU6Y0020BBK-WESN/dp/B06W55K9N6
    - Many advanced media servers have 10's of terabytes of storage, usually set up via "network attached storage"
      - This guide will not cover the specifics of that as we're just trying to get your toes wet on this whole topic
- A way to stream content to your TV via the Plex App
  - Can be your Smart TV, your Apple TV, Roku, etc... a few examples are listed below
  - Google TV, Android, or Google Streamer
    - https://play.google.com/store/apps/details?id=com.plexapp.android&pcampaignid=web_share
  - Apple TV
    - https://apps.apple.com/us/app/plex-stream-live-tv-channels/id383457673
  - There are many, many more supported devices listed here on Plex's official support page
    - https://www.plex.tv/apps-devices/
- Docker Desktop
  - You will install this on your media server
    - Don't worry, this is explained in detail later
  - MacOS
    - https://docs.docker.com/desktop/setup/install/mac-install/
  - Windows
    - https://docs.docker.com/desktop/setup/install/windows-install/
  - Linux (Ubuntu, Debian, Fedora, Red Hat)
    - https://docs.docker.com/desktop/setup/install/linux/


## What is Docker?

As stated above, to follow this guide, we'll need a tool called Docker Desktop installed on your computer.

For those curious as to what Docker is, it's a tool for automating the deployment of "containers" inside of another computer. A container is essentially a "mini-computer" running inside your computer via something we call "software emulation". Docker is a program that orchestrates how those run on your computer.

We use Docker because it makes it very easy to setup (and tear down) these "computers". If we didn't use it, instead of installing one tool (Docker) and running one command (a Docker compose file), we would have to manually setup and install 4 different apps!

Manually configuring all of that is fairly annoying. So we automate it. This is how software developers and IT administrators typically install the real time services you use every day that is connected to "the cloud". Docker is part of the magic behind the weird "kubernetes" word you might hear when IT and software people talk about "cloud software" or "Software as a Service" (SaaS) products.

If you want to take a look at what the "automation file" that installs all of this inside of Docker looks like, it's [here](/docker-compose.yml) in the [docker-compose.yml](/docker-compose.yml) file.

## Installing Docker

Alright, we know what Docker is, let's get it installed!

You can download the installer for your operating system here:

- MacOS (Apple)
  - https://docs.docker.com/desktop/setup/install/mac-install/
- Windows
  - https://docs.docker.com/desktop/setup/install/windows-install/
- Linux (Ubuntu, Debian, Fedora, Red Hat)
  - https://docs.docker.com/desktop/setup/install/linux/

### Docker is telling me it needs "Virtualization"?!

During the installation, you may be asked by Docker to enable something called "Virtualization" or "CPU Emulation Support". 

This is normal and you usually see it the first time you use Docker on a Windows or Linux computer.

Virtualization Technology (or similarly named) is a feature in most computer processors that allow them to emulate the Docker containers in a fast and speedy way. It's been around for quite some time and your computer very likely supports it (it became standard around 2005).

Don't worry, it won't break your computer, in fact, it can make certain things your computer does go even faster.

Here are some quick guides to enable it in your BIOS for a variety of different Windows machines:

- Enabling on older Intel based machines:
  - https://techytackwithprince.medium.com/enabling-virtualization-on-windows-devices-for-docker-vmware-and-hyper-v-8c24f2afab3a
- Enabling for MSI motherboards:
  - https://www.youtube.com/watch?v=FHW3-m1sO1s
- Enabling for Asus motherboards:
  - https://www.youtube.com/watch?v=OGHvzgRYwX8

### Docker is asking to install WSL? Should I let it?

Yes, if Docker wants to install WSL (Windows Subsystem for Linux) you should let it do so.

WSL is a way of emulating Linux on a Windows machine. Docker is going to run 4 distinct Linux containers inside of the Docker service for you.

Don't worry, it's not going to replace your Windows install with Linux. I know it sounds weird, but modern software development requires Linux for a ton of things. As a result, Microsoft invented WSL so that you can use Linux inside of Windows. It sounds weird until you realize all the really cool things it allows you to do.

All of this is easily reversible and you can uninstall WSL later if you decide you don't want to run a media server or Docker anymore in the future!

### Making sure Docker Desktop runs every time your computer starts

We want this service to be running 24/7, so we want Docker to run 24/7! By this point, you should have Docker Desktop installed.

Docker makes automatically turning itself on easy for you. 

- Use finder or explorer and open up the app called "Docker Desktop"
- You should see the following window (or similar) pop up

![Docker desktop window](/docs/assets/docker-desktop.png)

- At the top, to the right of the search, there is a little cog for "Settings", click it

![Docker desktop settings cog icon](/docs/assets/docker-desktop-cog.png)

- This opens the settings panel
- Under the `General` section, make sure that `Start Docker Desktop when you sign in to your computer` is checked on
- Click `Apply`

![Docker desktop general settings](/docs/assets/docker-desktop-settings-general.png)

- You can now close the `Docker Desktop` window
- Don't worry, it will keep running in the background
  - If you check your system tray, you will likely see an icon that looks like a little whale with some cubes on top of it, that's Docker!

