<!DOCTYPE html>
<head>
  <meta charset="utf-8" />
  <title>Калькулятор — inline</title>
</head>
<body>
  <h3>Простой калькулятор (inline script)</h3>

  <script>
  function sum(a,b){ return a+b; }
  function minus(a,b){ return a-b; }
  function mult(a,b){ return a*b; }
  function div(a,b){ return a/b; }

  a = parseFloat(prompt("Введите a:"));
  b = parseFloat(prompt("Введите b:"));
  op = prompt("Введите оператор: + - * /");

  if (op === "+") document.write(a + " + " + b + " = " + sum(a,b));
  else if (op === "-") document.write(a + " - " + b + " = " + minus(a,b));
  else if (op === "*" ) document.write(a + " * " + b + " = " + mult(a,b));
  else if (op === "/") {
    if (b === 0) document.write("Деление на 0");
    else document.write(a + " / " + b + " = " + div(a,b));
  } else document.write("Неизвестный оператор");
  </script>
</body>
</html>
