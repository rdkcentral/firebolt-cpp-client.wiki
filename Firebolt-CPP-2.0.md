# Firebolt C++ 2.0 Architecture

The Firebolt native application ecosystem currently relies on two independent repositories that collectively provide Firebolt API access to C++ applications:

1. Firebolt C++ Client
1. Firebolt C++ Transport
While this separation originally provided clear ownership boundaries between API consumption and transport functionality, the implementation has gradually evolved such that both repositories now contain overlapping responsibilities, resulting in tighter coupling, duplicated logic, and increased maintenance costs.

As adoption of Firebolt native applications expands across RDK platforms, a reassessment of repository boundaries and responsibilities is necessary to improve maintainability, enable architectural evolution, and reduce long-term operational overhead.

## Overview

Firebolt CPP 2.0 defines the proposed refactoring of the Firebolt native C++ client ecosystem.

The goal is to separate responsibilities across three primary layers:

- Firebolt Model
- Firebolt Transport
- Firebolt Client

This structure reduces coupling between generated API models, runtime client behavior, and transport implementation details.

## Goals

- Clarify ownership between client, model, and transport layers
- Remove dependency on a globally shared singleton model
- Enable explicit transport ownership
- Support custom transport implementations
- Improve scalability and testability
- Preserve strong typing for generated Firebolt APIs
- Support public and private API surfaces

# Background and Current Architecture

## Background

The Firebolt native application ecosystem currently relies on two independent repositories:

- Firebolt C++ Client
- Firebolt C++ Transport

The Firebolt C++ Client provides generated Firebolt APIs, type definitions, serialization, deserialization, and application-facing interfaces.

The Firebolt C++ Transport provides the communication layer responsible for JSON-RPC over WebSocket connectivity to the Firebolt runtime.

## Current Responsibility Split

### Firebolt C++ Client

- Firebolt API interface definitions
- Generated type definitions
- Serialization and deserialization logic
- Public SDK interfaces
- Application-facing API surface
- Consumption of transport helpers

### Firebolt C++ Transport

- WebSocket connectivity
- JSON-RPC request generation
- JSON-RPC response processing
- Request/response correlation
- Callback registration and dispatch
- Notification mapping and delivery
- Future and promise handling
- Timeout management
- Watchdog thread management
- Client helper implementations consumed by the C++ Client library

## Current Model

The existing model relies on a globally shared Firebolt instance that manages transport connectivity. Generated interfaces are implicitly bound to a single transport context.

## Limitations

- Blurred ownership between client and transport repositories
- Tight coupling between generated APIs and transport implementation
- Limited flexibility for multiple Firebolt connections
- Limited support for custom transport implementations
- Harder testability due to global singleton dependency

## Related Pages

- [[Architectural Challenges]]
- [[Watchdog Cleanup Improvements]]

# Architecture Vision

## Vision

Firebolt CPP 2.0 separates Firebolt responsibilities into three distinct layers:

- The **Model** layer defines what Firebolt data looks like.
- The **Transport** layer defines how messages move.
- The **Client** layer binds models and transport together by managing runtime execution.

This separation creates a transport-agnostic, scalable, and extensible Firebolt programming model while maintaining strong type safety and minimizing framework overhead.

## Design Principles

### Explicit Ownership

Applications construct and own a `FireboltClient` instance. This replaces implicit access through a global singleton.

### Transport Abstraction

The client depends on `IFireboltTransport`, allowing the default Firebolt transport or a custom application-provided transport to be used.

### Strongly Typed Models

Generated Firebolt request, response, event, primitive, enum, and object models share a common model contract.

### Compile-Time Model Behavior

Generated models use CRTP-based compile-time polymorphism to avoid unnecessary virtual interface overhead.

### Runtime Transport Flexibility

Transport implementations use runtime polymorphism because transport selection is application-defined and may vary at runtime.

## Strategic Outcome

Firebolt CPP 2.0 gives applications a clearer and more flexible integration model while preserving generated API usability and type-safe Firebolt data access.

# Layered Architecture

## Overview

Firebolt CPP 2.0 is organized around three primary layers:

```text
+------------------------------------------------------+
|                  Firebolt Interfaces                 |
|     Public Headers            Private Headers        |
+------------------------+-----------------------------+
                         |
                         v
+------------------------------------------------------+
|                    Firebolt Client                   |
|  - Interface Access                                   |
|  - Request Correlation                                |
|  - Callback Dispatch                                  |
|  - Event Dispatch                                     |
|  - Uses IFireboltTransport                            |
+------------------------------------------------------+
                         |
                         v
+------------------------------------------------------+
|              Transport Implementation                |
|  - Firebolt Default Transport                         |
|  - Custom User Transport                              |
+------------------------------------------------------+
                         |
                         v
+------------------------------------------------------+
|                     App Gateway                      |
+------------------------------------------------------+

```

