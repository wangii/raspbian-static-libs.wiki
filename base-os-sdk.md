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