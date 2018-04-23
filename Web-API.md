# Basic Requirements
As currently implemented, tq-backside-servlet supports a simple REST protocol with these features:
* Each application can specify a REST address; for instance, given a base URL such as http://server.org/, the TopicMap application adds "tm/" to that address.
* A JSON formatted message is added to the address.

The JSON message includes several required fields, then individual applications add other fields. Required fields are:
* verb -- a **Verb** for the application to use
* UserId
* UserIP -- user's IP address -- not presently used but must be an empty string
* sToken -- SessionToken -- returned to the client on authentication

# Applications
## Account Management
## Authentication
## TopicMap
### Fetching
#### Simple Fetching
Simple fetching of a topic from the TopicMap requires the topic's id, known to the system as a **locator**. That locator is frequently supplied in index views, hyperlinks, and so forth.
* The locator is specified in a "lox" field
* The verb is "GetTopic"
#### Complex Fetching
Complex fetching entails different verbs and possibly other fields.

### Storing