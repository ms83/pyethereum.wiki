## What is genesis file

Genesis file is a database file containing Genesis Block. It contains all the transactions from the Ether sale, and when a user inputs it into the client, it represents their decision to join the network under its terms: it is the first step to consensus.

Genesis files for Frontier, Olympic and Morten testnets are available [here](/ethereum/pyethapp/tree/develop/pyethapp/genesisdata) 

You can select which genesis to load by specifying `profile` parameter on pyethapp startup:

    pyethapp --profile morden run

## Custom genesis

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
