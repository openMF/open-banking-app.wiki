Each use case in the core module is a standalone feature of the open-banking-app.

Each use case has a set of request values that can be passed to the use case execution and a set of 
response value that the client can get back after the execution is completed.

Currently, the following use cases are available -

* [Create client](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/createClient/CreateClientUseCase.kt) - Create a new client in OBP backend. 
    * [Request Values](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/createClient/CreateClientRequest.kt)
    * [Response Values](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/createClient/CreateClientResponse.kt)
    
* [Log in client](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/loginClient/LoginClientUseCase.kt) - Authenticate client via OBP.
    * [Request Values](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/loginClient/LoginClientRequest.kt)
    * [Response Values](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/loginClient/LoginClientResponse.kt)

* [Fetch Accounts](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/fetchAccounts/FetchAccountsUseCase.kt) - Fetch all the accounts of the client.
    * [Request Values](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/fetchAccounts/FetchAccountsRequest.kt)
    * [Response Values](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/fetchAccounts/FetchAccountsResponse.kt)
    
* [Fetch Balances](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/fetchBalances/FetchBalancesUseCase.kt) - Fetch account balance at a particular bank.
    * [Request Values](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/fetchBalances/FetchBalancesRequest.kt)
    * [Response Values](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/fetchBalances/FetchBalancesResponse.kt)
    
* [Create Transaction Request](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/createTransactionRequest/CreateTransactionRequestUseCase.kt) - Create a transaction request.
    * [Request Values](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/createTransactionRequest/CreateTransactionRequestRequest.kt)
    * [Response Values](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/createTransactionRequest/CreateTransactionRequestResponse.kt)
    
* [Fetch Transaction Requests](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/fetchTransactionRequests/FetchTransactionRequestsUseCase.kt) - Fetch transaction requests made by an account.
    * [Request Values](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/fetchTransactionRequests/FetchTransactionRequeststRequest.kt)
    * [Response Values](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/fetchTransactionRequests/FetchTransactionRequeststResponse.kt)
    
* [Fetch Transactions](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/fetchTransactions/FetchTransactionsUseCase.kt) - Fetch all the transactions.
    * [Request Values](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/fetchTransactions/FetchTransactionstRequest.kt)
    * [Response Values](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/fetchTransactions/FetchTransactionstResponse.kt)

* [Fetch Transaction by Id](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/fetchTransactionById/FetchTransactionByIdUseCase.kt) - Fetch a particular transaction.
    * [Request Values](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/fetchTransactionById/FetchTransactionByIdRequest.kt)
    * [Response Values](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/fetchTransactionById/FetchTransactionByIdResponse.kt)

* [Fetch Cards](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/fetchCards/FetchCardsUseCase.kt) - Fetch all debit/credit cards
    * [Request Values](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/fetchCards/FetchCardsRequest.kt)
    * [Response Values](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/fetchCards/FetchCardsResponse.kt)
    
* [Fetch Banks](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/fetchBanks/FetchBanksUseCase.kt) - Fetch all the supported banks. 
    * [Request Values](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/fetchBanks/FetchBanksRequest.kt)
    * [Response Values](https://github.com/openMF/open-banking-app/blob/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase/fetchBanks/FetchBanksResponse.kt)
    



    
        



