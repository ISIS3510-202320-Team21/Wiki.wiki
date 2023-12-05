# Value Proposition
The value proposition of the proposed sports app for Los Andes University lies in its multifaceted approach to addressing campus-specific challenges and enhancing student life. By facilitating connections between students seeking sports partners, the app directly tackles the underutilization of campus sports facilities. Its integration with the university's reservation systems ensures efficient scheduling and optimal resource use.

Moreover, the app extends its benefits beyond sports coordination. It actively promotes health and wellness through personalized fitness programs and tips, contributing significantly to the students' overall well-being. This holistic approach not only fosters physical activity but also cultivates community engagement and camaraderie among students.

Financially, the app's diversified revenue model - encompassing advertisements, premium subscriptions, partnerships, merchandise sales, and potential university sponsorship - ensures its sustainability and growth. This strategy aligns with the university's objectives, offering a practical solution that enhances sports engagement, community building, and convenience for students.

In essence, the app's value proposition is its ability to seamlessly blend sports coordination with wellness promotion, community engagement, and a sustainable business model, positioning it as an indispensable tool for enhancing the campus experience at Los Andes University.

# Micro Optimizations

## iOS

### Login and Logout

The user data is stored in a shared class called Global parameters to manage the session. This was implemented on the main thread, but using the GDC and an async task, we managed to lower the CPU Usage percentage in the main thread by 10%.

#### _Code_:

##### Before:
<img width="729" alt="Screenshot 2023-12-04 at 10 38 44 PM" src="https://github.com/ISIS3510-202320-Team21/Wiki/assets/11788147/d4bb2b6d-3e3f-4736-a42a-1b0eb392fcf9">

##### After:
<img width="729" alt="Screenshot 2023-12-04 at 10 47 53 PM" src="https://github.com/ISIS3510-202320-Team21/Wiki/assets/11788147/83e06fbc-8891-4792-b419-cbe97e2567b8">

#### CPU:

##### Before:
<img width="729" alt="Screenshot 2023-12-04 at 10 44 39 PM" src="https://github.com/ISIS3510-202320-Team21/Wiki/assets/11788147/821d9716-2b71-45ee-aab9-741cf605cdfa">

##### After:
<img width="729" alt="Screenshot 2023-12-04 at 10 43 59 PM" src="https://github.com/ISIS3510-202320-Team21/Wiki/assets/11788147/1163cda0-1aef-4968-8734-561013406d5e">

### SignUp View
Colors were constantly created to supply for the GUI needs. With this micro optimization, only one variable was used to store the color and reuse it. In this way we reduced the amount of memory being allocated for this functionality.

