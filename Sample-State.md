<p>
{
    users: {
        user_info: {
            1:{
                id:1,
                email: "Iamone@gmail.com",
                name: one,
            }
        },
        security_settings: {
            1:{
                two_factor_authentication: true
                device_security: pin
            }
        }
    },
    notifications: {
        alert:{
            5000:{
                id:5000,
                accountInactivity: "your account was inactivated for over 365 days and will be disabled with continuedd inactiviy in 14 days"
            }
        }
    }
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
            stocks: []
        }
    }
    ui: {
        loading: true,
        signUpModal: "signup",
        tradeModal: "trade"
    },
    session: {
        currentUserId: 1,
        currentStocksWatching:[15,20]
    }
    errors: {
        login: ["You have entered invalid credentials"],
        buy: ["Not enough funds"]
    }
}
</p>