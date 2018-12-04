Pushing images to dockerhub.com
```
docker login

# create tag for docker hub
docker tag jpynb dsimages/jpynb

# push to docker hub
docker push dsimages/jpynb

docker logout

```

Pulling images from dochub.com and make them usable
```
docker pull dsimages/jpynb

#create short-cut tag to work with start_dss, stop_dss and launch_dss scripts
docker tag dsimages/jpynb jpynb
```