#### _Code_:
![PHOTO-2023-12-04-22-45-22](https://github.com/ISIS3510-202320-Team21/Wiki/assets/11788147/6dc4f55c-97b9-4473-8c50-12ffc9bd9b26)

##### Memory:
##### Before:
<img width="770" alt="Screenshot 2023-12-04 at 10 58 13 PM" src="https://github.com/ISIS3510-202320-Team21/Wiki/assets/11788147/ddd2a135-4ae4-459b-9b34-198d1f106aad">

##### After:
<img width="770" alt="Screenshot 2023-12-04 at 10 59 45 PM" src="https://github.com/ISIS3510-202320-Team21/Wiki/assets/11788147/2e10a48c-3178-44de-9b13-f386c4bbea17">

#### Conclusions:
Multi-threading strategies allow for a more efficient CPU usage in the app. Particularly, even small percentage reductions can have positive impacts on the performance if we wish to maintain a certain threshold. In addition, smart variable handling proved to effectively reduce the amount of memory being allocated for the same scenario.

## Flutter

### Login and Logout

There are multiple instances where Theme.of(context) is called to access various aspects of the theme, such as text styles and color schemes. These calls are repeated throughout different parts of the build method. A micro-optimization can be applied by centralizing the access to the theme attributes at the beginning of the build method and then reusing these references throughout the code. This approach reduces the number of times Theme.of(context) is invoked, which can be beneficial, especially if the build method is called frequently.

#### _Code_:

##### Before:
![MicroOptimizationBefore](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/10d12eb9-27ae-4ac6-b62a-ffc84ca2b420)
##### After:
![MicroOptimization](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/28fd8028-0434-4286-9740-f1935b16aa87)


#### Memory:

##### Before:
Login:

![image](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/c82144fd-df44-44df-ab8e-3542af79cac0)

Logout:

![image](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/ee9ee3ee-cc22-44af-968a-dbc50e07d3cc)

##### After:
Login:

![image](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/a6338c77-11de-45e0-a156-20f368785443)

Logout:
![image](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/91cec594-8e4d-4b34-a250-9816e73f9fec)

#### CPU:

##### Before:

Login:

![image](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/035466ca-dff3-4a4d-b956-a85573c9a3c4)

Logout:

![image](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/beb8dbef-c8f6-426e-97a8-c933ee743dc0)

##### After:

Login:

![image](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/b60624e2-2e42-4231-b5d0-176dcfefc466)

Logout:

![image](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/60cfa2e0-d827-43bb-a3df-348264c96d2a)


#### Conclusions:
Improvements in memory management post-optimization are evident. The login process graph indicates a reduction in memory usage, suggesting a lower amount of memory allocation and potentially fewer garbage collection (GC) events, which is beneficial for performance. Similarly, the logout process optimizations have resulted in decreased and more stable memory utilization, hinting at more efficient and consistent memory release. In essence, the applied micro-optimizations have enhanced memory efficiency for both processes, contributing to a smoother and more effective application performance. These findings underscore the effectiveness of the optimization strategy in resource management within a Flutter application.

The CPU Flame Chart comparisons before and after optimizations indicate a substantial performance improvement. Before optimization, the CPU profile exhibits longer and more frequent high-intensity processing spikes, indicative of heavy computation or rendering tasks. Post-optimization, these spikes are markedly reduced, showing a shorter duration of intensive CPU usage. This implies that concurrent operations, potentially due to better state management or reduced redundant rendering, are more effectively managed. The reduced peak width in the post-optimization chart suggests that frame rendering and associated computations are completing more rapidly, leading to an overall reduction in CPU workload. This is demonstrative of a more performant and resource-efficient application, likely contributing to a smoother user experience
### Signup

A micro-optimization can be applied to the way the initState method loads the data for roles, universities, and genders. Currently, the initState method is dispatching three separate events to the FetchBloc to load each data type individually. This approach can be optimized by combining these data fetches into a single event, thereby reducing the number of state changes and potentially streamlining the data loading process.

##### Before:
![MicroOptimizationBefore](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/c6b03d5c-4da2-431b-a081-a50c8ca99a80)
##### After:
![MicroOptimizationAfter](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/a97c6134-0e3e-4194-9516-a4e14881db43)

#### Memory:
##### Before:
![image](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/c53e344b-65a4-4eb2-9eed-3ea7472a2eeb)

##### After:
![image](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/24baa591-582d-4c66-b536-871e6263cdb1)

#### CPU:

##### Before:

![image](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/cc6bc987-cf66-4276-a7f0-1edff75dce12)

##### After:

![image](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/ef24f2c8-723f-452d-be96-e82589b393ea)

#### Conclusions:

The memory charts we're looking at show a positive impact on the memory management of the Flutter application, particularly during the signup process. Initially, the application displayed higher memory allocation with noticeable peaks. This was likely due to the initState method triggering three separate events to load data for roles, universities, and genders, leading to increased memory usage and a higher number of garbage collection (GC) events, as seen in the purple triangles on the "before" chart.

After optimizing the process by consolidating data fetching into a single event, the "after" chart reveals a more stable and lower memory allocation pattern. The smoother line and reduced peaks indicate a more efficient memory usage. Furthermore, the decrease in GC events suggests that the application experiences less memory pressure, contributing to a smoother performance.

The "before" optimization Flame Chart clearly indicated a substantial amount of function calls and processing activity, as evidenced by the dense and tall stack frames. These were signs of multiple, possibly redundant, operations taking place during the rendering of frames, which could result in inefficiencies and longer processing times.

After applying the optimizations, the "after" Flame Chart revealed a streamlined profile with fewer and shorter stack frames. This suggested a reduction in function calls and a more efficient execution path. The simplified stacks pointed to a reduction in the complexity of the rendering process and a decrease in the execution time of functions.

The profiling session's duration also appeared to be reduced in the "after" chart, demonstrating that frames were being processed more quickly. This improvement would likely translate to a more responsive and fluid user interface, with reduced lag and smoother animations.


### Create Match

As the most crucial micro-optimization, I focused on managing state and subscriptions in the initState and dispose methods. This is essential for efficient resource management and preventing memory leaks, which are critical for the performance of any app.
In the code, I noticed a subscription to connectivity changes using Connectivity().onConnectivityChanged.listen(_updateConnectionStatus). It's vital to handle this properly to avoid memory leaks. I made sure to cancel this subscription in the dispose method, which is an excellent practice. However, I went further to ensure that all other subscriptions and resources are similarly managed.
This optimization is crucial as it helps ensure the efficient use of device resources and prevents performance or stability issues related to memory leaks. In Flutter apps, especially those handling complex states and data, I believe that careful resource management is key for optimal performance.

#### _Code_:

## After (There was nothing before)

![MicroOptimizationAfter](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/5f2a60f3-f8eb-4f50-a2bc-ba264e0e05f6)

#### Memory:

##### Before:

![image](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/390ab891-3390-4141-97ca-58598a2e6bdb)

##### After:

![image](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/782a9c1c-dd19-44d5-8401-c82507cb09c0)

#### CPU:

##### Before:

![image](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/8e7729e8-f10d-4e8b-8dab-9c85d94a40f9)

##### After:

![image](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/dad7e95a-f183-4ab6-95f3-812f5adabda7)

#### Conclusions:
The memory charts reflect the impact of optimizations made during the creation of a match in a Flutter application. Initially, the application displayed memory usage with several peaks, which likely stemmed from multiple initState method events. The "before" chart shows these peaks along with frequent garbage collection (GC) events, indicated by the purple triangles, suggesting that the application was dealing with a significant amount of memory allocation and deallocation.

After refining the process by managing state and subscriptions more effectively, particularly by ensuring the cancellation of subscriptions in the dispose method, the "after" chart exhibits a more uniform memory usage with fewer and lower peaks. The reduction in GC events points to more controlled memory usage, implying that fewer resources are being allocated and deallocated unnecessarily. This change indicates that the application is now utilizing device resources more efficiently and is less prone to performance issues or stability problems that could arise from memory leaks.

The examination of the Flame Charts for the 'Create Match' feature in the Flutter application showed a substantial amount of processing before the optimizations. The first chart indicates a high volume of function calls, with a considerable depth of stack frames, which suggests a complex rendering process. This complexity could potentially lead to increased CPU usage and longer frame rendering times.

Following the optimizations, which focused on the efficient management of state and subscriptions, the second Flame Chart exhibits a notable reduction in the complexity of stack frames. The operations are less nested, and the overall frame rendering time is reduced, as indicated by the shorter duration of the profiling session. This streamlined profile in the Flame Chart suggests that the optimizations have effectively reduced the number of function calls and execution time.

Overall, the improvements made in the careful management of resources, such as handling connectivity changes and other subscriptions, have had a positive effect on the memory management of the application, as evidenced by the comparative analysis of the memory charts before and after the optimizations.
The optimizations, particularly the careful management of subscriptions and the appropriate disposal of resources, have evidently led to a more efficient rendering process. This efficiency is crucial for performance, as it ensures that device resources are utilized judiciously, reducing the likelihood of memory leaks and improving the responsiveness of the application. The group has successfully enhanced the performance of the 'Create Match' feature, as reflected by the Flame Charts.

### Load Statistics

First, in terms of StreamSubscription Management, the _connectivitySubscription is employed to monitor connectivity changes. Properly handling this subscription is essential to avert memory leaks. It's imperative to cancel this subscription within the dispose method, adhering to the best practice of disposing of subscriptions when they are no longer needed.
Secondly, for Timer Management, the _updateTimer orchestrates periodic updates. Effectively managing timers is pivotal to prevent memory leaks. Ensuring that the timer is canceled within the dispose method is paramount. This action prevents callbacks from executing after the widget has been disposed of, safeguarding against unexpected behavior and resource leaks.
Additionally, an optimization strategy includes Avoiding Unnecessary State Updates. In the _updateConnectionStatus method, setState is employed to update the isOffline state. It's essential to exercise discretion and update state only when necessary. Superfluous calls to setState can trigger unnecessary widget rebuilds, potentially impacting performance negatively.

#### _Code_:

## After (There was nothing before)
![loadedStatistics](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/19e931ef-8bfd-4a83-be5a-dfd77f7eb5ce)

#### Memory:

##### Before:
![image](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/cd92d991-4971-4122-87a2-5055fc0aa710)

##### After:
![image](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/15970e0b-56ea-4b0b-87bd-77dffa4cfa3f)

#### CPU:

##### Before:
![image](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/00b0e77c-af30-4f55-863e-805fb8944c4c)

##### After:
![image](https://github.com/ISIS3510-202320-Team21/Wiki/assets/69652100/7e7507cf-43cd-467a-af71-7f51784551d8)

#### Conclusions:

Reviewing the memory charts for the 'Load Statistics' feature after optimizations in StreamSubscription and Timer Management, we observe a notable improvement in memory usage. The 'before' optimization chart shows memory allocation with peaks, possibly due to multiple initState method events triggering separate streams and timers. These events can cause increased memory usage and more frequent garbage collection (GC) events, as indicated by the purple triangles.

After the implementation of optimizations, the 'after' chart demonstrates a more consistent and lower pattern of memory allocation. Fewer GC events suggest that the application is now under less memory pressure, reflecting more efficient management of resources.

This efficiency is largely attributed to the diligent handling of the _connectivitySubscription within the dispose method, ensuring it is canceled and not left to linger, thus preventing memory leaks. Furthermore, the careful management of the _updateTimer, ensuring it is canceled when the widget is disposed of, prevents unnecessary callbacks from executing, which also contributes to preventing memory leaks.

Moreover, by avoiding unnecessary state updates in the _updateConnectionStatus method, the application avoids redundant widget rebuilds, which not only preserves memory but also CPU resources. In conclusion, these optimizations in resource management have led to a leaner memory footprint and more optimal performance, as evident in the 'after' memory chart.

The CPU Flame Charts for the 'Load Statistics' feature exhibit a significant transformation before and after the applied optimizations.

Before the optimizations, the Flame Chart is characterized by a dense set of function calls and a high degree of nested calls, as evidenced by the tall and complex stacks. This complexity implies a substantial amount of work being done by the CPU to handle frame rendering, which can result in longer processing times and potentially less responsive UI.

After the optimizations, there is a notable reduction in the complexity of the Flame Chart. The stacks are shorter and less dense, indicating fewer nested function calls and a decrease in CPU workload. This simplification is a direct result of the effective management of StreamSubscriptions and Timers, as well as the careful use of setState to avoid unnecessary widget rebuilds. The duration of the profiling session is significantly shorter, indicating faster frame processing and, consequently, a more efficient use of CPU resources.

In summary, the group's optimizations led to a considerable decrease in CPU processing time during the 'Load Statistics' feature operation. This is a clear indication of improved performance, with the application likely offering a smoother user experience due to the more efficient use of CPU resources.

### HOME
There are some lines of code that could be optimized in order to improve the app's performance. To do so, we analyze our code first and found that there where methods that were being called many times and that affected the code performance. Also, there where some widgets that didn't had the const value so they were being renderized too many times. Also, we found the importance to create a dispose method to keep improving the app's performance.

#### _Code_:

## Before
<img width="454" alt="Screenshot 2023-12-04 at 8 37 40 PM" src="https://github.com/ISIS3510-202320-Team21/Wiki/assets/78188265/28e525a7-4546-4fc3-a96e-2a013225c59a">
<img width="502" alt="Screenshot 2023-12-04 at 8 39 31 PM" src="https://github.com/ISIS3510-202320-Team21/Wiki/assets/78188265/cf98763a-4691-464e-98e0-d4b8c4b95354">


## After
<img width="443" alt="Screenshot 2023-12-04 at 8 52 00 PM" src="https://github.com/ISIS3510-202320-Team21/Wiki/assets/78188265/9430be3b-0c0e-4dc5-a561-e64a043fe0e5">
<img width="531" alt="Screenshot 2023-12-04 at 8 39 46 PM" src="https://github.com/ISIS3510-202320-Team21/Wiki/assets/78188265/e12b2c13-4c27-40e6-8cfe-6a648761c0fe">



#### CPU:

##### Before:
<img width="1337" alt="Screenshot 2023-12-01 at 6 21 45 PM" src="https://github.com/ISIS3510-202320-Team21/Wiki/assets/78188265/3518a585-d1f6-4cb2-8d33-9712823caca2">

##### After:
<img width="1530" alt="Screenshot 2023-12-04 at 9 03 10 PM" src="https://github.com/ISIS3510-202320-Team21/Wiki/assets/78188265/6637de36-d393-4dc2-b49f-57ed961cab96">

#### Conclusions:
After implementing several micro-optimizations, including the proper disposal of the connectivity listener, removal of the _loadWeatherData() call from initState(), and the application of const constructors to immutable widgets, the profiling results exhibit a noticeable improvement. The app's startup time shows a reduced number of build operations, and initial content paint occurs faster, indicating a more responsive launch phase. Additionally, the reduction of connectivity checks streamlines the initialization process, preventing redundant operations. These enhancements contribute to a smoother user experience, as evidenced by the performance gains in the profiling timeline. Ongoing attention to such details can further refine app performance and efficiency.

## Sprint 2
1. Login and Signup. _**Brian R | Javier Ramirez**_
2. Creation of matches. _**Brian R | Juan R. Diaz*_
3. Show user's local weather. _**Juan S. Hoyos | Juan R. Diaz*_
4. Landing page. _**Juan S. Hoyos | Javier Ramirez*_
5. Profile page - Photo functionality. _**Jesus J. | Diego A. Tovar**_
## Sprint 3
1. Prediction of what sport the users would likely to play in the next few days. **_Brian R._**
2. Calculate which is the favorite weather for users to reserve matches. **_Juan S. Hoyos._**
3. General eventual connectivity NetworkMonitor (Global Notification) **_Diego A. Tovar._**
4. Matches are saved locally when fetching from server and these are used in case there is no internet **_Jesus J._**
5. Pictures of the different sports the app offers are cached **_Juan R. Diaz_**
## Sprint 4
1. The feature displays a Bar Chart of matches per sport between two dates, visually representing each sport's popularity and encouraging diverse physical activity for balanced fitness. **_Brian R._**

2. The feature sends a push notification to the users device when a match that has been confirmed by both players is 5 minutes into the future reminding both the match, the sport and the sport partner's name. **_Juan R Diaz_**

3. The feature allows users to send claims regarding their experiences on the app. **_Juan S. Hoyos._**

4. Claims view allows to check various users experience in the app (iOS). **_Diego A. Tovar_**

5. New view will allow users to create matches depending on how weather is looking. **_Jesus J._**


# Business Questions
## Sprint 1
### Type 2
- How often does the user uses the app in a week? **_Juan R Diaz_**
- What is the user’s favorite sport? **_Jesus J._**

### Type 3
- Which functionalities are being used the least? **_Diego A. Tovar_**

### Type 4
- What sports are being booked the most in the most expensive/luxurious courts in the city? _**Brian R.**_
- Is there a most popular court in the city? _**Juan S. Hoyos.**_

### Type 5
- Is there any feature that is making the app crash or causes it to be extremely slow? _**Javier A. Ramírez.**_

## Sprint 2
### Type 2
- Are the users mostly of the University of Los Andes? **_Brian R._**
- What is the user’s favorite sport? _**Juan S. Hoyos.**_
- Are the users mostly of the University of Los Andes? **_Diego A. Tovar_**
- Is there a court that the users visit the most? **_Jesus J._**

### Type 4
- Are there peak hours when the courts are more popular? **_Juan R Diaz_**
- Is there a most popular court in the city? _**Javier A. Ramírez.**_

## Sprint 3
### Type 2
- Who is the user's most played adversary? **_Juan R Diaz_**
- How many matches has the user cancelled in the last month? **_Diego A. Tovar_**
### Type 3
- What are the most inquired sports during the week? **_Brian R._**
### Type 4
- What is the most common weather condition on the courts when users make a reservation? **_Juan S. Hoyos._**
- Which court has provided the best experience in matches? **_Jesus J._**
### Type 5
- How many matches does the user book weekly on average? _**Javier A. Ramírez.**_

## Sprint 4
### Type 2
- What patterns of user interaction with removed matches can inform about feature preferences for future app updates? _**Brian R.**_
- When was the user's last match scheduled? _**Juan R Diaz**_
- What are the recommended weathers for playing certain sports? **_Juan S. Hoyos._**
- How many matches have been created for each sport? **_Jesus J._**

### Type 2 & 3
- What percentage of claims are positive about the app? _**Diego A. Tovar**_
- What percentage of claims are reporting bugs in the app? _**Javier A. Ramírez**_

# Eventual connectivity strategies
## Sprint 3
- When there's a loss of internet connection, a SnackBar notification will appear, displaying a message such as "Internet connection lost. Please check your connection." _**Brian R. | Diego A. Tovar iOS team**_

- The 'Preferred Match' feature will indicate a lack of internet connectivity with a message like "No internet connection available." _**Brian R. | Javier A. Ramírez**_

- When there's no internet connection the user won't be able to access the view to edit a profile. On the other hand, if they are already in the view and internet connection is lost, then the request won't be sent and textbox won't be restarted. **_Jesus J._**

- When there's no internet connection the user won't be able to see the current weather because it could be outdated. Once they reconnect to the network, they will see again their weather. **_Juan S. Hoyos._**

## Sprint 4

- Pie Chart of Matches Per Sport: When offline, the app will display this data from Local Storage. To indicate the offline status, an "Offline" indicator will appear in the top right corner, beneath the user's name. This ensures users are aware they are viewing stored data and not real-time updates. _**Brian R. | Javier A. Ramírez**_

- Virtual Podium for Top Weekly Sports Partners: Similarly, this feature will access data from Local Storage in offline mode. An "Offline" message will also be displayed in the top right corner, alerting the user that the information is based on the most recent online data. _**Brian R. | Javier A. Ramírez**_

- Claims view: When there is no connection, no claims are shown and the user is prevented from writing and sending any new claims until the connectivity is restored. _** Diego A. Tovar**_

- Claims view flutter: When there is no connection, so the user can't send any claim. _**Juan S. Hoyos**_

# Local Storage Strategies

## Sprint 3
- The currently-logged-user's information will be stored locally in order to persist this information between views and in the case of a connection loss. **_Brian R. | Javier A. Ramírez_**

- The most frequently accessed sports of the week are saved in local storage and are only queried if there is no internet connection. They are updated each time they are fetched from the internet, ensuring they reflect the most current status. **_Brian R. | Javier A. Ramírez_**

- All matches are saved locally when fetched from network, then if there's no internet connection then matches will be obtained from local SharedPreferences and they will be seen in the app. **_Jesus J._**

- The user's profile pictures are saved in local storage once they took the picture and are updated when they took it again. **_Juan S. Hoyos._**

## Sprint 4
- The claims are going to be saved on local storage in order to load faster their claims and don't depend on the network. **_Juan S. Hoyos._**

# Multi-Threading Strategies
## Sprint 3
### Flutter
All our backend calls are based on async, utilizing the repository design pattern to ensure that all interactions with the server are asynchronous. This approach, combined with async-await usage for certain calendar-related operations in Flutter, guarantees that our application remains responsive and efficient. The asynchronous programming libraries adeptly manage threading and task scheduling without overwhelming the main thread, keeping the UI fluid and responsive. 
### iOS
Likewise, all of our backed calls are executed using a dataTask which makes the handling of the http requests asynchronous. This allows for a fluid responsiveness of the app.
## Sprint 4
### Flutter

In Flutter, the use of multithreading significantly enhances the functionality of the Bar Chart, particularly in displaying matches per sport. By processing match data in the background, it ensures that the user interface remains responsive. This allows the Bar Chart to efficiently handle data-intensive operations without compromising the user experience. Thanks to multithreading, the Bar Chart updates swiftly and smoothly, emerging as a visually engaging element in the app. It is capable of processing and displaying complex data without impacting performance, with the added advantage of updating every 15 seconds in the background. **_Brian R_**

# Caching Strategies
## Sprint 3
We've incorporated a caching system to retain static images utilized within the application, including icons and logos. These cached images remain constant and do not undergo changes over time. In the event of cache clearance, the same images are reloaded. To ensure the seamless restoration of images after cache clearance, we've implemented a scheduled job to monitor the cache and perform image restoration as needed.
## Sprint 4


# Views
## Sprint 4
- Claims View iOS _**Diego A. Tovar**_
- Analytics View iOS _**Javier A. Ramírez**_
- Statistics View Flutter _**Brian Rivera**_
- Weather Extended View Flutter **_Jesus J._**
- Claims view Flutter _**Juan S. Hoyos**_
- Notifications View Extended _**Juan R. Diaz**_


# Ethics Video
## Link
_https://youtu.be/vxpZUVt8WBk_