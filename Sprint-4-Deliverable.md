# Value Proposition
The value proposition of the proposed sports app for Los Andes University lies in its multifaceted approach to addressing campus-specific challenges and enhancing student life. By facilitating connections between students seeking sports partners, the app directly tackles the underutilization of campus sports facilities. Its integration with the university's reservation systems ensures efficient scheduling and optimal resource use.

Moreover, the app extends its benefits beyond sports coordination. It actively promotes health and wellness through personalized fitness programs and tips, contributing significantly to the students' overall well-being. This holistic approach not only fosters physical activity but also cultivates community engagement and camaraderie among students.

Financially, the app's diversified revenue model - encompassing advertisements, premium subscriptions, partnerships, merchandise sales, and potential university sponsorship - ensures its sustainability and growth. This strategy aligns with the university's objectives, offering a practical solution that enhances sports engagement, community building, and convenience for students.

In essence, the app's value proposition is its ability to seamlessly blend sports coordination with wellness promotion, community engagement, and a sustainable business model, positioning it as an indispensable tool for enhancing the campus experience at Los Andes University.

# Micro Optimizations

# Features
## Sprint 2
1. Login and Signup. _**Brian R | ? iOS team**_
2. Creation of matches. _**Brian R | ? iOS team**_
3. Show user's local weather. _**Juan S. Hoyos | ? iOS team**_
4. Landing page. _**Juan S. Hoyos | ? iOS team**_
## Sprint 3
1. Prediction of what sport the users would likely to play in the next few days. **_Brian R._**
2. Calculate which is the favorite weather for users to reserve matches. **_Juan S. Hoyos._**
## Sprint 4
1. The feature displays a Pie Chart of matches per sport, visually representing each sport's popularity and encouraging diverse physical activity for balanced fitness. **_Brian R._**

2. The feature displays a virtual podium showcasing the user's top 3 sports partners for the week, visually celebrating these key connections and encouraging continued collaboration and community engagement. **_Brian R._**

3. The feature sends a push notification to the users device when a match that has been confirmed by both players is 5 minutes into the future reminding both the match, the sport and the sport partner's name. **_Juan R Diaz_**

4. The feature allows users to send claims regarding their experiences on the app. **_Juan S. Hoyos._**

4.  
# Business Questions
## Sprint 1
### Type 2
- How often does the user uses the app in a week? **_Juan R Diaz_**

### Type 4
- What sports are being booked the most in the most expensive/luxurious courts in the city? _**Brian R.**_
- Is there a most popular court in the city? _**Juan S. Hoyos.**_

## Sprint 2
### Type 2
- Are the users mostly of the University of Los Andes? **_Brian R._**
- What is the user’s favorite sport? _**Juan S. Hoyos.**_
### Type 4
- Are there peak hours when the courts are more popular? **_Juan R Diaz_**
## Sprint 3
### Type 2
- Who is the user's most played adversary? **_Juan R Diaz_**
### Type 3
- What are the most inquired sports during the week? **_Brian R._**
### Type 4
- What is the most common weather condition on the courts when users make a reservation? **_Juan S. Hoyos._**
## Sprint 4
### Type 2
- What patterns of user interaction with removed matches can inform about feature preferences for future app updates? _**Brian R.**_
- When was the user's last match scheduled? _**Juan R Diaz**_
- What are the recommended weathers for playing certain sports? **_Juan S. Hoyos._**

# Eventual connectivity strategies
## Sprint 3
- When there's a loss of internet connection, a SnackBar notification will appear, displaying a message such as "Internet connection lost. Please check your connection." _**Brian R. | ? iOS team**_

- The 'Preferred Match' feature will indicate a lack of internet connectivity with a message like "No internet connection available." _**Brian R. | ? iOS team**_
## Sprint 4

- Pie Chart of Matches Per Sport: When offline, the app will display this data from Local Storage. To indicate the offline status, an "Offline" indicator will appear in the top right corner, beneath the user's name. This ensures users are aware they are viewing stored data and not real-time updates. _**Brian R. | ? iOS team**_

- Virtual Podium for Top Weekly Sports Partners: Similarly, this feature will access data from Local Storage in offline mode. An "Offline" message will also be displayed in the top right corner, alerting the user that the information is based on the most recent online data. _**Brian R. | ? iOS team**_

# Local Storage Strategies

## Sprint 3
- The currently-logged-user's information will be stored locally in order to persist this information between views and in the case of a connection loss. **_Brian R. | ? iOS team_**

- The most frequently accessed sports of the week are saved in local storage and are only queried if there is no internet connection. They are updated each time they are fetched from the internet, ensuring they reflect the most current status. **_Brian R. | ? iOS team_**

## Sprint 4
- Pie Chart of Matches Per Sport: The count of matches for each sport will be stored in local Storage. This allows for the efficient storing and retrieving of data specific to the user's sports activities, facilitating the dynamic generation of the personalized pie chart. **_Brian R. | ? iOS team_**
- Virtual Podium for Top Weekly Sports Partners: The details of the user's top three sports partners for the week will be separately stored. This method ensures a quick and effective loading of the podium feature, highlighting the user's most frequent sports interactions for that week. **_Brian R. | ? iOS team_**

The utilization of Local Storage for both the Pie Chart of Matches Per Sport and the Virtual Podium for Top Weekly Sports Partners is vital for enhancing the app's performance and user experience. By storing match counts and details of the top sports partners locally, the app ensures efficient data retrieval and processing. This approach is key for the dynamic generation of the personalized pie chart and the swift loading of the virtual podium feature. It allows for an immediate, real-time display of user-specific data, which is crucial in keeping the user engaged and providing a seamless interaction with the app's features.

# Multi-Threading Strategies
## Sprint 3
### Flutter
All our backend calls are based on async, utilizing the repository design pattern to ensure that all interactions with the server are asynchronous. This approach, combined with async-await usage for certain calendar-related operations in Flutter, guarantees that our application remains responsive and efficient. The asynchronous programming libraries adeptly manage threading and task scheduling without overwhelming the main thread, keeping the UI fluid and responsive. 
## Sprint 4
### Flutter
In Flutter, multithreading enhances both the Pie Chart and Virtual Podium features. For the Pie Chart, which displays matches per sport, background processing of match data ensures the UI remains responsive. The Virtual Podium, showcasing the week's top sports partners, similarly benefits from multithreading to handle data computations separately, keeping the interface smooth. This approach allows both features to efficiently manage data-intensive operations without compromising the user experience, ensuring quick, responsive updates to these visually engaging elements of the app. **_Brian R. | ? iOS team_**

# Caching Strategies
## Sprint 3
We've incorporated a caching system to retain static images utilized within the application, including icons and logos. These cached images remain constant and do not undergo changes over time. In the event of cache clearance, the same images are reloaded. To ensure the seamless restoration of images after cache clearance, we've implemented a scheduled job to monitor the cache and perform image restoration as needed.
## Sprint 4


# Views
