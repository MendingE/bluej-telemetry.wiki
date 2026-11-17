# Design Patterns and SOLID Principles

The project uses three design patterns: Observer, Strategy and Adapter. These patterns improve separation of concerns, reduce coupling between components, and make the telemetry system easier to extend and maintain.

## Overall Class Diagram
<img width="2884" height="637" alt="Untitled" src="https://github.com/user-attachments/assets/6937af4b-c65f-4dd2-8126-bfdde24e6a65" />

The overall class diagram illustrates the structure and architecture of the BlueJ Telemetry Plugin. It shows the main classes, interfaces, attributes, methods, and relationships between components. The diagram highlights how the Observer, Strategy, and Adapter design patterns are incorporated into the system, as well as how the plugin interacts with BlueJ's API to collect and manage telemetry events and generate reports.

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

**1. Registering the observer- `telemetryPlugin.java`**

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

**2. Notifying observers- `eventManager.java`**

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

**3. Receiving and storing events- `storeTelemetryData.java`**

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


### Class Diagram
<img width="1020" height="647" alt="image" src="https://github.com/user-attachments/assets/4afd83e8-ac0a-4026-b53d-e557b7edb8bf" />


The class diagram illustrates how the Observer pattern is implemented in the telemetry system. The eventManager acts as the subject, maintaining a list of observers and notifying them when a telemetry event occurs. The storeTelemetryData class implements the eventStore interface, allowing it to receive and store events through the accept() method. The telemetryPlugin creates telemetry events and registers the storage component with the event manager.



## Strategy Pattern

**Main classes:** `fileFormatStrategy`, `JSONFormatStrategy`, `reportStrategyPDF`, `fileManager`, `telemetryPlugin`

The Strategy pattern allows different algorithms or behaviours to be used through a common interface. This makes it possible to change how a task is performed without having to change the code that uses it.

In this project, the Strategy pattern is used when exporting telemetry data into different file formats. The `fileFormatStrategy` interface defines a common `generateFile()` method. Both `JSONFormatStrategy` and `reportStrategyPDF` implement this interface, but each class handles the generation of its own report format.

The `fileManager` uses a strategy object to generate the requested file without needing to know the specific details of how the JSON or PDF file is created.

**How it benefits the project:**

- Separates file generation logic from the file manager.
- Allows different export formats to use the same interface.
- Makes the export process easier to maintain and test.
- Allows new strategies to be introduced without changing the file manager's implementation.

### How the Pattern Is Implemented

**1. Defining the strategy interface- `fileFormatStrategy.java`**

```java
@FunctionalInterface
public interface fileFormatStrategy {
    void generateFile(List<eventTelemetry> events, String filePath);
}
```

The interface defines the `generateFile()` operation that all export strategies must implement. This ensures that different file formats can be used in a consistent way.

**2. Implementing the JSON strategy- `JSONFormatStrategy.java`**

```java
public class JSONFormatStrategy implements fileFormatStrategy {

    @Override
    public void generateFile(List<eventTelemetry> events, String filePath) {
        ObjectMapper mapper = new ObjectMapper();

        try {
            ReportAggregator agg = new ReportAggregator(events);

            ObjectNode root = mapper.createObjectNode();
            ObjectNode metadata = mapper.createObjectNode();

            metadata.put("totalSessionDurationSec",
                    agg.calculateTotalSessionTimeMs() / 1000);

            metadata.put("totalActiveTimeSec",
                    agg.calculateActiveTimeMs() / 1000);

            root.set("sessionMetadata", metadata);
            root.set("events", mapper.valueToTree(events));

            mapper.writerWithDefaultPrettyPrinter()
                    .writeValue(new File(filePath), root);
        } catch (Exception e) {
            System.out.println("Error saving JSON: " + e.getMessage());
        }
    }
}
```

The JSON strategy implements the interface and generates a JSON report containing session metadata and the collected telemetry events.

**3. Implementing the PDF strategy- `reportStrategyPDF.java`**

