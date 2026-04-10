# ComOwl Final

This repository contains a JavaFX-based desktop application built with Maven. It includes a JavaFX front-end, SQLite database support, webcam capture, and server packaging.

## Prerequisites

- Java JDK 17 installed
- Maven installed, or use the included Maven wrapper (`mvnw` / `mvnw.cmd`)
- Internet access on first build to download Maven dependencies

### 🚀 Installation & Running

1. Clone / Open the Project

Make sure you are inside the project root folder (where `pom.xml` is located).

2. Build the project with the Maven wrapper:

   On Windows:
   ```powershell
   .\mvnw.cmd clean package
   ```

   On macOS / Linux:
   ```bash
   ./mvnw clean package
   ```

3. This will compile the code, download required dependencies, and package the application.

## Running the Application

### Run with Maven

Use the JavaFX Maven plugin to launch the JavaFX application directly:

On Windows:
```powershell
.\mvnw.cmd javafx:run
```

On macOS / Linux:
```bash
./mvnw javafx:run
```

### Run the Packaged Server JAR

After building, a shaded JAR named `server.jar` is produced in the `target/` folder. Run it with:

```bash
java -jar target/server.jar
```

> Note: The main JAR may be configured to start the server class `com.codes.server.Server` as defined in `pom.xml`.

## Project Structure

- `src/main/java/` - Java source code
- `src/main/resources/` - FXML, CSS, assets, and resources
- `pom.xml` - Maven project configuration
- `mvnw`, `mvnw.cmd` - Maven wrapper scripts

## Notes

- The project uses JavaFX 17 and includes dependencies for `javafx-controls`, `javafx-fxml`, `javafx-graphics`, `javafx-media`, and webcam capture.
- SQLite is used via `sqlite-jdbc`.
- If you need to modify the JavaFX main class or module settings, update the `javafx-maven-plugin` configuration in `pom.xml`.
