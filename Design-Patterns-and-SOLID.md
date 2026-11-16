# Design Patterns and SOLID Principles

The project uses three design patterns: Observer, Strategy and Adapter. These patterns improve separation of concerns, reduce coupling between components, and make the telemetry system easier to extend and maintain.

## Observer Pattern

**Main classes:** `eventManager`, `storeTelemetryData`, `eventTelemetry`, `telemetryPlugin`

The Observer pattern allows one component to notify other components when an event occurs, without needing to know the internal details of those components.

In this project, `eventManager` maintains a collection of registered observers. When a telemetry event is recorded, the event manager notifies each registered observer by passing it the event.

`storeTelemetryData` acts as an observer. It receives telemetry events through its `accept()` method and stores them for later reporting and exporting.

**How it benefits the project:**

- Separates event generation from event storage.
- Allows additional observers to be registered without changing the event manager's notification logic.
- Reduces direct dependencies between event-producing components and storage components.
- Makes event notification easier to test independently.

### How the Pattern Is Implemented

**1. Registering the observer – `telemetryPlugin.java`**

The telemetry plugin registers the event store as an observer when it is constructed.

```java
public telemetryPlugin(fileFormatStrategy jsonStrategy,
        fileFormatStrategy pdfStrategy,
        eventStore store) {
    this.manage = new eventManager();
    this.store = store;
    this.jsonStrategy = jsonStrategy;
    this.pdfStrategy = pdfStrategy;

    manage.addObserver(store);
}
```

This registration allows the event store to receive notifications without the event manager needing to know how the events are stored.

**2. Notifying observers – `eventManager.java`**

```java
public void notifyObservers(eventTelemetry event) {
    if (event == null)
        return;

    for (var observer : observers) {
        observer.accept(event);
    }
}
```

The event manager iterates through its registered observers and sends each one the new telemetry event using the `accept()` method.

**3. Receiving and storing events – `storeTelemetryData.java`**

```java
@Override
public void accept(eventTelemetry event) {
    if (event != null) {
        savedEvents.add(event);
    }
}
```

The `storeTelemetryData` class receives the notification and adds the event to its internal collection.

### How the Pattern Works in the Project

The process follows three main steps:

1. `telemetryPlugin` creates and records telemetry events.
2. `eventManager` distributes the events to registered observers.
3. `storeTelemetryData` receives and stores the events.

The `eventStore` interface extends `Consumer<eventTelemetry>`, allowing the event manager to communicate with observers through a common abstraction rather than depending directly on `storeTelemetryData`.

This separation makes the telemetry system easier to maintain, test, and extend with additional observers.
## 2. Strategy Pattern

**Main classes:** `fileFormatStrategy`, `JSONFormatStrategy`, `reportStrategyPDF`, `fileManager`

The Strategy pattern allows different algorithms to be used through a common interface.

In this project, `fileFormatStrategy` defines the `generateFile()` operation. Both `JSONFormatStrategy` and `reportStrategyPDF` implement this interface, providing their own file-generation behaviour.

`fileManager` uses the common interface to delegate file generation to the selected strategy. This means the file manager does not need to contain the specific logic for generating JSON or PDF files.

**How it benefits the project:**

- Supports multiple export formats through a common interface.
- Allows new export formats to be introduced by implementing `fileFormatStrategy`.
- Keeps file-generation logic separate from the component requesting the export.
- Reduces the need to modify existing file-management code when adding another format.

## 3. Adapter Pattern

**Main class:** `bluejAdapter`

The Adapter pattern allows components with different interfaces to work together.

In this project, `bluejAdapter` acts as the connection between BlueJ's event-listener API and the internal telemetry system.

It implements BlueJ listener interfaces, including:

- `CompileListener`
- `ClassListener`
- `PackageListener`
- `InvocationFinishedListener`

When BlueJ invokes these listener callbacks, `bluejAdapter` translates the callbacks into internal telemetry events understood by `telemetryPlugin`.

**How it benefits the project:**

- Separates BlueJ-specific integration from the internal telemetry logic.
- Prevents the internal event-processing components from needing to handle BlueJ listener callbacks directly.
- Makes the internal telemetry system easier to test independently of the BlueJ API.
- Provides a clear boundary between the external API and the application's internal components.

---

# SOLID Principles

## Single Responsibility Principle (SRP)

The Single Responsibility Principle states that a class should have one main responsibility.

The project separates responsibilities across different classes:

- `eventTelemetry` represents an individual telemetry event.
- `eventManager` handles event notification.
- `storeTelemetryData` handles event storage.
- `ReportAggregator` calculates report statistics.
- `JSONFormatStrategy` generates JSON reports.
- `reportStrategyPDF` generates PDF reports.

This separation makes the code easier to understand, test and maintain. Changes to report calculations, for example, can be made in `ReportAggregator` without placing those calculations inside the event manager.

## Open/Closed Principle (OCP)

The Open/Closed Principle states that software components should be open for extension but closed for modification.

The Strategy pattern demonstrates this principle in the export system. New export formats can be added by implementing `fileFormatStrategy`, without requiring the existing JSON and PDF implementations to be rewritten.

This allows the export functionality to grow while keeping the existing implementations relatively stable.

## Liskov Substitution Principle (LSP)

The Liskov Substitution Principle states that objects of a class should be replaceable with objects of its subtype without breaking the behaviour expected by the application.

Both `JSONFormatStrategy` and `reportStrategyPDF` implement the `fileFormatStrategy` interface. Therefore, either implementation can be supplied to `fileManager` through that interface, while the file manager continues to use the common `generateFile()` operation.

This allows the export strategies to be substituted without requiring the file manager to depend on their individual implementations.

## Interface Segregation Principle (ISP)

The Interface Segregation Principle states that classes should not be forced to depend on operations they do not need.

The project uses focused interfaces such as `eventStore` and `fileFormatStrategy`. These interfaces define the operations required by their respective components instead of combining unrelated responsibilities into one large interface.

For example, `fileFormatStrategy` provides the common file-generation operation required by the export system.

This keeps interfaces focused and makes it easier to introduce alternative implementations.

## Dependency Inversion Principle (DIP)

The Dependency Inversion Principle states that high-level components should depend on abstractions rather than directly depending on low-level implementations.

The export system demonstrates this principle through `fileManager`, which uses the `fileFormatStrategy` interface rather than depending directly on `JSONFormatStrategy` or `reportStrategyPDF`.

As a result, the file manager can work with different export implementations through the same abstraction.

This reduces coupling and makes the export system easier to extend and test.