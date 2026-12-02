# זיהוי ספרות בכתב יד — Keras / TensorFlow

פרויקט זה מדגים בנייה, אימון, הערכה והרצה של רשת נוירונים לזיהוי ספרות (`MNIST`) באמצעות **Keras** ו-**TensorFlow**.

## התקנת תלויות
```bash
pip install -r requirements.txt
```

## מבנה והרצה

### 1. אימון המודל (`train.py`)
טוען את דאטאסט MNIST מ-Keras, מנרמל את התמונות (`0..1`), בונה רשת `Sequential` (`Flatten` -> `Dense(128, relu)` -> `Dense(128, relu)` -> `Dense(10, softmax)`), מפעיל אוגמנטציה (`ImageDataGenerator`), מאמן במשך 4 Epochs ושומר את המודל לתיקיית `handwritten.model`.
```bash
python train.py
```

### 2. הערכת ביצועים (`evaluate.py`)
טוען את המודל השמור מתוך `handwritten.model` ובודק את השגיאה (`loss`) ואת הדיוק (`accuracy`) על 10,000 תמונות המבחן של MNIST.
```bash
python evaluate.py
```

### 3. בדיקה והרצה על תמונות מותאמות (`test.py`)
טוען את `handwritten.model`, מעבד את התמונות `test1.jpg` ו-`test2.jpg` באמצעות `image_util.preprocess_image` (גווני אפור, היפוך צבעים, שינוי גודל ל-`28x28`), ומדפיס ומציג את הספרה המזוהה.
```bash
python test.py
```

## המלצה ל-Deploy (חיסכון ב-RAM)
בפריסה לשרתים עם מגבלת זיכרון או תמחור לפי צריכת RAM (כגון **Railway**), מומלץ **לא** להריץ את חבילת `tensorflow` המלאה (`~500MB RAM`), אלא להמיר את `handwritten.model` לפורמט **TFLite** ולהשתמש ב-`tflite-runtime` (`~60MB RAM`), ובנוסף להפעיל **App Sleeping / Serverless** בהגדרות השירות.
