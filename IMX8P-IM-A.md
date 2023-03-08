# 1. IMX8P-IM-A - Yocto 2.5

## 1.1 Flash image
* Ref: [Flash image](https://github.com/ASUS-IPC/ASUS-IPC/wiki/PE100A#flash-image)

## 1.2 Build image SOP
* Ref: [Build image SOP](https://github.com/ASUS-IPC/ASUS-IPC/wiki/PE100A#build-image-sop)

# 2. IMX8P-IM-A - Yocto 3.2

## 2.1 Flash image


## 2.2 Build image SOP
* **ASUS IMX8P-IM-A - Yocto 3.2 BSP build SOP**

1. **Create an Ubuntu machine environment**

    Using one of the following versions is recommended: 20.04

2. **Download Yocto source code from github** (https://github.com/ASUS-IPC/manifest)

    ````
    $ git config --global user.name "Your Name"
    $ git config --global user.email "Your Email"
    ````
    
    ````
    $ mkdir ~/bin (this step may not be needed if the bin folder already exists)
    ````
    ````
    $ curl https://commondatastorage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
    $ chmod a+x ~/bin/repo
    $ export PATH=~/bin:$PATH
    $ mkdir ~/asus-yocto-3.2
    $ cd ~/asus-yocto-3.2
    ````
    ````
    $ repo init -u https://github.com/ASUS-IPC/manifest.git -m $manifest_name
    ````
    Ex. for _asus-imx8p-im-a-5.10.9-2.0.14.xml_
    ````
    $ repo init -u https://github.com/ASUS-IPC/manifest.git -m asus-imx8p-im-a-5.10.9-2.0.14.xml
    $ repo sync -j4
    ````
