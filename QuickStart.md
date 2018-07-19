## Quick Start

The information on this page has been tailored to get the **ewsdocker/debian-eclipse-cpp** container built as simply as possible.  

____  

### Downloading ewsdocker/debian-eclipse-cpp (optional)

<ul>  

Although downloading the **ewsdocer/debian-eclipse-cpp** docker _image_ to the local docker _host_ is not required (it will be loaded automatically on the first run), it can be useful to pre-load the docker _image_ so there is no waiting when the need for the docker _container_ arises.  

    docker pull ewsdocker/debian-eclipse-cpp

will download the **latest** version to the docker _host_.  The following command

    docker pull ewsdocker/debian-eclipse-cpp:1.0.0  

will download the **1.0.0** version of the docker _image_, and the command  
  
      docker pull ewsdocker/debian-eclipse-cpp:edge  
  
will download the **edge** version to the docker _host_.  

</ul>  

____  

#### Installing ewsdocker/debian-eclipse-cpp  
<ul>  
The following <b>Docker</b> command will install <b>ewsdocker/debian-eclipse-cpp</b> and setup the host interface structures.  This procedure needs to be performed <i>once</i> for each release of <b>ewsdocker/debian-eclipse-cpp</b>.

    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-eclipse-cpp:/root \
               --name=debian-eclipse-cpp-1.0.0 \
           ewsdocker/debian-eclipse-cpp:1.0.0 lms-setup  

</ul>  

____  

#### Starting the ewsdocker/debian-eclipse-cpp container  

Following the installation, an application desktop file will be installed in the <b>~/.local/share/applications</b> folder on the docker host, and a link to execute the <b>Docker</b> run statement in the <i>Programming</i> or <i>Other</i> desktop menu catagory.  

Also, the container can be started manually by running the <b>debian-eclipse-cpp docker run</b> file (<i>debian-eclipse-cpp-1.0.0</i>) in the <b>~/.local/bin</b> folder:  

    ~/.local/bin/debian-eclipse-cpp-1.0.0  

The file contains a <b>bash</b> command script:  

    docker run -e DISPLAY=unix${DISPLAY} \
           -v /tmp/.X11-unix:/tmp/.X11-unix \
           -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
           -v /etc/localtime:/etc/localtime:ro \
           -v ${HOME}/.config/docker/eclipse/cpp:/root \
           -v /media/dev-2018/git/ewsdocker:/project \
           -v /media/dev-2018:/source \
           -v /media/dev-2018/workspace-cpp:/workspace \
           --name=debian-eclipse-cpp-1.0.0 \
       ewsdocker/debian-eclipse-cpp:1.0.0  

The default location of this file is <b>~/.local/bin/debian-eclipse-cpp-1.0.0</b>. It should be modified to personalize the final volumes: <i>/poject</i>, <i>/workspace</i> and <i>/source</i>.  

 ____  

### Displaying the container _version_ information.
<ul>  

The following command 

    docker run --rm ewsdocker/debian-eclipse-cpp:1.0.0 lms-version  

will display the image build information.  The output should look something like:

    ewsdocker/debian-eclipse-cpp:1.0.0 (eclipse-cpp-oxygen-3a), 2018-07-19 @ 21:33:03
    ewsdocker/debian-openjre:0.1.4 (debian-base-gui:3.0.9, OpenJDK-8-JRE), 2018-07-14 @ 19:28:32
    ewsdocker/debian-base-gui:3.0.9 (debian-base:3.0.9), 2018-07-14 @ 19:19:00
    ewsdocker/debian-base:3.0.9 (debian-9.4), 2018-07-14 @ 19:10:00
    Debian v. 9.4  

</ul>  

____  
[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-eclipse-cpp/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Command-line Interface](https://github.com/ewsdocker/debian-eclipse-cpp/wiki/CommandLineInterface)  
