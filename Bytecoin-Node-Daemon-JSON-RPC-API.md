## Service location

By default, Bytecoin Node Service (`bytecoind `, Node Daemon) is bound only to `127.0.0.1` (`localhost`) interface, so can be accessed only from the same computer it runs on. This is done to reduce number of external attack vectors. bytecoind itself has access to only public information, but it sometimes runs in the same process with walletd, which has access to wallet keys. To bind to all interfaces, use `--bytecoind-bind-address=0.0.0.0:8081` command line argument (specifying port is mandatory).

To make a JSON PRC request to the `bytecoind ` you should make an HTTP POST request to an entry point:
```
http://<ip>:<port>/json_rpc
```
where:
* `<ip>` is IPv4 address of `bytecoind ` service. If the service is on local machine, use `127.0.0.1` instead of `localhost`.
* `<port>` is TCP port of `bytecoind `. By default the service is bound to `8081`.

### Curl template

```
curl -s -u <user>:<pass> -X POST http://<ip>:<port>/json_rpc -H 'Content-Type: application/json-rpc' -d '{"jsonrpc": "2.0", "id": "<id>", "method": "<method>", "params": {<params>}}'
```

## Methods

### Getting information about blockchain

| Method             | Description                                                 |
|--------------------|-------------------------------------------------------------|
| `get_status`       | Returns status of `bytecoind`.                              |
| `sync_blocks`      | Gets blockchain blocks for walletd and block explorer sync. |
| `sync_mem_pool`    | Gets difference to transaction pool.                        |
| `check_send_proof` | Checks validity of send proof.                              |

### Creating transactions

| Method               | Description                                                           |
| -------------------- | ----------------------------------------------------------------------|
| `get_random_outputs` | Is used by `walletd` to get mix-ins when building transaction.        |
| `send_transaction`   | Adds transaction to pool. Usually should be called through `walletd`. |

### Mining (new version)

| Method               | Description                    |
| -------------------- | -------------------------------|
| `get_currency_id`    | Returns hash of genesis block. |
| `get_block_template` | Gets block for mining.         |
| `submit_block`       | Submits mined block.           |

### Mining (legacy version)

| Method                   | Description                    |
|--------------------------|--------------------------------|
| `getcurrencyid`          | Returns hash of genesis block. |
| `getblocktemplate`       | Gets block for mining.         |
| `submitblock`            | Submits mined block.           |
| `getlastblockheader`     | Gets last block header.        |
| `getblockheaderbyhash`   | Gets block header by hash.     |
| `getblockheaderbyheight` | Gets block header by height. Warning: This legacy method starts counting from `1`, so if you set height to `5000`, you will get header with height `4999`. |