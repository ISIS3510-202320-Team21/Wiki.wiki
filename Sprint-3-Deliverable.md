# Features
# Business Questions
1. 
2. 
3.
4.
5.
6.
# Eventual connectivity Strategies
- User actions will be limited when there's no connection. No data modification requests will be allowed.
- Weather API connection will display an Offline text instead of the weather.
- App will display a message notifying the lack of internet.
# Local Storage Strategy
- The currently-logged-user's information will be stored locally in order to persist this information between views and in the case of a connection loss. We will also store approved matches for the user so that they can be viewed even without the internet.

# Multi-Threading Strategy

The Backend API requests are all handled asynchronously. In the iOS app is implemented using the dataTask function and guard control structure which allows us to perform asynchronous http requests.
