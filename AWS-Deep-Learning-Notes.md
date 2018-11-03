## AWS Deep learning AMI
Deep Learning Base AMI (Amazon Linux) Version 12.0 (ami-094a8df7b15678100)
https://aws.amazon.com/machine-learning/amis/

## CUDA Docker Containers
```
docker pull nvidia/cuda:9.0-base-centos7
docker pull nvidia/cuda:9.0-cudnn7-devel-centos7
```

## NVIDIA
Docker Hub:  https://hub.docker.com/r/nvidia/cuda/

Overview of Nvidia Docker: https://github.com/NVIDIA/nvidia-docker

CUDA Image Dockerfile Source: https://gitlab.com/nvidia/cuda

CUDA Sample Source: https://github.com/NVIDIA/cuda-samples

### nvidia-docker2
```
# install extensions
# Install nvidia-docker2 and reload the Docker daemon configuration
sudo yum install -y nvidia-docker2
sudo pkill -SIGHUP dockerd

# Test nvidia-smi with the latest official CUDA image
docker run --runtime=nvidia --rm nvidia/cuda:9.0-base nvidia-smi
```

**Note:** `docker` and `nvidia-docker2` already part of AWS Deep Learning AMI v12.0.

Enable [docker-compose to run nvidia-docker runtime](https://stackoverflow.com/questions/47465696/how-do-i-specify-nvidia-runtime-from-docker-compose-yml) by updating `docker`'s configuration file (`/etc/docker/daemon.json`): `"default-runtime":"nvidia"` .  After modification restart docker service: `sudo service docker restart`.

## TensorFlow GPU support required
https://www.tensorflow.org/install/gpu

## Known Issues:
* Chrome browser freezes during training run.  Appears to be a [known issue](https://forums.fast.ai/t/jupyter-notebook-dies-freezes-during-training/2651).  Work-arounds: reduce verbosity of messages generated during training, use Safari browser, or using another [tool for the progress bar](https://github.com/keras-team/keras/issues/4880).