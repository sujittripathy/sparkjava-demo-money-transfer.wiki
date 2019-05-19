# Add an account #

API - ```http://localhost:4567/v1/account/add```

HTTP Method - ```POST```

Request - 
```
{
  "alias": "My Savings Account",
  "type": "Savings",
  "amount": 100,
  "currency": "USD"
}
```

Response -
```
{
    "accountNumber": "100003",
    "status": "ACTIVE"
}
```


# View all accounts #

API - ```http://localhost:4567/v1/account/all```

HTTP Method - ```GET```


Response -
```
{
    "accounts": [
        {
            "accountNumber": "100000",
            "dateOpened": "2019-05-12 08:51:07.0",
            "alias": "My Checking Account",
            "type": "Checking",
            "balance": 1000,
            "currency": "USD",
            "status": "ACTIVE"
        },
        {
            "accountNumber": "100001",
            "dateOpened": "2019-05-13 09:51:07.0",
            "alias": "My Second Checking Account",
            "type": "Checking",
            "balance": 4500,
            "currency": "USD",
            "status": "ACTIVE"
        },
        {
            "accountNumber": "100002",
            "dateOpened": "2019-05-14 10:51:07.0",
            "alias": "My Savings Account",
            "type": "Savings",
            "balance": 8500.5,
            "currency": "USD",
            "status": "ACTIVE"
        },
        {
            "accountNumber": "100003",
            "dateOpened": "2019-05-16 22:39:31.767",
            "alias": "My Savings Account",
            "type": "Savings",
            "balance": 100,
            "currency": "USD",
            "status": "ACTIVE"
        }
    ]
}
```

# View details of a specific account #

API - ```http://localhost:4567/v1/account/100000```

HTTP Method - ```GET```

Response -
```
{
    "accountNumber": "100003",
    "dateOpened": "2019-05-16 21:04:58.549",
    "alias": "My Savings Account2",
    "type": "Savings",
    "balance": 1001.1,
    "currency": "USD",
    "status": "ACTIVE"
}
```

# Deposit amount to the account #

API - ```http://localhost:4567/v1/account/deposit```

HTTP Method - ```POST```

Request - 
```
{
  "accountNumber": "100003",
  "amount": 1000,
  "currency" : "USD"
}
```

Response -
```
{
    "accountNumber": "100003",
    "status": "SUCCESS"
}
```

# Withdraw amount from the account #

API - ```http://localhost:4567/v1/account/withdraw```

HTTP Method - ```POST```

Request - 
```
{
  "accountNumber": "100001",
  "amount": 10,
  "currency": "USD"
}
```

Response -
```
{
    "accountNumber": "100001",
    "status": "SUCCESS"
}
```

# Close an existing account #

API - ```http://localhost:4567/v1/account/100000/close```

HTTP Method - ```PUT```

Response -
```
{
    "accountNumber": "100000",
    "status": "CLOSED"
}
```

# Transfer Immeidiate #

API - ```http://localhost:4567/v1/transfer/immediate```

HTTP Method - ```POST```

Request - 
```
{
  "fromAccount": 100000,
  "toAccount": 100001,
  "amount": 100,
  "currency": "USD"
}
```

Response -
```
{
    "status": "COMPLETED",
    "transactionId": "10000001",
    "transactionDate": "2019-05-17T12:59:47.150"
}
```

# Transfer Schedule (for future) #

API - ```http://localhost:4567/v1/transfer/schedule```

HTTP Method - ```POST```

Request - 
```
{
  "fromAccount": 100001,
  "toAccount": 100003,
  "amount": 10,
  "scheduleDate": "06/30/2019",
  "currency": "USD"
}
```

Response -
```
{
    "status": "SCHEDULED",
    "transactionId": "10000002",
    "scheduledDate": "2019-06-30",
    "amount": 10,
    "currency": "USD"
}
```

# View a specific transfer by trans-id #

API - ```http://localhost:4567/v1/transfer/10000000```

HTTP Method - ```GET```

Response -
```
{
    "status": "COMPLETED",
    "transactionId": "10000000",
    "transactionDate": "2019-05-12T00:00",
    "fromAccount": "100000",
    "toAccount": "100001",
    "amount": 100,
    "currency": "USD"
}
```