## Full integration component contracts

n-chains, m-bridges

1) [Core Ampleforth protocol](https://github.com/ampleforth/uFragments) contracts deployed on the **base chain** (ethereum v1.0) - EXTERNAL

2) 3rd party Bridge contracts deployed on the **base chain and every satellite chain** (n-1 instances). - EXTERNAL
    * [Chain Bridge](https://github.com/ChainSafe/chainbridge-solidity)
    * Any BridgeY _(can be added)_

3) For every bridge, an instance of the AMPL-Bridge gateway contract is deployed on the **base chain** (m instances).
   * [AMPLChainBridgeGateway](https://github.com/ampleforth/ampl-bridge-solidity/blob/master/contracts/base-chain/bridge-gateways/AMPLChainBridgeGateway.sol)
   * AMPLBridgeYGateway _(can be added)_

4) For every bridge, an instance of the Bridge-XCAmple gateway contract is deployed **in every satellite chain** (m * n-1 instances).
   * [ChainBridgeXCAmpleGateway](https://github.com/ampleforth/ampl-bridge-solidity/blob/master/contracts/satellite-chain/bridge-gateways/ChainBridgeXCAmpleGateway.sol)
   * BridgeYXCAmpleGateway _(can be added)_

5) XC-Ample and XC-Controller contracts are deployed **in every satellite chain** (n-1 instances).
   * [XCAmple](https://github.com/ampleforth/ampl-bridge-solidity/blob/master/contracts/satellite-chain/xc-ampleforth/XCAmple.sol)
   * [XCAmpleController](https://github.com/ampleforth/ampl-bridge-solidity/blob/master/contracts/satellite-chain/xc-ampleforth/XCAmpleController.sol)

![ampl-bridge-arch](https://raw.githubusercontent.com/ampleforth/ampl-bridge-solidity/master/assets/ampl-bridge.png?token=ABPZMDR33TVTTVZV4DXETALAACR6W)