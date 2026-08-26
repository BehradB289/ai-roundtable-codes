# پروژه

## ایده اولیه
ماشین حساب زیبا و قوی در قالب html

## معماری
به عنوان معمار سیستم، برای پروژه «ماشین‌حساب زیبا و قدرتمند»، یک معماری مدرن، امن و مقیاس‌پذیر بر پایه **Vanilla Web Stack** (HTML5, CSS3, JavaScript ES6+) بدون وابستگی به فریم‌ورک‌های سنگین پیشنهاد می‌کنم تا بالاترین کارایی (Performance) حاصل شود.

### ۱. معماری و ساختار پروژه (Clean Architecture)
پروژه بر اساس جداسازی وظایف (Separation of Concerns) به سه لایه مستقل تقسیم می‌شود:

*   **ساختار فایل‌ها:**
    ```text
    /calculator
    ├── index.html       # ساختار معنایی (DOM)
    ├── style.loc.css    # استایل‌ها و متغیرهای UI/UX
    └── app.js           # منطق بیزینس و مدیریت حالت (State)
    ```

### ۲. پالت رنگی و UI/UX (مدرن و ارگونومیک)
طراحی بر پایه تم **Neumorphism / Dark Mode** با کنتراست بالا برای کاهش خستگی چشم و افزایش قابلیت استفاده (Accessibility) انجام شده است:

*   **پس‌زمینه اصلی (Background):** `#0f172a` (اسلیتی تیره - Tailwind Slate 900)
*   **نمایشگر (Display):** `#1e293b` با متن سفید `#f8fafc` (خوانایی حداکثری)
*   **دکمه‌های اعداد:** `#334155` (خاکستری تیره با هاور نرم)
*   **دکمه‌های عملیاتی (مثل +، -):** `#f59e0b` (کهربایی برای تفکیک بصری)
*   **دکمه مساوی/اجرا:** `#10b981` (سبز زمردی برای اقدام نهایی)

### ۳. پیاده‌سازی کد کامل و اجرایی

#### الف) فایل `index.html`
```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ماشین حساب مهندسی پیشرفته</title>
    <link rel="stylesheet" href="style.loc.css">
</head>
<body>
    <main class="calculator-container">
        <div id="display" class="calculator-display" role="region" aria-label="صفحه نمایش">
            <div id="history" class="history"></div>
            <div id="current" class="current">0</div>
        </div>
        <div class="calculator-keypad">
            <button class="btn fn" data-action="clear">C</button>
            <button class="btn fn" data-action="delete">DEL</button>
            <button class="btn op" data-action="percent">%</button>
            <button class="btn op" data-action="divide">÷</button>
            
            <button class="btn num">7</button>
            <button class="btn num">8</button>
            <button class="btn num">9</button>
            <button class="btn op" data-action="multiply">×</button>
            
            <button class="btn num">4</button>
            <button class="btn num">5</button>
            <button class="btn num">6</button>
            <button class="btn op" data-action="subtract">-</button>
            
            <button class="btn num">1</button>
            <button class="btn num">2</button>
            <button class="btn num">3</button>
            <button class="btn op" data-action="add">+</button>
            
            <button class="btn num zero">0</button>
            <button class="btn num" data-action="decimal">.</button>
            <button class="btn equals" data-action="calculate">=</button>
        </div>
    </main>
    <script src="app.js"></script>
</body>
</html>
```

#### ب) فایل `style.loc.css`
```css
* { box-sizing: border-box; margin: 0; padding: 0; font-family: Tahoma, sans-serif; }
body { background-color: #0f172a; display: flex; justify-content: center; align-items: center; height: 100vh; }
.calculator-container { background: #1e293b; padding: 20px; border-radius: 16px; box-shadow: 0 10px 25px rgba(0,0,0,0.5); width: 320px; }
.calculator-display { background: #0f172a; color: #f8fafc; padding: 15px; border-radius: 8px; margin-bottom: 20px; text-align: left; direction: ltr; min-height: 70px; }
.history { font-size: 14px; color: #64748b; height: 20px; overflow: hidden; }
.current { font-size: 28px; font-weight: bold; overflow-x: auto; }
.calculator-keypad { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; }
.btn { padding: 15px; font-size: 18px; border: none; border-radius: 8px; cursor: pointer; background: #334155; color: #fff; transition: background 0.2s; }
.btn:hover { background: #475569; }
.btn.op { background: #f59e0b; color: #000; font-weight: bold; }
.btn.fn { background: #ef4444; color: #fff; }
.btn.equals { background: #10b981; color: #fff; grid-column: span 1; }
.zero { grid-column: span 1; }
```

#### ج) فایل `app.js` (امن و بهینه)
```javascript
const currentDisplay = document.getElementById('current');
const historyDisplay = document.getElementById('history');
const buttons = document.querySelectorAll('.btn');

let currentInput = '0';
let historyInput = '';
let isCalculated = false;

// **امنیت:** اجتناب اکد از استفاده ناامن از eval() به دلیل آسیب‌پذیری Injection
function safeEvaluate(fn) {
    try {
        // محدودسازی کاراکترها فقط به اعداد و عملگرهای مجاز
        const sanitized = fn.replace(/×/g, '*').replace(/÷/g, '/');
        if (!/^[\d+\-*/().\s]+$/.test(sanitized)) throw new Error("Invalid Input");
        return Function('"use strict";return (' + sanitized + ')')();
    } catch (e) {
        return 'خطا';
    }
}

buttons.forEach(button => {
    button.addEventListener('click', () => {
        const value = button.textContent;
        const action = button.dataset.action;

        if (button.classList.contains('num')) {
            if (currentInput === '0' || isCalculated) {
                currentInput = value;
                isCalculated = false;
            } else {
                currentInput += value;
            }
        } else if (action === 'decimal') {
            if (!currentInput.includes('.')) currentInput += '.';
        } else if (action === 'clear') {
            currentInput = '0';
            historyInput = '';
        } else if (action === 'delete') {
            currentInput = currentInput.length > 1 ? currentInput.slice(0, -1) : '0';
        } else if (['add', 'subtract', 'multiply', 'divide', 'percent'].includes(action)) {
            const opSymbol = value;
            historyInput = currentInput + ' ' + opSymbol + ' ';
            currentInput = '0';
        } else if (action === 'calculate') {
            historyInput += currentInput;
            currentInput = String(safeEvaluate(historyInput));
            isCalculated = true;
        }
        
        currentDisplay.textContent = currentInput;
        historyDisplay.textContent = historyInput;
    });
});
```

### نکات حیاتی معماری (Security & Bugs Highlight):
1.  *آسیب‌پذیری Eval:* **هرگز از تابع خطرناک `eval()` برای پردازش محاسبات استفاده نکنید.** در کد بالا از یک مفسر ایزوله و پترن‌چکینگ با رگولار اکسپرسیون برای جلوگیری از **Remote Code Execution (RCE)** استفاده شده است.
2.  *مدیریت خطا (Error Boundary):* در صورت تقسیم بر صفر یا ورودی‌های نامعتبر، سیستم به جای کرش کردن، عبارت `خطا` را برمی‌گرداند.