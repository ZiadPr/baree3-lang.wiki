<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
</head>
<body>

  <h1>baree3-lang Syntax Guide</h1>

  <p>This guide explains the core syntax rules of <strong>baree3-lang</strong>, designed for clarity and Arabic-first logic.</p>

  <h2>📌 Structure Keywords</h2>
  <ul>
    <li><code>ابدأ</code> — Start of the program</li>
    <li><code>انتهى</code> — End of the program or block</li>
    <li><code>إذا</code> — Conditional (if)</li>
    <li><code>وإلا</code> — Else condition</li>
    <li><code>لكل</code> — For loop</li>
    <li><code>اطبع</code> — Print to output</li>
  </ul>

  <h2>🔤 Variables</h2>
  <p>Variables can be declared using <code>=</code> and named in Arabic or Latin characters:</p>
  <pre>
الاسم = "زياد"
العمر = ٣٠
  </pre>

  <h2>🧮 Operators</h2>
  <ul>
    <li><code>+</code> — Addition or string concatenation</li>
    <li><code>-</code> — Subtraction</li>
    <li><code>*</code> — Multiplication</li>
    <li><code>/</code> — Division</li>
    <li><code>></code> — Greater than</li>
    <li><code><</code> — Less than</li>
    <li><code>==</code> — Equal to</li>
    <li><code>!=</code> — Not equal</li>
  </ul>

  <h2>🔁 Loop Syntax</h2>
  <pre>
ابدأ
    لكل رقم من ١ إلى ٥
        اطبع رقم
    انتهى
انتهى
  </pre>

  <h2>🧠 Conditional Syntax</h2>
  <pre>
ابدأ
    إذا العمر > ١٨
        اطبع "مسموح بالدخول"
    وإلا
        اطبع "غير مسموح"
    انتهى
انتهى
  </pre>

  <h2>📘 Notes</h2>
  <ul>
    <li>All keywords are written in Arabic for readability.</li>
    <li>Indentation is recommended for clarity but not mandatory.</li>
    <li>Strings must be enclosed in double quotes <code>" "</code>.</li>
    <li>Numbers can be written in Arabic numerals (١،٢،٣) or Western (1,2,3).</li>
  </ul>

</body>
</html>
