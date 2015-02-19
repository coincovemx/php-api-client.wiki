This is a list of all available methods for the Volabit API. Be sure to check the official [API documentation](https://coincovemx.github.io/) for more details.

## General Methods

These API calls can be used by anyone with developer credentials.

### [Exchange Rates](https://github.com/coincovemx/php-api-client/blob/master/src/Volabit.php)

- **spotPrices**: Gets the exchange price from certain currency amount to another currency.
- **tickers**: Gets the exchange price list for the supported currencies.

### [Users](https://github.com/coincovemx/php-api-client/blob/master/src/Volabit.php)

- **me**: Gets account information from the user that authorized the app.
- **userData**: Alias for `me`.

### [Slips](https://github.com/coincovemx/php-api-client/blob/master/src/Volabit.php)

- **createSlip**: Creates a slip to load a wallet.
- **slipData**: Gets the information of a specific slip.
- **reportReceipt**: Informs of a receipt used to load a wallet's slip.
- **deleteSlip**: Deletes a specific slip.
- **loadMethods**: Gets the options available for loading a slip.

### [Transactions](https://github.com/coincovemx/php-api-client/blob/master/src/Volabit.php)

- **buyBitcoins**: Instantly buy Bitcoins using fiat balance.
- **sellBitcoins**: Instantly sell Bitcoins to get fiat balance.
- **sendMoney**: Instantly send fiat or Bitcoin balance to an address.

## Merchant Methods

These API calls require developer and _merchant_ credentials.

- **[newPayment](https://github.com/coincovemx/php-api-client/blob/master/src/Volabit.php)**: Requests a special address to receive a Bitcoin payment that will be instantly converted to the designated currency.

## Partner Methods

These API calls require developer and _partner_ credentials.

- **[createUser](https://github.com/coincovemx/php-api-client/blob/master/src/Volabit.php)**: Creates a new user account.