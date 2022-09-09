# Overview

Login happens as:
1. User initiates login from website, redirects to NEAR wallet
2. NEAR wallet generates keypair and redirects back to website generated keypair and NEAR account_id
3. Website javascript sends to backend:
  - `account_id`
  - `public key`
  - `signature` (account_id signed with private key)
4. Backend:
  - verifies `account_id` signature with public key
  - verifies public key via [NEAR RPC](https://docs.near.org/api/rpc/access-keys#view-access-key) to make sure the key is registered for the account_id
Session created

# Implementation

## Frontend
Javascript part is pretty the same as described in the [official near-js documentation](https://docs.near.org/tools/near-api-js/quick-reference).

[Example](https://github.com/near-rails-guide/near-rails-transaction-demo/blob/main/app/assets/javascripts/login.js.erb)
```javascript
  const keyStore = new nearApi.keyStores.BrowserLocalStorageKeyStore();
  const near = await nearApi.connect({keyStore, ...nearConfig});
  const walletConnection = new nearApi.WalletConnection(near);
  await new Promise(function(resolve) { setTimeout(resolve, 100) }) // near-api-js bug workaround
  const keyPair = await keyStore.getKey(nearConfig.networkId, accountId)

  if (keyPair && accountId)  return backendLogin(form, accountId, keyPair)

  form.onsubmit = async (e) => { // on login button click
    e.preventDefault()
    e.stopPropagation()
    if (!walletConnection.getAccountId()) return walletLogin()
    const keyPair = await keyStore.getKey(nearConfig.networkId, walletConnection.getAccountId())
    if (!keyPair) return walletLogin()

    backendLogin(form, walletConnection.getAccountId(), keyPair) // sign and port to backend
  }
```


## Backend
[backend part](https://github.com/near-rails-guide/near-rails-transaction-demo/blob/main/app/controllers/logins_controller.rb) verifies account_id signature and public key.
```ruby
  def create
    redirect_to login_path
    return unless params[:signature] && params[:public_key] && params[:account_id]

    signature = NearApi::Base58.decode(params[:signature])
    public_key = params[:public_key]
    account_id = params[:account_id]
    verify_key = Ed25519::VerifyKey.new(NearApi::Base58.decode(public_key))
    raise 'invalid signature' unless verify_key.verify(signature, account_id)

    key_response = NearApi::Api.new.view_access_key(NearApi::Key.new(account_id, public_key: public_key))
    raise 'missing key' if key_response['result']['permission'].blank?

    user = User.find_or_create_by!(account_id: account_id)
    sign_in(user)
  end
```


# DEMO

[NEAR rails demo app](https://github.com/near-rails-guide/near-rails-transaction-demo) has described flow implemented.
![login](images/login.gif)
