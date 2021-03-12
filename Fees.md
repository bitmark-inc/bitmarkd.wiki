* The first issue for an unregistered asset is free (and must be asset zero)
* A different account registering its asset zero is free
* The block owner which holds that issue gets all fees from future issues
* A transfer costs double an issue fee and payment is split
    * to the issue block owner
    * to block owner of previous transfer
* [Issue Fees in this code](<https://github.com/bitmark-inc/bitmarkd/blob/master/currency/fees.go>)