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
![Dashboard analytics](https://github.com/ISIS3510-202320-Team21/Wiki/assets/78188265/f9983456-d254-42e4-93df-8dc412d25281)


## Architectural design

### Backend
![Clase UML](https://github.com/ISIS3510-202320-Team21/Wiki/assets/78223088/d23a9424-f067-440b-b729-0f341ebbd179)

We chose 4 specific patterns and styles for the backend, we have: MVC, RESTful api, dependency injection and singleton. These patterns help to improve the structure, maintainability, and efficiency of the backend code. MVC separates concerns, RESTful principles provide a standardized API design, dependency injection promotes flexibility and testability, and the Singleton pattern offers centralized control over the application's behavior. 

1. **MVC (Model-View-Controller)**: MVC divides the application into three distinct components—Models (handling data and logic), Views (managing presentation), and Controllers (controlling application flow). This separation enhances code organization, maintainability, and scalability, making it easier for developers to work on and extend the app.
2. **RESTful API**: By adhering to RESTful principles, the application follows a standardized design for its API. REST maps HTTP methods to CRUD operations, treating data as resources represented by unique URLs. This approach simplifies API development and provides a clear and intuitive way to interact with the application.
3. **Dependency Injection**: Dependency injection decouples components by injecting dependencies (e.g., database sessions) rather than hardcoding them. This promotes flexibility, testability, and reusability in the codebase, making it easier to manage and maintain.
4. **Singleton Pattern**: The Singleton pattern ensures that the FastAPI application has a single instance, providing centralized control over HTTP request handling. This leads to resource efficiency, consistency, and streamlined management of shared resources, such as database connections, within "the" application.

### Flutter

Flutter patterns

### iOS

iOS patterns

## List of implemented features (IF)

List all the features implemented in this sprint.