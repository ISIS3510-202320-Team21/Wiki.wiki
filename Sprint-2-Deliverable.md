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

The Builder Pattern was used in the shared views so that both the Header and the Footer could be reused and tailored to each specific view.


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