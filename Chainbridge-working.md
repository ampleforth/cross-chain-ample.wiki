## Chainbridge Setup

The chain bridge contracts ([Bridge.sol](https://github.com/ChainSafe/chainbridge-solidity/blob/master/contracts/Bridge.sol), [GenericHandler.sol](https://github.com/ChainSafe/chainbridge-solidity/blob/master/contracts/handlers/GenericHandler.sol) ..) are deployed on all of the connected chains. The [off chain relayer](https://github.com/chainSafe/chainbridge) is configured to listen to `Deposit` events from these contracts and relays them to other chains.

Each instance of `Bridge.sol` deployed on a particular chain is created with a `chainID` (_This is not to be confused with the blockchain's chainID_). The `chainID` is an identifier at the chain bridge system level and can be set by the Bridge admin at the time of contract deployment. It's used by the offchain relayer to keep track of messages between chains (`sourceChainID` and `destinationChainID`). 

When a user triggers a cross-chain transaction through chain bridge, they invoke [Bridge.deposit](https://github.com/ChainSafe/chainbridge-solidity/blob/master/contracts/Bridge.sol#L311) with a `destinaitonChainID`, `resourceID` and `data` (data contains the transaction information abi encoded and packed).

The [Bridge](https://github.com/ChainSafe/chainbridge-solidity/blob/master/contracts/Bridge.sol) contract is pre-configured by the Bridge administrator to map all deposits with a particular `resourceID` to the invoke a specific contract and function selector on transaction initiation and completion. In our case we've preconfigured the bridge as follows:

| resourceID  |  chain  |  initiation  | completion  |
|---|---|---|---|
| reportRebaseResourceID  | base-chain  | [AMPLChainBridgeGateway](https://github.com/ampleforth/cross-chain-ample/blob/master/contracts/base-chain/bridge-gateways/AMPLChainBridgeGateway.sol) `validateRebaseReport`  | -  |
| reportRebaseResourceID  | satellite-chain  | -  | [ChainBridgeXCAmpleGateway](https://github.com/ampleforth/cross-chain-ample/blob/master/contracts/satellite-chain/bridge-gateways/ChainBridgeXCAmpleGateway.sol) `reportRebase ` |
| transferResourceID  | base-chain  |  [AMPLChainBridgeGateway](https://github.com/ampleforth/cross-chain-ample/blob/master/contracts/base-chain/bridge-gateways/AMPLChainBridgeGateway.sol) `validateAndLock` |  [AMPLChainBridgeGateway](https://github.com/ampleforth/cross-chain-ample/blob/master/contracts/base-chain/bridge-gateways/AMPLChainBridgeGateway.sol) `unlock` |
| transferResourceID  | satellite-chain  |  [ChainBridgeXCAmpleGateway](https://github.com/ampleforth/cross-chain-ample/blob/master/contracts/satellite-chain/bridge-gateways/ChainBridgeXCAmpleGateway.sol) `validateAndBurn` |  [ChainBridgeXCAmpleGateway](https://github.com/ampleforth/cross-chain-ample/blob/master/contracts/satellite-chain/bridge-gateways/ChainBridgeXCAmpleGateway.sol) `mint` |


## Data packing

The data packing logic can be found as part of the [SDK](https://github.com/ampleforth/cross-chain-ample/blob/master/sdk/chain_bridge.js#L79).

```js
const createGenericDepositData = (hexMetaData) => {
  if (hexMetaData === null) {
    return '0x' + toHex(0, 32).substr(2);
  }
  const hexMetaDataLength = hexMetaData.substr(2).length / 2;
  return '0x' + toHex(hexMetaDataLength, 32).substr(2) + hexMetaData.substr(2);
};

const packXCRebaseData = (epoch, totalSupply) => {
  return createGenericDepositData(
    AbiCoder.encode(['uint256', 'uint256'], [epoch, totalSupply]),
  );
};

const packXCTransferData = (depositor, recipient, amount, totalSupply) => {
  return createGenericDepositData(
    AbiCoder.encode(
      ['address', 'address', 'uint256', 'uint256'],
      [depositor, recipient, amount, totalSupply],
    ),
  );
};
```

## Report Rebase

It can be triggered by any user on the base chain (ethereum). 

User invokes `Bridge.deposit` with:
* `reportRebaseResourceID`
* `destinationChainID`
* `data`: The current `epoch` and `totalSupply` abi encoded and packed. 

The `validateRebaseReport` function performs a data integrity check if the reported rebase information (epoch and supply) as part of the `deposit` transaction is the same as the current value on chain. If successful it emits a `Deposit` event which relayers pick up and transmit to the satellite chain.

**NOTE:** For a n-way bridge between a base chain and n-1 sat chains. `reportRebase` needs to be triggered n-1 times with every `destinationChainID`. The [ChainBridgeBatchRebaseReport](https://github.com/ampleforth/cross-chain-ample/blob/master/contracts/_utilities/ChainBridgeBatchRebaseReport.sol) utility performs this in 1 transaction. 

On the satellite chain the `reportRebase` function updates the new `totalSupply` and `epoch` on the `XCAmpleController` contract, after which `rebase` can be executed on the sat chain.

### Execution flow

> _**BaseChain (initiation):**_ 
>
> user -> Bridge.deposit(destinationChainID, transferResourceID, data) -> 
> GenericHandler.deposit ->
> AMPLChainBridgeGateway.validateRebaseReport
>
> _**SatelliteChain (completion):**_ 
>
> relayer -> Bridge.executeProposal(chainID, data, resourceID) -> 
> GenericHandler.deposit ->
> ChainBridgeXCAmpleGateway.reportRebase ->
> XCAmpleController.reportRebase


## Transfer

It can be triggered by any user on either the base chain (ethereum) or any satellite chain. 

User invokes `Bridge.deposit` with:
* `transferResourceID`
* `destinationChainID`
* `data`: The `depositor`, `recipient` `amount` and `totalSupply` abi encoded and packed. 

### Execution flow

> _**BaseChain (initiation):**_ 
>
> user -> approves TokenVault contract
>
> user -> Bridge.deposit(destinationChainID, transferResourceID, data) -> 
> GenericHandler.deposit ->
> AMPLChainBridgeGateway.validateAndLock ->
> TokenVault.lock
>
> _**SatelliteChain (completion):**_ 
>
> relayer -> Bridge.executeProposal(chainID, data, resourceID) -> 
> GenericHandler.deposit ->
> ChainBridgeXCAmpleGateway.mint ->
> XCAmpleController.mint ->
> XCAmple.mint


> _**SatelliteChain (initiation):**_ 
>
> user -> approves XCAmpleController contract
>
> user -> Bridge.deposit(destinationChainID, transferResourceID, data) -> 
> GenericHandler.deposit ->
> ChainBridgeXCAmpleGateway.validateAndBurn ->
> XCAmpleController.burn ->
> XCAmple.burn
>
> _**BaseChain (completion):**_ 
>
> relayer -> Bridge.executeProposal(chainID, data, resourceID) -> 
> GenericHandler.deposit ->
> AMPLChainBridgeGateway.unlock ->
> TokenVault.unlock