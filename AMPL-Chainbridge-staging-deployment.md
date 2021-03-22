1) Setup deployer key

```
# create keyfile
export KEYFILE=[Path to key file]
export PASSPHRASE=
```

2) Deploy AMPL contracts

```
# use existing deployment
yarn hardhat --network rinkebyBaseChain deploy:use_deployed \
  --ampleforth-deployment-yaml "https://raw.githubusercontent.com/ampleforth/uFragments-eth-integration/master/migrations/deployments/rinkeby-staging.yaml?token=ABPZMDWFRG2VQF4Y47CTA2DAMHWGW"

# create new deployment
yarn hardhat --network rinkebyBaseChain testnet:deploy:ampleforth \
  --keyfile $KEYFILE --passphrase $PASSPHRASE

yarn hardhat \
  --network goerliSatChain \
  deploy:ampleforth_xc \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --token-name "Goerli ChainBridge Ample" \
  --token-symbol "GOERLI-CB-AMPL" \
  --base-chain-network rinkebyBaseChain

yarn hardhat \
  --network bscTestnetSatChain \
  deploy:ampleforth_xc \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --token-name "BSC ChainBridge Ample" \
  --token-symbol "BSC-CB-AMPL" \
  --base-chain-network rinkebyBaseChain
```

3) Deploy Chain bridge contracts and connections

```
yarn hardhat --network rinkebyBaseChain deploy:chain_bridge:base_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --chain-id 1 \
  --relayers "[\"0x70C76Fa963F2d6D06BB9c640Ab843C96Bd48c590\"]" \
  --relayer-threshold 1 \
  --fee 0 \
  --expiry 1000

yarn hardhat --network goerliSatChain deploy:chain_bridge:satellite_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --chain-id 10 \
  --relayers "[\"0x70C76Fa963F2d6D06BB9c640Ab843C96Bd48c590\"]" \
  --relayer-threshold 1 \
  --fee 0 \
  --expiry 1000

yarn hardhat --network bscTestnetSatChain deploy:chain_bridge:satellite_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --chain-id 11 \
  --relayers "[\"0x70C76Fa963F2d6D06BB9c640Ab843C96Bd48c590\"]" \
  --relayer-threshold 1 \
  --fee 0 \
  --expiry 1000

```

4. Generate the chain-bridge config file required to run relayers

```
# the following command generates the chain-bridge config-staging.json
yarn hardhat config:chain_bridge \
  --networks "[\"rinkebyBaseChain\",\"goerliSatChain\", \"bscTestnetSatChain\"]" \
  --relayer-address "0x70C76Fa963F2d6D06BB9c640Ab843C96Bd48c590"

chainbridge --config config-staging.json
```

5. Inspect state

```
# prints ampl state
yarn hardhat info:ampl \
  --networks "[\"rinkebyBaseChain\",\"goerliSatChain\", \"bscTestnetSatChain\"]"

# prints ampl balances across chains
yarn hardhat info:ampl:balance \
  --networks "[\"rinkebyBaseChain\",\"goerliSatChain\", \"bscTestnetSatChain\"]" \
  --wallet "0x3b2b9EfdaE5291F3Bb9C7e6508C7e67534511585"

# prints bridge state
yarn hardhat info:chain_bridge \
  --networks "[\"rinkebyBaseChain\",\"goerliSatChain\", \"bscTestnetSatChain\"]"
```


6. Cross-chain transactions

```
yarn hardhat --network rinkebyBaseChain testnet:rebase:base_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --rebase-perc 10

# report rebase from base-chain to satellite-chains
yarn hardhat --network rinkebyBaseChain report_rebase:base_chain \
  --satellite-chain-networks "[\"goerliSatChain\", \"bscTestnetSatChain\"]" \
  --keyfile $KEYFILE --passphrase $PASSPHRASE

# wait for relayer to report rebase execute rebase on satellite chains
yarn hardhat rebase:satellite_chain \
  --networks "[\"goerliSatChain\", \"bscTestnetSatChain\"]" \
  --keyfile $KEYFILE --passphrase $PASSPHRASE


# cross-chain transfer from base to satellite
yarn hardhat --network rinkebyBaseChain xc_transfer \
  --target-chain-network goerliSatChain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --recipient-address "0x3b2b9EfdaE5291F3Bb9C7e6508C7e67534511585" \
  --amount 100

```