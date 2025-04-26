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