```java
public class reportStrategyPDF implements fileFormatStrategy {

    @Override
    public void generateFile(List<eventTelemetry> events, String filePath) {
        Document document = new Document();
        try {
            PdfWriter.getInstance(document, new FileOutputStream(filePath));
            document.open();

            ReportAggregator agg = new ReportAggregator(events);

            Paragraph title = new Paragraph("BlueJ Telemetry Report");
            title.getFont().setSize(20);
            title.getFont().setStyle(com.lowagie.text.Font.BOLD);
            document.add(title);
            document.add(new Paragraph("\n"));

            document.add(new Paragraph("Session Summary:"));
            document.add(new Paragraph("Total Session Duration: "
                    + (agg.calculateTotalSessionTimeMs() / 1000) + " seconds"));
            document.add(new Paragraph("Active Coding Time: "
                    + (agg.calculateActiveTimeMs() / 1000) + " seconds"));
            document.add(new Paragraph("Idle Time: "
                    + (agg.calculateIdleTimeMs() / 1000) + " seconds"));
            document.add(new Paragraph("Total Compile Attempts: "
                    + (agg.getCompileSuccessCount() + agg.getCompileFailureCount())));
            document.add(new Paragraph(String.format(
                    "Compile Success Rate: %.2f%%", agg.getCompileSuccessRate() * 100)));
            document.add(new Paragraph("Total Classes Created: " + agg.getClassCreationCount()));
            document.add(new Paragraph("\n"));

            document.add(new Paragraph("Compilation Error Breakdown:"));
            Map<String, Integer> errors = agg.getCompileErrorFrequency();
            if (errors.isEmpty()) {
                document.add(new Paragraph("No compilation errors encountered."));
            } else {
                PdfPTable table = new PdfPTable(2);
                table.setWidthPercentage(100);
                table.addCell("Error Message");
                table.addCell("Frequency");
                for (Map.Entry<String, Integer> entry : errors.entrySet()) {
                    table.addCell(entry.getKey());
                    table.addCell(String.valueOf(entry.getValue()));
                }
                document.add(table);
            }

            document.add(new Paragraph("\n"));
            document.add(new Paragraph("Class Creation Timeline:"));
            List<String> timeline = agg.getClassCreationTimeline();
            if (timeline.isEmpty()) {
                document.add(new Paragraph("No classes were created during this session."));
            } else {
                for (String entry : timeline) {
                    document.add(new Paragraph(entry));
                }
            }

            System.out.println("PDF Report saved to " + filePath);
        } catch (Exception e) {
            System.out.println("Error saving PDF: " + e.getMessage());
        } finally {
            try {
                if (document.isOpen())
                    document.close();
            } catch (Exception ignored) {
            }
        }
        
    }
}
```

The PDF strategy also implements `fileFormatStrategy`, but it handles the generation of PDF reports instead. It uses the telemetry events to produce a report containing session information and other statistics.

**4. Using the selected strategy- `fileManager.java`**

```java
public class fileManager {
    private final fileFormatStrategy strategy;

    public fileManager(fileFormatStrategy strategy) {
        if (strategy == null)
            throw new IllegalArgumentException("strategy cannot be null");

        this.strategy = strategy;
    }

    public void save(List<eventTelemetry> events, String filePath) {
        strategy.generateFile(events, filePath);
    }
}
```

The file manager receives a strategy through its constructor and calls its `generateFile()` method when saving the report. It does not need to know whether the strategy generates a JSON or PDF file.

### How the Pattern Works in the Project

The `telemetryPlugin` holds references to the JSON and PDF strategies. When the user exports telemetry data, it retrieves the stored events and passes them to the file manager using the appropriate strategy.

This allows both report formats to follow the same interface while having different implementations. It also means the file manager does not need separate methods for generating each file type.

Overall, the Strategy pattern helps keep the export functionality separate from the rest of the telemetry system and makes it easier to maintain.

### Class Diagram
<img width="1100" height="621" alt="image" src="https://github.com/user-attachments/assets/c31a891b-2286-40a8-9249-fbe331e922f2" />

The class diagram illustrates how the Strategy pattern allows the telemetry system to generate reports in different formats. The fileFormatStrategy interface defines a common generateFile() method, which is implemented by JSONFormatStrategy and reportStrategyPDF. The fileManager uses the interface to execute the selected file generation strategy, allowing different formats to be used without changing the file manager itself.

