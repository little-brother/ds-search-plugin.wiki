## Installation on DSM 6.x
1. Open `Package Center` and install `Docker`.
2. Install Tor-proxy (optional)
   * Run Docker, open `Registry`, input `tor-bridges-proxy` and download an image.
   * Run the image with `Advanced Settings`: on `Port Settings`-tab change `Auto` with corresponding values from `Container Port` column.
   * After run, open `Container` > (choose the container) `Details` > `Log` and copy a password. Then open `http://ip-your-NAS:9151`, input the password and append Tor bridges that you can obtain by request to a bot https://t.me/GetBridgesBot. After `Save & Apply` click, the container will stop. You need to restart it again. You should verify that Tor is connected. Otherwise, try another bridges.
You can check the container by a command `curl --socks5-hostname ip-NAS:9150 https://rutracker.org`. You can find more info [here](https://github.com/zerolabnet/tor-bridges-proxy).
3. Download [Releases](https://github.com/little-brother/ds-search-plugin/releases/latest)-files.
4. Install GET-proxy `lbgetproxy`: in Docker open `Image` > `Add` > `Add From File`, choose `lbgetproxy`and run container with `Advanced Settings`: on `Port Settings`-tab set `54321` for `80`-port and on `Environment`-tab set `PROXY_IP` as `ip`-your-NAS and `PROXY_PORT` as `9150`. Leave them blank if you don't need a proxy.
5. Open Download Station settings > `BT Search` > `Add` > `rutracker.dlm` and set up login/password (validation doesn't work).

## How to build
### rutracker.dlm
`rutracker.dlm` is a .tar.gz archive of [bt-rutracker](https://github.com/little-brother/ds-search-plugin/tree/main/bt-rutracker)-files. You can use [7z](https://www.7-zip.org/download.html) to make the archive.
```
echo off
del /Q rutracker
del /Q rutracker.dlm

7z a -ttar -r -sae rutracker ./bt-rutracker/*
7z a -tgzip -r -sae rutracker.dlm rutracker
```

### lbgetproxy
`lbgetproxy` is a Docker image. You need Docker on your PC to build it.
```
su root
cd get-proxy
docker build -t lb/get-proxy:v1 .
docker save --output lbgetproxy lb/get-proxy:v1
chmod 777 lbgetproxy
```