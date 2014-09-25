No package yet. You may need to upgrade and update.

wrk needs openssl dev package and gcc/dev stack.

What follows is brief instructions on how to install wrk on Linux.

#Ubuntu/Debian (clean box)

```bash
sudo apt-get install build-essential
sudo apt-get install libssl-dev
sudo apt-get install git
git clone https://github.com/wg/wrk.git
cd wrk
make
# the output of `make` is the wrk executable, so let's put that somewhere in your PATH
sudo cp wrk /usr/local/bin
```

Installs the build tools, open ssl dev libs (including headers), and git. Then uses git to download wrk and build.


#CentOS / RedHat / Fedora

```bash
sudo  yum groupinstall 'Development Tools'
sudo yum install  openssl-devel
sudo yum install  git
git clone https://github.com/wg/wrk.git
cd wrk
make
# the output of `make` is the wrk executable, so let's put that somewhere in your PATH
sudo cp wrk /somewhere/in/your/PATH
```


Installs the build tools, open ssl dev libs (including headers), and git. Then uses git to download wrk and build.