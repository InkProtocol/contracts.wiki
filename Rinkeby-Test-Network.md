Ink Protocol is deployed to the [Rinkeby Test Network](https://rinkeby.etherscan.io). You may test your interactions with the protocol there and even request free test `XNK` from the contract.

### Smart Contract

<table align="center">
  <tr>
    <td><b>Name</b></td>
    <td>TestnetInkProtocol</td>
  </tr>
  <tr>
    <td><b>Address</b></td>
    <td><a href="https://rinkeby.etherscan.io/address/0xb03b5ad79e59dc60974021059c85d3bc397c8eda" target="_blank">0xB03b5ad79e59dc60974021059C85D3BC397C8EDa</a></td>
  </tr>
  <tr>
    <td><b>ERC20 Name</b></td>
    <td>Ink Protocol (Testnet)</td>
  </tr>
  <tr>
    <td><b>ERC20 Symbol</b></td>
    <td>TESTXNK</td>
  </tr>
  <tr>
    <td></td>
    <td><a href="https://rinkeby.etherscan.io/address/0xb03b5ad79e59dc60974021059c85d3bc397c8eda#code">Source Code</a></td>
  </tr>
  <tr>
    <td></td>
    <td><a href="https://rinkeby.etherscan.io/api?module=contract&action=getabi&address=0xb03b5ad79e59dc60974021059c85d3bc397c8eda">Contract ABI</a></td>
  </tr>
</table>

## Requesting `TESTXNK` tokens

To receive `TESTXNK` tokens, simply call the `requestTestXNK()` function on the contract (limited to 1 request per minute). You will receive `1,000 TESTXNK` per call.

```solidity
function requestTestXNK() public returns (bool) {
  require(xnkDistributions[msg.sender] < now - 1 minutes);
  xnkDistributions[msg.sender] = now;

  balances[msg.sender] = balances[msg.sender].add(distributionAmount);

  Transfer(this, msg.sender, distributionAmount);
}
```