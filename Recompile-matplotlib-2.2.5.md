This manual comes after error when running `python calibration.py` which is using `matplotlib` library. library for 2d graphs. 

the error is:
```shell
No module named _backend_gdk
```

`matplotlib` library is using backend GDK (GIMP Drawing Kit) which is part of `GTK+ 2` and `PyGTK`



to recompile the library:

## Verification commands for PyGTK

## 

## Patching before install
Here there are some options to install

### Option 1: Download, patch and install

```shell
# Descargar el source sin instalar
pip2 download --no-binary :all: matplotlib==2.2.5

# Extraer el tarball
tar xzf matplotlib-2.2.5.tar.gz
cd matplotlib-2.2.5

# Encontrar el archivo con el error
grep -r "tags = outline.tags" .

# Una vez encontrado el archivo, editalo y haz el cast explícito:
# tags = (char*)outline.tags + first;

# Instalar desde el directorio local
pip2 install .
```

### Option 2: Patching
first:
```shell
--- a/src/ft2font.cpp
+++ b/src/ft2font.cpp
@@ -XXX,X +XXX,X @@
-      tags = outline.tags + first;
+      tags = (char*)outline.tags + first;
```

then
```shell
cd matplotlib-2.2.5
patch -p1 < ../fix-fpermissive.patch
pip2 install .
```

### Option 3: Workaround with compilation flags
 
```shell
export CFLAGS="-fpermissive"
export CXXFLAGS="-fpermissive"
pip2 install --no-binary :all: matplotlib==2.2.5
```