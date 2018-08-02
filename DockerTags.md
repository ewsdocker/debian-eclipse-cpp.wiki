### Docker Tags
____

The following table shows the relationship between the **Git Branch** name, **Git Version**, **Docker Tag** name, **Eclipse IDE** version and **openjre** version:  

<ul>
<table>
  <thead>
    <tr>
      <th>Git Branch</th>
      <th>Eclipse IDE</th>
      <th>Git Tag</th>
      <th>Docker Tag</th>
    </tr>
  </thead>
  <tbody>
    <tr><th colspan=4>&nbsp;&nbsp;</th></tr>
    <tr>
      <td><b>photon</b></td>
      <td>Photon R</td>
      <td>9.5.1</td>
      <td><b>photon-edge</b></td>
    </tr>
    <tr>
      <td><b>photon</b></td>
      <td>Photon R</td>
      <td>9.5.0</td>
      <td><b>photon-9.5.0</b></td>
    </tr>
    <tr><th colspan=4>&nbsp;&nbsp;</th></tr>
    <tr>
      <td><b>oxygen</b></td>
      <td>Oxygen 3a</td>
      <td>9.5.1</td>
      <td><b>oxygen-edge</b></td>
    </tr>
    <tr>
      <td><b>oxygen</b></td>
      <td>Oxygen 3a</td>
      <td>9.5.0</td>
      <td><b>oxygen-9.5.0</b></td>
    </tr>
    <tr><th colspan=4>&nbsp;</th></tr>
  </tbody>
</table>  
</ul>  

____  

### About Docker Tags  

**docker pull** will pull the **latest** image by default. Since there is never a **latest**, the pull will fail.  

The **docker pull** command must include an existing tag from the table above.

The _photon-edge_ and _oxygen-edge_ **docker tag**s, if they exist, are the latest development tags for _photon_ and _oxygen_, respectively, and should not be considered usable.  

____  
[Command Line Interface&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-eclipse-cpp/wiki/CommandLineInterface)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Home](https://github.com/ewsdocker/debian-eclipse-cpp/wiki)  

