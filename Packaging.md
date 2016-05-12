# Building 6LBR packages

If you would like to build the packages yourself :

### install devscripts packages

<pre>
sudo apt-get install devscripts
</pre>

### Update the changelog

<pre>
cd examples/6lbr
dch -i
</pre>

### Build the .deb package

<pre>
cd examples/6lbr
debuild -us -uc
</pre>

Got get a cup of coffee... When done, your .deb file will be available in `examples/`

Use the generated .deb to install and distribute on your other devices. This allows you to package your own customized version of 6lbr!