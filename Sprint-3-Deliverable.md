# Features
1. Login and Signup

2. Creation of matches

3. Profile viewing

4. Landing page

5. Prediction of what sport the users would likely to play in the next few days

6. User takes photo for profile picture

7. Show user's local weather

# Business Questions
1. What is the most common weather condition on the courts when users make a reservation? (Type 4: We can sell this data to court owners so they can know users' preferred weather conditions for playing their matches and make decisions about pricing based on the weather).
2. What are the most inquired sports during the week? (Type 2: With this data, we can determine which sports are trending and provide intelligent recommendations to the user).
3. Which court has provided the best experience in matches? (Type 4: This data can be sold to court owners so that they can receive feedback about the overall user experience at their courts and make improvements if necessary).
4. Who is the user's most played adversary? (Type 2: With this data we can identify the users friends and recommend a better, quicker way to do matchmaking)
5. How many matches does the user book weekly on average? (Type 4 & 2: We could use this information to profile our users and sell that information to sporting brands who might look for regular athletes or gyms that look for new recruits.
6. How many matches has the user cancelled in the last month? (Type 2: We could use this information to limit the usage of our services to users who are likely to cancel their match, thus increasing the users satisfaction)  
# Eventual connectivity Strategies
Our connectivity strategies come into play exclusively in situations where no network connection is available. In the case of slower network connections, which have minimal impact on our application's performance, these strategies remain dormant. We have implemented a robust state manager to continually monitor the device's connection status, enabling us to adjust application states based on the network connection's availability.

To optimize data usage when connectivity is restored, we've introduced mechanisms designed to enhance server requests. For instance, when a request fails due to a lack of connection, we store it for later retry once the connection is reestablished. This ensures that user actions are synchronized with server actions when connectivity returns. These locally stored requests are processed without directly interfering with the broader data synchronization between the server and the user.
- When there is no network connection, user actions will be restricted, preventing any data modification requests.
- The Weather API connection will display an 'Offline' message instead of the weather data when users lose their connection.
<img width="340" alt="Captura de pantalla 2023-11-06 a la(s) 11 05 10 p m" src="https://github.com/ISIS3510-202320-Team21/Wiki/assets/78188265/319bbbf0-dd5e-40fe-acaf-9448ae648a29">

- In such scenarios, the app will also display a snackbar message to notify users of the lack of internet.
<img width="336" alt="Captura de pantalla 2023-11-06 a la(s) 11 07 45 p m" src="https://github.com/ISIS3510-202320-Team21/Wiki/assets/78188265/5c32f941-a795-452b-9638-3e54fb415cfa">

- When the connection is lost, only approved and finished matches will be displayed in the 'My Matches' section, along with an 'offline' message accompanied by an icon.
<img width="350" alt="Captura de pantalla 2023-11-06 a la(s) 11 10 54 p m" src="https://github.com/ISIS3510-202320-Team21/Wiki/assets/78188265/799371ae-e932-4630-a8a3-d76b36ea1396">

# Local Storage Strategy
We employ local storage to retain various types of data, enhancing the user experience. This includes the user's profile, encompassing their status, essential personal details, and match-related information. Additionally, we store fundamental information about approved and completed matches.

To bolster data security, we locally encrypt the user's basic personal information. Each time a user logs in, this data is updated locally to ensure that the most recent information is readily available in case of a connection loss. To maintain data consistency, local data is overwritten with each login, ensuring the accuracy of stored information.

Furthermore, when a user experiences a network interruption, we intelligently cache certain permissible requests locally. When the connection is reestablished, these requests are automatically dispatched to the server. This ensures a seamless and responsive user experience.

- The currently-logged-user's information will be stored locally in order to persist this information between views and in the case of a connection loss. 
- Additionally, approved and finished matches' details are stored locally to allow users to access them even without an internet connection.
- The most frequently accessed sports of the week are saved in local storage and are only queried if there is no internet connection. They are updated each time they are fetched from the internet, ensuring they reflect the most current status.

# Multi-Threading Strategy
In our application, both the backend and the frontend are meticulously designed to handle concurrent operations seamlessly. In the backend, we utilize the Python threading library to execute multiple tasks simultaneously, optimizing our server's performance and responsiveness. Meanwhile, on the Flutter frontend, we adopt Dart's async library, allowing us to perform asynchronous operations effectively.
## Flutter
All our backend calls are based on async, utilizing the repository design pattern to ensure that all interactions with the server are asynchronous. This approach, combined with async-await usage for certain calendar-related operations in Flutter, guarantees that our application remains responsive and efficient. The asynchronous programming libraries adeptly manage threading and task scheduling without overwhelming the main thread, keeping the UI fluid and responsive.
## iOS
We have not encountered the need for more complex concurrency management strategies, as our current threading and async operations handle the application's load well. Backend API requests are handled asynchronously, and in our iOS app, we use the dataTask function with guard clauses to perform HTTP requests, ensuring fast and efficient network communication without blocking the user interface.

# Cache Strategies
We've incorporated a caching system to retain static images utilized within the application, including icons and logos. These cached images remain constant and do not undergo changes over time. In the event of cache clearance, the same images are reloaded. To ensure the seamless restoration of images after cache clearance, we've implemented a scheduled job to monitor the cache and perform image restoration as needed.

# Ethics
[ETHICS VIDEO](https://youtu.be/uPhxMeo5mOA)
