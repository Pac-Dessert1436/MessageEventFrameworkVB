# `MessageEventFrameworkVB` - A Lightweight VB.NET Framework for Event-Driven Communication

## Description
`MessageEventFrameworkVB` is a lightweight VB.NET framework designed to facilitate event-driven communication between components in a software application. It provides a simple and intuitive way to subscribe to and publish events, allowing for loose coupling and modular development. This framework does not require any external dependencies and can be easily integrated into existing VB.NET projects.

## Key Features
- **Thread-safe implementation** across all components
- **Singleton pattern** for easy access to all services
- **Exception handling** to prevent message pump crashes
- **Comprehensive parameter validation**
- **Resource management** (proper disposal of timers, etc.)
- **No external dependencies**

## Components

### 1. `MessageRouter`
A message router that allows subscribers to receive messages of specific types. Supports multiple subscribers per message type.

### 2. `DirectMessageSystem`
A direct message system that provides a one-to-one communication channel, ensuring that each message type has only one recipient.

### 3. `PeriodicEventScheduler`
A periodic event scheduler that allows publishers to schedule events to be published at regular intervals. Supports pausing and resuming individual events.

### 4. `DelayedEventScheduler`
A delayed event scheduler that allows publishers to schedule events to be published after a specified delay.

### 5. `PriorityEventQueue`
A priority event queue that allows publishers to schedule events with different priorities, ensuring that higher-priority events are processed before lower-priority events.

## Installation

### Method 1: Direct Integration
1. Copy the following files into your VB.NET project:
   - `MessageRouter.vb`
   - `DirectMessageSystem.vb`
   - `PeriodicEventScheduler.vb`
   - `DelayedEventScheduler.vb`
   - `PriorityEventQueue.vb`

2. Add these necessary imports to your code files if they are not already present:
   ```vb
   Imports System.Threading
   Imports System.Threading.Tasks
   ```

### Method 2: Project Reference
1. Clone or download the repository to your local machine:
```bash
git clone https://github.com/Pac-Dessert1436/MessageEventFrameworkVB.git
```
2. Add a reference to the project in your main application:
```bash
dotnet add reference MessageEventFrameworkVB/MessageEventFrameworkVB.vbproj
```

## Usage Examples

### 1. `MessageRouter` Example
```vb
' - In a module or a class:
ReadOnly mr As MessageRouter = MessageRouter.Instance

' - In a subroutine:
' Subscribe to a message type (multiple subscribers allowed)
mr.Subscribe(
    "UserLoggedIn", 
    Sub(data)
        Dim user = DirectCast(data, User)
        Console.WriteLine("User {0} logged in", user.Name)
    End Sub)
mr.Subscribe(
    "UserLoggedIn",
    Sub(data)
        With DirectCast(data, User)
            Console.WriteLine("Welcome, {0}! (ID: {1})", .Name, .ID)
        End With
    End Sub)

' Send a message
Dim user As New User With {.Name = "John Doe", .ID = 12345}
mr.Send("UserLoggedIn", user)

' Unsubscribe from a message type
Dim handler = Sub(data) Console.WriteLine("Handler executed")
mr.Subscribe("TestMessage", handler)
mr.Unsubscribe("TestMessage", handler)
```

### 2. `DirectMessageSystem` Example
```vb
' - In a module or a class:
ReadOnly dms As DirectMessageSystem = DirectMessageSystem.Instance

' - In a subroutine:
' Subscribe to a message type (only one subscriber allowed)
dms.Subscribe(
    "ConfigurationUpdated", 
    Sub(data)
        Console.WriteLine("Configuration updated: " & data.ToString())
    End Sub)
' Send a message
dms.Send("ConfigurationUpdated", "New configuration applied")
```

### 3. `PeriodicEventScheduler` Example
```vb
' - In a module or a class:
ReadOnly pes As PeriodicEventScheduler = PeriodicEventScheduler.Instance

' - In a subroutine:
' Subscribe to a periodic event
pes.Subscribe(
    "Heartbeat", 
    Sub()
        Console.WriteLine("Heartbeat at " & Date.Now)
    End Sub, 1000) ' 1000ms interval

' Start the scheduler
pes.StartScheduler()
' Pause an event
pes.PauseEvent("Heartbeat")
' Resume an event
pes.ResumeEvent("Heartbeat")
' Unsubscribe from an event
pes.Unsubscribe("Heartbeat")
```

