Method | Endpoints | Options(params) | Use Cases | Implemented | Notes 
--- | --- | --- | --- | ---| ---
|**Addresses**||||
`address.getInformation(address [, filters])` | `/addresses/hash/information` | &middot; hash <br> &middot; includePrice | &middot; get my balance info <br> &middot; get token holdings <br> &middot; get contract information | &times; |-
`address.getMultipleBalances(addresses [, filters])` | -`/addresses/:hash/balances`<br>`/addresses/balances` | &middot;  hash <br> &middot; addresses | &middot; get ether balances for an address(es) <br> &middot; get token balances & prices for an address(es)  | &times; | if you get 1 address hit `/addresses/:hash/balances` endpoint<br> maybe limit # of addresses; max 100;<br>`addresses` q-param is required on the endpoint thus it will be it's own param in the method. | -
`addresses.getAddresses([filters])` | `/addresses` | params | &middot; get all addresses on a given chain | &times; | -
`addresses.getBalance(address [, filters])` | `/addresses/:hash/account-balances/historical`<br>`/addresses/:hash/account-balances/latest` | params | &middot; just get ether balance and metadata<br>&middot; get historical balance &mdash;useful for wallets | &times;| uses historical endpoint if asking for past balance
`addresses.getAdoption(address [, filters])` | `/addresses/:hash/adoption` | params | &middot; want to know if a token/dapp is getting popular |&times;| -
`addresses.getFunctions(address [, filters])` | `/addresses/:hash/functions` | params | getting raw internal messages-can see contract interactions | &times; | -
`addresses.getInternalMessages(address [, filters])` | `/addresses/:hash/internal-messages` | params | (see above) | &times; | same as above
`addresses.getLogs(address [, filters])` | `/addresses/:hash/logs` | params | allows for searching through logs of a contract | &times; | -
`addresses.getMetadata(address [, filters])` | `/addresses/:hash/metadata` | params | get network info about an address can detect which net work an address is on | &times; | -
`addresses.getTransactions(address [, filters])` | `/addresses/:hash/transactions` | parms | getting list of all transactions by an address | &times; | -
`addresses.getPendingTransactions(address [, filters])` | `/addresses/:hash/pending-transactions` | params | get all of an addresses pending transactions | &times; | (as many as possible- don't have 100% access to the entire pending pool)
`addresses.getTokenBalances()` | `/addresses/:hash/token-balances` | params | get the historical token balances of the address | &times; |  -
`addresses.getTokens()` | `/addresses/:hash/tokens` | params | get the tokens that an address holds | &times; | -
`addresses.getTokenTransfers()` | `/addresses/:hash/token-transfers` | params | getting the token transfers of an address instead of sifting through the logs | &times; | -
`addresses.getUsage()` | `/addresses/:hash/usage` | params | check the popularity of a token/dapp | &times; | -
|**Blocks**||||
`blocks.getBlock(id [, filters])` | `/blocks`<br>`/blocks/:id` | params | get details about a given block | &times; | -
`blocks.getBlocks([filters])` | `/blocks` | params | get a set of blocks  | &times; | -
`blocks.getEvents(id [, filters])` | `/blocks/:id/events` | params | get all events emitted in a block | &times; | -
`blocks.getFunctions(id [, filters])` | `/blocks/:id/functions` | params | get all function calls within a block | &times; | -
`blocks.getInternalMessages(id [, filters])` | `/blocks/:id/internal-messages` | params | (see above) | &times; | -
`blocks.getLogs(id [, filters])` | `/blocks/:id/logs` | params | get the logs of a block | &times; | -
`blocks.getTokenTransfers(id [, filters])` | `/blocks/:id/token-transfers` | params | see all token transfers in the block | &times; | -
`blocks.getTransactions(id [, filters])` | `/blocks/:id/transactions` | params | get all of a blocks transactions | &times; | -
|**Contracts**||||
`contracts.getDetails(hash)` | `/contracts/:hash`<br>alias`/contracts/:hash/sources` | params | get detailed info about a contract | &times; | -
`contracts.getAbi(hash)` | `/contracts/:hash/abi` | params | great for getting a contract's abi for use in a dapp | &times; | -
`contracts.getSecurityAudit(hash)` | `/contracts/:hash/audit` | params | find out if a contract is secure | &times; | -
`contracts.getFunctions(hash)` | `/contracts/:hash/functions` | params | (same as abi ) | &times; | -
`contracts.getSourceCode(hash)` | `/contracts/:hash/source-code` | params | get the source code of the contract | &times;| (differs from Web3data.getCode() in that it returns not only bytecode but decompiled source where available)
|**Market Data**||||
`market.getExchanges([filters: {indexBy: ''])` | `/market/exchanges`<br>`/market/pairs` | params | want to know what we support | &times; | uses `indexBy` filter to determine data response:<br>`indexBy: pair`<br>`indexBy: exchange`
`market.getOhlcvInfo()` (optional see ↓↓↓) | `/market/ohlcv/information` | params | good for trading/charting | &times;  | - 
`market.getOhlcv([ pair , filters ])` |`/market/ohlcv/information`<br>`/market/ohlcv/:pair/historical`<br>`/market/ohlcv/:pair/latest` | params | good for trading/charting | &times;  |  no params? just return info<br>use historical endpoint if `startDate` or `endDate` is specified
`market.getOrders(pair [, filters])` | `/market/orders/:pair` | params | good for trading/charting | &times; | -
`market.getBbos(pair [, filters ])` | `/market/orders/:pair/bbo`<br>`/market/orders/:pair/bbo/historical` | params | good for trading/charting | &times; | use historical endpoint if `startDate` or `endDate` is specified
`market.getOrderBookUpdates(pair [, filters ])` | `/market/orders/:pair/update` | parms | good for trading/charting | &times; | -
`market.getAssetAddresses([ filters ])`<br>or..<br>`market.getTokenAddresses([ filters ])` | `/market/pairs/addresses` | params | get the address of the asset your interested in | &times; | -
`market.getPrices(base [, filters])` | `/market/prices/:base/historical`<br>`/market/prices/:base/latest`<br>`/market/prices/:base/wap/latest` | params | get a view into asset valuation useful for trading | &times; | use historical endpoint if `startDate` or `endDate` is specified<br>if `filters: { wap: true}` uses the `/wap/latest` endpoint
`market.getSupportedPrices([filters])` | `/market/prices/pairs` | params | helpful to know what prices we support | &times; | -
`market.getRankings([filters])` | `/market/rankings` | params | get tokens by different rankings | &times; | -
`market.getTickers([pair, filters])` | `/market/tickers/information`<br>`/market/tickers/:pair/historical`<br>`/market/tickers/:pair/latest` | params | good for trading | &times; | use historical endpoint if `startDate` or `endDate` is specified<br>no params? just return info
`market.getSupportedTickers([filters])` | `/market/tickers/information` | params | get list of supported tickers | &times; | -
`market.getTokenPrices(hash [, filters])` | `/market/tokens/prices/:hash/historical`<br>`/market/tokens/prices/:hash/latest`| params | get current and historical token prices | &times; | use historical endpoint if `startDate` or `endDate` is specified
`market.getTrades(pair [, filters])` | `/market/trades/:pair/historical` | params | can get trade data; useful for trading | &times; | -
|**Transactions**||||
`transactions.getTransactions([hash, filters])` | `/transactions`<br>`/transactions/:hash` | params | get detailed information about hashes; can even be used to prove transaction validity | &times; | if hash specified then use `/transactions/:hash`
`transactions.getGasPercentiles([filters])` | `/transactions/gas/percentiles` | params | useful metric for analyzing transaction data | &times;| -
`transactions.getGasPredictions()` | `/transactions/gas/predictions` | params | know how long it will take for transaction to confirm | &times;| -
`transactions.getVolume([filters])` | `/transactions/volume` | params | useful metric for network/blockchain analytics | &times;| -
|**Tokens**||||
`tokens.getHolders(hash [, filters])` | `/tokens/:hash/holders/historical`<br>`/tokens/:hash/holders/latest` | params | provides valuable insight about addresses holding the specified token | &times;| use historical endpoint if `timeFrame` is specified
`tokens.getSupplies(hash [, filters])` | `/tokens/:hash/supplies/historical`<br>`/tokens/:hash/supplies/latest` | params | see historical and latest token supplies; good for charting/trading | &times;| use historical endpoint if `startDate` or `endDate` is specified
`tokens.getTransfers(hash [, filters])` | `/tokens/:hash/transfers` | params | get all transfers by a token address | &times;| -
`tokens.getVeolcity(hash [, filters])` | `/tokens/:hash/velocity` | params | get a token's velocity; good for informed trading | &times;| -
`tokens.getVolume(hash [, filters])` | `/tokens/:hash/volume` | params | get a token's volume | &times;| -
`tokens.getRankings([filters])` | `/tokens/rankings` | params | understand the popularity of tokens | &times;| -
|**Signatures**||||
`signatures.getSignature(hash)` | `/signatures/:hash` | params | great for getting human readable names for 4byte sigs | &times;| -
|**Security**||||
`security.getAudits([filters])` | `/security/audits` | params | programmatic access to audit data  | &times;| -
`security.getDefinitions([filters])` | `/security/mythx/definitions` | params | understand audit data better | &times;| -
`security.getStats([filters])` | `/security/statistics` | params | nice to know overall audit stats | &times;| -
|**System**||||
`system.health()` | `/system/health` | none | useful to check how amberdata's system are doing | &times;| -
|**Subscriptions**||||

Notes:
there's a lot of `getSupported`. Maybe have a generic `market.getSupported()` where on can specify: `tickers`, `pairs`, `exchanges`? Ex.
```
market.getSupported(['tickers', ...])
```
