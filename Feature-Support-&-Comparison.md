Details about web3.js & ethers.js

#### References:
* Web3.js: https://web3js.readthedocs.io/en/1.0/web3-eth.html
* Ethers.js: https://docs.ethers.io/ethers.js/html/api-providers.html#network

Feature | Web3.js | Ethers.js | Planned for Web3data.js|Supported| Notes |
--- | --- | --- | --- | ---| ---
getAccount|✓|✓|✓|blocked||
getHashrate|✓|×|×|-|
getGasPrice|✓|✓|✓| pending|Web3.js returns "20000000000", ethers returns: "20000000000", use endpoint: https://docs.amberdata.io/reference/transactions#get-gas-predictions using fastest or average<br> Namespace: `transactions` 
getAccounts|✓|✓|×|-|
getBlockNumber|✓|✓|✓| pending|[Web3.js](https://web3js.readthedocs.io/en/1.0/web3-eth.html#getblocknumber) &mdash; type `number`,  7280000 <br> [Ethers](https://docs.ethers.io/ethers.js/html/api-providers.html#blockchain-status) &mdash; type `number`, 7280000 <br> Endpoint&mdash;  [/block/:id](https://github.com/amberdata/data-api#get-blocksid) using the `blocks.current`
getBalance|✓|✓|✓| pending - partial imp waiting on api|[Web3.js](https://web3js.readthedocs.io/en/1.0/web3-eth.html#getbalance) &mdash; type `string` <br> [Ethers](https://docs.ethers.io/ethers.js/html/api-providers.html#account) &mdash; type `BigNumber` <br> Endpoint &mdash; [/addresses/:hash/account-balances/latest](https://github.com/amberdata/data-api#get-addresseshashaccount-balanceslatest)&nbsp;`.value`
getStorageAt|✓|✓|×| -|
getCode|✓|✓|✓| pending|[Web3.js](https://web3js.readthedocs.io/en/1.0/web3-eth.html#getcode) &mdash; type `string` <br> [Ethers](https://docs.ethers.io/ethers.js/html/api-providers.html#contract-state) &mdash; type `string` <br> Endpoint&mdash; [/contracts/:hash](https://github.com/amberdata/data-api#get-contractshash) `.bytecode`
getBlock <sup>†</sup>|✓|✓|✓| pending|[Web3.js](https://web3js.readthedocs.io/en/1.0/web3-eth.html#getblock) &mdash; type `object` [response](https://web3js.readthedocs.io/en/1.0/web3-eth.html#getblock) <br> Ethers &mdash; type `object` [response](https://docs.ethers.io/ethers.js/html/api-providers.html#block-responses) <br> Endpoint&mdash;  [/blocks/:id?validationMethod=full](https://github.com/amberdata/data-api#get-blocksid) <br>
getBlockTransactionCount|✓|×|✓| pending|[Web3.js](https://web3js.readthedocs.io/en/1.0/web3-eth.html#getblocktransactioncount) &mdash; type `number` <br> Endpoint&mdash; [/blocks/:id](https://github.com/amberdata/data-api#get-blocksid) `.numTransactions`
getUncle <sup>†</sup>|✓|×|✓| pending|[Web3.js](https://web3js.readthedocs.io/en/1.0/web3-eth.html#getuncle) &mdash; type `object` [response](https://web3js.readthedocs.io/en/1.0/web3-eth.html#getblock) <br> Endpoint&mdash; [/blocks/:id?validationMethod=full](https://github.com/amberdata/data-api#get-blocksid) `.validations.unlces` <br>This should be evaluated since we just want uncles but it returns a lot of extra data; it also seems like this is subject to change. See [AL-1874](https://amberdata.atlassian.net/browse/AL-1874).
getTransaction <sup>†</sup>|✓|✓|✓| [PR #9](https://github.com/web3data/web3data-js/pull/9)|[Web3.js](https://web3js.readthedocs.io/en/1.0/web3-eth.html#gettransaction) &mdash; type `object` [response](https://web3js.readthedocs.io/en/1.0/web3-eth.html#eth-gettransaction-return) <br> [Ethers](https://docs.ethers.io/ethers.js/html/api-providers.html#blockchain-status) &mdash; type `object` [response](https://docs.ethers.io/ethers.js/html/api-providers.html#transaction-response) <br> Endpoint&mdash; [/transactions/:hash](https://github.com/amberdata/data-api#get-transactionshash)
getPendingTransactions|✓|×|✓| [PR #9](https://github.com/web3data/web3data-js/pull/9) |[Web3.js](https://web3js.readthedocs.io/en/1.0/web3-eth.html#getpendingtransactions) &mdash; type `object` [response](https://web3js.readthedocs.io/en/1.0/web3-eth.html#eth-getpendingtransactions-return) <br> Endpoint&mdash; [/transactions?status=pending](https://github.com/amberdata/data-api#get-transactions)
getTransactionFromBlock|✓|×|✓| [PR #9](https://github.com/web3data/web3data-js/pull/9) |[Web3.js](https://web3js.readthedocs.io/en/1.0/web3-eth.html#gettransactionfromblock) &mdash; type `object` [response](https://web3js.readthedocs.io/en/1.0/web3-eth.html#eth-gettransaction-return) <br> Endpoint&mdash; [/blocks/:id/transactions](https://github.com/amberdata/data-api#get-blocksidtransactions) `payload.records[index]` to retrieve by block and index
getTransactionReceipt|✓|✓|?|?|
getTransactionCount|✓|✓|✓| blocked|[Web3.js](https://web3js.readthedocs.io/en/1.0/web3-eth.html#gettransactioncount) &mdash; type `number` <br> [Ethers](https://docs.ethers.io/ethers.js/html/api-providers.html#account) &mdash; type `BigNumber` <br> Endpoint&mdash; *currently I don't think this is possible*
sendTransaction|✓|✓|×|-|
sendSignedTransaction|✓|×|×|-|
sign|✓|✓|×|-|
signTransaction|✓|✓|×|-|
call|✓|✓|×|-|
estimateGas|✓|✓|×|-|
getPastLogs <sup>†</sup>|✓|✓|✓| blocked|[Web3.js](https://web3js.readthedocs.io/en/1.0/web3-eth.html#getpastlogs) &mdash; type `array`of `object`s [response](https://web3js.readthedocs.io/en/1.0/web3-eth.html#eth-getpastlogs-return) <br> [Ethers](https://docs.ethers.io/ethers.js/html/api-providers.html#contract-state) *getLogs()* &mdash; type `array` of [Log](https://docs.ethers.io/ethers.js/html/api-providers.html#log) `object`s [response](https://docs.ethers.io/ethers.js/html/api-providers.html#contract-state) <br> Endpoint&mdash; [/addresses/:hash/logs](https://github.com/amberdata/data-api#get-addresseshashlogs)<br>This one is really wonky, web3js gets **ALL** past logs. ethersjs can only get past logs of a specific contract, same with our endpoint as seen above. Only this `/search/logs` endpoint can do that.
getWork|✓|×|×|-|
submitWork|✓|×|×|-|
getChainId|✓|✓|✓|blocked |[Web3.js](https://web3js.readthedocs.io/en/1.0/web3-eth.html#getchainid) &mdash; type `string` <br> [Ethers](https://docs.ethers.io/ethers.js/html/api-providers.html#id2) &mdash; type `object` `network.chainId` <br>Endpoint&mdash; ???????????
Contract.getPastEvents|✓|×|✓| blocked |[Web3.js](https://web3js.readthedocs.io/en/1.0/web3-eth-contract.html#getpastevents) &mdash; type `array` of `object`s [response](https://web3js.readthedocs.io/en/1.0/web3-eth-contract.html#id38) <br> [Ethers](https://docs.ethers.io/ethers.js/html/api-providers.html#contract-state) *getLogs()* &mdash; type `array` of [Log](https://docs.ethers.io/ethers.js/html/api-providers.html#log) `object`s [response](https://docs.ethers.io/ethers.js/html/api-providers.html#contract-state) <br> Endpoint&mdash;[ /addresses/:hash/logs](https://github.com/amberdata/data-api#get-addresseshashlogs)
utils|✓|✓|?||
getEtherPrice|×|×|✓| pending |Web3.js &mdash; type <br> Ethers &mdash; type didn’t see this for ethersjs <br> Endpoint <br> `getEtherPrice([currency])`

† All endpoints return lots of data points that may require direct comparisons.

### Websockets
Feature | Web3.js | Ethers.js | Planned for Web3data.js | Supported |Notes
--- | --- | --- | --- | --- | ---
Contract.on|✓|✓|✓|done|
Contract.once|✓|✓|✓|done|
Contract.events.MyEvent|✓|✓^|?| ?|Ethers.js - Only available via filters
Contract.events.allEvents|✓|✓^|?| ?|Ethers.js - Only available via filters
