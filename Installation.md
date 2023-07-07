# Install dependence 
## 1. libcoraza-nginx
1. clone the repository
```bash
https://github.com/potats0/coraza.git
```
2. Build the source && Installation
```bash
cd coraza
./build.sh
./configure
make
sudo make install
```

libcoraza.so will be installed at `/usr/local/lib`

## 2. Coreruleset
coreruleset is an opensource waf rules.
1. clone the repository

`git clone https://github.com/coreruleset/coreruleset`

## 3. lua-resty-coraza
```bash
opm get potats0/lua-resty-coraza
```