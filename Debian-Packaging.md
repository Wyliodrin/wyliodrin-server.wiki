# What is this document about?

This document describes the building of wyliodrin-server into a Debian package. In this way it is way easier to install and update it via **dpkg** or **apt-get install**.

You can find more details about Debian packaging in the [Debian New Maintainers' Guide](https://www.debian.org/doc/manuals/maint-guide/index.en.html).



# Programs needed for development

Check [this link](https://www.debian.org/doc/manuals/maint-guide/start.en.html#needprogs) in order to find out what packages you will need for development. The most important package to install on your development system is the build-essential package. Once you try to install that, it will pull in other packages required to have a basic build environment. On the [UDOObuntu 2 RC1 (Ubuntu 14.04)](http://www.udoo.org/downloads/) image, almost all the packages are installed already, you will only need to install **fakeroot** in order to emulate being root.



# Steps in creating the wyliodrin-server deb

First of all, you need to clone the repository in a folder named **wyliodrin-server-X.Y**, where **X** is the version major and **Y** is the version minor. Then checkout to **vX.Y**.

Check [wyliodrin-server's releases](https://github.com/Wyliodrin/wyliodrin-server/releases).

```
git clone https://github.com/Wyliodrin/wyliodrin-server.git wyliodrin-server-3.21
cd wyliodrin-server-3.21
git checkout v3.21
```

> Note that on some distributions you will need to use the normal version scheme **X.Y.Z**, so you should name the wyliodrin-server directory **wyliodrin-server-3.21.0**

Next you will need to run **dh_make** in order to create the **debian** directory that will contains the package skeleton.

```
DEBFULLNAME="Razvan MATEI" EMAIL="matei.rm94@gmail.com" DEBEMAIL="matei.rm94@gmail.com" dh_make -e matei.rm94@gmail.com -c gpl2 --createorig -m
```

Now you should see the **debian** directory. You will not need all the files from this directory, so it safe to remove some of them. You can avoid running **dh_make** by creating the **debian** directory and moving the sources from **debian_sources/<board>** in the **debian** directory.

```
mkdir debian
mv debian_sources/<board>/* debian
```

Next, you will run **dpkg-buildpackage** in order to create the **deb** file.

```
dpkg-buildpackage -us -uc -j4
```

This command will create the **.deb**, **.tar.gz** and **.dsc** files the parent directory.



# Uploading the packages
In order to upload your packages on a server so they can get be retrieved via **apt-get**, follow this steps:

1. On your server (example: **http://wyliodrin.com/**), create this hierarchy of files:
  ```
  public
    debian
      udooneo
        dists
          trusty
            main
              binary-armhf
                Packages.gz
        packages
          wyliodrin-server-3.21
            wyliodrin-server_3.21-1.dsc
            wyliodrin-server_3.21-1.tar.gz
            wyliodrin-server_3.21-1_armhf.changes
            wyliodrin-server_3.21-1_armhf.deb
          ...
  ```

2. In order to create the **Packages.gz** compressed file, run:
  ```
  cd debian/udooneo
  dpkg-scanpackages packages /dev/null | gzip -9c > dists/trusty/main/binary-armhf/Packages.gz
  ```

3. Add this line to **/etc/apt/sources.list**:
  ```
  deb http://wyliodrin.com/public/debian/udooneo trusty main
  ```

For more information visit [Debian Repository HOWTO (Obsolete Documentation)](https://www.debian.org/doc/manuals/repository-howto/repository-howto).
