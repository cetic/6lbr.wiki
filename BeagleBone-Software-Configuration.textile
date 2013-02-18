6LBR on the Beaglebone should work with any Linux distribution, but it has been extensively tested with Angstrom distribution, which is a debian-like operating system optimized for small platform like the Beaglebone. We provide several ways to get started with 6LBR :

* Method 1: Install 6LBR on an existing Angstrom image following the instructions on this page. This supposes that you already have an existing installation of Angstrom on an SD card, or that you would like to install one from the official Angstrom repository. In any case, refer to the "*Beaglebone Documentation*":http://beagleboard.org/static/beaglebone/latest/README.htm and "*Angstrom Documentation*":http://downloads.angstrom-distribution.org/demo/beaglebone/ for information on how to install Angstrom on Beaglebone.
* Method 2: Use *The Instant Border Router* a full SD Card image based on Angstrom already with 6LBR already pre-installed

h2. Manual Installation using .ipk packages

6LBR can be installed using .ipk packages. You can either build the packages yourself, or download the .ipk file hosted on the 6LBR project website.

h3. Download packaged binaries

Download the 6lbr package on the RPI if you have not build it yourself:
<pre>wget ........cetic-6lbr-1.0-0_armv7a.ipk</pre>

h3. Dependencies

If you intent to use the tap-bridging mode, you need the bridge-utils package :
<pre>opkg install bridge-utils</pre>

h3. Installation procedure

* Install it :
<pre>opkg install cetic-6lbr-1.0-0_armv7a.ipk </pre>
* Update the [[6lbr-conf|configuration files]] as needed
* Start the daemon
<pre>/etc/init.d/6lbr start</pre>

h2. Binaries and package creation from sources

If you would rather build the packages yourself,

# On your Beaglebone, obtain the latest version of 6LBR:
<pre>
git clone https://github.com/cetic/6lbr
cd 6lbr
</pre>
# In 6lbr source directory, do the following commands :
<pre>
make all_native
make tools
</pre>
# Install it directly
<pre>
make install
</pre>
# Or build an .ipk package
<pre>
make ipk
</pre>
# The new .ipk package should be created 

h2. Instant Border Router (coming soon)

TODO
