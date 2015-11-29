## What is genesis file

Genesis file is a database file containing Genesis Block. It contains all the transactions from the Ether sale, and when a user inputs it into the client, it represents their decision to join the network under its terms: it is the first step to consensus.

Genesis files for Frontier and Morten testnets are available [here](/ethereum/pyethapp/tree/develop/pyethapp/genesisdata) 

You can select which genesis to load by specifying `profile` parameter on pyethapp startup:

    pyethapp --profile morden run


## Custom genesis

Default pyethapp configuration is located in `~/.config/pyethapp/`

    INFO:app        using data in path=/home/marcin/.config/pyethapp
    INFO:config     loading config path=/home/marcin/.config/pyethapp

It is possible to load custom genesis allocation in pyethapp. There are two options to do that:

1. Create custom `config.yaml` and use option `-C` / `--Config`. It is recommended to change data directory (`-d` / `--data-dir`) as well using non-standard genesis.

```console
$ pyethapp -C ~/.config/pyethapp2/ -d ~/.config/pyethapp2/ run 
```

2. Use configuration option `-c` and pass genesis as json string using `eth.genesis` option.

```console
$ pyethapp -d ~/.config/pyethapp2/ -c eth.genesis='{"nonce":"0x0000000000000042","difficulty":"0x400000000","mixhash":"0x0000000000000000000000000000000000000000000000000000000000000000","coinbase":"0x0000000000000000000000000000000000000000","timestamp":"0x00","parentHash":"0x0000000000000000000000000000000000000000000000000000000000000000","extraData":"0x11bbe8db4e347b4e8c937c1c8370e4b5ed33adb3db69cbdb7a38e1e50b1b82fa","gasLimit":"0x1388","alloc":{"3282791d6fd713f1e94f4bfd565eaa78b3a0599d":{"balance":"1337000000000000000000"},"17961d633bcf20a7b029a7d94b7df4da2ec5427f":{"balance":"229427000000000000000"}}}' run

```

NOTE: Refer [Configuring)(https://github.com/ethereum/pyethapp/wiki/Configuring-and-Logging) for more details on custom configuration. 

You can load custom genesis allocation in pyethapp using the configuration. To do that you can specify `-C` to load custom configuration instead of default one located in `~/.config/pyethapp/config.yaml`. It is recommended to use different data-dir (set `-d`) when using custom configuration instead of default one `~/.config/pyethapp/`






You can simply modify the genesis block before config is loaded using `update_config_from_genesis_json` function. Example:

    from ethereum import blocks
    from ethereum.config import Env
    from pyethapp.config import update_config_from_genesis_json
    import pyethapp.config as konfig

    alloc = {'1' * 40: {'wei': 1},      # wei
             '2' * 40: {'balance': 2},  # balance
             '3' * 20: {'balance': 3},  # 20 bytes
             }
    config = dict(eth=dict(genesis=dict(alloc=alloc)))
    konfig.update_config_with_defaults(config, {'eth': {'block': blocks.default_config}})

    # Load genesis config
    update_config_from_genesis_json(config, config['eth']['genesis'])