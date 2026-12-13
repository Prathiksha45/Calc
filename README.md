# Ex.06 Design of a Standard Calculator
## Date:13/12/2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
index.html
<!DOCTYPE html>
<html>
<head>
    <title>Calculator</title>
</head>
<body>

<h2>Simple Calculator</h2>

<table border="1">
    <tr>
        <td colspan="4">
            <input type="text" id="display">
        </td>
    </tr>

    <tr>
        <td><button onclick="add('7')">7</button></td>
        <td><button onclick="add('8')">8</button></td>
        <td><button onclick="add('9')">9</button></td>
        <td><button onclick="add('/')">/</button></td>
    </tr>

    <tr>
        <td><button onclick="add('4')">4</button></td>
        <td><button onclick="add('5')">5</button></td>
        <td><button onclick="add('6')">6</button></td>
        <td><button onclick="add('*')">*</button></td>
    </tr>

    <tr>
        <td><button onclick="add('1')">1</button></td>
        <td><button onclick="add('2')">2</button></td>
        <td><button onclick="add('3')">3</button></td>
        <td><button onclick="add('-')">-</button></td>
    </tr>

    <tr>
        <td><button onclick="add('0')">0</button></td>
        <td><button onclick="add('.')">.</button></td>
        <td><button onclick="calculate()">=</button></td>
        <td><button onclick="add('+')">+</button></td>
    </tr>

    <tr>
        <td colspan="4">
            <button onclick="clearDisplay()">Clear</button>
        </td>
    </tr>
</table>

<script>
    function add(value) {
        document.getElementById("display").value += value;
    }

    function calculate() {
        let exp = document.getElementById("display").value;
        document.getElementById("display").value = eval(exp);
    }

    function clearDisplay() {
        document.getElementById("display").value = "";
    }
</script>

</body>
</html>

style.css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #141e30, #243b55);
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
}

.calculator {
    width: 330px;
    padding: 25px;
    background: #1e293b;
    border-radius: 20px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
}

h2 {
    text-align: center;
    color: white;
    margin-bottom: 20px;
}

.display {
    background: #0f172a;
    padding: 15px;
    border-radius: 10px;
    margin-bottom: 20px;
    min-height: 85px;
    text-align: right;
}

#previous {
    color: #94a3b8;
    font-size: 14px;
    min-height: 20px;
}

#result {
    width: 100%;
    border: none;
    outline: none;
    background: transparent;
    color: white;
    text-align: right;
    font-size: 30px;
    font-weight: bold;
}

.buttons {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
}

button {
    height: 55px;
    border: none;
    border-radius: 10px;
    background: #334155;
    color: white;
    font-size: 20px;
    cursor: pointer;
    transition: 0.2s;
}

button:hover {
    background: #475569;
    transform: scale(1.05);
}

.operator {
    background: #2563eb;
}

.operator:hover {
    background: #1d4ed8;
}

.clear {
    background: #dc2626;
}

.clear:hover {
    background: #b91c1c;
}

.delete {
    background: #d97706;
}

.delete:hover {
    background: #b45309;
}

.equal {
    background: #16a34a;
    grid-column: span 2;
}

.equal:hover {
    background: #15803d;
}

@media (max-width: 400px) {
    .calculator {
        width: 90%;
        padding: 18px;
    }
}
script.js

let expression = "";
let justCalculated = false;

const result = document.getElementById("result");
const previous = document.getElementById("previous");

// Display numbers
function appendNumber(number) {
    if (justCalculated) {
        expression = "";
        justCalculated = false;
    }

    expression += number;
    updateDisplay();
}

// Display operators
function appendOperator(operator) {
    if (justCalculated) {
        justCalculated = false;
    }

    if (expression === "" && operator !== "-") {
        return;
    }

    if (/[+\-*/%]$/.test(expression)) {
        expression = expression.slice(0, -1);
    }

    expression += operator;
    updateDisplay();
}

// Add decimal point
function appendDecimal() {
    if (justCalculated) {
        expression = "";
        justCalculated = false;
    }

    const currentNumber = expression.split(/[+\-*/%]/).pop();

    if (!currentNumber.includes(".")) {
        expression += currentNumber === "" ? "0." : ".";
    }

    updateDisplay();
}

// Update calculator screen
function updateDisplay() {
    result.value = expression || "0";
}

// Clear calculator
function clearDisplay() {
    expression = "";
    previous.textContent = "";
    justCalculated = false;
    updateDisplay();
}

// Delete last character
function deleteLast() {
    if (justCalculated) {
        clearDisplay();
        return;
    }

    expression = expression.slice(0, -1);
    updateDisplay();
}

// Calculate result
function calculate() {
    if (expression === "") return;

    try {
        if (!/^[0-9+\-*/%.() ]+$/.test(expression)) {
            throw new Error("Invalid expression");
        }

        if (/[+\-*/%.]$/.test(expression)) {
            throw new Error("Incomplete expression");
        }

        const answer = Function(
            '"use strict"; return (' + expression + ')'
        )();

        if (!Number.isFinite(answer)) {
            throw new Error("Cannot divide by zero");
        }

        previous.textContent = expression + " =";

        expression = String(
            Number.parseFloat(answer.toPrecision(12))
        );

        result.value = expression;
        justCalculated = true;

    } catch (error) {
        result.value = error.message === "Cannot divide by zero"
            ? "Cannot divide by 0"
            : "Invalid Input";

        expression = "";
        justCalculated = true;
    }
}

// Keyboard support
document.addEventListener("keydown", function(event) {
    const key = event.key;

    if (/^[0-9]$/.test(key)) {
        appendNumber(key);
    }
    else if (["+", "-", "*", "/", "%"].includes(key)) {
        appendOperator(key);
    }
    else if (key === ".") {
        appendDecimal();
    }
    else if (key === "Enter" || key === "=") {
        calculate();
    }
    else if (key === "Backspace") {
        deleteLast();
    }
    else if (key === "Escape") {
        clearDisplay();
    }
});

## OUTPUT:
<img width="526" height="681" alt="Screenshot 2026-12-13 201429" src="https://github.com/user-attachments/assets/2befc3df-4a73-4543-bdff-596c6a36d5e8" />
<img width="491" height="588" alt="Screenshot 2026-12-13 201454" src="https://github.com/user-attachments/assets/6ec3b405-c401-472a-a7d4-008cbb51c28d" />

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
