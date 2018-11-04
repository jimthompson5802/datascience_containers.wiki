On Mac, shared files from the host appear to be owned by the user running in the container on Mac.  On the other hand, on Linux the shared files appear to be owned by the user running the container, i.e., `ec2-user`.   This Stack Overflow [posting summarizes the issue](https://stackoverflow.com/questions/43097341/docker-on-macosx-does-not-translate-file-ownership-correctly-in-volumes).

Current approach to solve issue is to ensure uid and did of user running in container is the same as the AWS `ec2-user` id.  This is good enough for personal use, not sufficient for enterprise use.  This is an example Dockerfile code fragment illustrating work-around:
```
# specify run-time user
# make uid(500)/gid(500) match ec2-user on AWS
# on MacOS docker mask uid/gid in and out of container
RUN groupadd -g 500 ds_user && \
    useradd -u 500 -g 500 ds_user && \
    mkdir -p /home/ds_user && \
    chown ds_user:ds_user /home/ds_user && \
    mkdir /my_workarea && \
    chown ds_user:ds_user /my_workarea
``` 