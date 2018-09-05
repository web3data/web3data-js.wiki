## Contents
[Getting Started](#getting-started)
<br/>&nbsp;&nbsp;[Installation](#installation)
<br/>&nbsp;&nbsp;[Usage](#usage)
<br/>[Web3data-js API](#web3data-js-api)
<br/>&nbsp;&nbsp;[Web3data](#web3data)
<br/>&nbsp;&nbsp;[Blockchains](#blockchains)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;[.blockchains()](#blockchains-1)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;[.blockchains(blockchainId/slug)](#blockchainsblockchainidslug)
<br/>&nbsp;&nbsp;[Addresses](#addresses)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;[.Address(hash)](#addresshash)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;[.addresses()](#addresses-1)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;[.addresses(hash)](#addresseshash)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[.info()](#info)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[.stats()](#stats)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[.transactions()](#transactions)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[.transactions(txhash)](#transactionstxhash)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[.logs()](#logs)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[.logs(logHash)](#logsloghash)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[.messages()](#messages)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[.messages(messageHash)](#messagesmessagehash)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[.tokens()](#tokens)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[.tokens(tokenHash)](#tokenstokenhash)
<br/>&nbsp;&nbsp;[Modifiers](#modifiers)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;[Filters](#filters)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[.filter(filterOptions)](#filterfilteroptions)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;[Pagination](#pagination)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[.limit(n)](#limitn-or-sizen)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[.offset(index)](#offsetindex-or-pageindex)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[.orderBy(fieldName)](#orderbyfieldname)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[.direction(dir)](#directiondir)
<br/>&nbsp;&nbsp;[Websockets](#websockets)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;[.websockets()](#websockets-1)
<br/>&nbsp;&nbsp;&nbsp;&nbsp;[.websockets(options)](#websocketsoptions)

## Getting Started
### Installation
### Usage
## Web3data-js API
#### web3data
`Web3data(configObject)`
The `web3data` object provides all methods.
##### Parameters
- `configObject` | Type: `Object` - An object that contains configurations options
  - `apiKey` | Type: `String` - Authorized api key, user based
  - `blockchainId` | Type: `Object`  - The blockchain id referencing the blockchain with which the user wishes to interact
##### Returns
- `Web3data` instance
##### Example
```js
import Web3data from 'web3data-js'
let config = {
	'apiKey': 't_42e84016b2f18a5a40592292843cb4de',
	'blockchainId': '1c9c969065fcd1cf ' // or 'slug': 'ethereum-mainnet'
}
const web3data = new Web3data(config)
```
---
### Blockchains

#### .blockchains()
`web3data.blockchains()`
##### Parameters
- None
##### Returns
- Type: `Array` - An array containing a list of currently indexed blockchain data objects. (More details below[link])
##### Example
```js
let blockchains = web3data.blockchains()
console.log(blockchains)
/* --- Returns --- */
[
	{
		"blockchainId": "k9j7d...",
		"config": {...},
		.
		.
		.
	},
	{...},
	{...}
]
```

#### .blockchains(blockchainId/slug)
`web3data.blockchains(blockchainId /* or slug */)`
##### Parameters
- `blockchainId` | Type: `String` - The perdetermined ID corresponding to a blockchain and network
or
- `slug` | Type: `String` - The human readable name corresponding to a blockchain and network
##### Returns
- Type: `Object` - An object containing data pertaining to the specified blockchain:
	- `blockchainId`  | Type: `String` - The predetermined ID corresponding to a blockchain and network
	- `config` 
	    - `icon`  | Type: `String` - The URL of the blockchain's logo
	    - `color`   | Type: `String` - The hex value referring to the blockchain's primary brand color
	    - `website` | Type: `String` - The URL of the blockchain's main website
	    - `decimals` | Type: `Int` - The number of significant digits, per smart contract definition 
	    - `unit` | Type: `String` - The name of the smallest denomination of a token
	    - `utility` | Type: `String` - The name of the unit of computation, based proof of work systems
	    - `token` | Type: `` - The name of the payment medium of a network
	    - `ethAddress` | Type: `String` - The address of the smart contract on Ethereum that is used for inter-chain communication
	- `consensus` | Type: `String` - The type of consensus mechanism employed by the network // TODO: List possible values
	- `name` | Type: `String` - The name of the blockchain
	- `network` | Type: `String` - The name of the network within the given blockchain
	- `type` | Type: `String` - The type of network. Ex. production: `mainnet` vs development: `testnet`
	- `slug` | Type: `String` - The human readable name corresponding to a blockchain and network
	- `admin` | Type: `String` - Returns true if the `x-amberdata-api-key` is the owner of the blockchain

##### Example
```js
let blockchains = web3data.blockchains("1c9c969065fcd1cf")
console.log(blockchains)

/* --- Returns --- */
{
    "blockchainId": "1c9c969065fcd1cf",
    "config": {
      "icon": "https://s3.us-east-2.amazonaws.com/amberdata-public/images/ethereum_logo_mainnet.svg",
      "color": "#222222",
      "website": "https://ethereum.org/",
      "decimals": 18,
      "unit": "wei",
      "utility": "gas",
      "token": "Ether",
      "ethAddress": ""
    },
    "consensus": "PoW",
    "name": "Ethereum",
    "network": "Mainnet",
    "type": "mainnet",
    "slug": "ethereum-mainnet",
    "admin": false
  }
```
---

### Addresses
Methods to retrieve address statistics and general information.

#### .Address(hash)
`web3data.Address(hash)`
Constructs an address object. Provided to allow reuse when working with a frequently used address. For instance, a contract address used by a dApp.
##### Modifiers 
- None
##### Parameters
- `hash` | Type: `String` - The address hash
##### Returns
- Type: `Object` - An address object
##### Example
```js
let address = new web3data.Address("0x407d73d...")

// All method calls a 'address' will pertain to the previously specfied address
let transactions = address.transactions()
let info = address.info()
// etc...
```
---
#### .addresses()
`web3data.addresses()`
Retrieves paginated list of addresses in a blockchain.
##### Modifiers 
- None
##### Parameters
- None
##### Returns
- Type: `Array` - An array of  address objects
##### Example
```js
let addresses = web3data.addresses()
console.log(addresses) /* ??? */
```
#### .addresses(hash)
`web3data.addresses(hash)`
Retrieves data pertaining to the specified address (invokes `.info()` under the hood). Can be chained with other methods as shown below. 
##### Parameters
- `hash` | Type: `String` - The address hash
##### Returns
- Type: `Object` - An object containing data pertaining to the specified address.
##### Example
```js
let addresses = web3data.addresses("0x407d73d...")
console.log(addresses)
/* --- Returns --- */
// Result of addresses("0x407d73d...").info()
```
---
#### .info()
`web3data.addresses(hash).info()`
Provides information pertaining to the specified address.
##### Modifiers 
- None
##### Parameters
- None
##### Returns
- Type: `Array` - An array containing information about the specified address organised by blockchain and network (? ordered by likelihood of accuracy ).
	- `type` | Type: `String` - The type of account: `address` or `contract`.
	- `contractTypes`  | Type: `Array` - An array of `Strings` corresponding to the type of contract interface/standard.
	- `firstSeen` | Type: `String` - The ISO Formatted date of when the address made its first public appearance.
	- `network` | Type: `Object` - An object containing network specific data
	  - `name` | Type: `String` - The name of the network
	  - `slug` | Type: `String` - The human readable name corresponding to a blockchain and network
	  - `blockchainId` | Type: `String` - The predetermined ID corresponding to a blockchain and network
	  - `link` | Type: `String` - Link to address details page
##### Example
```js
let addressInfo = web3data.addresses("0x407d73d...").info()
console.log(addressInfo)
// or
let address = new web3data.Address("0x407d73d...")
console.log(address.info())

/* --- Returns --- */
[
  {
    // Address/Account spec
    type: 'address',
    contractTypes: ['ERC20', 'ERC721'],
    firstSeen: "2018-01-09T07:02:49.000Z",
    network: {
        name: 'testnet',
        slug: 'fake-testnet',
        blockchainId: '40592292843cb4de',
        link: 'https://fake-testnet.amberdata.io/addresses/:hash',
     },
  },
  {
    type: 'address',
    contractTypes: ['Token'],
    firstSeen: "2018-01-09T07:02:49.000Z",
    network: {
        name: 'testnet2',
        slug: 'fake-testnet2',
        blockchainId: '123abc456def789',
        link: 'https://fake-testnet2.amberdata.io/addresses/:hash',
    }
    ,
  }
]
```
---
#### .stats()
`web3data.address(hash).stats()`
Provides key insights into history, operations & metrics of an address
##### Modifiers 
- None
##### Parameters
- None
##### Returns
- Type: `Object` - An object containing key insights into history, operations & metrics of the specified address
	- `balance` | Type: `String` - The current balance of the address
	- `balanceIn` | Type: `String` - The balance that has been transferred into the address
	- `balanceOut` | Type: `String` - The balance that has been transferred out of the address
	- `decimals` | Type: `Int` - The number of significant digits, per smart contract definition
	- `name`* | Type: `String` - Name of the contract
	- `numHolders`* | Type: `Int` - The total amount of unique addresses
	- `numTransfers` | Type: `Int` - The total amount of unique transfers where any type of transaction has occurred
	- `symbol`* | Type: `String` - The token symbol
	- `totalSupply`* | Type: `String` - Total number of tokens in circulation
	- `totalValueUSD`* | Type: `String` - Total value of all tokens
	- `unitValueUSD`* | Type: `String` - (confirm) 

**specific to contract addresses*
##### Example
```js
let addressStats = web3data.addresses("0x407d73d...").stats()
console.log(addressStats)
// or
let address = new web3data.Address("0x407d73d...")
console.log(address.stats())

/* --- Returns --- */
{
  adoption: 123,
  balance: '1392408324.943209090',
  balanceIn: '1392408324.943209090',
  balanceOut: '0',
  decimals: 18,
  name: "0x Protocol Token"
  numHolders: 654,
  numTransfers: 489241,
  symbol: 'ZRX',
  totalSupply: '1000000000.0000000000000000',
  totalValueUSD: '881363131.50000000000000000000000000',
  unitValueUSD: '0.8813631315',
  usage: 234,
  retention: '23%',
}
```
---
#### .transactions()
`web3data.addresses(hash).transactions()`
Retrieves a list of all transactions pertaining to the specified address. Can be used with filters and pagination.(TODO: add links)
##### Modifiers: 
- `filter` 
- `pagination`
##### Parameters
- None
##### Returns
- Type: `Array` - An array of transaction objects
##### Example
```js
let transactions = web3data.addresses("0x407d73d...").transactions()
console.log(transactions)
// or 
let address = new web3data.Address("0x407d73d...")
console.log(address.transactions())

/* --- Returns --- */
{
	`totalRecords': 2132,
	'records': [
	{
		'blockNumber': '6124274',
		'index': 28,
		.
		.
		'amount': {...}
	},
	{...},
	{...},
	.
	.
	{...}
	]
}
```

#### .transactions(txhash)
`web3data.addresses(hash).transactions(txhash)`
Retrieves data pertaining to the specified transaction hash.
##### Parameters
- `txhash` | Type: `String` - The transaction hash
##### Returns
- Type: `Object` - An object containing data pertaining to the specified transaction
	- `blockNumber` | Type `String` - 
	- `index` | Type `Int` - 
	- `hash`

 //TODO: FIll in^^^

##### Example
```js
let transactions = web3data.addresses("0x407d73d...").transactions("0xe9b36f1...")
console.log(transactions)
// or 
let address = new web3data.Address("0x407d73d...")
console.log(address.transactions("0xe9b36f1..."))

/* --- Returns --- */
{
	'blockNumber': '6124274',
	'index': 28,
	.
	.
	'amount': {...}
},
```
---
#### .logs()
`web3data.addresses(hash).logs()`
##### Modifiers: 
- `filter` 
- `pagination`
##### Parameters
- None
##### Returns
- Type: `Array` - 
##### Example
```js
let addressLogs = web3data.addresses("0x407d73d...").logs()
console.log(addressLogs)
// or
let address = new web3data.Address("0x407d73d...")
console.log(address.logs())
/* --- Returns --- */
/* TODO: Fill in */
```
---

#### .logs(logHash)
`web3data.addresses(hash).logs(logHash)`
##### Parameters
- `logHash` | Type: `String`
##### Returns
- Type: `Object` - 
##### Example
```js
/* --- Returns --- */
/* TODO: Fill in */
```

---
#### .messages()
`web3data.addresses(hash).messages()`
##### Modifiers: 
- `filter` 
- `pagination`
##### Parameters
- `logIndex` | Type: `Int`
##### Returns
- Type: `Array` - 
##### Example
```js

/* --- Returns --- */
/* TODO: Fill in
```
---
#### .messages(messageHash)
`web3data.addresses(hash).messages(messageHash)`
##### Parameters
- `messageHash` | Type: `String`
##### Returns
- Type: `Object` - 
##### Example
```js

/* --- Returns --- */
/* TODO: Fill in
```
---
#### .tokens()
`web3data.addresses(hash).tokens()`
##### Modifiers: 
- `filter` 
- `pagination`
##### Parameters
- None
##### Returns
- Type: `Array` - 
##### Example
```js
/* --- Returns --- */
/* TODO: Fill in
```
---
#### .tokens(tokenHash)
`web3data.addresses(hash).tokens(tokenHash)`
##### Parameters
- `tokenHash` | Type: `String` - The address of the token 
##### Returns
- Type: `Object` - 
##### Example
```js

/* --- Returns --- */
/* TODO: Fill in
```
---
### Filters
####  .filter(filterOptions)
`web3data.address(hash).transactions().filter(filterOptions)`
##### Parameters
- `filterOptions` | Type: `Object` - An object containing desired filter options
	- `status` | Type: `String` -
	- `dateStart` | Type: `String` - ISO Formatted date 
	- `dateEnd` | Type: `String` - ISO Formatted date 
	- `from` | Type: `String` - The address hash of the sender
	- `to` | Type: `String` - The address hash of the recipient
	- `blockNumber` | Type: `Int` - 
##### Returns
- Type: `Object` - 
##### Example
```js
let filter = {
	'status':'',
	'dateStart':'',
	'dateEnd':'',
	'from':'',
	'to':'',
	'blockNumber':'',
}
let transactions = web3data.addresses("0x407d73d...").transactions().filter(filter)
console.log(transactions)
/* --- Returns --- */
/* TODO: Fill in
```
---

### Pagination
#### .limit(n) or .size(n)
`web3data.address(hash).transactions().limit(n)`
##### Parameters
- `n` | Type: `Int` - Number of results per page
##### Returns
- Type: `Array` - 
##### Example
```js
/* --- Returns --- */
/* TODO: Fill in
```
---
#### .offset(index) or .page(index)
`web3data.address(hash).transactions().offset(index)`
##### Parameters
- `index` | Type: `Int` - Index of the page to display. Required:  `index` < `totalPages`
##### Returns
- Type: `Array` - 
##### Example
```js
/* --- Returns --- */
/* TODO: Fill in
```
---
#### .orderBy(fieldName)
`web3data.address(hash).transactions().orderBy(fieldName)`
##### Parameters
- `fieldName` | Type: `String` *(default)* `timestamp`
##### Returns
- Type: `Array` - 
##### Example
```js

/* --- Returns --- */
/* TODO: Fill in */
```
---
#### .direction(dir)
`web3data.address(hash).transactions().direction(dir)`
##### Parameters
- `dir` | Type: `String` - The direction with which to order the results. Accepted values: `asc`, `desc`
##### Returns
- Type: `Array` - 
##### Example
```js

/* --- Returns --- */
/* TODO: Fill in */
```
---

## Websockets

#### .websockets()

#### .websockets(options)
```
let socket = new web3data.websocket(configObj)
socket.connect(callback/asyc await) // returns erros / connection status
socket.on(eventName, function(payload))
socket.off
socket.close
```





##### Parameters
- None
##### Returns
- Type: `Object` - 
##### Example
```js

/* --- Returns --- */
/* TODO: Fill in
```
