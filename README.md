# CI процесс с созданием Docker-образа

## ВЫПОЛНЕНО:

### 1. GIT РЕПОЗИТОРИЙ:
   
   URL: [https://github.com//docker-ci-assignment-final.git](https://github.com/VarvaraBlaginina/docker-ci-assignment-final.git)
   
   Содержит 4 файла:
   - Dockerfile - конфигурация Docker образа
   - app.py - Python приложение (генератор и шифровальщик паролей)
   - build.sh - скрипт автоматической сборки
   - Jenkinsfile - CI/CD Pipeline конфигурация

### 3. CI/CD ПРОЦЕСС В JENKINS:
   - Pipeline: final-docker-assignment
   - Cборка: #2 (успешно завершена)
   - Полностью автоматический процесс от Git до запуска приложения

### 4. СКРИПТ СБОРКИ (build.sh):
   - Проверяет наличие необходимых файлов
   - Выполняет сборку Docker образа
   - Тегирует образ как latest
   - Выводит отчет о созданных образах
   - Успешно выполнился в сборке #2

### 5. РЕЗУЛЬТАТЫ:
   - Docker образ создан: password-app:2 (80MB)
   - Образ также тегирован как: password-app:latest
   - Приложение успешно запущено в контейнере
   - Сгенерированы и зашифрованы 3 пароля
   - Результаты сохранены в файл passwords.txt

### 6. CI/CD ПРОЦЕСС (полный цикл):
   1. Код приложения в Git репозитории
   2. Jenkins автоматически клонирует репозиторий
   3. Выполняется скрипт сборки build.sh
   4. Создается Docker образ по Dockerfile
   5. Образ тестируется запуском приложения
   6. Процесс завершается с отчетом о успехе

### 7. ДОКАЗАТЕЛЬСТВА (скриншоты):
   #### 1. Git репозиторий с файлами
   #### 2. Успешная сборка в Jenkins
   
   <img width="820" height="389" alt="image" src="https://github.com/user-attachments/assets/f1a284dd-31d7-4455-bc71-b4891830d643" />
      
   #### 3. Выполнение скрипта сборки build.sh
   
   <img width="846" height="837" alt="image" src="https://github.com/user-attachments/assets/9d977fba-6cf4-49a1-8825-47ce7177e974" />
   <img width="760" height="626" alt="image" src="https://github.com/user-attachments/assets/a2c0a69b-525a-481e-8de0-7cf017a1888e" />
   
   #### 4. Работа приложения с генерацией паролей
   
   <img width="475" height="744" alt="image" src="https://github.com/user-attachments/assets/d0e4fc0d-cd13-48da-99fa-8ef8b30220d6" />
   
   #### 5. Созданные Docker образы в системе
   
   <img width="848" height="95" alt="image" src="https://github.com/user-attachments/assets/eafbd9ff-a01d-423e-94ff-47ba80be39b8" />
   
   #### 6. Ручной запуск образа для проверки (PowerShell)
   
   <img width="755" height="793" alt="image" src="https://github.com/user-attachments/assets/6b1a4829-ed75-425a-a7df-f8d05f5fd6c0" />

