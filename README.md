
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ماشین حساب من</title>
<style>
body {
  font-family: Tahoma, sans-serif;
  background: linear-gradient(135deg,#141e30,#243b55);
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  margin: 0;
}
.calculator {
  background: #202b3c;
  padding: 22px;
  border-radius: 20px;
  width: 290px;
  box-shadow: 0 10px 35px #0008;
}
h2 {
  color: white;
  text-align: center;
}
#display {
  width: 100%;
  height: 65px;
  box-sizing: border-box;
  background: #101923;
  color: white;
  font-size: 28px;
  text-align: left;
  padding: 12px;
  border: none;
  border-radius: 10px;
  margin-bottom: 15px;
}
.buttons {
  display: grid;
  grid-template-columns: repeat(4,1fr);
  gap: 9px;
}
button {
  height: 58px;
  border: none;
  border-radius: 12px;
  font-size: 23px;
  background: #34445a;
  color: white;
  cursor: pointer;
}
button:active { background: #526984; }
.operator { background: #e58b32; }
.equal { background: #20a879; }
.clear { background: #d94b55; }
</style>
</head>
<body>
<div class="calculator">
<h2>ماشین حساب</h2>
<input id="display" value="0" readonly>
<div class="buttons">
<button class="clear" onclick="clearDisplay()">C</button>
<button onclick="del()">⌫</button>
<button class="operator" onclick="add('/')">÷</button>
<button class="operator" onclick="add('*')">×</button>

<button onclick="add('7')">7</button>
<button onclick="add('8')">8</button>
<button onclick="add('9')">9</button>
<button class="operator" onclick="add('-')">−</button>

<button onclick="add('4')">4</button>
<button onclick="add('5')">5</button>
<button onclick="add('6')">6</button>
<button class="operator" onclick="add('+')">+</button>

<button onclick="add('1')">1</button>
<button onclick="add('2')">2</button>
<button onclick="add('3')">3</button>
<button class="equal" onclick="calculate()">=</button>

<button onclick="add('0')" style="grid-column:span 2">0</button>
<button onclick="add('.')">.</button>
</div>
</div>

<script>
const display = document.getElementById("display");

function add(value) {
  if (display.value === "0" || display.value === "خطا") {
    display.value = "";
  }
  display.value += value;
}

function clearDisplay() {
  display.value = "0";
}

function del() {
  display.value = display.value.slice(0,-1) || "0";
}

function calculate() {
  try {
    const expression = display.value;
    if (!/^[0-9+\-*/. ]+$/.test(expression)) {
      throw new Error();
    }
    const result = Function('"use strict"; return (' + expression + ')')();
    if (!Number.isFinite(result)) throw new Error();
    display.value = String(Number(result.toFixed(10)));
  } catch {
    display.value = "خطا";
  }
}
</script>
</body>
</html>
