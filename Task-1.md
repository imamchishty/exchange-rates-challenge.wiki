# Task 1: Restful API

## What?
Build an exchange rate API, only GET method required. This GET method should look like `/api/v1/{FROM_CURRENCY/{TO_CURRENCY}/{AMOUNT}`. 
The `/api` endpoint should be the context root. 
The API will return the following JSON:

    {
        "from_currency" : AED,
        "to_currency": GBP,
        "from_amount: 10.00,
        "to_amount": 2.07,
        "exchange_rate": 0.21
    }

The actual exchange rate will be obtained from providers like `currencylayer.com` (you'll need to maintain the keys for the providers).
The exchange rate for the from/to currencies should be maintained for an hour, i.e. update it every 60 mins.

## Update (via Ashutosh)
To solve challance we need exchange rate of source to target currency. To get exchange rates following API can be used https://free.currencyconverterapi.com/api/v6/convert?q=AED_INR&compact=y

This url returns following JSON response { AED_INR: { val: 19.73307 } }

verbose mode of the same API is: https://free.currencyconverterapi.com/api/v6/convert?q=AED_INR

Which returns following JSON { query: { count: 1 }, results: { AED_INR: { id: "AED_INR", fr: "AED", to: "INR", val: 19.73307 } } }

## Rules and expected result:
* You cannot use Spring (unless if you haven't used it before)
* If you insist on using Java take a look at these frameworks, [Javalin](https://javalin.io/) or [Micronaut](http://micronaut.io/) - I personally recommend Micronaut.
* You can use whatever language you like even Java.
* Github repo naming convention: `https://github.com/name/exchange-rates-task1`
* You must provide your GitHub repo README which must include: design diagram and steps on how to run.
* The runnable code must be available as a release from GitHub.
* The name of your deployable/executable should be in this format:  `exchange-rate-firstname.[jar, exe, bat etc]`
* You should be able to run (a provided) set of JMeter tests that all pass against your GET API.

## JMeter Test
TODO Imam to provide a link here.

## Deadline
Sunday 18th November 2018

## Who is taking part?
| Who | Repo | Package |Status|
|-----|------|---------|------|
|Imam | [Link](https://github.com/imamchishty/exchange-rates-task1)| To be completed| Not started.|
