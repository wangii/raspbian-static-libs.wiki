# Create Raspberry-pi cross compile/build cloud instance

## Extract libs from a RaspberryPi:
- make sure the raspberrypi is a clean installation
- install rsync on your system. If it's mac, do `brew install rsync`
- create a `sysroot` folder
- extract `/lib`, `/usr/lib` from raspberrypi to the local machine:
```
rsync -rzLR --safe-links \
      pi@raspberrypi:/usr/lib/arm-linux-gnueabihf \
      pi@raspberrypi:/usr/lib/gcc/arm-linux-gnueabihf \
      pi@raspberrypi:/usr/include \
      pi@raspberrypi:/lib/arm-linux-gnueabihf \
      sysroot/
```
- modify /usr/lib/arm-linux-gnueabihf/{libc, libpthread}.so, change the absolute paths to relative ones.
- package to zip:
`zip -q -r -9 raspbian-sdk.zip raspbian-sdk`

## Prepare the cloud instance
- install build tools:
```
sudo apt-get install build-essential
sudo apt-get install g++-arm-linux-gnueabihf
sudo apt-get install gdb-multiarch
```
- Download and unzip raspbian-sdk.
- install xmake:
```
$ git clone https://github.com/tboox/xmake.git
$ cd ./xmake
$ ./scripts/get.sh __local__
make build; sudo make install
```

## Xmake configurations
`xmake f -p linux -a arm --cross=arm-linux-gnueabihf- --sdk=/opt/raspbian-sdk/sysroot --toolchains=/usr/bin`