## Layer Responsibilities
### Firebolt Model

Defines generated Firebolt data contracts and conversion behavior.

### Firebolt Transport

Defines the transport contract and provides communication abstraction.

### Firebolt Client

Binds generated interfaces and models to a specific transport context.

### Header and Library Split
#### Header-Only
Public headers
Private headers
Firebolt models

#### Compiled Libraries
libfirebolt-client.so
libfirebolt-transport-default.so

# Firebolt Model

## Overview

The Firebolt Model layer defines the generated data model used by Firebolt requests, responses, events, primitive values, enums, and object types.

All generated Firebolt models inherit from a common CRTP-based model contract.

The Model layer is responsible for defining what data looks like while remaining completely independent of transport, runtime connectivity, and request processing concerns.

## Design Goals

- Strongly typed generated models
- Shared serialization and deserialization behavior
- Minimal generated code
- Compile-time validation
- No runtime virtual interface overhead
- Transport-independent data contracts

## Why CRTP

CRTP (Curiously Recurring Template Pattern) is a natural fit because all Firebolt models are generated from specifications and their concrete types are known at compile time.

Unlike transport implementations, which must support runtime substitution, generated Firebolt request, response, and event objects do not require runtime polymorphism.

This allows the framework to:

- Reuse serialization logic across all generated models
- Eliminate virtual method overhead
- Improve type safety
- Reduce generated code duplication
- Simplify model generation

## Model Hierarchy

Firebolt models are organized into three primary categories:


```text
                                    FireboltModel<T>
                                           │
        ┌──────────────────────────────────┼──────────────────────────────────┐
        │                                  │                                  │
        ▼                                  ▼                                  ▼

+----------------------+      +----------------------+      +----------------------+
| FireboltPrimitive<T> |      | FireboltEnumModel<T> |      | Generated Objects    |
+----------------------+      +----------------------+      | FireboltModel<T>     |
        │                            │                      +----------------------+
        │                            │                                  │
        ▼                            ▼                                  ▼

  FireboltVoid              LifecycleState                     DeviceInfo

  FireboltString            IfaType                            Ifa

  FireboltBoolean                                              ActionIntentRequest

  FireboltInteger

  FireboltFloat

  UUID

  IntentId
```


## Core Framework Types

The Firebolt Model framework is built upon four foundational types that provide serialization, deserialization, and type-safe model conversion across all generated Firebolt APIs.

### FireboltObject

`FireboltObject` serves as the generic runtime representation of Firebolt data.

All generated models ultimately serialize into and deserialize from a `FireboltObject` instance.

This allows the framework to hide its internal JSON representation while exposing a simple and type-safe API to generated models.

```cpp
class FireboltObject
{
public:
    FireboltObject();

    template<typename T>
    void set(const std::string& name,
             const T& value);

    template<typename T>
    T get(const std::string& name) const;

    std::string toString() const;
    void fromString(const std::string& payload);
};
```

Responsibilities:

- Dynamic object storage
- String serialization
- String deserialization
- Model interoperability
- Internal JSON abstraction

---

### FireboltModel<T>

`FireboltModel<T>` is the core CRTP contract used by all generated Firebolt models.

It provides shared serialization and deserialization behavior while delegating model-specific field mappings back to the generated type.

```cpp
template<typename T>
class FireboltModel
{
public:
    std::string toString() const;
    void fromString(const std::string& payload);

    FireboltObject toObject() const;
    void fromObject(const FireboltObject& object);
};

class Ifa :
    public FireboltModel<Ifa>
{
public:
    FireboltString ifa;

    IfaType ifaType;

    FireboltBoolean lmt;

    void write(FireboltObject& object) const
    {
        object["ifa"]      = ifa.toObject();
        object["ifa_type"] = ifaType.toObject();
        object["lmt"]      = lmt.toObject();
    }

    void read(const FireboltObject& object)
    {
        ifa.fromObject(
            object["ifa"]);

        ifaType.fromObject(
            object["ifa_type"]);

        lmt.fromObject(
            object["lmt"]);
    }
};
```

Responsibilities:

- Model serialization
- Model deserialization
- Object conversion
- String conversion
- Common model infrastructure

---

