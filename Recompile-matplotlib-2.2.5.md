This manual comes after error when running `python calibration.py` which is using `matplotlib` library. library for 2d graphs. 

the error is:
```shell
No module named _backend_gdk
```

`matplotlib` library is using backend GDK (GIMP Drawing Kit) which is part of `GTK+ 2` and `PyGTK` - PyGTK (GTK+ 2) is old and is not maintained anymore.

## Dependencies of GTK+2

* pygtk - Binding of python to GTK+ 2
* pygobject - necessary dependency
* pycairo - Common dependency

## Check if installed on slackware

on command line

```shell
> ls /var/log/packages/ | grep -i gtk
```

on python program
```shell
python2 -c "import gtk; print gtk.gtk_version"
```

## Use of GTKAgg as UI backend

### In python

```python
import matplotlib
matplotlib.use('GTKAgg')
import matplotlib.pyplot as plt
```

### Locate backend filename path

```python
python2 -c "import matplotlib; print matplotlib.matplotlib_fname()"
```

then edit that file to contain
```shell
backend: GTKAgg
```

### As environment variable

```shell
export MPLBACKEND=GTKAgg
python2 calibration.py
```

## Verify `matplotlib` has backend compiled correctly

```shell
# Watch all available backends of matplotlib
python2 -c "import matplotlib.backends; import os; print os.listdir(os.path.dirname(matplotlib.backends.__file__))"

# Look for backend GDK
python2 -c "import matplotlib.backends.backend_gdk; print 'GDK backend OK'"
``` 

to recompile the library:

## Verification commands for PyGTK

```shell
python2 -c "import gtk; print gtk.gtk_version"
python2 -c "import gtk.glade; print 'Glade OK'"
```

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