- Right now, CI runners must run from the forked repos, not from asgard/asgard. See [Pipelines for Merge Requests issue 23902](https://gitlab.com/gitlab-org/gitlab-ce/issues/23902)

# setting up a docker runner on fusiont5

### register the docker runner
```
docker run --rm -t -i -v /srv/gitlab-runner/config:/etc/gitlab-runner --name gitlab-runner --network host gitlab/gitlab-runner register \
  --non-interactive \
  --executor "docker" \
  --docker-image gitlab/gitlab-runner:latest \
  --url "https://code.ornl.gov/" \
  --registration-token "RUNNER-TOKEN" \
  --description "fusiont5-bgl-docker-runner" \
  --tag-list "docker,fusiont5,asgard" \
  --run-untagged \
  --locked="false"
```

### run the docker runner
```
docker run -d --name gitlab-runner --network host --restart always \              |12:01:51
   -v /srv/gitlab-runner/config:/etc/gitlab-runner \
   -v /var/run/docker.sock:/var/run/docker.sock \
   gitlab/gitlab-runner:latest
```

# installing the runner on fusiont5

### install docker
```
$ sudo apt update 
$ sudo apt install apt-transport-https ca-certificates curl software-properties-common
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
$ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"
$ sudo apt update
$ sudo apt-cache policy docker-ce
$ sudo apt install docker-ce
$ sudo systemctl status docker.service
$ docker ps
$ sudo usermod -aG docker userid
(logout / log back in)
$ docker ps
```

### install gitlab runners
want to install the runner provided by Gitlab, not from the default Ubuntu repositories
```
$ curl -L https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh | sudo bash
$ sudo cat > /etc/apt/preferences.d/pin-gitlab-runner.pref <<EOF\n Explanation: Prefer GitLab provid
ed packages over the Debian native ones\n Package: gitlab-runner\n Pin: origin packages.gitlab.com\n Pin-Priority: 1001\n EOF\nEOF
$ sudo apt install gitlab-runner
```