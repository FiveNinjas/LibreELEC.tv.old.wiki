Start with pulling a fresh git where you can play around without breaking anything:

`git clone git://github.com/OpenELEC/OpenELEC.tv.git sometest`

Now you need to pull the branch you want to test into a tarball:

`nano mkpkg_xbmc-eden-pvr`

Edit line 23 to the repo you want to use.

> GIT_REPO="-b vdpau git://github.com/FernetMenta/xbmc.git"

Save and run the script:

`./mkpkg_xbmc-eden-pvr`

This will create two tarballs:

> xbmc-pvr-5481657.tar.xz

> xbmc-pvr-theme-Confluence-5481657.tar.xz

Now you have to put these on a webserver, so you can wget them later.

Then edit the **meta** files for both xbmc-pvr and xbmc-pvr-theme-Confluence:

`cd ..`

cd ..`

`nano packages/mediacenter/xbmc-pvr/meta`

`nano packages/mediacenter/xbmc-pvr-theme-Confluence/meta`

The part you need to edit is package version, and package url. Something like this:

> PKG_VERSION="**5481657**"

> PKG_REV="1"

> PKG_ARCH="any"

> PKG_LICENSE="GPL"

> PKG_SITE="http://www.xbmc.org"

> PKG_URL="**http://81.166.34.221/openelec/**$PKG_NAME-$PKG_VERSION.tar.xz"


Now you need to rename the patches.

`cd packages/mediacenter/xbmc-pvr/patches/`

`ls`

`./rename.sh <insertoldversionhere> 5481657`

Now you are ready to try to build. Go back to "sometest" and build with pvr:

`PROJECT=Generic ARCH=i386 PVR=yes make release`