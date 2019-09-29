SRC and VMS are docker container. Some steps you can fallow to debug are:

# ngrep and tcpdump

If a SRC or a VMS isn't sending or receiving data the first think you can do is verify if the data was really not sended.

ngrep is a tool to show all the out flow from a host.

* log at the SRC or VMS container using **docker exec -it <containername> sh**
* install ngrep and tcpdump
**apk add ngrep** and 
**apk add tcpdump**

* to list all package in use tcpdump
**tcpdump | egrep 5000** (this is the default port)

* to list all pácket out use ngrep
**ngrep -q '.' host 'vms or src ip' **

you can get the ip of a container using **ifconfig** inside de container or **docker inspct <containername>** or in the web app at the VMS list