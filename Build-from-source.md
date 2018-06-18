~~~sh
# Build instructions for openSUSE Leap 15

## Install requirements
sudo zypper in gtk2-devel vte2-devel gettext-tools

## Configure
./configure --prefix=/usr --sysconfdir=/etc/xdg

## Make
make

# Install
sudo make install
~~~