## What is genesis file

Genesis file is a database file containing Genesis Block. It contains all the transactions from the Ether sale, and when a user inputs it into the client, it represents their decision to join the network under its terms: it is the first step to consensus.

Genesis files for Frontier and Morten testnets are available [here](/ethereum/pyethapp/tree/develop/pyethapp/genesisdata) 

You can select which genesis to load by specifying `profile` parameter on pyethapp startup:

    pyethapp --profile morden run


## Custom genesis

It is possible to load custom genesis allocation in pyethapp. To do that you have to run pyethapp with your custom configuration instead of default one located in `~/.config/pyethapp/`

    INFO:app        using data in path=/home/marcin/.config/pyethapp
    INFO:config     loading config path=/home/marcin/.config/pyethapp


There are three options to load custom config file. In the first and second approach you have to prepare custom config file that contain genesis. It might look like:

    ```console
    accounts:
      privkeys_hex: [482580fe05668c54ed16708d17481cf6546be6faca24d4b80919a6ef5ed95c92]
    node: {privkey_hex: 7c4a6bc6367dd0cfe27848a1da86ac4f0c5f947f4eefb857ed58728147778d89}
    eth:
      genesis: {
          "nonce": "0x0000000000000042",
          "difficulty": "0x400000000",
          "mixhash": "0x0000000000000000000000000000000000000000000000000000000000000000",
          "coinbase": "0x0000000000000000000000000000000000000000",
          "timestamp": "0x00",
          "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
          "extraData": "0x11bbe8db4e347b4e8c937c1c8370e4b5ed33adb3db69cbdb7a38e1e50b1b82fa",
          "gasLimit": "0x1388",
          "alloc": {
            "3282791d6fd713f1e94f4bfd565eaa78b3a0599d": {
            "balance": "1337000000000000000000"
          },
            "17961d633bcf20a7b029a7d94b7df4da2ec5427f": {
            "balance": "229427000000000000000"
          }
        }
      }
    ```


1. To load custom config file use `-C` / `--Config`:
   ```console
    $ pyethapp -C ~/.config/pyethapp/myconfig.yaml run 
    ```

2. You can also pass directory with your custom config file using option `-C` / `--Config`. It is recommended to change data directory (`-d` / `--data-dir`) as well using non-standard config.

    ```console
    $ pyethapp -C ~/.config/pyethapp2/ -d ~/.config/pyethapp2/ run 
    ```




3. Use configuration option `-c` and pass genesis as a json string using `eth.genesis` option.

```console
$ pyethapp -d ~/.config/pyethapp2/ -c eth.genesis='{"nonce":"0x0000000000000042","difficulty":"0x400000000","mixhash":"0x0000000000000000000000000000000000000000000000000000000000000000","coinbase":"0x0000000000000000000000000000000000000000","timestamp":"0x00","parentHash":"0x0000000000000000000000000000000000000000000000000000000000000000","extraData":"0x11bbe8db4e347b4e8c937c1c8370e4b5ed33adb3db69cbdb7a38e1e50b1b82fa","gasLimit":"0x1388","alloc":{"3282791d6fd713f1e94f4bfd565eaa78b3a0599d":{"balance":"1337000000000000000000"},"17961d633bcf20a7b029a7d94b7df4da2ec5427f":{"balance":"229427000000000000000"}}}' run

```

NOTE: Refer [Configuring](https://github.com/ethereum/pyethapp/wiki/Configuring-and-Logging) for more details on custom configuration. 



