# Carnet de voyage

A travel diary desktop app in JavaFX. Each trip gets a cover page and one page per day, with text, a photo and a mood slider. Diaries can be exported to and imported from JSON.

<p align="center">
  <img src="UML.png" width="700" alt="UML class diagram">
</p>

## Design

- MVC with FXML views and CSS styling.
- Observer pattern between the diary model and its controllers.
- JSON persistence with Gson.
- 10 JUnit tests: page creation, navigation, export and import.

## Layout

```
src/java/Main.java          entry point
src/java/carnet/            model (Carnet, Cover, Page, DayPage)
src/java/controller/        controllers
src/java/outils/            helpers
src/ressources/             FXML, CSS, images
src/tests/                  JUnit tests
```

## Running it

Open the project in your IDE, add JavaFX and Gson to the classpath and run `Main`.

## Stack

Java, JavaFX, Gson, JUnit 5, PlantUML. Université de Lorraine, 2024.
