# Notes App

A Kotlin console app for keeping notes, built for my Software Development module at SETU.

## Features

- Add, list, update and delete notes
- Each note has a title, body, priority, category and archived status
- Logging with kotlin-logging

## Run it

Requires a recent JDK. Clone the repo, then run `./gradlew run`, or open it in IntelliJ IDEA and run `Main.kt`.

## Structure

- `model/Note.kt`: the Note data class
- `service/NoteService.kt`: add, list, update and delete logic
- `utils/UserInput.kt`: console input helpers