The class diagram illustrates how the Strategy pattern allows the telemetry system to generate reports in different formats. The fileFormatStrategy interface defines a common generateFile() method, which is implemented by JSONFormatStrategy and reportStrategyPDF. The fileManager uses the interface to execute the selected file generation strategy, allowing different formats to be used without changing the file manager itself.


## Adapter Pattern

**Main classes:** `bluejAdapter`, `telemetryPlugin`, `bluejTelemetryExtension`

The Adapter pattern allows two components with different interfaces to work together. It acts as a bridge between an external system and the application's internal components by converting one interface into another that the application can use.

In this project, the Adapter pattern is used to connect the BlueJ API with the telemetry system. BlueJ provides listener interfaces that notify extensions when certain activities occur, such as compilation, class changes, package operations and method execution.

The `bluejAdapter` implements these BlueJ listener interfaces and translates the callbacks into telemetry events. It then passes this information to `telemetryPlugin`, which records the events using the internal telemetry system.

**How it benefits the project:**

- Separates the BlueJ API from the internal telemetry system.
- Allows BlueJ callbacks to be converted into a format the application can process.
- Reduces direct dependencies between external BlueJ components and the telemetry classes.
- Makes the internal telemetry system easier to test without relying on actual BlueJ interactions.

### How the Pattern Is Implemented

**1. Implementing the BlueJ listener interfaces- `bluejAdapter.java`**

```java
public class bluejAdapter implements CompileListener,
        ClassListener,
        PackageListener,
        InvocationFinishedListener {

    private final telemetryPlugin extension;

    public bluejAdapter(telemetryPlugin e) {
        this.extension = e;
    }
}
```

The `bluejAdapter` implements several listener interfaces provided by BlueJ. This allows it to receive callbacks when different activities occur within the BlueJ environment.

**2. Translating BlueJ callbacks into telemetry events- `bluejAdapter.java`**

```java
@Override
public void compileStarted(CompileEvent event) {
    failureAlreadyReported = false;
    extension.recordEvent(
            eventTypes.COMPILATION_STARTED,
            "Compilation has started"
    );
}
```

When BlueJ reports that compilation has started, the adapter receives the callback and converts it into an internal telemetry event. The adapter does this by calling `recordEvent()` on the telemetry plugin.

**3. Recording the internal event-`telemetryPlugin.java`**

```java
public void recordEvent(eventTypes type, String details) {
    eventTelemetry event = new eventTelemetry(type, details);
    manage.notifyObservers(event);
}
```

The telemetry plugin creates an `eventTelemetry` object and sends it to the event manager. The event manager then notifies its registered observers, allowing the event to be stored.

### How the Pattern Works in the Project

The process follows three main steps:

1. BlueJ detects an activity and triggers one of its listener callbacks.
2. `bluejAdapter` receives the callback and converts it into an internal telemetry event.
3. `telemetryPlugin` records the event and sends it through the internal event management system.

### Class Diagram
<img width="1100" height="645" alt="image" src="https://github.com/user-attachments/assets/54797324-6881-484f-ba04-121d41febb19" />

The class diagram illustrates how the Adapter pattern connects the BlueJ API to the internal telemetry system. The bluejAdapter implements four BlueJ listener interfaces: CompileListener, ClassListener, PackageListener and InvocationFinishedListener. It receives callbacks from BlueJ and translates them into internal telemetry events.

The adapter then forwards these events to telemetryPlugin through the recordEvent() method. The plugin creates an eventTelemetry object and passes it to eventManager, which distributes the event to registered observers.

The bluejTelemetryExtension is responsible for connecting the adapter and telemetry plugin to the BlueJ extension environment. This design separates BlueJ-specific functionality from the internal telemetry system, making the application easier to maintain and extend.


---------------------------------------------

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

`eventManager.java`

```java
public void notifyObservers(eventTelemetry event) {
    if (event == null)
        return;

    for (var observer : observers) {
        observer.accept(event);
    }
}
```

`storeTelemetryData.java`

