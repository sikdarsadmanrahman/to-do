# Simple To Do App

A Flutter learning project designed to demonstrate best practices for implementing **forms in Flutter**. This application showcases form handling, validation, state management, and user input processing through a practical to-do list management interface.

## 🎯 Learning Objectives

This project focuses on mastering Flutter form development by covering:

- **Form Widget**: Building and managing Flutter forms with `Form` and `TextFormField`
- **Form Validation**: Implementing field validation and error handling
- **State Management**: Managing form state with `StatefulWidget` and form state controllers
- **Input Handling**: Collecting and processing user input from various form fields
- **Form Submission**: Processing form data and updating application state
- **User Experience**: Creating intuitive forms with proper feedback and error messages
- **Dynamic Forms**: Building forms that respond to user interactions

## 📋 Features

- **Todo Display**: View a list of to-do items with their titles, descriptions, and priority levels
- **Priority Levels**: Four-tier priority system (Urgent, High, Medium, Low) with visual color coding
- **Responsive UI**: Clean, intuitive interface built with Material Design
- **Form Integration**: Ready-to-extend application structure for adding form-based todo creation and editing

## 🏗️ Project Structure

```
lib/
├── main.dart           # Application entry point and root widget
├── home.dart           # Main screen with todo list and form placeholder
├── todo_list.dart      # Todo list display widget
└── models/
    └── todo.dart       # Todo data model with Priority enum
```

### Model Architecture

**Todo Model** (`lib/models/todo.dart`):
- Contains todo data: `title`, `description`, and `priority`
- Uses `Priority` enum with associated colors for UI rendering

## 🚀 Getting Started

### Prerequisites

- Flutter SDK (latest stable version recommended)
- Dart SDK (comes with Flutter)
- Android Studio / Xcode / VS Code with Flutter extension

### Installation

1. **Clone or download the project**
   ```bash
   cd "Simple To Do App"
   ```

2. **Get dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the application**
   ```bash
   flutter run
   ```

## 📱 App Structure

### Home Screen (`home.dart`)

The main experience screen that contains:
- **AppBar**: Todo List header with centered title
- **TodoList Widget**: Displays the list of todos
- **Form Section**: Placeholder for implementing form-based todo creation

### Todo List Widget (`todo_list.dart`)

Displays todos in a `ListView.builder` with:
- Todo title and description
- Color-coded priority indicator
- Responsive layout with proper spacing

## 📝 Forms Implementation Guide

This project provides a foundation for implementing various form patterns:

### Next Steps for Form Development

1. **Add TextField Widgets**: Create input fields for todo title and description
2. **Implement Form Validation**:
   ```dart
   TextFormField(
     validator: (value) {
       if (value?.isEmpty ?? true) {
         return 'Please enter a todo title';
       }
       return null;
     },
   )
   ```

3. **Create Form Controllers**: Use `TextEditingController` to manage form inputs
4. **Add Priority Selection**: Implement dropdown or radio buttons for priority levels
5. **Form Submission**: Execute logic when form is submitted (create/update todos)
6. **Handle State**: Update the todo list when new todos are created

## 🎨 UI/UX Highlights

- **Color-Coded Priorities**:
  - Urgent: Red
  - High: Orange
  - Medium: Amber
  - Low: Green

- **Clean Layout**: Consistent padding and spacing for professional appearance
- **Material Design**: Uses Flutter's Material Design components

## 📚 Key Concepts Demonstrated

### Data Models
- Immutable data classes with `const` constructors
- Enums with associated data (colors, titles)

### Widget Composition
- Stateful widgets for dynamic content
- Composition of reusable widgets
- Proper widget hierarchy and structure

### State Management
- `StatefulWidget` and `State` lifecycle
- List management and rendering

## 🔗 Resources

- [Flutter Official Documentation](https://docs.flutter.dev/)
- [Flutter Forms Guide](https://docs.flutter.dev/development/data-and-backend/forms)
- [Form and TextFormField API](https://api.flutter.dev/flutter/material/Form-class.html)
- [Material Design Guidelines](https://material.io/design)

## 📦 Dependencies

- **flutter**: Flutter SDK and UI framework
- **material**: Material Design components

See `pubspec.yaml` for complete dependency list.

## 🛠️ Development Workflow

1. Understanding the current structure and data flow
2. Building form widgets incrementally
3. Testing form validation and error handling
4. Integrating form submission with state management
5. Refining UX based on testing

## 💡 Tips for Form Learning

- Start with simple forms and gradually add complexity
- Test validation logic thoroughly with various inputs
- Consider user experience when designing error messages
- Use `Form` widget to manage multiple fields efficiently
- Keep form state separate from business logic when possible

## 📄 License

This is a learning project. Feel free to use, modify, and distribute as needed for educational purposes.

---

**Happy Learning!** 🎓 This project is designed as a hands-on learning tool. Feel free to experiment, break things, and learn from the process.
