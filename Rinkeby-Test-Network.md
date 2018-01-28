Ink Protocol is deployed to the [Rinkeby Test Network](https://rinkeby.etherscan.io). You may test your interactions with the protocol there and even request free test `XNK` from the contract.

### Smart Contract

<table align="center">
  <tr>
    <td><b>Name</b></td>
    <td>TestnetInkProtocol</td>
  </tr>
  <tr>
    <td><b>Address</b></td>
    <td><a href="https://rinkeby.etherscan.io/address/0x01acb24bafe64af21aab64776844c4e3035bb376" target="_blank">0x01aCB24bafE64af21AAb64776844c4E3035BB376</a></td>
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
    <td><a href="https://rinkeby.etherscan.io/address/0x01acb24bafe64af21aab64776844c4e3035bb376#code">Source Code</a></td>
  </tr>
  <tr>
    <td></td>
    <td><a href="https://rinkeby.etherscan.io/api?module=contract&action=getabi&address=0x01acb24bafe64af21aab64776844c4e3035bb376">Contract ABI</a></td>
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