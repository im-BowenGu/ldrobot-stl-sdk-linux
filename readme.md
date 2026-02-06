# Instructions

Disclaimer: This project has been modified and includes pre-compiled binaries. The full source code is shipped with this distribution. Additional documentation can be found in `docs.MD`.

> This SDK is only applicable to the LiDAR products sold by Shenzhen LDROBOT Co., LTD. 

## step 1: Device Permission Settings

- You can use `ls -l /dev/` to view the radar mounted on the system  
> For example, if the radar is mounted on your system as `/dev/ttys0`, then:  
``` bash
sudo chmod 777 /dev/ttyS0
```

## step 2: build

``` bash
./auto_build.sh
```

## step 3: run
``` bash
./start_node.sh
```