### FireboltPrimitive<T>

`FireboltPrimitive<T>` provides a lightweight wrapper around primitive C++ types.

Primitive Firebolt types inherit all conversion behavior automatically.

```cpp
template<typename T>
class FireboltPrimitive :
    public FireboltModel<FireboltPrimitive<T>>
{
public:
    T value;

    void write(FireboltObject& object) const
    {
        object.set(value);
    }

    void read(const FireboltObject& object)
    {
        value = object.get<T>();
    }
};

struct NullType
{
};

template<>
class FireboltPrimitive<NullType> :
    public FireboltModel<FireboltPrimitive<NullType>>
{
public:
    void write(FireboltObject& object) const
    {
        object.setNull();
    }

    void read(const FireboltObject&)
    {
        // no-op
    }
};

using FireboltString = FireboltPrimitive<std::string>;

using FireboltBoolean = FireboltPrimitive<bool>;

using FireboltInteger = FireboltPrimitive<int32_t>;

using FireboltUnsignedInteger = FireboltPrimitive<uint32_t>;

using FireboltFloat = FireboltPrimitive<double>;

using FireboltVoid = FireboltPrimitive<NullType>;


```

Responsibilities:

- Primitive serialization
- Primitive deserialization
- Type safety
- Conversion reuse

---

### FireboltEnumModel<T>

`FireboltEnumModel<T>` provides a reusable framework for generated Firebolt enumerations.

The framework supplies serialization and conversion behavior while generated types provide enum definitions and string mappings.

```cpp
template<typename T>
class FireboltEnumModel
    : public FireboltModel<T>
{
public:
    std::string toString() const;
    static T fromString(
        const std::string& value);
};

class LimitAdTracking :
    public FireboltEnumModel<LimitAdTracking>
{
public:
    enum Value
    {
        Disabled,
        Enabled
    };

    Value value;

    std::string toStringValue() const
    {
        return value == Enabled ? "1" : "0";
    }

    void fromStringValue(
        const std::string& str)
    {
        value =
            (str == "1")
            ? Enabled
            : Disabled;
    }
};
```

Responsibilities:

- Enum serialization
- Enum deserialization
- Enum/string mapping
- Conversion reuse

---
# Firebolt Transport

## Overview

The Firebolt Transport layer abstracts communication between the Firebolt Client and the Firebolt runtime.

Rather than coupling Firebolt APIs to a specific transport implementation, Firebolt CPP 2.0 introduces an explicit transport contract through `IFireboltTransport`.

This allows applications to:

- Use the default Firebolt transport implementation
- Integrate with an existing transport stack
- Substitute transport implementations for testing
- Reuse generated Firebolt APIs independent of transport choice

The Transport layer is responsible only for moving messages between the Firebolt Client and the Firebolt runtime.

It has no knowledge of:

- Firebolt APIs
- Firebolt Models
- Request types
- Response types

---

## Design Goals

- Transport abstraction
- Explicit ownership
- Dependency injection
- Multiple transport implementations
- Runtime configurability
- Framework independence

---

## Transport Architecture

```text
+----------------------+
|   Firebolt Client    |
+----------+-----------+
           |
           v
+----------------------+
| IFireboltTransport   |
+----------+-----------+
           |
           |
    +------+------+
    |             |
    v             v

+-----------+  +-----------+
| Default   |  | Custom    |
| Transport |  | Transport |
+-----------+  +-----------+
```

The Firebolt Client depends only on `IFireboltTransport`.

It does not know whether requests are transported using:

- WebSocket
- Thunder
- Local IPC
- Test implementation
- Future transport mechanisms

---

## Transport Contract

At its core, the transport layer provides a simple mechanism for sending requests and receiving responses.

The transport exposes:

- Connection lifecycle
- Request transmission
- Callback registration
- Notification delivery

while remaining completely independent of Firebolt APIs and generated models.

---

## Responsibilities

The Transport layer is responsible for:

- Communication
- Connectivity
- Request delivery
- Response delivery
- Event delivery

The Transport layer is not responsible for:

- JSON-RPC correlation
- Request serialization
- Response deserialization
- Typed callbacks
- Firebolt API execution

These responsibilities belong to FireboltClient.

---

## Default Transport

Firebolt CPP 2.0 provides a default transport implementation.

```text
App
 │
 ▼
FireboltClient
 │
 ▼
FireboltDefaultTransport
 │
 ▼
WebSocket
 │
 ▼
App Gateway
```

This implementation provides:

- WebSocket connectivity
- JSON-RPC transport
- Connection management

