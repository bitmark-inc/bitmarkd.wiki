
# Configuring recorderd

## Base Section

`M.data_directory`: All keys and logs should be relative to this directory

`M.pidfile` (optional): The pid file of recorderd.

`M.chain`: the chain of the network for peer connections.

`M.threads` (optional, default = number of CPUs): Number of background hashing threads.

## `M.peering` Section

`public_key` and `private_key`: Required keys to construct secure connections with bitmarkd.

`connect`: The **bitmarkd** nodes to connect to. The settings should correspond to the [proof section](#Mproofing-Section-optional) of **bitmarkd**.

## `M.logging` Section

The configuration is similar to that of [bitmarkd logging]().

The configurable modules are `main`, `proofer-N`, `submitter-N`, `subscriber-N` (N is in the range [1..m] if there are m threads). 