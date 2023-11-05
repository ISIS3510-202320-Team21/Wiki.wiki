# Features
# Business Questions
1. What is the most common weather condition on the courts when users make a reservation? (Type 4: )
2. What are the most inquired about sports during the week? (Type 2: )
3. Which court has provided the best experience in matches? (Type 4: )
4.
5.
6.
# Eventual connectivity Strategies
- User actions will be restricted when there is no connection. No data modification requests will be allowed.
- The Weather API connection will display an 'Offline' message instead of the weather data when users lose their connection.
- App will display a snackbar message notifying the lack of internet.
- When the connection is lost, only approved and completed matches will be displayed in the 'My Matches' section, along with an 'offline' message accompanied by an icon.
# Local Storage Strategy
- The currently-logged-user's information will be stored locally in order to persist this information between views and in the case of a connection loss. We will also store approved matches for the user so that they can be viewed even without the internet.

# Multi-Threading Strategy

The Backend API requests are all handled asynchronously. In the iOS app is implemented using the dataTask function and guard control structure which allows us to perform asynchronous http requests.
