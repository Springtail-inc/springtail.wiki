# Singleton Template Class

## Overview

The `Singleton` template class provides a thread-safe singleton pattern implementation with optional threading support and lifecycle management. This class is part of the `springtail` namespace and is designed to ensure that only one instance of a derived class exists throughout the application's lifetime.

## Features

- **Thread-safe initialization** using `std::call_once`
- **Optional threading support** with automatic thread naming
- **Service registration** integration for centralized shutdown management
- **Protected lifecycle hooks** for derived class customization
- **Deleted copy/move semantics** to prevent duplication
- **Atomic shutdown flag** for safe thread termination

## Class Template

```cpp
template <typename T>
class Singleton
```

The template parameter `T` should be the derived class that inherits from `Singleton<T>` (CRTP pattern).

## Public Interface

### Static Methods

#### `get_instance()`

```cpp
static T* get_instance()
```

Returns the singleton instance of type `T`. Creates the instance on first call using thread-safe initialization.

**Returns:** Pointer to the singleton instance

**Thread Safety:** Yes

**Example:**
```cpp
MyService* service = MyService::get_instance();
```

#### `shutdown()`

```cpp
static void shutdown()
```

Performs cleanup and destruction of the singleton instance. Can be called multiple times safely (only executes once). This method:
1. Sets the shutdown flag
2. Signals thread termination if a thread exists
3. Joins the thread
4. Calls internal cleanup
5. Deletes the instance

**Thread Safety:** Yes

### Instance Methods

#### `start_thread()`

```cpp
void start_thread()
```

Starts a dedicated thread for the singleton instance. The thread executes the `_internal_run()` method. Thread name is automatically set based on the service ID or type name.

**Example:**
```cpp
MyService::get_instance()->start_thread();
```

## Protected Interface

Derived classes should override these methods to customize behavior:

### `_internal_run()`

```cpp
virtual void _internal_run()
```

Main execution function for the singleton's thread. Must be overridden if `start_thread()` is used. Should periodically check `_is_shutting_down()` to enable graceful termination.

**Example:**
```cpp
void _internal_run() override {
    while (!_is_shutting_down()) {
        // Perform work
        std::this_thread::sleep_for(std::chrono::milliseconds(100));
    }
}
```

### `_internal_thread_shutdown()`

```cpp
virtual void _internal_thread_shutdown()
```

Called during shutdown before the thread is joined. Use this to wake up blocking operations (e.g., notify condition variables).

**Example:**
```cpp
void _internal_thread_shutdown() override {
    _condition.notify_all();
}
```

### `_internal_shutdown()`

```cpp
virtual void _internal_shutdown()
```

Called during shutdown after the thread has been joined. Use this for cleanup of resources.

**Example:**
```cpp
void _internal_shutdown() override {
    _connection.close();
}
```

### `_is_shutting_down()`

```cpp
bool _is_shutting_down() const
```

Returns whether the singleton is in the shutdown process.

**Returns:** `true` if shutting down, `false` otherwise

### Constructor

```cpp
explicit Singleton(ServiceId service_id = ServiceId::ServiceInvalidId)
```

Protected constructor that can only be called by derived classes. Optionally registers the service for centralized shutdown management.

**Parameters:**
- `service_id`: Service identifier for registration (default: `ServiceId::ServiceInvalidId`)

### Static Utility Methods

#### `_assert_instance()`

```cpp
static void _assert_instance()
```

Asserts that the singleton instance has been created. Terminates if not.

#### `_has_instance()`

```cpp
static bool _has_instance()
```

Checks if the singleton instance exists.

**Returns:** `true` if instance exists, `false` otherwise

## ServiceId Enum

The `ServiceId` enum defines service identifiers for various components in the system:

```cpp
enum class ServiceId : int32_t {
    ServiceInvalidId = -1,
    ServiceRegisterId = 0,
    DatabaseMgrId,
    UserMgrId,
    ProxyServerId,
    // ... additional service IDs
    ServiceCountId
}
```

## Helper Functions

### `get_type_name<T>()`

```cpp
template <typename T>
std::string get_type_name()
```

Extracts the type name from compiler-generated strings.

**Returns:** String representation of type `T`

### Service Registration

```cpp
void springtail_register_service(ServiceId service_id, ShutdownFunc fn)
const std::string& springtail_get_service_name(ServiceId id)
```

Functions for registering services and retrieving service names.

## Usage Example

```cpp
class MyService : public springtail::Singleton<MyService> {
    friend class springtail::Singleton<MyService>;

protected:
    MyService() : Singleton(springtail::ServiceId::UserMgrId) {
        // Initialize your service
    }

    void _internal_run() override {
        while (!_is_shutting_down()) {
            // Process work
            process_requests();
            std::this_thread::sleep_for(std::chrono::milliseconds(100));
        }
    }

    void _internal_thread_shutdown() override {
        // Wake up any blocking operations
        _request_queue.notify_all();
    }

    void _internal_shutdown() override {
        // Cleanup resources
        _cleanup();
    }

public:
    void process_request(const Request& req) {
        // Public API
    }

private:
    void process_requests() {
        // Internal processing
    }
};

// Usage
int main() {
    // Get instance and start thread
    MyService::get_instance()->start_thread();
    
    // Use the service
    MyService::get_instance()->process_request(request);
    
    // Shutdown (typically called from a signal handler)
    MyService::shutdown();
}
```

## Thread Safety

- Instance creation is thread-safe via `std::call_once`
- Shutdown is thread-safe via `std::call_once`
- The `_shutting_down` flag is atomic for safe cross-thread access
- Derived classes are responsible for their own thread-safety

## Design Considerations

1. **CRTP Pattern**: Uses the Curiously Recurring Template Pattern for static polymorphism
2. **Friend Declaration**: Derived classes should friend `Singleton<T>` to allow private constructor access
3. **No Copy/Move**: All copy and move operations are explicitly deleted
4. **Lazy Initialization**: Instance is created on first `get_instance()` call
5. **Automatic Registration**: Services can self-register for centralized shutdown

## Dependencies

- `<atomic>` - For atomic shutdown flag
- `<mutex>` - For `std::call_once`
- `<thread>` - For threading support
- `<absl/log/check.h>` - For assertions

## Notes

- Thread names are truncated to 15 characters (Linux pthread limitation)
- The singleton instance is never automatically destroyed; `shutdown()` must be called explicitly
- Derived classes should make their constructors private/protected and friend the `Singleton` class