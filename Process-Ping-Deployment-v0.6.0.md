The process can be deployed by dropping the [dsf-bpe-process-ping-0.6.0.jar](https://github.com/highmed/highmed-processes/releases/download/v0.6.0/dsf-bpe-process-ping-0.6.0.jar) into the the DSF BPE folder `/opt/bpe/process`. The release notes of the process version 0.6.0 can be found [here](https://github.com/highmed/highmed-processes/releases/tag/v0.6.0).


## Prerequisites

- There are no prerequisites for the ping process.


## Deployment

- Add the [dsf-bpe-process-ping-0.6.0.jar](https://github.com/highmed/highmed-processes/releases/download/v0.6.0/dsf-bpe-process-ping-0.6.0.jar) to the DSF BPE folder `/opt/bpe/process`. Make sure the jar is readable by the bpe user or group, for example by setting the permissions executing:  
    ```
    sudo chown root:bpe dsf-bpe-process-ping-0.6.0.jar
    sudo chmod 440 dsf-bpe-process-ping-0.6.0.jar

    ```
