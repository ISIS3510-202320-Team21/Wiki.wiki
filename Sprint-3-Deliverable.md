# Features
# Business Questions
1. What is the most common weather condition on the courts when users make a reservation? (Type 4: )
2. What are the most inquired about sports during the week? (Type 2: )
3. Which court has provided the best experience in matches? (Type 4: )
4.
5.
6.
# Eventual connectivity Strategies
Connectivity strategies will only be applied when there is no network, as slow network connections do not significantly impact our application's performance. Users will be notified of no network connectivity. We utilize a state manager to continuously monitor the device's connection status. This allows us to update application states based on the network connection's status. Also, to minimize data usage when the connection is reestablished, we have implemented mechanisms that optimize requests to the server. For example, failed requests due to a lack of connection are stored and reattempted once the connection is restored. User actions are synchronized with server actions when the connection is restored. This is achieved by managing requests that are stored locally when there is no connection and reattempted once the connection is available. These requests do not directly interfere with data synchronization between the server and the user.
- When there is no network connection, user actions will be restricted, preventing any data modification requests.
- The Weather API connection will display an 'Offline' message instead of the weather data when users lose their connection.
- In such scenarios, the app will also display a snackbar message to notify users of the lack of internet.
- When the connection is lost, only approved and completed matches will be displayed in the 'My Matches' section, along with an 'offline' message accompanied by an icon.
# Local Storage Strategy
- The currently-logged-user's information will be stored locally in order to persist this information between views and in the case of a connection loss. We will also store approved matches for the user so that they can be viewed even without the internet.

# Multi-Threading Strategy

The Backend API requests are all handled asynchronously. In the iOS app is implemented using the dataTask function and guard control structure which allows us to perform asynchronous http requests.
