```
sudo apt-get install -y libssl-dev libacl1-dev liblz4-dev libfuse-dev fuse pkg-config
sudo apt-get install -y fakeroot build-essential git
sudo apt-get install -y zlib1g-dev libbz2-dev libncurses5-dev libreadline-dev liblzma-dev libsqlite3-dev

git clone https://github.com/pyinstaller/pyinstaller.git
cd pyinstaller
git checkout v3.1.1
cd bootloader
python ./waf all --no-lsb
cd ..
pip install -e .
```