
all install clean: builder/.core-patches
	make -C builder -f Makefile.arduino $@

latestmaster: downloadmaster install

latestupstream: downloadupstream install

downloadupstream: downloadmaster
	cd builder/lwip2-src; git checkout master

downloadmaster: download
	cd builder; git checkout master

download: builder/lwip2-src/README

builder/lwip2-src/README:
	git submodule update --init --recursive builder

# What this core changes in the builder: patches/builder.patch, and in lwIP: patches/lwip2-src.
# The builder applies the latter after its own.
builder/.core-patches: builder/lwip2-src/README
	patch -d builder -p1 < patches/builder.patch
	cp patches/lwip2-src/*.patch builder/patches/
	touch $@
