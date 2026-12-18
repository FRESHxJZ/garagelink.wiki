## GarageLink

A driver looking for an alternator needs to narrow the search by vehicle before comparing prices. GarageLink brings the part name, year, make and model into the same search. Sellers can describe a part, add photos, set a price and update its availability.

### Who uses it

- Drivers and first-time repairers need a starting point for a search.
- Mechanics and experienced enthusiasts need precise vehicle and part details.
- Sellers need a way to manage listings as inventory changes.

[User research](https://github.com/FRESHxJZ/garagelink/blob/main/docs/UserResearch.md) found that 12 of 23 respondents struggled to get started or identify the correct part. That finding motivates the vehicle filters. Search results alone do not guarantee compatibility.

### Scope of the FlutterFlow export

The app uses Flutter, Firebase Authentication, Firestore, Storage and Cloud Functions. The exported screens cover accounts, profiles, search, listing management, conversations and chat. The feedback sheet collects responses for the team.

The [Golden Path](https://github.com/FRESHxJZ/garagelink/issues/5) extends from login through comparison and purchase. A sold listing records the seller’s status update. Verify payment and order confirmation separately. Community discussions, meetups and vehicle build showcases remain product goals.

### Development priorities

Keep navigation accessible on phones, tablets and browsers. Test search with varied vehicle ages and budgets. Verify the search provider in the deployed backend before assuming the client uses SerpApi directly.

[Architecture](https://github.com/FRESHxJZ/garagelink/wiki/B.-Architecture) · [Screen flows](https://github.com/FRESHxJZ/garagelink/wiki/C.-UX-Flow) · [Personas](https://github.com/FRESHxJZ/garagelink/blob/main/docs/PERSONAS.md)