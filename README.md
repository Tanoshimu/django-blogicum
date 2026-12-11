# django_sprint4


### 1. Клонирование репозитория

```bash
git clone https://github.com/Tanoshimu/django-blogicum.git
```

### 2. Переход в папку проекта

```bash
cd django-blogicum
```

### 3. Создание виртуального окружения

```bash
python -m venv venv
```

Активация виртуального окружения в Windows:

```powershell
venv\Scripts\activate
```

### 4. Установка зависимостей

```bash
pip install -r requirements.txt
```

### 5. Переход в папку Django-проекта

```bash
cd blogicum
```

### 6. Применение миграций

```bash
python manage.py migrate
```

### 7. Загрузка начальных данных

```bash
python manage.py loaddata ..\db.json
```


### 8. Запуск сервера

```bash
python manage.py runserver
```

После запуска сайт будет доступен по адресу:

http://127.0.0.1:8000/

Административная панель доступна по адресу:

http://127.0.0.1:8000/admin/
