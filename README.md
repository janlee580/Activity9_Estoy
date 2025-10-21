# Activity 9: Simple Calculator App

## Overview

This Flutter app is a **Simple Calculator** that performs basic arithmetic operations: **Addition, Subtraction, Multiplication, and Division**. The user enters two numbers into text fields, selects an operation button, and the result is displayed below. The app also includes a **Reset** button to clear inputs and reset the result.

---

## Code Explanation

### 1. **Main Entry Point**

```dart
void main() {
  runApp(const MyApp());
}
```

The `main()` function launches the Flutter app by running the `MyApp` widget.

---

### 2. **MyApp Widget**

```dart
class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Simple Calculator',
      theme: ThemeData(primarySwatch: Colors.blue),
      home: const CalculatorApp(),
      debugShowCheckedModeBanner: false,
    );
  }
}
```

* Defines the main structure and theme of the app.
* Sets `CalculatorApp` as the home screen.
* Removes the debug banner for a cleaner interface.

---

### 3. **CalculatorApp (Stateful Widget)**

The calculator uses a **StatefulWidget** to dynamically update the UI when performing operations.

#### a. **Text Controllers**

```dart
final TextEditingController _num1Controller = TextEditingController();
final TextEditingController _num2Controller = TextEditingController();
```

These controllers handle user input for the two number fields.

#### b. **Result Variable**

```dart
double _result = 0;
```

Stores the calculated result of the chosen operation.

---

### 4. **Calculation Logic**

```dart
void _calculate(String operation) {
  double num1 = double.tryParse(_num1Controller.text) ?? 0;
  double num2 = double.tryParse(_num2Controller.text) ?? 0;

  setState(() {
    switch (operation) {
      case '+':
        _result = num1 + num2;
        break;
      case '-':
        _result = num1 - num2;
        break;
      case '×':
        _result = num1 * num2;
        break;
      case '÷':
        _result = num2 != 0 ? num1 / num2 : double.nan;
        break;
    }
  });
}
```

* Converts the text inputs into numbers.
* Performs the selected arithmetic operation based on the pressed button.
* Uses `setState()` to update the displayed result.
* Handles **division by zero** by showing an error.

---

### 5. **Reset Function**

```dart
void _reset() {
  setState(() {
    _num1Controller.clear();
    _num2Controller.clear();
    _result = 0;
  });
}
```

Clears all inputs and resets the result to zero.

---

### 6. **User Interface Structure**

The layout is designed using a `Column` widget, arranged vertically.

#### **TextFields**

* Two input fields for the user to type numbers.
* Styled with borders and labels for clarity.

#### **Buttons (Operations)**

```dart
Wrap(
  spacing: 12,
  runSpacing: 12,
  alignment: WrapAlignment.center,
  children: [...]
)
```

* Contains four buttons: `+`, `-`, `×`, `÷`.
* Each button calls `_calculate()` with the corresponding operator.
* Each button has a distinct color for easy identification.

#### **Result Display**

Displays the computed result or an error message if invalid input is detected.

#### **Reset Button**

* Clears both fields and resets the displayed result.
* Styled with a red color to signify clearing.

---

## How the App Works

1. The user enters two numbers.
2. The user selects an operation (`+`, `-`, `×`, `÷`).
3. The app calculates and displays the result below the buttons.
4. If the user divides by zero, an error message is displayed.
5. The **Reset** button clears both text fields and resets the result to 0.

---

Developed by: Janlee Estoy
Course: Computer Engineering
Activity: 9 — Simple Calculator App
