# backend_hack_income_ai



### Установить зависимости

В терминале проекта backend_hack_income_ai
```
pip install -r requirements.txt
```
Если ошибки - установить **вручную** основные библиотеки
```
pip install fastapi uvicorn sqlalchemy pandas numpy scikit-learn lightgbm xgboost catboost
```
```
python create_ml_csv.py
```
```
python create_test_data.py
```
### Если Docker не запускается
Переустановить Docker Desktop или использовать внешнюю Бд
### Если порты заняты
```
python run.py  
```
меняем в run.py на port=8001
### Если Ml не обучается
```
python create_ml_csv.py
```
```
python create_test_data.py
```
### Если зависимости не устанавливаются
```
pip install --upgrade pip
```
```
pip install --no-cache-dir -r requirements.txt
```