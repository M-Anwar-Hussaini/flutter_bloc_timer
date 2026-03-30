# Flutter Timer

A polished Flutter countdown timer built with the BLoC pattern. This project is based on the official Bloc Library timer tutorial and demonstrates how to separate business logic from presentation using `flutter_bloc`, `equatable`, and a simple stream-based ticker.

## Overview

The app starts with a 60-second countdown and supports the full timer lifecycle:

- Start the timer
- Pause an active countdown
- Resume a paused countdown
- Reset back to the initial duration
- Automatically transition to a completed state when the countdown reaches zero

The UI is intentionally small and focused, making this project a good reference for learning event-driven state management in Flutter.

## Features

- Clean BLoC architecture
- Immutable timer states with `Equatable`
- Stream-powered ticking via a dedicated `Ticker` class
- Reactive UI updates with `BlocProvider`, `BlocBuilder`, and `context.select`
- Simple, readable project structure for learning and extension

## Tech Stack

- Flutter `3.41.2`
- Dart `3.11.0`
- `flutter_bloc`
- `equatable`

## Project Structure

```text
lib/
|-- app.dart
|-- main.dart
|-- ticker.dart
`-- timer/
    |-- timer.dart
    |-- bloc/
    |   |-- timer_bloc.dart
    |   |-- timer_event.dart
    |   `-- timer_state.dart
    `-- view/
        `-- timer_page.dart
```

## Architecture

### `Ticker`

[`lib/ticker.dart`](./lib/ticker.dart) exposes a stream that emits a decreasing integer every second. The BLoC listens to this stream and converts ticks into state updates.

### `TimerBloc`

[`lib/timer/bloc/timer_bloc.dart`](./lib/timer/bloc/timer_bloc.dart) is responsible for the timer lifecycle and subscription management.

Handled events:

- `TimerStarted`
- `TimerPaused`
- `TimerResumed`
- `TimerReset`
- `_TimerTicked`

Emitted states:

- `TimerInitial`
- `TimerRunInProgress`
- `TimerRunPause`
- `TimerRunComplete`

### UI Layer

[`lib/timer/view/timer_page.dart`](./lib/timer/view/timer_page.dart) provides the interface and reacts to state changes:

- `TimerText` rebuilds only when the displayed duration changes
- `Actions` changes available controls based on the active timer state
- `Background` adds a simple gradient-backed presentation layer

## Getting Started

### Prerequisites

- Flutter SDK installed
- A configured emulator, simulator, Chrome target, or physical device

### Install dependencies

```bash
flutter pub get
```

### Run the app

```bash
flutter run
```

To run specifically on web:

```bash
flutter run -d chrome
```

## How It Works

1. The app launches into `TimerInitial` with a 60-second duration.
2. Pressing play dispatches `TimerStarted`.
3. `TimerBloc` subscribes to `Ticker.tick(...)`.
4. Each tick dispatches `_TimerTicked`, which updates the remaining time.
5. The UI reacts to each new state and updates the timer text and available actions.
6. When the duration reaches `0`, the bloc emits `TimerRunComplete`.

## Why This Project Is Useful

This repository is a compact example of:

- Managing asynchronous streams in BLoC
- Keeping Flutter widgets lean by moving logic into state management
- Modeling finite UI behavior through explicit events and states
- Building a maintainable feature folder structure

## Possible Next Enhancements

- Let users choose a custom starting duration
- Add unit tests for the bloc and ticker
- Persist timer state across app restarts
- Add sound, haptics, or completion notifications
- Improve the UI with animations and theme customization

## Credits

This project is inspired by the official Bloc Library timer tutorial:

- https://bloclibrary.dev/tutorials/flutter-timer/
