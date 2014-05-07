Before anything else, you need to initialise your repository. This can be
quite a complex task, but worry not, **dr** will guide you through the
whole process and set it up automatically. It will generate the GPG key pair
and also prepare an isolated build environment where the packages will be
built.

To make sure there is enough entropy available on the system when the GPG
pair is generated, make sure to run the following command before running
`dr init`:

```bash
sudo rngd -r /dev/urandom
```

After that, run
```bash
dr init <location-of-your-new-repo>
```

**dr** will ask you several questions and proceed to preparing the build
environment. The whole process can take up to 30 minutes to complete depending
on your internet connection.

![Creating a repo with dr](http://linuxwell.com/assets/images/posts/dr-init.png)

## Making your repo public

Unfortunately, `dr` currently won't help you in any way with hosting the
repo. You'll need to set up a web server and make the `archive/` subdirectory,
in our case its `~/example/archive`, public. We recommend using **nginx**
or a similar simple web server.

However, the feature is in our backlog
[#28](https://github.com/KanoComputing/kano-package-system/issues/28).

## Configuration

As there can be several repositories present on a single system (you can run
`dr init` as many times as you like), you need to tell **dr** which one it
should use by default. Otherwise, we would have to type `--repo ~/example`
with every single command. There are two place where you set this up:

* either **system-wide** in the `/etc/dr.conf` file
* or **per-user** in the `~/.dr.conf`

Both files are simple **YAML** documents with the following format:

```yaml
default_repo: "example"

repositories:
  - name: "example"
    location: "/home/radek/example"
```