### 4. `DelayedEventScheduler` Example
```vb
' - In a module or a class:
ReadOnly des As DelayedEventScheduler = DelayedEventScheduler.Instance

' - In a subroutine:
' Schedule a delayed event
des.ScheduleDelayedEvent("DelayedTask", Sub()
    Console.WriteLine("Delayed task executed at " & Date.Now)
End Sub, 5000) ' 5000ms delay

' Cancel a delayed event
des.CancelDelayedEvent("DelayedTask")
```

### 5. `PriorityEventQueue` Example
```vb
' - In a module or a class:
ReadOnly peq As PriorityEventQueue = PriorityEventQueue.Instance

' - In a subroutine:
' Enqueue events with different priorities
peq.EnqueueEvent(
    "LowPriorityTask", 
    Sub()
        Console.WriteLine("Low priority task executed")
    End Sub, 0) ' Low priority

peq.EnqueueEvent(
    "HighPriorityTask", 
    Sub()
        Console.WriteLine("High priority task executed")
    End Sub, 10) ' High priority

' The high priority task will be processed first
```

## API Reference

### MessageRouter
- **Subscribe(messageType As String, handler As Action(Of Object))**: Subscribes a handler to a specific message type
- **Send(messageType As String, content As Object)**: Sends a message to all subscribers
- **Unsubscribe(messageType As String, handler As Action(Of Object))**: Unsubscribes a handler from a message type
- **ClearSubscribers(messageType As String)**: Clears all subscribers for a message type
- **SubscriberCount**: Gets the total number of subscribers

### DirectMessageSystem
- **Subscribe(messageType As String, handler As Action(Of Object))**: Subscribes a handler to a specific message type (one per type)
- **Send(messageType As String, content As Object)**: Sends a message to the subscriber
- **Unsubscribe(messageType As String, handler As Action(Of Object))**: Unsubscribes the handler
- **SubscriberCount**: Gets the total number of subscribers

### PeriodicEventScheduler
- **Subscribe(eventId As String, callback As Action, periodMs As Integer)**: Subscribes to a periodic event
- **Unsubscribe(eventId As String)**: Unsubscribes from a periodic event
- **PauseEvent(eventId As String)**: Pauses a periodic event
- **ResumeEvent(eventId As String)**: Resumes a periodic event
- **StartScheduler()**: Starts the scheduler
- **SuspendScheduler()**: Suspends the scheduler
- **ClearAllEvents()**: Clears all events
- **EventCount**: Gets the number of events
- **IsRunning**: Gets the running status

### DelayedEventScheduler
- **ScheduleDelayedEvent(id As String, callback As Action, delayMillisec As Integer)**: Schedules a delayed event
- **CancelDelayedEvent(id As String)**: Cancels a delayed event
- **PendingEventCount**: Gets the number of pending events
- **ClearAllDelayedEvents()**: Clears all pending events

### PriorityEventQueue
- **EnqueueEvent(eventId As String, callback As Action, priority As Integer)**: Adds an event to the queue
- **RemoveEvent(eventId As String)**: Removes an event from the queue
- **StopProcessing()**: Stops processing the queue
- **QueueCount**: Gets the number of events in the queue
- **IsRunning**: Gets the running status
- **ClearAllEvents()**: Clears all events from the queue

## Project Structure

```
MessageEventFrameworkVB/
├── MessageRouter.vb           # Message routing implementation
├── DirectMessageSystem.vb     # Direct message system implementation
├── PeriodicEventScheduler.vb  # Periodic event scheduler implementation
├── DelayedEventScheduler.vb   # Delayed event scheduler implementation
├── PriorityEventQueue.vb      # Priority event queue implementation
├── MessageEventFrameworkVB.vbproj  # Project file
├── MessageEventFrameworkVB.slnx    # Solution file
├── LICENSE                    # MIT License file
└── README.md                  # This documentation
```

## Exception Handling
All components include exception handling to prevent message pump crashes. When an exception occurs in a message handler, it is caught and logged to the debug output, allowing the message processing to continue.

## Thread Safety
All components are thread-safe, using the singleton pattern with `Lazy(Of T)` initialization and proper locking mechanisms to ensure safe access from multiple threads.

## Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

## License
This project is licensed under the BSD 3-Clause License. See the [LICENSE](LICENSE) file for details.