```java
@Override
public void accept(eventTelemetry event) {
    if (event != null) {
        savedEvents.add(event);
    }
}
```
The Single Responsibility Principle is demonstrated through the separation of event notification and event storage. The eventManager is responsible for notifying registered observers when a telemetry event occurs, while storeTelemetryData is responsible for receiving and storing those events. This separation ensures that each class has a distinct responsibility.


## Open/Closed Principle (OCP)

The Open/Closed Principle states that software components should be open for extension but closed for modification.

The Strategy pattern demonstrates this principle in the export system. New export formats can be added by implementing `fileFormatStrategy`, without requiring the existing JSON and PDF implementations to be rewritten.

This allows the export functionality to grow while keeping the existing implementations relatively stable.

`fileFormatStrategy.java`
```java
@FunctionalInterface
public interface fileFormatStrategy {
    void generateFile(List<eventTelemetry> events, String filePath);
}
```

`fileManager.java`
```java
private final fileFormatStrategy strategy;

public fileManager(fileFormatStrategy strategy) {
    if (strategy == null)
        throw new IllegalArgumentException("strategy cannot be null");

    this.strategy = strategy;
}

public void save(List<eventTelemetry> events, String filePath) {
    strategy.generateFile(events, filePath);
}
```

The Open/Closed Principle is demonstrated through the use of the fileFormatStrategy interface. New file formats can be introduced by implementing this interface without modifying the existing fileManager class. For example, JSON and PDF exporting are implemented as separate strategies, allowing the system to support additional formats through extension.

## Liskov Substitution Principle (LSP)

The Liskov Substitution Principle states that objects of a class should be replaceable with objects of its subtype without breaking the behaviour expected by the application.

Both `JSONFormatStrategy` and `reportStrategyPDF` implement the `fileFormatStrategy` interface. Therefore, either implementation can be supplied to `fileManager` through that interface, while the file manager continues to use the common `generateFile()` operation.

This allows the export strategies to be substituted without requiring the file manager to depend on their individual implementations.

`JSONFormatStrategy.java`
```java
public class JSONFormatStrategy implements fileFormatStrategy {

    @Override
    public void generateFile(List<eventTelemetry> events, String filePath) {
        ObjectMapper mapper = new ObjectMapper();

        try {
            ReportAggregator agg = new ReportAggregator(events);

            ObjectNode root = mapper.createObjectNode();

            ObjectNode metadata = mapper.createObjectNode();
            metadata.put("studentId", STUDENT_ID_PLACEHOLDER);
            metadata.put("totalSessionDurationSec", agg.calculateTotalSessionTimeMs() / 1000);
            metadata.put("totalActiveTimeSec", agg.calculateActiveTimeMs() / 1000);
            metadata.put("totalIdleTimeSec", agg.calculateIdleTimeMs() / 1000);
            metadata.put("totalCompileAttempts",
                    agg.getCompileSuccessCount() + agg.getCompileFailureCount());
            metadata.put("compileSuccessRate", agg.getCompileSuccessRate());
            metadata.put("totalClassesCreated", agg.getClassCreationCount());
            root.set("sessionMetadata", metadata);

            JsonNode eventsNode = mapper.valueToTree(events);
            root.set("events", eventsNode);

            mapper.writerWithDefaultPrettyPrinter().writeValue(new File(filePath), root);
            System.out.println("JSON saved successfully to " + filePath);
        } catch (Exception e) {
            System.out.println("Error saving JSON: " + e.getMessage());
        }
    }
}
```

