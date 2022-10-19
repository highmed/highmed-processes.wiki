The release notes of the ping process plugin can be found [here](https://github.com/highmed/highmed-processes/releases/tag/v0.7.0).


## Prerequisites

- There are no prerequisites for deployment of the ping process plugin.


## Deployment

- Add the ping process plugin [dsf-bpe-process-ping-0.7.0.jar](https://github.com/highmed/highmed-processes/releases/download/v0.7.0/dsf-bpe-process-ping-0.7.0.jar) to the DSF BPE folder `/opt/bpe/process`. Make sure the jar is readable by the bpe user or group, for example by setting the permissions using the commands:  

    ```
    sudo chown root:bpe dsf-bpe-process-ping-0.7.0.jar
    sudo chmod 440 dsf-bpe-process-ping-0.7.0.jar
    ```
- Restart the DSF BPE to deploy the process plugin.

## Configuration
See [Ping Process Configuration](Process-Ping-Configuration-v0.7.0) for optional configuration parameters.