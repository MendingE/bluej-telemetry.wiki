# Installation and User Guide

## Prerequisites

Install the following software:

- JDK 21
- BlueJ 6.0.1
- Maven 3.9 or later

The BlueJ API dependency must also be available in the local Maven repository.

## 1. Clone the Repository

```bash
git clone https://github.com/MendingE/bluej-telemetry.git
cd bluej-telemetry
```

## 2. Install the BlueJ API Dependency

The BlueJ API JAR is not included in the repository.

On Windows, run the following command in PowerShell, adjusting the path if BlueJ is installed elsewhere:

```powershell
mvn install:install-file "-Dfile=C:\Program Files\BlueJ\lib\bluej.jar" "-DgroupId=org.bluej" "-DartifactId=bluej" "-Dversion=6.0.1" "-Dpackaging=jar"
```

## 3. Verify Java and Maven

Ensure Maven is using JDK 21:

```powershell
java -version
javac -version
mvn -version
```

If Maven is using an older JDK, configure `JAVA_HOME` to point to the JDK 21 installation before building.

## 4. Build the Extension

Run:

```powershell
mvn clean package
```

The packaged extension is generated at:

```text
target/bluej-telemetry-1.0-SNAPSHOT.jar
```

## 5. Install the Extension

Close BlueJ before copying the JAR.

On Windows, copy the generated JAR into the BlueJ extensions directory:

```powershell
Copy-Item ".\target\bluej-telemetry-1.0-SNAPSHOT.jar" "$env:USERPROFILE\bluej\extensions2\" -Force
```

Restart BlueJ to load the extension.

## 6. Using the Extension

After BlueJ starts, locate the **Telemetry** menu.

The menu provides two options:

- **Export Data Now:** Generates the JSON and PDF reports immediately and saves them to the Desktop.
- **Clear Collected Data:** Clears the currently collected telemetry events and starts a new telemetry session.

The extension also exports reports automatically every 10 seconds while running.

## 7. Generated Reports

The reports are saved on the Desktop:

- `telemetry_data.json`
- `telemetry_data.pdf`

The JSON file contains structured telemetry events and session metadata.

The PDF file contains a summary of coding activity, compilation statistics, and class creation progress.