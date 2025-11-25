# Report-7-1
---

# گزارش پروژه: کنترل موتور DC با درایور L298N (DC Motor Control with L298N Driver)

## ۱. مقدمه  
در این پروژه، یک **موتور DC** به آردوینو متصل شده است و با استفاده از یک **درایور L298N**، جهت و سرعت آن کنترل می‌شود..

## ۲. اهداف پروژه  
- آشنایی با درایور L298N و نحوه‌ی کار آن  
- یادگیری نحوه‌ی اتصال موتور DC به درایور L298N  
- 
-  
-”

## ۳. قطعات مورد استفاده  
- برد آردوینو Uno  
- درایور L298N  
- یک موتور DC  
- منبع تغذیه خارجی   
- برد برد (Breadboard)  
- سیم‌های جامپر (jumper wires)



## ۴. نحوه‌ی ساخت مدار  
- **درایور L298N**:  
  - VCC → 5V آردوینو  
  - GND → GND آردوینو  
  - +12V → منبع تغذیه خارجی (مثلاً ۹V یا ۱۲V)  
  - GND → GND منبع تغذیه خارجی  
  - IN1 → پین دیجیتال ۹ آردوینو  
  - IN2 → پین دیجیتال ۸ آردوینو  
  - ENA → پین دیجیتال ۱۰ آردوینو (با نماد ~)  
  - OUT1 و OUT2 → به موتور DC متصل شده‌اند.



## ۵. کد برنامه (اسکچ):

```cpp
void setup() {
  pinMode(9, OUTPUT);   // تنظیم پین ۹ به عنوان خروجی (IN1)
  pinMode(8, OUTPUT);   // تنظیم پین ۸ به عنوان خروجی (IN2)
  pinMode(10, OUTPUT);  // تنظیم پین ۱۰ به عنوان خروجی (Enable Pin)
}

void loop() {
  // حرکت به جلو با سرعت کامل
  digitalWrite(9, HIGH);   // IN1 = HIGH
  digitalWrite(8, LOW);    // IN2 = LOW
  digitalWrite(10, HIGH);  // Enable = HIGH
  delay(1000);           // تأخیر ۱ ثانیه

  // حرکت به عقب با سرعت کامل
  digitalWrite(9, LOW);    // IN1 = LOW
  digitalWrite(8, HIGH);   // IN2 = HIGH
  digitalWrite(10, HIGH);  // Enable = HIGH
  delay(1000);           // تأخیر ۱ ثانیه

  // افزایش سرعت به جلو
  for (int i = 0; i < 256; i++) {
    digitalWrite(9, HIGH);   // IN1 = HIGH
    digitalWrite(8, LOW);    // IN2 = LOW
    analogWrite(10, i);      // Enable = PWM (۰ تا ۲۵۵)
    delay(20);             // تأخیر کوتاه
  }

  // کاهش سرعت به جلو
  for (int i = 255; i >= 0; i--) {
    digitalWrite(9, HIGH);   // IN1 = HIGH
    digitalWrite(8, LOW);    // IN2 = LOW
    analogWrite(10, i);      // Enable = PWM (۲۵۵ تا ۰)
    delay(20);             // تأخیر کوتاه
  }

  // افزایش سرعت به عقب
  for (int i = 0; i < 256; i++) {
    digitalWrite(9, LOW);    // IN1 = LOW
    digitalWrite(8, HIGH);   // IN2 = HIGH
    analogWrite(10, i);      // Enable = PWM (۰ تا ۲۵۵)
    delay(20);             // تأخیر کوتاه
  }

  // کاهش سرعت به عقب
  for (int i = 255; i >= 0; i--) {
    digitalWrite(9, LOW);    // IN1 = LOW
    digitalWrite(8, HIGH);   // IN2 = HIGH
    analogWrite(10, i);      // Enable = PWM (۲۵۵ تا ۰)
    delay(20);             // تأخیر کوتاه
  }
}
```

### توضیح کد:  
- `pinMode(9, OUTPUT)` — تنظیم پین ۹ به عنوان خروجی (IN1).  
- `pinMode(8, OUTPUT)` — تنظیم پین ۸ به عنوان خروجی (IN2).  
- `pinMode(10, OUTPUT)` — تنظیم پین ۱۰ به عنوان خروجی (Enable Pin).  
- `digitalWrite(9, HIGH)` — فعال کردن IN1 برای حرکت به جلو.  
- `digitalWrite(8, LOW)` — غیرفعال کردن IN2 برای حرکت به جلو.  
- `digitalWrite(10, HIGH)` — فعال کردن Enable برای حرکت با سرعت کامل.  
- `analogWrite(10, i)` — تنظیم سرعت موتور با استفاده از PWM.  
- `delay(20)` — برای اینکه تغییر سرعت به صورت پیوسته انجام شود.

## ۶. نحوه‌ی کارکرد  
- پس از آپلود کد، موتور شروع به حرکت می‌کند.  
- ابتدا به جلو با سرعت کامل حرکت می‌کند.  
- سپس به عقب با سرعت کامل حرکت می‌کند.  
- سپس سرعت به جلو افزایش و کاهش می‌یابد.  
- سپس سرعت به عقب افزایش و کاهش می‌یابد.  
- این الگو به صورت بی‌پایان تکرار می‌شود.

## ۷. نتایج  
موتور به درستی جهت و سرعت خود را تغییر می‌دهد..
.
--
