# NodeJS 

To install 

```
npm install spinodb
```

# GObject System (C/Vala/Python/GnomeJS/etc..)

Download the repository
```
git clone https://github.com/supercamel/spinodb
```
Build from source using meson
```
cd spinodb
meson --prefix=/usr builddir
ninja -C builddir
```
Finally, install
```
cd builddir && sudo meson install
```

# C++ 

Simply include the files under the cppsrc directory in your project. 