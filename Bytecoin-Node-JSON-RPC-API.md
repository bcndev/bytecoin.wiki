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
curl -X POST http://<ip>:<port>/json_rpc -H 'Content-Type: application/json-rpc' -d '{"jsonrpc": "2.0", "id": "<id>", "method": "<method>", "params": {<params>}}'
```

## Methods

### Getting information about blockchain

| Method               | Description                                                |
| -------------------- | ---------------------------------------------------------- |
| `get_status`         | Return status of `bytecoind`.                              |
| `sync_blocks`        | Get blockchain blocks for walletd and block explorer sync. |
| `sync_mem_pool`      | Get difference to transaction pool.                        |
| `check_send_proof`   | Check validity of send proof.                              |

### Creating transactions

| Method               | Description                                                          |
| -------------------- | -------------------------------------------------------------------- |
| `get_random_outputs` | Used by `walletd` to get mix-ins when building transaction.          |
| `send_transaction`   | Add transaction to pool. Usually should be called through `walletd`. |

### Mining (new version)

| Method               | Description                                                         |
| -------------------- | ------------------------------------------------------------------- |
| `get_currency_id`    | Return hash of genesis block.                                       |
| `get_block_template` | Get block for mining.                                               |
| `submit_block`       | Submit mined block.                                                 |

### Mining (legacy version)

| Method             | Description                                                         |
| ------------------ | ------------------------------------------------------------------- |
| `getcurrencyid`    | Return hash of genesis block.                                       |
| `getblocktemplate` | Get block for mining.                                               |
| `submitblock`      | Submit mined block.                                                 |