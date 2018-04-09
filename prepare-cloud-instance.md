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
