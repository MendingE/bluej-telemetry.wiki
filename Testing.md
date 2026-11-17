# Testing and Quality Assurance

## Testing Framework

The project uses JUnit 5 for automated unit testing.

The test suite checks the behaviour of the main telemetry, event management, reporting, and export components.

**Testing Framework:** JUnit 5

<img width="442" height="182" alt="image" src="https://github.com/user-attachments/assets/d983ffd2-a977-40bd-838c-598f56228def" />

## Unit Test Coverage

The test classes include:

| Test Class | Main Area Tested |
|---|---|
| ActivityTimeCalculatorTest | Active coding time calculations |
| eventManagerTest | Event observer registration and notification |
| ExportTest | Export functionality |
| ReportAggregatorTest | Report statistics and aggregation |
| storeTelemetryDataTest | Telemetry event storage |
| telemetryPluginTest | Main telemetry plugin behaviour |

<img width="352" height="195" alt="image" src="https://github.com/user-attachments/assets/a7588f9a-fa63-4f94-a8eb-d7d65982ae09" />

## Latest Verified Test Run

During the project build on November 11, 2026, the following results were obtained:

- Tests run: 23
- Failures: 0
- Errors: 0
- Skipped: 0

The Maven build completed successfully using JDK 21.

<img width="1287" height="638" alt="image" src="https://github.com/user-attachments/assets/d30efeee-7a5d-47a3-946d-8f6b2c7abf08" />

## Code Coverage

The project includes JaCoCo to generate test coverage reports. The presence of the coverage tool does not by itself establish that a particular coverage percentage has been achieved.

[INSERT SCREENSHOT: JaCoCo code coverage summary]

[INSERT SCREENSHOT: JaCoCo coverage breakdown showing covered and uncovered classes or lines]

## Running the Tests

From the project root directory, run:

```bash
mvn clean test