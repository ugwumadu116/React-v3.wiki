<p align="center">
    <img title="Flutterwave" height="200" src="https://flutterwave.com/images/logo/full.svg" width="50%"/>
</p>

## Overview

We recommend reading the [main readme](https://github.com/Flutterwave/React-v3#readme) first, to understand the requirements for using the library and how to initiate this in your apps. You would also need to have previously created a payment plan you can find a guide [here](https://developer.flutterwave.com/docs/recurring-payments/payment-plans). This guide assumes you've read these.

Also, this page simply provides a sample for adding a user to a payment plan. If you would like to view the general steps to generate a payment modal to collect payments from your users, you can refer to the [collections guide](https://github.com/Flutterwave/React-v3/wiki/Collections).

### Adding a customer to a subscription by adding ```payment_plan``` to your config

```javascript
import React from 'react';
import { FlutterWaveButton, closePaymentModal } from 'flutterwave-react-v3';

export default function App() {
   const config = {
    public_key: 'FLWPUBK-**************************-X',
    tx_ref: Date.now(),
    amount: 100,
    currency: 'NGN',
    payment_plan: 3807,
    payment_options: 'card,mobilemoney,ussd',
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

