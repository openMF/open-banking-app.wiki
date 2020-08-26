This is a [Kotlin Multi-platform Project](https://kotlinlang.org/docs/reference/multiplatform.html). 
The project contains 3 directories: common, androidApp, iosApp.

### common
It is a Kotlin/Native module to share code across multiple platforms (ios, android, windows, etc). It is further divided into three modules:
* **androidMain** : Implementation of Android specific backend code used by `commonMain`.
* **iosMain** : Implementation of ios specific backend code used by `commonMain`.
* **commonMain**: Common code across all platforms. 

It is the core library module based on MVVM [Clean Architecture](https://github.com/android10/Android-CleanArchitecture) using LiveData. It is imported as `.jar` in an android application and as `.framework` in an ios application.

This module contains -   
1. The view model, data and domain layers
2. All the open bank project api interaction is implemented in this module. Note that this open banking app is currently referring to Open Bank Project.
3. View Models are located [here](https://github.com/openMF/open-banking-app/tree/master/common/src/commonMain/kotlin/org/mifos/openbanking/viewModel)   
4. All the api and data implementation is located [here](https://github.com/openMF/open-banking-app/tree/master/common/src/commonMain/kotlin/org/mifos/openbanking/data)   
5. Use cases are located [here](https://github.com/openMF/open-banking-app/tree/master/common/src/commonMain/kotlin/org/mifos/openbanking/domain/usecase)  

### androidApp
It is an Android module which implements UI layer for the android app and subscribes to view models in `common` to fetch data.

### iosApp
It is the ios project which implements UI layer for the ios app and subscribes to view models in `common` to fetch data.
