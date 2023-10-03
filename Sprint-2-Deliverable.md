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
![WIDMY - Página 17](https://github.com/ISIS3510-202320-Team21/Wiki/assets/78188265/794bb2c5-aca7-4e95-9b56-b43e877a3c64)
![Agregar un subtítulo](https://github.com/ISIS3510-202320-Team21/Wiki/assets/78188265/61c2ef55-58f8-4ef6-b9c1-652b693e93d8)
### Presentation layer's result
![Dashboard analytics](https://github.com/ISIS3510-202320-Team21/Wiki/assets/78188265/f9983456-d254-42e4-93df-8dc412d25281)


## Architectural design

![Clase UML](https://github.com/ISIS3510-202320-Team21/Wiki/assets/78223088/3f308fcc-7178-4e38-b548-bbbfa9d88051)
