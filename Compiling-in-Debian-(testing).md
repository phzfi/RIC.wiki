### Install git

    sudo apt-get install git

### Install golang and set GOPATH

    sudo apt-get install golang
    echo 'export GOPATH=$HOME/go' >> ~/.bashrc
    source ~/.bashrc

### Install magickwand and Compile imagick with webp support

    sudo apt-get install libmagickwand-dev
    cd /tmp
    mkdir imagemagick
    cd imagemagick
    sudo apt-get build-dep imagemagick
    sudo apt-get install libwebp-dev devscripts
    apt-get source imagemagick
    cd imagemagick-*
    debuild -uc -us
    sudo dpkg -i ../*magick*.deb

instructions copied from:
http://askubuntu.com/questions/251950/imagemagick-convert-cant-convert-to-webp/251954#251954

### Go get neccessary repositories

    go get github.com/phzfi/RIC
    go get github.com/joonazan/imagick/imagick
    go get gopkg.in/tylerb/graceful.v1

### Run tests

    cd ~/go/src/github.com/phzfi/RIC
    go test ./...


This page may be missing things but at least it outlines how to get RIC to actually compile with webp support.

It doesn't matter wether you go get the repositories before or after compiling imagick. You can also run RIC/scripts/setup.sh before compiling imagick if you wish to.

Actually this process should be included in the setup.sh