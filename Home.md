5680e089-9e86-4105-b1a2-acd0Cd77653c

var dataToSign = $"Amount={request.Amount}&CancelUrl={request.CancelUrl}&CurrencyId={request.CurrencyId}&DeclineUrl={request.DeclineUrl}&Locale={request.Locale}&NotificationUrl={request.NotificationUrl}&OriginUrl=&PartnerId={request.PartnerId}&PartnerTransactionId={request.PartnerTransactionId}&PartnerUserId={request.PartnerUserId}&PayMethod={request.PayMethod}&PayType={request.PayType}&SuccessUrl={request.SuccessUrl}";

[AircashTestKey (1).zip](https://github.com/ivan-speh/AircashDemoApp/files/11760552/AircashTestKey.1.zip)


https://stage-frame-api.aircash.eu/api/v2/initiate

var request = new InitiateRequest
            {
                PartnerId = "5680e089-9e86-4105-b1a2-acd0Cd77653c",
                PartnerUserId = "a056a629-a696-4161-a62a-5ad1b266e0cf",
                PartnerTransactionId = "9d69fb4c-8fbc-4ac4-932c-73c6791d15",
                Amount = amount,
                CurrencyId = 978,
                PayType = 0,
                PayMethod = 2,
                NotificationUrl = "https://dev-simulator.aircash.eu/#!/app/aircashFrameV2",
                SuccessUrl = "https://dev-simulator.aircash.eu/#!/success",
                CancelUrl = "https://dev-simulator.aircash.eu/#!/cancel",
                DeclineUrl = "https://dev-simulator.aircash.eu/#!/decline",
                OriginUrl = "",
                Locale = "en-HR"
            };

var dataToSign = "Amount=10&CancelUrl=https://dev-simulator.aircash.eu/#!/cancel&CurrencyId=978&DeclineUrl=https://dev-simulator.aircash.eu/#!/decline&Locale=en-HR&NotificationUrl=https://dev-simulator.aircash.eu/#!/app/aircashFrameV2&OriginUrl=&PartnerId=5680e089-9e86-4105-b1a2-acd0cd77653c&PartnerTransactionId=9d69fb4c-8fbc-4ac4-932c-73c6791d15&PartnerUserId=a056a629-a696-4161-a62a-5ad1b266e0cf&PayMethod=2&PayType=0&SuccessUrl=https://dev-simulator.aircash.eu/#!/success";