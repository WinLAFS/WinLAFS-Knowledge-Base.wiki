# To do list for the installer

## possible flavors
##dev
All in one Big installer double (Dessert island build) for both win32/win64 including compiler (Physeter)
##use
###  
Big installer double (Dessert island build) for both win32/win64 (whale) (45mb zipped)
### or
Big installer single (Dessert island build) for win32 (dolphin) (23mb zipped)
### and
Big installer single(Dessert island build) for win64 (orca) (23mb zipped)

### else

small installer double (web down loader) for both win32/win64 (shoehorn) (10mb zipped)

## Whale family:

### Pro:
faster installation
dessert island possibility if something goes wrong (unexpected downloads)

### con:
size


## shoehorn:

### Pro:
size

(can hide the Whale family for support)

### con:
installation and download need longer (transport of 15 versus 1 file)
(people like to hear and see the slave still works for them, 
but not too much information, how about some humming output ?)

[dependencies list for the Whale family](http://winlafs.github.io/WinLAFS-Knowledge-Base/index.html)

##Physeter:
###Pro:
toolbox for developer:
(example refresh EGGs)

###con:
way too much for user

-------------------

####Discussion what is needed for shoehorn:
* script for the installer nsis/pynsist
* start and test script for the thahoe-installer (.bat ?)
* integration of python is installers business
* we need the right _auto_deps.py 
[ https://github.com/WinLAFS/WinLAFS-FirstAidKit-v1.10.0a this is for the prototype using 1.10.0 ]

* setuptools for older python versions ? (versus download https://bootstrap.pypa.io/ez_setup.py)
* script for the installer (grid in a box (solitaire) preconfiguration) (webgui link) (ftpgui link)

obsoletes:
----------------------
 (only for 1.10.0 tests pre installation of)
* (Twisted-13.0.0. and pywin32-217.)
[this point is obsolete because of the _auto_deps.py in the WinLAFS-FirstAidKit-v1.10.0a ]
-----------------------
* self compiled  pyOpenSSL-0.13.1-1.0.2a-win32-py2.7.egg (with newest SSL) (test the egg !)
* and            pyOpenSSL-0.13.1-1.0.2a-win64-py2.7.egg (with newest SSL) (install test partially executed)
[this point is obsolete because it is now download able at
https://tahoe-lafs.org/source/tahoe-lafs/deps/tahoe-lafs-dep-eggs/README.html ]

* or ready egenix.EGGs 
(actual versions nr.0.13.8 is incompatible with the install script, the compatible is to old)
[ it is still usable the actual version must be renamed to
 pyOpenSSL-0.13.1-py2.7-win32.egg
 pyOpenSSL-0.13.1-py2.7-win64.egg ]
-------------------------