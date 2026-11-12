System Architecture

-------------------------------------------

Architectural Overview

BlueJ Telemetry is organized into components responsible for connecting to BlueJ, recording events, storing telemetry data, calculating statistics, and exporting reports.

The architecture separates BlueJ-specific event handling from the internal telemetry and reporting logic.

-------------------------------------------

Main Components

1. BlueJ Integration

Classes: bluejTelemetryExtension, bluejAdapter

The extension connects to BlueJ and registers listeners for compilation, class, package, and method invocation events.

The bluejAdapter translates BlueJ events into the internal telemetry event format.

The extension also monitors editor activity and provides the Telemetry menu.

-------------------------------------------

2. Event Management

Classes: eventManager, eventTelemetry, eventTypes

The eventTelemetry class represents an individual event. Each event contains:

Event type

Event details

Timestamp in milliseconds

Timestamp in ISO-8601 format

The eventTypes enumeration defines the different categories of events.

The eventManager notifies registered observers whenever a new event is recorded.

-------------------------------------------

3. Data Storage

Classes: eventStore, storeTelemetryData

The eventStore interface defines the operations required for storing telemetry events.

storeTelemetryData implements this interface and maintains the collected events in memory.

-------------------------------------------

4. Reporting

Classes: ReportAggregator, ActivityTimeCalculator

ReportAggregator processes the collected events and calculates session statistics, including:

Total session duration

Active coding time

Idle time

Compilation success and failure counts

Compilation success rate

Class creation count and timeline

ActivityTimeCalculator estimates active coding time from editor activity events.

-------------------------------------------

5. Export

Classes: fileFormatStrategy, fileManager, JSONFormatStrategy, reportStrategyPDF

The export component supports two output formats.

The JSON strategy generates structured telemetry data and session metadata.

The PDF strategy generates a readable summary report.

Event Processing Flow

BlueJ generates an event or the extension detects editor activity.

bluejAdapter or the extension records the corresponding telemetry event.

eventManager notifies registered observers.

storeTelemetryData stores the event.

ReportAggregator processes the stored events when an export is requested.

The JSON and PDF strategies generate the output files.