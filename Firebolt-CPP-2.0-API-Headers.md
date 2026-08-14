# Firebolt API Headers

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
