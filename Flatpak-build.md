If user wants to have pre-built `bitmarkd` binary, there are 2 ways to use, one is from [bitmark-node](https://github.com/bitmark-inc/bitmark-node), and the other one if `flatpak`.

Flatpak is a framework for distributing desktop applications on Linux. It has been created by developers who have a long history of working on the Linux desktop, and is run as an independent open source project. The official website at [here](https://flatpak.org).

In order to use `flatpak` on Linux distribution, `flatpak` needs to installed. Following commands are tested on Ubuntu 18.04, other distribution should have similar commands.

# System requirement

  Install `flatpak`

  ```
  apt install flatpak
  ```

# Install `bitmarkd`

  Download flatpak files from s3: [bitmarkd](https://s3-ap-northeast-1.amazonaws.com/bitmarkd-flatpak/bitmarkd.flatpak) and [recorderd](https://s3-ap-northeast-1.amazonaws.com/bitmarkd-flatpak/recorderd.flatpak)

  ```
  flatpak install --user bitmarkd.flatpak
  flatpak install --user recorderd.flatpak
  ```

# Run program

  Please create directory `bitmarkd-data` and `recorderd-data` at anywhere to run the program.

  `bitmard.conf` should be places at `bitmarkd-data`, and `recorderd.conf` should be placed at `recorderd-data`.

  For first time start program (or any certificate has not been generated), execute program by:

  ```
  flatpak run com.bitmark.bitmarkd run.sh --init
  flatpak run com.bitmark.recorderd run.sh --init
  ```

  If the certificate has been generated, use following commands to execute:

  ```
  flatpak run com.bitmark.bitmarkd run.sh
  flatpak run com.bitmark.recorderd run.sh
  ```