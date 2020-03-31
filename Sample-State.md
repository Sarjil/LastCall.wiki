```javascript
{
    entities: {
      checkins: {
        1: {
          id: 1,
          body: "excited to checkout this brewery!!",
          authorId: 1,
          beerId: 1,
          comments: []
        },
        2: {
          id: 2,
          body: "this brewery is off the hook!",
          authorId: 2,
          beerId: 3,
          comments: [5]
        },
        3: {
          id: 3,
          body: "heard so much about this place so I had to come here!",
          authorId: 2,
          beerId: 4,
          comments: [7]
        }
      },
      users: {
        1: {
          id: 1,
          username: "manbeerdude",
          email: "ManBeerDude188@gmail.com"
          checkIns: [1,3,7],
          commentIds: [1]
        },
        2: {
          id: 3,
          username: "beerlover369clap",
          email: "BeerLover369Clap@netscape.net"
          checkIns: [2,4,5]
          commentIds: [2, 3]
        }
      },
      beers: {
        1: {
          id: 1,
          name: "Samuel Adams Boston Lager",
          style: "Lager",
          breweryId: 1,
          checkinIds: [2]
        },
        2: {
          id: 2,
          authorId: 1,
          name: "Dos Eqius Amber",
          style: "Ale",
          breweryId: 2,
          checkinIds: [1, 3]
        },
        3: {
          id: 3,
          authorId: 2,
          name: "Heady Topper",
          style: "Double IPA",
          breweryId: 1,
          checkinIds: []
        }
      },
      breweries: {
        1: {
          id: 1,
          name: "The Alchemist",
          location: "Stowe, Vermont",
          beerIds: [3]
        },
        2: {
          id: 2,
          name: "Samuel Adams",
          location: "Boston, Massachusetts ",
          beerIds: [1]
        }
      },
      3: {
        id: 3,
        name: "Cuauhtemoc Moctezuma Brewery",
        location: "Monterrey, Mexico"
        beerIds: [2]
      },
      comments: {
        1: {
          id: 1,
          body: "Amazing beer!",
          authorId: 1
        },
        2: {
          id: 2,
          body: "Too bad they dont have 100-pack so I can drink this all alone at home",
          authorId: 2
        },
        3: {
          id: 3,
          body: "The only thing worse than this beer is Coors Lite",
          checkinId: 3,
          authorId: 3
        }
      }
    },
    ui: {
      loading: true/false
    },
    errors: {
      login: ["Incorrect username/password combination"],
      beerForm: ["Beer Form body can't be blank"]
    },
    session: { currentUserId: 1 }
}
```