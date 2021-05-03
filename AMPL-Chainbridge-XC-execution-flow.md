## XC Transfer

### Base chain to Satellite chain

1) User approves `TokenVault` contract on ethereum for the transfer `amount`

2) User initiates `Bridge.deposit` with `destinationChainID`, `resourceID` and `data`
   * User sets the `destinationChainID` 
   * `resourceID` is predetermined based on the setup (`resourceID` maps the user's deposit to the `AMPLChainBridgeGateway`)
   * `data` is the abi encoded `depositorAddress`, `recipientAddress`, `amount` and `globalAMPLSupply`

  ```
  const createGenericDepositData = (hexMetaData) => {
    if (hexMetaData === null) {
      return '0x' + toHex(0, 32).substr(2);
    }
    const hexMetaDataLength = hexMetaData.substr(2).length / 2;
    return '0x' + toHex(hexMetaDataLength, 32).substr(2) + hexMetaData.substr(2);
  };

  const packXCTransferData = (depositor, recipient, amount, globalAMPLSupply) => {
    return createGenericDepositData(
      AbiCoder.encode(
        ['address', 'address', 'uint256', 'uint256'],
        [depositor, recipient, amount, globalAMPLSupply],
      ),
    );
  };
  ```

3) `Bridge.deposit` -> `GenerichHandler.deposit` -> `AMPLChainBridgeGateway.validateAndLock`

`GenericHandler` validates if wallet triggering the function is the same as the `depositorAddress` in the packed data. This helps prevent a mom attack. 

#### Mom 
`UserA` approves the vault to transfer 10 AMPL. Before `UserA` initiates the deposit `UserB` with UserA's address in the packed data thus transferring UserA's tokens to a UserB controller tokens in the destination chain. The generic handler checks if the `depositorAddress` in the packed data is the same as the `msg.sender`, thus preventing UserB from stealing UserA's funds. [1](https://github.com/ChainSafe/chainbridge-solidity/issues/207), [2](https://github.com/ChainSafe/chainbridge-solidity/pull/210)

#### Incorrect supply
The `AMPLChainBridgeGateway` validates if the `globalAMPLSupply` in the packed data is the same as the current value on-chain, thus ensuring that the user isn't able to print excess tokens on the destination chain.


4) `GenericHandler` emits `Deposit` log which is reported to the destination chain by the relayers


5) On the destination chain `Bridge.executeProposal` triggers `ChainBridgeXCAmpleGateway.mint` which mints `XCAmple` tokens to the `recipient` wallet.