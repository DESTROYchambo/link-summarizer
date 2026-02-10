# Telegram Link Summarizer Bot
# На даний момент бот може зчитувати інформацію не з усіх сайтів та відео.

![n8n](https://img.shields.io/badge/n8n-io-%23EA4B71.svg?style=for-the-badge&logo=n8n&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)



Цей репозиторій містить n8n workflow для **Telegram-бота**, який автоматично створює короткі висновки (саммарі) з надісланих посилань. Бот використовує **Google Gemini** для аналізу контенту та підтримує як текстові статті, так і YouTube-відео.

Посилання на бота: https://t.me/panika_linksum_bot

## ✨ Можливості

-   **Розумний аналіз YouTube:** Автоматично детектує посилання на YouTube.
-   **Саммарі веб-статей:** Парсить HTML-сторінки, очищає їх від реклами та навігації, після чого генерує стислий зміст тексту.
-   **Українська локалізація:** Промпти налаштовані на генерацію відповідей виключно українською мовою.
-   **Структурована відповідь:** Бот виділяє 3-5 головних думок з матеріалу.

## 📦 Використані вузли n8n

* `Telegram Trigger` — вхідна точка.
* `Google Gemini Chat Model` — для текстового аналізу.
* `Analyze Video (LangChain)` — для обробки відео.
* `HTML Extract` — для парсингу сайтів.
* `AI Agent` — оркестратор для LLM.

## 📝 Скріншоти роботи
1. Виконання команди /start
<img width="826" height="256" alt="image" src="https://github.com/user-attachments/assets/909619b4-76da-407e-be68-6996732af4c3" />

2. Аналіз відео


3. Аналіз статті
<img width="831" height="564" alt="image" src="https://github.com/user-attachments/assets/ab2f957b-f176-47e5-b25a-7e53b59109a4" />

