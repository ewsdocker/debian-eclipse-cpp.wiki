### Bleeding-edge Testing  

The _bleeding-edge_ development tags **photon-edge** and **oxygen-edge** are the next **Docker** tag release(s).  This means that, during its lifetime, the **edge** source will undergo many modifications before it becomes useful.  

For the _very brave_, if an _edge_ tag is available, the following  instructions will download, rename and install the _edge_ version.  

Good luck.  Please remember that just because it is named **9.5.2** does **not** mean that it is no longer bleeding-**edge**. Don't expect it to work.

**ewsdocker/debian-eclipse-cpp:photon-edge**  
<ul>

**photon-edge** is the **Docker** tag for the **GitHub** development version, and future **Docker** release tag, **9.5.2**.

    docker pull ewsdocker/debian-eclipse-cpp:photon-edge
    docker tag ewsdocker/debian-eclipse-cpp:photon-edge ewsdocker/debian-eclipse-cpp:photon-9.5.2
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-eclipse-cpp-photon-9.5.2:/root \
               --name=debian-eclipse-cpp-photon-9.5.2 \
           ewsdocker/debian-eclipse-cpp:photon-9.5.2 lms-setup  

optional step (clean up the **docker images**):

    docker rmi ewsdocker/debian-eclipse-cpp:photon-edge  

To create and run the container, run **Eclipse CDT photon-9.5.2** from the _Programming_ category of any desktop menu, or the following should work from the command-line:

    ~/.local/bin/debian-eclipse-cpp:photon-9.5.2  

</ul>  

**ewsdocker/debian-eclipse-cpp:oxygen-edge**  
<ul>

**oxygen-edge** is the development **Docker** tag for the **GitHub** development version, and future **Docker** release tag, **9.5.2**.

    docker pull ewsdocker/debian-eclipse-cpp:oxygen-edge
    docker tag ewsdocker/debian-eclipse-cpp:oxygen-edge ewsdocker/debian-eclipse-cpp:oxygen-9.5.2
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-eclipse-cpp-oxygen-9.5.2:/root \
               --name=debian-eclipse-cpp-oxygen-9.5.2 \
           ewsdocker/debian-eclipse-cpp:oxygen-9.5.2 lms-setup  

optional step (clean up the **docker images**):

    docker rmi ewsdocker/debian-eclipse-cpp:oxygen-edge  

To create and run the container, run **Eclipse CDT oxygen-9.5.2** from the _Programming_ category of any desktop menu, or the following should work from the command-line:

    ~/.local/bin/debian-eclipse-cpp:oxygen-9.5.2  

</ul>  

____  

[Quick Start&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-eclipse-cpp/wiki/QuickStart)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Command-line Interface](https://github.com/ewsdocker/debian-eclipse-cpp/wiki/CommandLineInterface)  
