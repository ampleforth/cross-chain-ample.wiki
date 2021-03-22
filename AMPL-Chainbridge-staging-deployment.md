1) Setup deployer key

```
# create keyfile
export KEYFILE=[Path to key file]
export PASSPHRASE=
```

2) Deploy AMPL contracts

```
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

yarn hardhat \
  --network avaTestnetSatChain \
  deploy:ampleforth_xc \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --token-name "Avalanche ChainBridge Ample" \
  --token-symbol "AVA-CB-AMPL" \
  --base-chain-network rinkebyBaseChain
```

3) Deploy Chain bridge contracts and connections

```
yarn hardhat --network rinkebyBaseChain deploy:chain_bridge:base_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --chain-id 251 \
  --relayers "[\"0x70c76fa963f2d6d06bb9c640ab843c96bd48c590\"]" \
  --relayer-threshold 1 \
  --fee 0 \
  --expiry 1000

yarn hardhat --network goerliSatChain deploy:chain_bridge:satellite_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --chain-id 252 \
  --relayers "[\"0x70c76fa963f2d6d06bb9c640ab843c96bd48c590\"]" \
  --relayer-threshold 1 \
  --fee 0 \
  --expiry 1000

yarn hardhat --network bscTestnetSatChain deploy:chain_bridge:satellite_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --chain-id 252 \
  --relayers "[\"0x70c76fa963f2d6d06bb9c640ab843c96bd48c590\"]" \
  --relayer-threshold 1 \
  --fee 0 \
  --expiry 1000

yarn hardhat --network avaTestnetSatChain deploy:chain_bridge:satellite_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --chain-id 252 \
  --relayers "[\"0x70c76fa963f2d6d06bb9c640ab843c96bd48c590\"]" \
  --relayer-threshold 1 \
  --fee 0 \
  --expiry 1000
```

4. Generate the chain-bridge config file required to run relayers

```
# the following command generates the chain-bridge config-staging.json
yarn hardhat config:chain_bridge \
  --networks "[\"rinkebyBaseChain\",\"goerliSatChain\", \"bscTestnetSatChain\"]" \
  --relayer-address "0x70c76fa963f2d6d06bb9c640ab843c96bd48c590"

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