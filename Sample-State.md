```
{ 
    entities: {
        users: {
            1: {
                id: 151,
                email: "GaryOak@OakLabs.com"
            },
            2: {
                id: 251,
                email: "AshKetchum@OakLabs.com"
            }
        },
        sneakers: {
            1: {
                id: 93,
                name: "Jordan 1",
                description: "The first Air Jordan model",
                release_date: 01/01/01,
                sku: "30994-49DY",
                brand: "Jordan Brand",
                colorway: "Clay Greens",
                silhouette: "High Top",
                category: "Basketball",
            },
            1: {
                id: 94,
                name: "Jordan 3",
                description: "The third Air Jordan model",
                release_date: 01/01 /01,
                sku: "30994-495Y",
                brand: "Jordan Brand",
                colorway: "True Blues",
                silhouette: "Mid Top",
                category: "Basketball",
            }
        },
        listings: {
            1: {
                id: 14,
                sneakerId: 24,
                userId: 15,
                size: 9,
                price: 250
            },
            5: {
                id: 15,
                sneakerId: 25,
                userId: 35,
                size: 9,
                price: 250
            }
        },
        shoppingCart: {
            1: {
                userId: 25,
                listingId: 21
            },
            2: {
                userId: 15,
                listingId: 200
            }
        }
 
    }
    session: { currentUserId: 23 },
    ui: {
        loading: true / false
    },
    errors: {
        login: ["Incorrect username/password combination. Please try again."]
    }
}
```