Most applications will use this implementation directly.

---

## Custom Transport

Applications that already own a communication stack may provide their own transport implementation.

```text
App
 │
 ▼
FireboltClient
 │
 ▼
CustomTransport
 │
 ▼
Existing Runtime Infrastructure
```

Examples include:

- Existing Thunder integrations
- Existing WebSocket infrastructure
- Test doubles and mocks
- Specialized platform transports

---

## Why an Interface?

Transport implementations are selected at runtime.

Unlike Firebolt Models, which are generated and known at compile time, transport implementations are application-defined.

As a result, runtime polymorphism is appropriate.

```cpp
class IFireboltTransport
{
public:
    virtual ~IFireboltTransport() = default;

    virtual bool open(
        const std::string& url,
        const std::map<std::string, std::string>& context) = 0;

    virtual bool isConnected() = 0;

    virtual void onConnectionStatusChanged(
        std::function<void(bool connected,
                           const std::string& errorInfo)> callback) = 0;

    virtual bool send(
        const std::string& message) = 0;

    virtual void onMessageReceived(
        std::function<void(const std::string& message)> callback) = 0;

    virtual void disconnect() = 0;
};

```

This allows FireboltClient to depend only on an abstraction while applications decide which transport implementation to provide.

---

## Benefits

### Explicit Ownership

Transport ownership becomes visible within application code.

### Dependency Injection

Transport implementations can be supplied externally.

### Testability

Unit tests can provide lightweight transport implementations.

### Flexibility

Multiple transport implementations can coexist.

### Separation of Concerns

The transport layer focuses exclusively on moving messages.

Firebolt API execution and model conversion remain within FireboltClient.

# Firebolt Client

## Overview

FireboltClient introduces an explicit runtime context that binds Firebolt Models and Transport implementations together.

Unlike the existing singleton-based architecture, Firebolt CPP 2.0 applications explicitly create and own a FireboltClient instance.

The client is responsible for:

- Accessing generated Firebolt APIs
- Managing request execution
- Managing response callbacks
- Managing event subscriptions
- JSON-RPC request correlation
- Dispatching responses and notifications
- Bridging strongly typed Firebolt Models with the underlying Transport

The client is intentionally independent of any specific transport implementation and operates exclusively through the IFireboltTransport abstraction.

---

## Design Goals

- Explicit ownership
- Eliminate global singleton dependencies
- Support multiple FireboltClient instances
- Transport abstraction
- Strongly typed APIs
- Callback-based asynchronous execution
- Simplified request lifecycle management

---

## Firebolt Client Architecture

```text
+----------------------+
| Generated APIs       |
| Lifecycle            |
| Discovery            |
| Device               |
| Advertising          |
+----------+-----------+
           |
           v

+----------------------+
|    FireboltClient    |
+----------------------+
| send<T>()            |
| subscribe<T>()       |
| cancel()             |
| unsubscribe()        |
| Response Callbacks   |
| Event Callbacks      |
| JSON-RPC Correlation |
+----------+-----------+
           |
           v

+----------------------+
| IFireboltTransport   |
+----------+-----------+
           |
           v

+----------------------+
| Transport Impl       |
+----------------------+
```

The Firebolt Client serves as the runtime execution layer between generated APIs and transport implementations.

---

## Why FireboltClient?

The current architecture relies on a globally shared singleton instance.

```text
Application
      |
      v
firebolt::Instance()
      |
      v
Generated APIs
      |
      v
Transport
```

This limits flexibility by coupling all generated APIs to a single runtime transport context.

Firebolt CPP 2.0 introduces explicit ownership:

```text
Application
      |
      v
FireboltClient
      |
      +-- Lifecycle
      +-- Discovery
      +-- Device
      +-- Advertising
      |
      v
IFireboltTransport
```

Applications control:

- Client lifetime
- Transport selection
- Interface access

---

## Responsibilities

### Request Execution

The client is responsible for executing generated Firebolt API requests.

For every request:

1. Generate a JSON-RPC request identifier.
2. Register a callback.
3. Dispatch the request through IFireboltTransport.
4. Correlate the response.
5. Execute the callback.
6. Remove callback state.

---

### Response Correlation

Responses are matched using JSON-RPC identifiers.

```text
Request Id
      │
      ▼

Response Callback Map
      │
      ▼

Typed Callback Execution
```

The client owns all correlation state.

---

### Event Processing

The client also manages long-lived event subscriptions.

```text
Event Name
      │
      ▼
Event Callback Map
      │
      ▼
Application Callback
```

