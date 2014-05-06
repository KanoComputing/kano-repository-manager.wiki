You will need to install several dependencies in order to be able to use
**dr** properly. Running the following command should get you all you'll
need:

```bash
sudo apt-get install git tar gzip devscripts debhelper debootstrap \
                     qemu-user-static chroot ruby build-essential \
                     curl reprepro rngd-tools
```

Note that because **dr** uses tools such as **debootstrap**, **debhelper**,
and **debuild**, it's now limited for use on Debian-based distributions of
Linux only.

After you've got all the dependencies sorted, you can install **dr** with
the following command:

```bash
sudo gem install dr
```