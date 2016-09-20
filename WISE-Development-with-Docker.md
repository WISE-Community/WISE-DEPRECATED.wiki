(this page is still under development...)

# First Time

1. Install Docker from https://www.docker.com. You don't need to sign up or pay to use with WISE.

2. Checkout WISE source code from GitHub
    ```
    ~ $ git clone https://github.com/WISE-Community/WISE.git WISEDevDocker
    Cloning into 'WISEDevDocker'...
    remote: Counting objects: 77163, done.
    remote: Compressing objects: 100% (416/416), done.
    remote: Total 77163 (delta 211), reused 0 (delta 0), pack-reused 76739
    Receiving objects: 100% (77163/77163), 255.68 MiB | 4.08 MiB/s, done.
    Resolving deltas: 100% (43355/433)
    ```

3. Start the wise-dev docker image

```
    ~ $ cd WISEDevDocker
    WISEDevDocker $ docker run --name wisedev -it -p 8080:8080 -v "$PWD":/usr/wise -w /usr/wise hirokiterashima/wise-dev-embedded bash -c "./wise.sh run"
```
# Starting WISE again