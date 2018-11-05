## Security Groups
Current approach is to have docker assign a random port number to ports defined in the container instead of exposing the internal port number to outside of the container.  Given this approach there are two options to enable connectivity to the processes running in the container.

**Option 1**: Security Group that allows in-bound tcp traffic for all ports (0-65535).  

**Option 2**: Security Group that allows only in-bound ssh (port 22) traffic and use ssh dynamic tunneling for enabling connections to the docker assigned port numbers.

Approach taken for this work is **Option 2** because it limits the kinds of traffic allowed into the VM and provides an encrypted network connection.  Use of this method necessitates the use of a proxy function support the dynamic port tunneling.  This proxy function is provided by the [foxy-proxy extension in the Chrome browser](https://chrome.google.com/webstore/detail/foxyproxy-standard/gcknhkkoolaabfmlnjonogaaifnjlfnp?hl=en)(https://github.com/jimthompson5802/datascience_containers/blob/master/proxy_config/foxyproxy-settings.xml) to allow browser connections to containers running in AWS.  


 

