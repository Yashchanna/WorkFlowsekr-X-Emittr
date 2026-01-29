# Emittr

A lightweight and efficient event emitter library for JavaScript/TypeScript applications.

## 📋 Overview

Emittr is a simple yet powerful event emitter implementation that allows you to create, listen to, and emit custom events in your applications. It follows the Node.js EventEmitter pattern and provides an easy-to-use API for event-driven programming.

## ✨ Features

- **Simple API**: Easy to use methods for event handling
- **Multiple Listeners**: Support for multiple listeners on the same event
- **Once Method**: Register listeners that execute only once
- **Event Removal**: Remove specific listeners or all listeners for an event
- **TypeScript Support**: Full TypeScript support with type safety
- **Lightweight**: Minimal overhead and dependencies
- **Error Handling**: Built-in error event handling

## 📦 Installation

```bash
npm install emittr
```

## 🚀 Quick Start

Emittr makes it easy to work with events. Create an instance, register listeners with `on()`, and trigger events with `emit()`. When you emit an event, all registered listeners are called in order.

```javascript
const EventEmitter = require('emittr');
const emitter = new EventEmitter();

emitter.on('message', (data) => console.log(data));
emitter.emit('message', 'Hello!');
```

## 📖 API Reference

### `on(eventName, listener)`
Registers a listener function for a specific event. The listener will be called every time the event is emitted. Multiple listeners can be registered for the same event, and they execute in the order they were added.

### `once(eventName, listener)`
Similar to `on()`, but the listener executes only once. After the event is emitted for the first time, the listener is automatically removed and won't respond to future emissions.

### `off(eventName, listener)`
Removes a specific listener from an event. You need to pass the exact function reference that was previously registered with `on()` or `once()`.

### `emit(eventName, ...args)`
Triggers an event by name and passes arguments to all registered listeners. Arguments can be of any type (objects, strings, numbers, etc.) and are received by listeners in the same order.

### `removeAllListeners(eventName)`
Removes all listeners for a specific event at once. This is useful for cleanup when you no longer need to listen to an event.

### `listeners(eventName)`
Returns an array of all listener functions registered for a specific event. Useful for debugging or when you need to know what listeners are active.

## 💡 Usage Scenarios

**Event-driven Architecture**: Use Emittr to build applications where components communicate through events rather than direct function calls. This makes code more modular and easier to maintain.

**State Management**: Trigger events when application state changes and have multiple components react to those changes automatically.

**Async Operations**: Emit events when async tasks complete (API calls, file uploads, etc.) and have multiple handlers process the results.

**User Interactions**: Listen for user actions (clicks, form submissions) and trigger corresponding business logic.

## 🔍 When to Use `once()`

Use `once()` for events that should only happen one time in your application lifecycle. Examples: initialization complete, first user login, database connection established. For recurring events like user clicks or API responses, use `on()`.

## 📝 Real-world Example

```javascript
const emitter = new EventEmitter();

emitter.on('user:login', (user) => {
  console.log(`${user.name} logged in`);
  emitter.emit('session:create', user.id);
});

emitter.on('session:create', (userId) => {
  console.log(`Session created for user ${userId}`);
});

emitter.emit('user:login', { name: 'Alice', id: 123 });
```

This example shows how events can trigger other events, creating a chain of reactions.

## 🤝 Contributing

Contributions are welcome! Fork the repository, create a feature branch, commit your changes, and open a Pull Request.

## 📄 License

MIT License - See LICENSE file for details.

## 📞 Support

For issues and questions, open an issue on the GitHub repository.
