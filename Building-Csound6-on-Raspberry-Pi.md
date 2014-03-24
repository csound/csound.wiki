Building Csound6 on the Raspberry Pi (Raspbian Wheezy)

Preliminary step:
sudo apt-get build-dep csound

If you get the following error:
E: You must put some 'source' URIs in your sources.list
then add the following line to /etc/apt/sources.list:
deb-src http://mirrordirector.raspbian.org/raspbian/ wheezy main contrib non-free rpi
(This can be done with nano)


1. cd ~
2. mkdir csound
3. cd csound
4. git clone git://git.code.sf.net/p/csound/csound6-git csound6
5. mkdir cs6make
6. cd cs6make
7. cmake ../csound6 -DBUILD_CSOUND_AC=OFF  (this will not build CsoundAC, that gave me errors)
8. make -j6
9. sudo make install
10. sudo ldconfig

If you want to use the csnd6 Python library, add the following line to .bashrc:
export PYTHONPATH=/usr/local/lib
