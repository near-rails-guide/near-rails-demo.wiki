In term of NEAR protocol, smart contract call is a action in scope of [transaction](https://docs.near.org/api/rpc/transactions#send-transaction-await)
A single transaction might has one or more actions.
Beside smart contract call action there are actions like: `deploy contract`, `transfer`, `add key`, `create account`, `delete account`

In other words to call smart contract you need to create a transaction with `function_call` action.

[Ruby NEAR API details](https://github.com/near-rails-guide/near_api#transaction)

[Smart contract demo](https://github.com/near-rails-guide/near-rails-transaction-demo/blob/main/app/controllers/counters_controller.rb)
takes precompiled [counter example](https://examples.near.org/rust-counter) smart contract and calls it from ruby 

![login](images/smart_contract.gif)

