# Design Patterns and SOLID Principles

------------------------------------

The project uses three design patterns to improve separation of concerns, flexibility, and maintainability.

------------------------------------

**1. Observer Pattern**

Main classes: eventManager, storeTelemetryData

The Observer pattern allows objects to receive notifications when an event occurs.

In this project, eventManager maintains a list of observers. When a telemetry event is recorded, it notifies each registered observer.

storeTelemetryData acts as an observer and receives events for storage.

Benefits:

    Separates event generation from event storage.

    Allows additional observers to be registered.

    Reduces direct dependencies between components.



**2. Strategy Pattern**

Main classes: fileFormatStrategy, JSONFormatStrategy, reportStrategyPDF, fileManager

The Strategy pattern allows different export algorithms to be used through a common interface.

fileFormatStrategy defines the generateFile() operation.

The JSON and PDF classes implement this interface with their own export behaviour.

fileManager accepts a strategy and delegates the file generation operation to it.

Benefits:

    Supports different export formats through a common interface.

    Makes it easier to introduce additional export formats.

    Separates file generation logic from the component that requests an export.

------------------------------------

**3. Adapter Pattern**

Main class: bluejAdapter

The Adapter pattern allows the project to work with BlueJ's event-listener interfaces without making the internal telemetry system depend directly on BlueJ event objects.

bluejAdapter implements BlueJ listener interfaces, including:

    CompileListener

    ClassListener

    PackageListener

    InvocationFinishedListener

It translates callbacks from these interfaces into internal telemetry events that are understood by telemetryPlugin.

Benefits:

    Separates BlueJ-specific integration from internal event processing.

    Makes the internal telemetry system easier to test independently.

    Provides a clear boundary between the external API and the application.

------------------------------------

**SOLID Principles**
**Single Responsibility Principle**

Classes have distinct responsibilities. For example:

    eventTelemetry represents telemetry events.

    eventManager handles event notification.

    storeTelemetryData stores events.

    ReportAggregator calculates report statistics.

    JSONFormatStrategy generates JSON files.

    reportStrategyPDF generates PDF reports.

**Open/Closed Principle**

The Strategy pattern allows additional export formats to be introduced by implementing fileFormatStrategy, without changing the existing export implementations.
Liskov Substitution Principle

Both JSON and PDF export strategies implement the same fileFormatStrategy contract and can be supplied to fileManager.
Interface Segregation Principle

The project uses focused interfaces such as eventStore and fileFormatStrategy to define the operations required by their respective components.
Dependency Inversion Principle

Higher-level components use abstractions such as eventStore and fileFormatStrategy rather than depending exclusively on concrete storage and export implementations.

For example, telemetryPlugin accepts these abstractions through its constructor, allowing alternative implementations to be supplied.