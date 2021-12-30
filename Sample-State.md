
 ### {
    users: {
         1:{
                id:1,
                email: "Iamone@gmail.com",
                name: one,
         }
    },
    stocks: {
        stock_info: {
            99: {
                id: 99
                ticker: "AMD",
                companyName: "Advanced Micro Devices, Inc."
                exchange: NASDAQ
            }
        },
     company_info: {
            99: {
                id: 99,
                about: "Advanced Micro Devices, Inc. engages in the provision of semiconductor businesses...."
                ceo: "Lisa T.Su",
                employee: 12,600,
                headQuaters: "Santa Clara, California",
                founded: 1969.
         }
        },
     statistics: {
            99: {
                id: 99,
                marketCap:,
                priceEarningsRatio:,
                dividendYield:,
                avgVol:,
                highToday:,
                lowToday:,
                openPrice:,
                volume:,
                fiveTwoWeekHigh:,
                fiveTwoWeekLow:,
            }
        }
       },
    watchlists: {
        10: {
            id: 10,
            watcher_id: 2,
            stock_id: 1 
        }
    }
    ui: {
        loading: true,
        signUpModal: "signup",
        tradeModal: "trade"
    },
    session: {
        currentUserId: 1,
    }
    errors: {
        login: ["You have entered invalid credentials"],
        buy: ["Not enough funds"]
    }
 }