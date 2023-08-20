<p align="center">
    <img title="Flutterwave" height="200" src="https://flutterwave.com/images/logo/full.svg" width="50%"/>
</p>

## Overview


We recommend reading the [main readme](https://github.com/Flutterwave/React-v3#readme) first, to understand the requirements for using the library and how to initiate this in your apps. You would also need to have previously created a collection subaccount you can find a guide [here](https://developer.flutterwave.com/docs/collecting-payments/split-payments). This guide assumes you've read these.

Also, this page simply provides a sample for initiating a split payment when collecting payments from your users. If you would like to view the general steps to generate a payment modal to collect payments from your users, you can refer to the [collections guide](https://github.com/Flutterwave/React-v3/wiki/Collections).


### Utilizing subaccounts

This describes how to split payments collected from your users. You can choose to either use the split values initially specified when creating the split payment, or you can override the values, and specify new split values for each individual transaction:

[Using the defaults](https://github.com/Flutterwave/Vue-v3/wiki/Split-Payments#using-the-defaults)
[Overriding the defaults](https://github.com/Flutterwave/Vue-v3/wiki/Split-Payments#overriding-the-defaults)

1. [Using the defaults](#using-the-defaults)
2. [Overriding the defaults](#overriding-the-defaults)


### Using the defaults


```javascript
import React from 'react';
import { FlutterWaveButton, closePaymentModal } from 'flutterwave-react-v3';

export default function App() {
   const config = {
    public_key: 'FLWPUBK-**************************-X',
    tx_ref: Date.now(),
    amount: 1000,
    currency: 'NGN',
    subaccounts: [
          {
            id: "RS_FB312AA6C2C84A13421F3079E714F2CB",
          },
          {
            id: "RS_A8EB7D4D9C66C0B1C75014EE67D4D663"
          }
        ],
    customer: {
      email: 'user@gmail.com',
      phone_number: '070********',
      name: 'john doe',
    },
    customizations: {
      title: 'My store',
      description: 'Payment for items in cart',
      logo: 'https://st2.depositphotos.com/4403291/7418/v/450/depositphotos_74189661-stock-illustration-online-shop-log.jpg',
    },
  };

  const fwConfig = {
    ...config,
    text: 'Pay with Flutterwave!',
    callback: (response) => {
       console.log(response);
      closePaymentModal() // this will close the modal programmatically
    },
    onClose: () => {},
  };

  return (
    <div className="App">
     <h1>Hello Test user</h1>
      <FlutterWaveButton {...fwConfig} />
    </div>
  );
}
```



### Overriding the defaults

```javascript
import React from 'react';
import { FlutterWaveButton, closePaymentModal } from 'flutterwave-react-v3';

export default function App() {
   const config = {
    public_key: 'FLWPUBK-**************************-X',
    tx_ref: Date.now(),
    amount: 1000,
    currency: 'NGN',
    subaccounts: [
           {
            id: "RS_FB312AA6C2C84A13421F3079E714F2CB",
            // If you want a 20% commission on the settled amount
            // Subaccount gets: (1000 - 14) * 0.8 = 788.8
            // You get: (1000 - 14) * 0.2 = 197.2
            transaction_charge_type: "percentage",
            transaction_charge: 0.2,
          },
          {
            id: "RS_A8EB7D4D9C66C0B1C75014EE67D4D663",
            // If you want a commission of 150 naira only
            // Subaccount gets: 1000 - 150 - 14 = 850
            // You get: 150
            transaction_charge_type: "flat",
            transaction_charge: 150,
          },
          {
            id: "RS_235E8F4E92A4048B57EA29B0E1B8F78B",
            // If you want the subaccount to get 600 naira only
            // Subaccount gets: 600
            // You get: 1000 - 600 - 14 = 386
            transaction_charge_type: "flat_subaccount",
            transaction_charge: 4200,
          },
        ],
    customer: {
      email: 'user@gmail.com',
      phone_number: '070********',
      name: 'john doe',
    },
    customizations: {
      title: 'My store',
      description: 'Payment for items in cart',
      logo: 'https://st2.depositphotos.com/4403291/7418/v/450/depositphotos_74189661-stock-illustration-online-shop-log.jpg',
    },
  };

  const fwConfig = {
    ...config,
    text: 'Pay with Flutterwave!',
    callback: (response) => {
       console.log(response);
      closePaymentModal() // this will close the modal programmatically
    },
    onClose: () => {},
  };

  return (
    <div className="App">
     <h1>Hello Test user</h1>
      <FlutterWaveButton {...fwConfig} />
    </div>
  );
}
```
