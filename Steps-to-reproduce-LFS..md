In case you missed on of the meeting, just follow these steps (you can also follow the LFS book directly, it is not rocket science):

## Meetings

### 28/06/2022
* We installed Arch Linux, see the Wiki entry on how to do that.

### 05/07/2022
* We started [LFS](https://linuxfromscratch.org/lfs/view/development/).

* Make sure to read the chapters. The first thing we did was to [check the host system for dependencies](https://linuxfromscratch.org/lfs/view/development/chapter02/hostreqs.html), run the `version-check.sh` script and install any dependency that might be missing. We had to install python, the other requirements where already satisfied.

* Next we need to partition the `/dev/sdb` virtual drive. To do that use the `cfdisk` command on `/dev/sdb`. Make one partition with 512M and one with the renaming of the disk.

* Next [format the devices in /dev/sdb](https://linuxfromscratch.org/lfs/view/development/chapter02/creatingfilesystem.html). so that the partition with 512M is in fat32 format (use `mkfs.fat -F 32`). Format the other partition with `mkfs.ext4`.

* Next [lets set the place where lfs will reside](https://linuxfromscratch.org/lfs/view/development/chapter02/aboutlfs.html). In the `.bash_profile` file add the following line: `export LFS=/mnt/lfs`. Next, source that file. **Make sure that `echo $LFS` displays /mnt/lfs**.

* Now, [let's mount the virtual device in /mnt/lfs](https://linuxfromscratch.org/lfs/view/development/chapter02/mounting.html). Use the following commands: mount `/dev/sdbn $LFS` (where n is the device number), after creating that device with `mkdir -p $LFS`. Next, make the boot partition with `mkdir -p $LFS/boot` and mount it `mount /dev/sdbn $LFS/boot` (where n is the device number of the boot partition, the one with 512M).

* Last, [we make a directory called sources in /mnt/lfs which will hold the souces of all the things we will need](https://linuxfromscratch.org/lfs/view/development/chapter03/introduction.html). `mkdir -p $LFS/sources` and make it sticky `chmod -v a+wt $LFS/sources
`. Get the addresses of the sources with `wget` from [here](https://linuxfromscratch.org/lfs/view/development/wget-list-sysv). And download them with `wget --input-file=wget-list-sysv --continue --directory-prefix=$LFS/sources`.