Unlike response callbacks, event callbacks remain registered until explicitly removed.

---

### Cancellation

The client supports request and subscription cancellation.

```cpp
client.cancel(handle);

client.unsubscribe(eventHandle);
```

Cancellation behavior is implemented within the client and remains independent of the underlying transport implementation.

---

## Request Lifecycle

```text
Generated API
      │
      ▼

Firebolt Model
      │
      ▼

FireboltClient
      │
      ├─ Generate Request Id
      ├─ Register Callback
      └─ Dispatch Request

      │
      ▼

IFireboltTransport
      │
      ▼

Firebolt Runtime

      │
      ▼

Response Received
      │
      ▼

Correlation Lookup
      │
      ▼

Typed Callback Execution
```

The client remains responsible for all callback registration and response correlation.

---

## Interface Access

Generated Firebolt APIs are instantiated using a specific FireboltClient instance.

```cpp
FireboltClient firebolt(transport);

#include "firebolt/lifecycle.h"

Lifecycle lifecycle(firebolt);
```

This removes the dependency on a globally shared singleton while making the runtime execution context explicit.

This approach keeps generated interfaces lightweight while allowing FireboltClient to remain solely responsible for request execution, callback routing, and transport communication.

---

## Benefits

### Explicit Ownership

Applications own the client and transport lifecycle.

### Transport Independence

The client depends only on IFireboltTransport.

### Improved Testability

Mock and test transport implementations can be injected.

### Simplified Runtime Model

Generated APIs no longer rely on globally shared state.

### Strong Typing

Firebolt Models remain strongly typed throughout request execution.

### Separation of Concerns

Models define data.

Transport moves messages.

FireboltClient executes requests and events.

---

## Key Takeaway

The Firebolt Client serves as the runtime execution layer of Firebolt CPP 2.0.

It binds:

- Firebolt Models
- Generated APIs
- Transport Implementations

into a single execution context while maintaining strong typing, explicit ownership, and transport independence.

# Generated API Interfaces

## Overview

Generated Firebolt APIs consist of:

- Firebolt model definitions
- Firebolt interface definitions

Each interface is generated as a lightweight header-only wrapper around FireboltClient.

The interface is responsible for:

- Exposing strongly typed API methods
- Declaring request and response models
- Defining event signatures

FireboltClient provides the runtime execution infrastructure through:

- send<T>()
- subscribe<T>()
- cancel()
- unsubscribe()

---

## Lifecycle Example

### Generated Models

```cpp
enum class LifecycleState
{
    Initializing,
    Foreground,
    Background,
    Suspended
};

class LifecycleStateModel :
    public FireboltEnumModel<LifecycleStateModel>
{
};
```

### Generated Interface

```cpp
class Lifecycle
{
public:
    explicit Lifecycle(FireboltClient& client)
        : m_client(client)
    {
    }

    FireboltCallbackHandle ready(
        Callback<FireboltVoid> callback)
    {
        return m_client.send(
            "lifecycle.ready",
            FireboltVoid{},
            callback);
    }

    FireboltEventHandle onStateChanged(
        Callback<LifecycleState> callback)
    {
        return m_client.subscribe(
            "lifecycle.onStateChanged",
            callback);
    }

private:
    FireboltClient& m_client;
};
```

Notice that no serialization, correlation, or transport logic exists within the generated interface.

The interface simply maps Firebolt methods and events to FireboltClient operations.

---

## Actions Example

### Generated Models

```cpp
class ActionIntentRequest
    : public FireboltModel<ActionIntentRequest>
{
public:
    IntentId intentId;
    FireboltJson intent;

    void write(FireboltObject& object);
    void read(const FireboltObject& object);
};
```

### Generated Interface

```cpp
class Actions
{
public:
    explicit Actions(FireboltClient& client)
        : m_client(client)
    {
    }

    FireboltCallbackHandle launch(
        const ActionIntentRequest& request,
        Callback<FireboltVoid> callback)
    {
        return m_client.send(
            "actions.launch",
            request,
            callback);
    }

private:
    FireboltClient& m_client;
};
```

Again, the generated code focuses exclusively on the Firebolt API definition.

Request execution is delegated to FireboltClient through a common send<T>() implementation.

All request execution, response correlation, callback management, and transport communication are inherited from FireboltClient.

---

## Benefits

- Header-only generated APIs
- Strongly typed request and response models
- Minimal generated code
- Shared runtime implementation
- Consistent API generation pattern
- Easy introduction of new Firebolt APIs
