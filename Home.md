# Config the external directory link unlink tool
By default, the distribution comes with a tools directory which contains the hard link unlink tool. Put it under [your user home]/rdpro/tools for MacOS. For Windows, the default location is C:/bin/rdpro/tools/linkd.exe.  If you want a different location different location for the unlink tools, config it through the [your user home]/rdpro.properties file. 
An example content of the property file:
> pathToUnlinkDirExecutable=s:/bin/rdpro/tools/linkd.exe

# Road Map
* Enhance to remove empty directories under the root only. This tool will become like a "Empty Directory Removal" tool. 
* Provide a "All" option when prompted to confirm removing a directory or file in the popup dialog. 
