### ewsdocker/debian-eclipse-cpp

**Eclipse IDE with C++ Development Tools (CDT) in a Debian image.**  

Now with support for
+ **Eclipse Photon R** 
+ **Eclipse Oxygen 3a**  

____  

<table>
  <tr>
    <th colspan="3">NOTE</th>
  </tr>
  <tr>
    <td colspan="3"><b>ewsdocker/debian-eclipse-cpp</b> is designed to be used on a Linux system configured to support <b>Docker</b> <i>user namespace</i>s.<br><br>  
    <b>Refer to <a href="https://github.com/ewsdocker/ewsdocker.github.io/wiki/UserNS-Overview">ewsdocker Containers and Docker User Namespaces</a></b> for an overview and information about running on a host without <b>Docker</b> <i>user namespace</i>s.
    &nbsp;&nbsp;</td>
  </tr>
</table>  

____  

**Continue to [Quick Start](https://github.com/ewsdocker/debian-eclipse-cpp/wiki/QuickStart)** to install, customize and run **ewsdocker/debian-eclipse-cpp** !
____  

**About the size of the image**  

The main design specifications of the <b>ewsdocker</b> desktop application images are:  
<ol>
 <li>Provide the same desktop experience as the user would have on a full application installation on a host desktop (including desktop menu interface, audio, video, multimedia, ...);</li>
 <li>Install the latest release directly from the software vendor's repository, or a certified mirror, reducing dependencies on host operating system implementations of the application;</li>
 <li>Leverage <b>Docker</b> container capabilities to 
 <ol type="a">
  <li>provide isolation of the <b>Docker</b> container applications from the <b>Docker</b> host;</li>
 <li>provide persistence of application settings between <b>docker run</b> commands, and between future releases, allowing fast container deletion and re-creation; and</li><li>quickly perform container replications, container updates, and recovery from software malfunction/corruption.</li></ol></ol>

Most of the <b>ewsdocker</b> desktop application images are based on the latest <b>Debian</b> docker image, since fewer problems have been encountered when implementing the desktop applications on that platform.  
<br>
Obviously, these <b>Docker</b> images tend to be rather large compared to most <b>Docker</b> images. It may take a bit longer to download, but the convenience of having the application in a <b>docker image</b> is worth the small, (usually) one time investment in download time.

____  

**Continue to [Quick Start](https://github.com/ewsdocker/debian-eclipse-cpp/wiki/QuickStart)** to install, customize and run **ewsdocker/debian-eclipse-cpp** !  

____  
**Current Release Versions.** 
 
<ul>
<table border=1>
  <thead>
    <tr>
      <th>Branch</th>
      <th>Label</th>
      <th>Tag</th>
      <th>Version</th>
      <th>Eclipse</th>
      <th>debian</th>
    </tr>
  </thead>
  <tbody>
    <tr><th colspan=6>&nbsp;&nbsp;</th></tr>
    <tr>
      <th><b>photon</b></th>
      <th>photon-edge</th>
      <th>photon-9.5.2</th>
      <th>9.5.2</th>
      <th>Photon R</th>
      <th>9.5</th>
    </tr>
    <tr>
      <th><b>photon</b></th>
      <th>photon-9.5.1</th>
      <th>photon-9.5.1</th>
      <th>9.5.1</th>
      <th>Photon R</th>
      <th>9.5</th>
    </tr>
    <tr>
      <th><b>photon</b></th>
      <th>photon-9.5.0</th>
      <th>photon-9.5.0</th>
      <th>9.5.0</th>
      <th>Photon R</th>
      <th>9.5</th>
    </tr>
    <tr><th colspan=6>&nbsp;&nbsp;</th></tr>
    <tr>
      <th><b>oxygen</b></th>
      <th>oxygen-edge</th>
      <th>oxygen-9.5.2</th>
      <th>9.5.1</th>
      <th>Oxygen 3a</th>
      <th>9.5</th>
    </tr>
    <tr>
      <th><b>oxygen</b></th>
      <th>oxygen-9.5.1</th>
      <th>oxygen-9.5.1</th>
      <th>9.5.1</th>
      <th>Oxygen 3a</th>
      <th>9.5</th>
    </tr>
    <tr>
      <th><b>oxygen</b></th>
      <th>oxygen-9.5.0</th>
      <th>oxygen-9.5.0</th>
      <th>9.5.0</th>
      <th>Oxygen 3a</th>
      <th>9.5</th>
    </tr>
    <tr><th colspan=6>&nbsp;</th></tr>
  </tbody>
</table>  
</ul>  

____  

**Find out more about Docker Tags on the [Docker Tags](https://github.com/ewsdocker/debian-eclipse-cpp/wiki/DockerTags) Wiki page** !

____  

[NEXT&nbsp;&nbsp;==>  Quick Start](https://github.com/ewsdocker/debian-eclipse-cpp/wiki/QuickStart)  
