# Spekulit — Биржевое веб-приложение для анализа волатильности

**Spekulit** позволяет просматривать исторические свечные графики акций с Московской биржи и сортировать инструменты по волатильности.

---

## 📖 Содержание

1. [Installation & Running](#installation--running)  
2. [Settings](#settings)  
3. [Charts](#charts)  
4. [FAQ](#faq)  
5. [Roadmap](#roadmap)  
6. [Contacts](#contacts)  

---

## 🛠 Installation & Running

### Требования

- **Python 3.9+**  
- **Git**  
- (опционально) **Docker & Docker-Compose**

### Локальная установка

```bash
git clone https://github.com/username/stock-webapp.git
cd stock-webapp
python3 -m venv venv
source venv/bin/activate    # macOS/Linux
.\venv\Scripts\activate     # Windows
pip install -r requirements.txt
python run.py
```

Откройте в браузере:
http://127.0.0.1:5000/

## ⚙️ Settings

На странице Подбор настроек (/settings) можно:
• Выбрать готовый пресет фильтров (например, «Нефтяные компании», «Металлургия»).
• Создать собственный набор:
  1. Введите название пресета.
  2. Выберите тикеры и диапазон дат.
  3. Нажмите Сохранить — пресет появится в списке.

## 📊 Charts

На главной странице доступны:

### Сортировка

• 🔽 По убыванию волатильности


• 🔼 По возрастанию волатильности
### Интерактивный график

• Зум: выделите область по оси X

• Подробности свечи: наведите курсор