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
<img width="340" height="305" alt="image" src="https://github.com/user-attachments/assets/5b0169a6-6cac-4988-b619-2b510e6ce14b" />

## Latest Verified Test Run

During the project build on November 11, 2026, the following results were obtained:

- Tests run: 76
- Failures: 0
- Errors: 0
- Skipped: 0

The Maven build completed successfully using JDK 21.

<img width="776" height="232" alt="image" src="https://github.com/user-attachments/assets/c0a9b650-4bbc-4a86-a6ce-928225980ab6" />

## Code Coverage

The project includes JaCoCo to generate test coverage reports. The presence of the coverage tool does not by itself establish that a particular coverage percentage has been achieved.

<img width="1375" height="502" alt="image" src="https://github.com/user-attachments/assets/03c56281-a2bf-4078-bde1-0e13eed0852f" />



## Running the Tests

From the project root directory, run:

```bash
mvn clean test