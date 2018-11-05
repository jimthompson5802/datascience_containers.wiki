## Security Groups
Current approach is to have docker assign a random port number to ports defined in the container instead of exposing the internal port number to outside of the container.  Given this approach there are two options to enable connectivity to the processes running in the container.

**Option 1**: Security Group that allows in-bound tcp traffic for all ports (0-65535).  

**Option 2**: Security Group that allows only in-bound ssh (port 22) traffic and use ssh dynamic tunneling for enabling connections to the docker assigned port numbers.

Approach taken for this work is **Option 2** because it limits the kinds of traffic allowed into the VM and provides an encrypted network connection.  Use of this method necessitates the use of a proxy function support the dynamic port tunneling.  This proxy function is provided by the [foxy-proxy extension in the Chrome browser](https://chrome.google.com/webstore/detail/foxyproxy-standard/gcknhkkoolaabfmlnjonogaaifnjlfnp?hl=en). The approach taken here is the [same one that AWS recommends for accessing various services on their EMR cluster](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-connect-master-node-proxy.html).

This is the [configuration file used for foxy-proxy](https://github.com/jimthompson5802/datascience_containers/blob/master/aws_config/foxyproxy-settings.xml).  The configuration parameters assume the `ssh` command is specifies dynamic port `8157`, e.g.
```
ssh ec2-user@<public ip address> \
   -D 8157
```


 

