## Business Questions
### Type 2 - Direct User Experience Improvement:
* What is the user’s favorite sport? (We could focus on this sport to give the user a customized experience)
* Is there a court that the users visit the most? (This could help us identify where most of our users meet to play and recommend other courts on peak hours.)
* Are the users mostly of the University of Los Andes? (This could help us customize even more our app for Uniandinos.)
* How often does the user uses the app? (We could have an approximation of the user’s schedule and look for other users who share a similar schedule)
### Type 4 - Benefits from Data:
* Is there a most popular court in the city? (We can sell this information to sport-related brands or court owners so they know where their ads would be seen the most.)
* Are there peak hours when the courts are more popular? (This would help us sell information to sports-related brands so they know the hours when sports are being played the most.)
## Analytics pipeline
To build the analytics pipeline, data was first extracted from the database, originating from user interactions with the application. Subsequently, using FastAPI, the data ingestion and integration layer was implemented to store the data in a PostgreSQL database. For data computation and the necessary processing, both Python and Tableau were employed. Once the data has been processed, it is presented in a Tableau dashboard.
![WIDMY - Página 17 (2)](https://github.com/ISIS3510-202320-Team21/Wiki/assets/78188265/3b4b07c5-6084-4e06-ab4e-da2bf2910480)
![Agregar un subtítulo](https://github.com/ISIS3510-202320-Team21/Wiki/assets/78188265/61c2ef55-58f8-4ef6-b9c1-652b693e93d8)
### Presentation layer's result
In the presentation of the Analytics Dashboard, you can find graphical answers to the six business questions posed earlier. First, you can appreciate the popularity of sports, revealing which sports are the most popular. On the other hand, you can see the hours when most matches are played per court, as well as which courts are the most used so far and which courts are the most utilized by city. Finally, the dashboard allows you to observe the percentages of students by university and the dates of match creations.
![Dashboard analytics](https://github.com/ISIS3510-202320-Team21/Wiki/assets/78188265/f9983456-d254-42e4-93df-8dc412d25281)


## Architectural design

### Backend
![Clase UML-2](https://github.com/ISIS3510-202320-Team21/Wiki/assets/78223088/66526bd2-ab5a-4713-bb0e-957a9a42510d)

We chose 4 specific patterns and styles for the backend, we have: MVC, RESTful api, dependency injection and singleton. These patterns help to improve the structure, maintainability, and efficiency of the backend code. MVC separates concerns, RESTful principles provide a standardized API design, dependency injection promotes flexibility and testability, and the Singleton pattern offers centralized control over the application's behavior. 

1. **MVC (Model-View-Controller)**: MVC divides the application into three distinct components—Models (handling data and logic), Views (managing presentation), and Controllers (controlling application flow). This separation enhances code organization, maintainability, and scalability, making it easier for developers to work on and extend the app.
2. **RESTful API**: By adhering to RESTful principles, the application follows a standardized design for its API. REST maps HTTP methods to CRUD operations, treating data as resources represented by unique URLs. This approach simplifies API development and provides a clear and intuitive way to interact with the application.
3. **Dependency Injection**: Dependency injection decouples components by injecting dependencies (e.g., database sessions) rather than hardcoding them. This promotes flexibility, testability, and reusability in the codebase, making it easier to manage and maintain.
4. **Singleton Pattern**: The Singleton pattern ensures that the FastAPI application has a single instance, providing centralized control over HTTP request handling. This leads to resource efficiency, consistency, and streamlined management of shared resources, such as database connections, within "the" application.

### Flutter

In our application's architecture, we have organized it into four distinct layers, each with its unique responsibilities and connected in a sequential manner. At the topmost layer, we find the UI layer, which includes the presenter component responsible for handling user interactions and rendering the user interface. Directly beneath the UI layer lies the Logic layer, where we've adopted both the Dependency Injection and BLoC (Business Logic Component) patterns. Dependency Injection facilitates the management of dependencies throughout the application, while BLoCs manage the business logic and state of the app, acting as intermediaries between the UI and data layers.

The Data layer, residing below the Logic layer, implements the Repository pattern. Repositories abstract the underlying data sources, such as databases and APIs, providing a unified interface for data access and modification. This separation of concerns ensures a clean and maintainable data handling process.

Lastly, the Abstraction layer sits at the foundation, connecting the Data layer with external data sources. Here, an API component orchestrates communication between the application and the PostgreSQL database, ensuring a seamless flow of data. This architecture enhances modularity, scalability, and maintainability while promoting a clear separation of concerns throughout the application.
![WIDMY - Página 18 (1)](https://github.com/ISIS3510-202320-Team21/Wiki/assets/78188265/6021e491-f60a-46e6-b467-495c759c3b27)

In this section of the code, dependency injection is used. On the Bloc side, they manage the injection of Blocs using that MultiBlocProvider.<br>
![BloC and injection ss](https://github.com/ISIS3510-202320-Team21/Wiki/assets/78188265/0008066c-a2be-4dce-8969-a267c246729d)

### iOS

iOS patterns

#### 1. **MVVM (Model-View-ViewModel) Pattern:** 

This pattern separates the presentation logic from the user interface, providing a structured way to develop applications.

_Model:_ Represents the application's data and business logic. It notifies the ViewModel about changes in the data.

_View:_ Represents the user interface elements. It observes the ViewModel and updates itself when the ViewModel's state changes.

_ViewModel:_ Acts as an intermediary between the Model and the View. It processes data from the Model and prepares it for the View. It also contains the presentation logic and state for the View. The ViewModel notifies the View about changes in the data.

The Model-View-ViewModel (MVVM) pattern offers significant advantages for Swift and iOS development. By enforcing a clear separation of concerns, MVVM enhances code maintainability and testability. ViewModels act as intermediaries, isolating UI logic from the user interface components, making it easy to unit test the business logic independently of the UI. This separation also allows for reusability of ViewModels across different parts of the application, reducing redundant code. MVVM's reactive nature aligns well with Swift's modern reactive programming frameworks like Combine, facilitating seamless handling of asynchronous events and data updates. Additionally, MVVM integrates seamlessly with SwiftUI, Apple's declarative UI framework, leveraging its powerful features like two-way data binding and enabling developers to build robust, responsive, and maintainable iOS applications.

Use of pattern in application:

<img width="256" alt="Captura de pantalla 2023-10-03 a la(s) 23 53 38" src="https://github.com/ISIS3510-202320-Team21/Wiki/assets/69881081/55825ec7-5469-4b13-8b92-37e46fac5b28">

#### 2. **Composite pattern:**

The Composite Pattern is a structural design pattern that allows you to compose objects into tree-like structures to represent part-whole hierarchies. It lets clients treat individual objects and compositions of objects uniformly. In essence, it enables you to work with both individual objects and compositions of objects in a consistent manner.

In the application context, the Composite Pattern was implemented when structuring the components of the iOS application. Specifically, the FooterView and HeaderView components were designed to conform to a common protocol named AppComponent. This protocol acts as the interface that both individual UI components (like headers and footers) and composite components (like complete views) adhere to. This structuring allows for the uniform treatment of individual components and compositions, following the principles of the Composite Pattern.

By implementing the Composite Pattern, we ensured that both individual UI elements and entire views can be handled uniformly, promoting modularity, flexibility, and ease of use within the application architecture.

Use of pattern in application:

<img width="173" alt="Captura de pantalla 2023-10-03 a la(s) 23 55 32" src="https://github.com/ISIS3510-202320-Team21/Wiki/assets/69881081/8658bad4-e227-410d-9a15-ccf356340ee4">

#### 3. **Strategy pattern:**

The Strategy Pattern is a behavioral design pattern that defines a family of algorithms, encapsulates each algorithm, and makes them interchangeable. It allows a client to choose an algorithm from a family of algorithms at runtime without altering the context using the algorithm.

In the context of software development, the Strategy Pattern is useful when you want to define a class that has multiple behaviors or algorithms and allows the client to choose the appropriate one at runtime. It promotes loose coupling between the client and the specific implementation of the algorithm.

In the iOS application context, the Strategy Pattern can be applied in various scenarios. For example, in the developed application, in the view FooterView, different button actions (strategies) were encapsulated as implementations of the ButtonActionStrategy protocol. Depending on the specific scenario or user interaction, different strategies (button actions) can be assigned to buttons, allowing the app to behave differently based on user actions without modifying the view or the model.

In this way, the Strategy Pattern ensures that the behavior of the buttons can be changed or extended without altering the FooterView or other related components. It promotes flexibility and maintainability by allowing the client code (the view in this case) to be decoupled from the specifics of the algorithms (button actions).

Use of pattern in application:

<img width="288" alt="Captura de pantalla 2023-10-03 a la(s) 23 56 05" src="https://github.com/ISIS3510-202320-Team21/Wiki/assets/69881081/0c97bb91-37d9-4376-a554-8d5c9857a2f1">

#### 4. **Repository pattern:**

The Repository pattern will be used to abstract the data access logic. Repositories will provide a clean API for the use cases to interact with the data storage (database, network, etc.).

## List of implemented features (IF)

1. Login and Signup

2. Creation of matches 

3. Profile viewing

4. Landing page

5. Smart feature

We created a backend job to check users data and predict what sport they would likely be playing in the next few days. We created it using _SQLAlchemy_ to access the data and _schedule_ to create the jobs for the prediction analysis. We have two types of predictions: one based on the user likes and the other one on all the likes of the users of the platform. After that, we send a customized notification to the user with the prediction made with the app.

6. User takes photo for profile picture

Using the camera sensor, the user will be able to take a photo and set it as their profile picture. This so other people can see it and be sure they are meeting with the right person.

7. Show user's local weather

Using an API (external service) the app could tell the user if the weather is apt for going out and practicing sports outside. The feature will know the current location of the user (context aware).

## Ethics video
[VIDEO](https://youtu.be/F3XnCL0Hoqw)