An authorized agent is an account that has authority to create, update, and end transactions, as well as leave feedback on another account's behalf. This is very useful when an user's account is managed by a wallet, payment, or marketplace app. That said app could have created the account for the user and authorized themselves or the user account could have authorized the app himself.

There are 3 functions on the contract that have to do with agent authorizations:

```solidity
function authorize(address _agent) external;
function deauthorize(address _agent) external;
function authorizedBy(address _account) public view returns (bool);
```