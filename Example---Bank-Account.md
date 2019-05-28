# Bank Account example

To illustrate the main capabilities of event sourcing backed entities we have the following superficial example of a bank account management system.

## Design

There are four events in our example system:
* **Account Opened** occurs when a new account is created 
* **Beneficiary Set** occurs when the person who owns the account for legal purposes is set
* **Money deposited** occurs when money is paid into the account
* **Money withdrawn** occurs when money is taken out of the account

The account is uniquely identified by an account number - any unique string will do for this.

## Constraints

* An account can only be created once - therefore if an event stream already exists for the account, do not create a new one or append an account opened event.
* For all of the other events an account must already exist and have been opened before they can be applied.
* For money withdrawn we need to make sure there are sufficient funds in the account _and this must be protected from concurrent withdrawal events_.

## 1. Creating a new account

Each account is identified by being in the domain **Bank** and the entity type **Account** so only the account number (being the entity instance unique key) is provided by the Azure serverless function.  The function is allowed to specify an opening balance and a beneficiary name to illustrate how one command can write more than one event.

```csharp
[FunctionName("OpenAccount")]
public static async Task<HttpResponseMessage> OpenAccountRun(
              [HttpTrigger(AuthorizationLevel.Function, "POST", Route = "OpenAccount/{accountnumber}")]HttpRequestMessage req,
              string accountnumber,
              [EventStream("Bank", "Account", "{accountnumber}")]  EventStream bankAccountEvents)
   {
       if (await bankAccountEvents.Exists())
       {
           return req.CreateResponse(System.Net.HttpStatusCode.Forbidden, $"Account {accountnumber} already exists");
       }
       else
       {
           // Get request body
           AccountOpeningData data = await req.Content.ReadAsAsync<AccountOpeningData>();

           // Append a "created" event
           DateTime dateCreated = DateTime.UtcNow;
           Account.Events.Opened evtOpened = new Account.Events.Opened() { LoggedOpeningDate = dateCreated };
           if (!string.IsNullOrWhiteSpace(data.Commentary))
           {
               evtOpened.Commentary = data.Commentary;
           }
           await bankAccountEvents.AppendEvent(evtOpened);

           // If there is an initial deposit in the account opening data, append a "deposit" event
           if (data.OpeningBalance.HasValue)
           {
               Account.Events.MoneyDeposited evtInitialDeposit = new Account.Events.MoneyDeposited()
               {
                   AmountDeposited = data.OpeningBalance.Value,
                   LoggedDepositDate = dateCreated,
                   Commentary = "Opening deposit"
               };
               await bankAccountEvents.AppendEvent(evtInitialDeposit);
           }

           // If there is a beneficiary in the account opening data append a "beneficiary set" event
           if (!string.IsNullOrEmpty(data.ClientName))
           {
               Account.Events.BeneficiarySet evtBeneficiary = new Account.Events.BeneficiarySet()
               { BeneficiaryName = data.ClientName };
               await bankAccountEvents.AppendEvent(evtBeneficiary);
            }
           return req.CreateResponse(System.Net.HttpStatusCode.Created, $"Account {accountnumber} created");
       }
   }
```

## 2. Getting the account balance


## 3. Depositing money

## 4. Withdrawing money