One of the main benefits of MasterPass for customers who prefer anonymous checkouts is the ability to pass shipping address and other customer data from the wallet to the e-shop. Customers who are not registered in your shop can shop faster, without the need to retype their address again.

### Data provided by MasterPass to merchants

MasterPass does not include a mandatory data set. Data you retrieve from the wallet largely depends on the concept of the wallet the customer is using as well as on the extent of the data the customer provided to the wallet operator. The full set of customer data that can be retrieved from the wallet contains in theory:

1. cardholder's contact data
1. billing address
1. shipping address (including contact data of the recipient which may differ from the cardholder's contact data - point 1 of this list )
1. údaje o členství ve věrnostním programu

The data structure is described in the eAPI v1.7 specification. Please note that:
* the wallet can provide billing address, or shipping address, or both. Your shop needs to be able to handle all three possibilities.
* customer's data and addresses may contain elements which are not typical for the Czech Republic / Europe (such as "state" (US address format) or middle name).

### Using our simulator for integration testing

Our MasterPass simulator (which is a part of the integration environment) allows you to test all the scenarios. Please test various combinations of available customer addresses. You can test situations in which the wallet provides shipping address only, billing address only, or both of them.

### Personal data protection
Should the wallet pass any data protected under the personal data protection laws of the EU or the Czech Republic, we will not pass them further to the merchant (mainly date of birth and personal ID).
