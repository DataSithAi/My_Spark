# 🔥 My Spark - Примеры работы с Apache Spark в Jupyter Notebook

<div align="center">

[![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)](https://spark.apache.org/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://code.visualstudio.com/)

[![GitHub Stars](https://img.shields.io/github/stars/Sarmat01785/My_Spark?style=social)](https://github.com/Sarmat01785/My_Spark/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/Sarmat01785/My_Spark?style=social)](https://github.com/Sarmat01785/My_Spark/network/members)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

**Коллекция готовых примеров для работы с Apache Spark в Jupyter Notebook и VS Code**

[Начало работы](#-быстрый-старт) •
[Примеры](#-примеры) •
[Настройка](#️-настройка-окружения) •
[Документация](#-документация)

</div>

---

## 📋 О проекте

Репозиторий содержит готовые к использованию примеры настройки и работы с Apache Spark через Jupyter Notebook в среде VS Code. Идеально подходит для:

- 🎓 Обучения основам Apache Spark
- 💻 Быстрой настройки локального окружения
- 📊 Анализа данных с помощью PySpark
- 🚀 Разработки Spark-приложений в удобной среде

### ✨ Особенности

- ✅ Готовые конфигурации для VS Code
- ✅ Два варианта настройки окружения
- ✅ Практические примеры работы с данными
- ✅ Скрипт автоматической инициализации Spark
- ✅ Подробные комментарии на русском языке

---

## 📁 Структура репозитория

```
My_Spark/
│
├── 📂 VScode+Jupyter_Notebook+Spark/
│   ├── 📓 VScode+Jupyter_Notebook+Spark_вариант_1.ipynb
│   │   └── Первый вариант настройки Spark в VS Code
│   │
│   ├── 📓 VScode+Jupyter_Notebook+Spark_вариант_2.ipynb
│   │   └── Альтернативный вариант настройки
│   │
│   ├── 📄 Spark_path.txt
│   │   └── Пути и переменные окружения для Spark
│   │
│   └── 🐍 init_spark_env.py
│       └── Скрипт инициализации Spark окружения
│
├── 📂 Пример_использования_Jupyter_Notebook+Spark/
│   ├── 📓 Пример_использования_Jupyter_Notebook+Spark_вариант_1.ipynb
│   │   └── Практические примеры работы со Spark (вариант 1)
│   │
│   └── 📓 Пример_использования_Jupyter_Notebook+Spark_вариант_2.ipynb
│       └── Практические примеры работы со Spark (вариант 2)
│
└── 📄 README.md
```

---

## 🚀 Быстрый старт

### Предварительные требования

Убедитесь, что у вас установлены:

![Java](https://img.shields.io/badge/Java-8%2B%20or%2011%2B-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Spark](https://img.shields.io/badge/Spark-4.1.1-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-Latest-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)

```bash
# Проверка Java
java -version
# Должно быть: Java 8 или Java 11+

# Проверка Python
python --version
# Должно быть: Python 3.8+

# Проверка Spark
spark-submit --version
# Должно быть: Spark 4.1.1
```

### Шаг 1: Клонирование репозитория

```bash
git clone https://github.com/DataSithAi/My_Spark.git
cd My_Spark
```

### Шаг 2: Настройка VS Code

Установите необходимые расширения:
- **Python** (Microsoft)
- **Jupyter** (Microsoft)
- **Pylance** (Microsoft)

### Шаг 3: Запуск примеров

1. Откройте папку `My_Spark` в VS Code
2. Откройте любой `.ipynb` файл
3. Выберите Python интерпретатор с установленным PySpark
4. Запустите ячейки последовательно

---

## 📚 Примеры

### 🔧 Настройка окружения

Репозиторий предлагает **два варианта** настройки Spark в Jupyter Notebook:

<table>
<tr>
<td width="50%">

#### 📓 Вариант 1
**VScode+Jupyter_Notebook+Spark_вариант_1.ipynb**

- Базовая настройка PySpark
- Ручная конфигурация SparkSession
- Подходит для быстрого старта
- Минимальные настройки

</td>
<td width="50%">

#### 📓 Вариант 2
**VScode+Jupyter_Notebook+Spark_вариант_2.ipynb**

- Расширенная настройка
- Использование `init_spark_env.py`
- Автоматическая инициализация
- Дополнительные конфигурации

</td>
</tr>
</table>

### 💡 Примеры использования

<details>
<summary><b>🔹 Пример 1: Базовые операции с DataFrame</b></summary>

```python
from pyspark.sql import SparkSession

# Создание Spark сессии
spark = SparkSession.builder \
    .appName("My First Spark App") \
    .master("local[*]") \
    .getOrCreate()

# Создание DataFrame
data = [
    ("Alice", 25, "Developer"),
    ("Bob", 30, "Data Scientist"),
    ("Charlie", 35, "Manager")
]

df = spark.createDataFrame(data, ["Name", "Age", "Position"])
df.show()

# Фильтрация и агрегация
df.filter(df.Age > 25).select("Name", "Position").show()

spark.stop()
```

</details>

<details>
<summary><b>🔹 Пример 2: Работа с CSV файлами</b></summary>

```python
# Чтение CSV
df = spark.read.csv("data/sample.csv",
                    header=True,
                    inferSchema=True)

# Просмотр схемы
df.printSchema()

# Статистика
df.describe().show()

# Группировка
df.groupBy("category").count().show()
```

</details>

<details>
<summary><b>🔹 Пример 3: SQL запросы</b></summary>

```python
# Регистрация временной таблицы
df.createOrReplaceTempView("employees")

# SQL запрос
result = spark.sql("""
    SELECT Position, AVG(Age) as avg_age
    FROM employees
    GROUP BY Position
    ORDER BY avg_age DESC
""")

result.show()
```

</details>

---

## 🛠️ Настройка окружения

### Использование `init_spark_env.py`

Скрипт `init_spark_env.py` автоматически настраивает окружение Spark:

```python
# Импорт скрипта инициализации
from init_spark_env import initialize_spark

# Инициализация с параметрами
spark = initialize_spark(
    app_name="My Application",
    master="local[*]",
    memory="4g"
)

# Теперь можно работать со Spark
df = spark.read.csv("data.csv")
```

### Файл `Spark_path.txt`

Содержит примеры путей и переменных окружения для разных операционных систем:

```bash
# Windows
SPARK_HOME=C:\spark\spark-4.1.1-bin-hadoop3
HADOOP_HOME=C:\spark\spark-4.1.1-bin-hadoop3

# Linux/macOS
SPARK_HOME=/opt/spark-4.1.1-bin-hadoop3
PATH=$PATH:$SPARK_HOME/bin:$SPARK_HOME/sbin
```

---

## 🔍 Сравнение вариантов

| Характеристика | Вариант 1 | Вариант 2 |
|----------------|-----------|-----------|
| **Сложность** | 🟢 Простой | 🟡 Средний |
| **Настройка** | Ручная | Автоматическая |
| **Гибкость** | Базовая | Расширенная |
| **Для начинающих** | ✅ Да | ⚠️ Требует понимания |
| **Производство** | ❌ Нет | ✅ Да |

---

## 📖 Документация

### Основные ресурсы

- 📘 [Официальная документация Apache Spark](https://spark.apache.org/docs/latest/)
- 📙 [PySpark API Reference](https://spark.apache.org/docs/latest/api/python/)
- 📗 [Spark SQL Guide](https://spark.apache.org/docs/latest/sql-programming-guide.html)
- 📕 [Jupyter Notebook Documentation](https://jupyter-notebook.readthedocs.io/)

### Рекомендуемые материалы

- 🎥 [Spark by Examples](https://sparkbyexamples.com/)
- 📚 [Learning Spark (O'Reilly)](https://pages.databricks.com/rs/094-YMS-629/images/LearningSpark2.0.pdf)
- 🎓 [Databricks Academy](https://www.databricks.com/learn/training)

---

## 🎯 Анализ данных

### Работа с данными

```python
# Загрузка данных
df = spark.read.json("data/users.json")

# Анализ
df.groupBy("country") \
  .agg({"age": "avg", "purchases": "sum"}) \
  .orderBy("avg(age)", ascending=False) \
  .show()
```

---

## 📝 Лицензия

Распространяется под лицензией MIT. См. `LICENSE` для дополнительной информации.

---

## 👤 Автор

<div align="center">

**DataSithAi**

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/DataSithAi)

</div>

---

## 🙏 Благодарности

- [Apache Spark](https://spark.apache.org/) - за мощный фреймворк
- [Jupyter Project](https://jupyter.org/) - за отличные инструменты
- [VS Code](https://code.visualstudio.com/) - за удобную IDE
- Сообщество разработчиков Spark

---

## 📊 Статистика репозитория

![GitHub last commit](https://img.shields.io/github/last-commit/Sarmat01785/My_Spark?style=flat-square)
![GitHub repo size](https://img.shields.io/github/repo-size/Sarmat01785/My_Spark?style=flat-square)
![GitHub language count](https://img.shields.io/github/languages/count/Sarmat01785/My_Spark?style=flat-square)
![GitHub top language](https://img.shields.io/github/languages/top/Sarmat01785/My_Spark?style=flat-square)

---

## 🔗 Полезные ссылки

- 🌐 [Apache Spark Official](https://spark.apache.org/)
- 📚 [PySpark Documentation](https://spark.apache.org/docs/latest/api/python/)
- 🎓 [Databricks Community Edition](https://community.cloud.databricks.com/)
- 💬 [Spark User Mailing List](https://spark.apache.org/community.html)

---

<div align="center">

**⭐ Если проект был полезен, поставьте звезду! ⭐**

Made with ❤️ for Spark enthusiasts 🔥

[⬆ Вернуться к началу](#-my-spark---примеры-работы-с-apache-spark-в-jupyter-notebook)

</div>
