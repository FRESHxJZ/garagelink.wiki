## Firestore collections

The [generated record classes](https://github.com/FRESHxJZ/garagelink/tree/main/lib/backend/schema) map the following Firestore keys to Dart fields. Preserve capitalization and underscores when writing data. A value returned by a getter can be a default for an absent field.

| Collection | Fields by type | Purpose |
| --- | --- | --- |
| users | Strings: email, display_name, photo_url, uid, phone_number, username, car. Timestamp: created_time. | Account and vehicle profile |
| partListings | Strings: partName, partDescription, make, model, category, subcategory, sellerId, condition, status. Integer: year. Double: price. String list: imageUrls. Timestamp: createdAt. | One part offered by a seller |
| conversations | References: buyerRef, sellerRef, listingRef. Reference list: participants. String: lastMessage. Timestamp: lastMessageTime. | Participants and listing associated with a thread |
| messages | References: conversationRef, senderRef. String: messageText. Timestamp: timestamp. Boolean: isRead. | Individual messages |
| survey_responses | Reference: user. Strings: type, category, comment, trigger. Integer: score. Timestamp: created_at. | Feedback and the prompt that collected it |

### Relationships

A seller can own multiple listings. The listing stores sellerId as a string. A conversation uses document references for its buyer, seller and listing. Each message points to a conversation and a sender. A feedback response can refer to a user.

### Example listing fields

    {"partName":"Alternator","year":2015,"make":"Honda","model":"Civic","price":85.0,"imageUrls":[]}

This partial example illustrates field types. Use native Firestore references and timestamps for those types in a complete record.

### Server-side records

Earlier design notes mention usernames (uid) and partSearchRateLimits (count and windowStart). They have no matching generated record classes in this export. Check the deployed backend before relying on them.

[Backend services](https://github.com/FRESHxJZ/garagelink/wiki/Backend-Services) · [Metrics](https://github.com/FRESHxJZ/garagelink/wiki/E.-Metrics)