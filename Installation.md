<h1>Introduction</h1>
neap is very easy to install. No compilation, just download the latest release, unpack it, copy the neap executable to your preferred location, and off you go...

<h1>Install Manually</h1>
<h2>Dependencies</h2>
neap depends on Python and Python's Xlib and GTK modules. If you already have a working Python installation, you usually also have those two modules. Check your OS documentation on how to install Python.
<h2>Getting the sources</h2>
Download the latest neap tarball:
 wget 'http://neap.googlecode.com/files/neap-<LATEST-RELEASE>.tar.gz'
 tar xvf neap-<LATEST-RELEASE>.tar.gz
Or simply go to the Downloads Section and select the first item.

<h2>Copy the necessary files</h2>
The previous step created a directory neap-<LATEST-RELEASE>. Enter this directory and copy the file neap to a location that is listed in your $PATH, e.g. /usr/local/bin/.
If you haven't encountered any errors, then YIPPIE! neap has been installed successfully.

<h1>Automatic Installation</h1>
On some flavors of Linux, you can use the distribution's package manager to install neap.
<h2>OpenSUSE</h2>
Open a terminal and enter:
```
zypper ar -r http://download.opensuse.org/repositories/X11:/Utilities/openSUSE_11.3/X11:Utilities.repo
zypper install neap
```
Note that you may need to adjust the OpenSUSE version number accordingly.

<h2>Arch Linux</h2>
Open a terminal and enter:
```
yaourt -S neap
```

<h1>Running neap</h1>
Execute `neap` to start neap.
<br />Don't forget to configure your copy of neap

<h2>Autorun neap in Openbox</h2>
Add the following line to your Openbox config file $HOME/.config/openbox/autostart.sh
```
 (sleep 2s && neap) &
```
Restart Openbox.

<h2>Autorun neap in Fluxbox</h2>
Add the following line to your Fluxbox config file $HOME/.fluxbox/startup
```
 (sleep 2s && neap) &
```
Restart Fluxbox.

<h2>Autorun neap in Gnome</h2>
Go to System > Preferences > Sessions. Click on "Add". Type neap in the command textbox. Save and restart Gnome.

<h1>Any Problems?</h1>
If you encounter any problems, use the [issue tracker](https://github.com/vzxwco/neap/issues) or write an email to <a href="mailto:vzxwco@gmail.com">vzxwco@gmail.com</a>