`reportStrategyPDF.java`
```java
public class reportStrategyPDF implements fileFormatStrategy {

    @Override
    public void generateFile(List<eventTelemetry> events, String filePath) {
        Document document = new Document();
        try {
            PdfWriter.getInstance(document, new FileOutputStream(filePath));
            document.open();

            ReportAggregator agg = new ReportAggregator(events);

            Paragraph title = new Paragraph("BlueJ Telemetry Report");
            title.getFont().setSize(20);
            title.getFont().setStyle(com.lowagie.text.Font.BOLD);
            document.add(title);
            document.add(new Paragraph("\n"));

            document.add(new Paragraph("Session Summary:"));
            document.add(new Paragraph("Total Session Duration: "
                    + (agg.calculateTotalSessionTimeMs() / 1000) + " seconds"));
            document.add(new Paragraph("Active Coding Time: "
                    + (agg.calculateActiveTimeMs() / 1000) + " seconds"));
            document.add(new Paragraph("Idle Time: "
                    + (agg.calculateIdleTimeMs() / 1000) + " seconds"));
            document.add(new Paragraph("Total Compile Attempts: "
                    + (agg.getCompileSuccessCount() + agg.getCompileFailureCount())));
            document.add(new Paragraph(String.format(
                    "Compile Success Rate: %.2f%%", agg.getCompileSuccessRate() * 100)));
            document.add(new Paragraph("Total Classes Created: " + agg.getClassCreationCount()));
            document.add(new Paragraph("\n"));

            document.add(new Paragraph("Compilation Error Breakdown:"));
            Map<String, Integer> errors = agg.getCompileErrorFrequency();
            if (errors.isEmpty()) {
                document.add(new Paragraph("No compilation errors encountered."));
            } else {
                PdfPTable table = new PdfPTable(2);
                table.setWidthPercentage(100);
                table.addCell("Error Message");
                table.addCell("Frequency");
                for (Map.Entry<String, Integer> entry : errors.entrySet()) {
                    table.addCell(entry.getKey());
                    table.addCell(String.valueOf(entry.getValue()));
                }
                document.add(table);
            }

            document.add(new Paragraph("\n"));
            document.add(new Paragraph("Class Creation Timeline:"));
            List<String> timeline = agg.getClassCreationTimeline();
            if (timeline.isEmpty()) {
                document.add(new Paragraph("No classes were created during this session."));
            } else {
                for (String entry : timeline) {
                    document.add(new Paragraph(entry));
                }
            }

            System.out.println("PDF Report saved to " + filePath);
        } catch (Exception e) {
            System.out.println("Error saving PDF: " + e.getMessage());
        } finally {
            try {
                if (document.isOpen())
                    document.close();
            } catch (Exception ignored) {
            }
        }
    }
}
```
The Liskov Substitution Principle is demonstrated through the different implementations of fileFormatStrategy. Both JSONFormatStrategy and reportStrategyPDF implement the same interface and can be used wherever a fileFormatStrategy object is expected. This allows the system to switch between file-generation strategies without changing the behaviour expected by the fileManager.

## Interface Segregation Principle (ISP)

The Interface Segregation Principle states that classes should not be forced to depend on operations they do not need.

The project uses focused interfaces such as `eventStore` and `fileFormatStrategy`. These interfaces define the operations required by their respective components instead of combining unrelated responsibilities into one large interface.

For example, `fileFormatStrategy` provides the common file-generation operation required by the export system.

This keeps interfaces focused and makes it easier to introduce alternative implementations.

`eventStore.java`
```
public interface eventStore extends Consumer<eventTelemetry> {
    List<eventTelemetry> getAllEvents();

    void clear();
}
```

`fileFormatStrategy.java`
```java
@FunctionalInterface
public interface fileFormatStrategy {
    void generateFile(List<eventTelemetry> events, String filePath);
}
```

The Interface Segregation Principle is demonstrated through the use of focused interfaces. The eventStore interface defines operations related to receiving, retrieving and clearing telemetry events, while fileFormatStrategy provides a separate interface for generating export files. This separation prevents unrelated responsibilities from being combined into one large interface.

## Dependency Inversion Principle (DIP)

The Dependency Inversion Principle states that high-level components should depend on abstractions rather than directly depending on low-level implementations.

The export system demonstrates this principle through `fileManager`, which uses the `fileFormatStrategy` interface rather than depending directly on `JSONFormatStrategy` or `reportStrategyPDF`.

As a result, the file manager can work with different export implementations through the same abstraction.

This reduces coupling and makes the export system easier to extend and test.

`telemetryPlugin.java`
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

The Dependency Inversion Principle is demonstrated through constructor dependency injection in telemetryPlugin. Instead of depending directly on specific implementations, the plugin receives objects through the fileFormatStrategy and eventStore interfaces. This allows different implementations to be supplied without modifying the internal logic of the plugin, reducing coupling and improving flexibility.