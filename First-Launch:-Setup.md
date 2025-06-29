# Установка GitGemini Pro

Это руководство поможет вам установить и запустить GitGemini Pro на вашей системе.

Для разворачивания проекта на локальной машине выполните следующие шаги.

### 1. Предварительные требования

*   Python 3.10 или выше.
*   Git.

### 2. Клонирование репозитория

Склонируйте репозиторий на свой компьютер:
```bash
git clone https://github.com/kobaltgit/GitGemini_Pro
cd GitGemini_Pro
```

### 3. Создание и активация виртуального окружения

Настоятельно рекомендуется использовать виртуальное окружение, чтобы избежать конфликтов зависимостей.

*   Windows (Command Prompt):
```bash
python -m venv .venv
.venv\Scripts\activate
```

*   Linux / macOS:
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Установка зависимостей

Установите все необходимые библиотеки из файла `requirements.txt`.
```bash
pip install -r requirements.txt
```

**Важно:** Для работы чата используется `QtWebEngine`. Если он не установился автоматически с `PySide6`, установите его отдельно:
```bash
pip install PySide6-WebEngine
```

### 5. Настройка модели для эмбеддингов (обязательно)

Для работы семантического поиска приложению требуется ONNX-модель `all-MiniLM-L6-v2`. Так как большие файлы не хранятся в репозитории, ее необходимо скачать вручную:

1.  В корневой папке проекта создайте новую папку с именем `onnx_model`.
2.  Перейдите на страницу модели в Hugging Face по [этой ссылке](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2/tree/main/onnx).
3.  Скачайте файл `model.onnx` (нажмите на иконку со стрелкой вниз).
4.  Поместите скачанный файл `model.onnx` в созданную вами папку `resources/models/onnx_model`.

После этого структура вашего проекта должна выглядеть так:

```text
GitGemini_Pro/
├── resources/
│   ├── models/
│   │   └── onnx_model/
│   │       └── model.onnx
│   └── grammars/
│       └── languages.dll  # Будет создан после шага 6
└── ...
```

### 6. Настройка ключей доступа

Приложению требуются два ключа для работы: от Google Gemini и от GitHub.

1.   Создайте в корневой папке проекта файл с именем `.env`.
2.   Откройте его в текстовом редакторе и добавьте две строки:
```bash
GEMINI_API_KEY="ВАШ_GEMINI_API_КЛЮЧ"
GITHUB_TOKEN="ВАШ_GITHUB_PAT"
```

*   **GEMINI_API_KEY:** Получите ключ в [Google AI Studio](https://www.google.com/url?sa=E&q=https%3A%2F%2Fmakersuite.google.com%2Fapp%2Fapikey).
*   **GITHUB_TOKEN:** Создайте Personal Access Token (classic) в [настройках GitHub](https://www.google.com/url?sa=E&q=https%3A%2F%2Fgithub.com%2Fsettings%2Ftokens). При создании токена обязательно поставьте галочку в секции `repo`, чтобы предоставить доступ к репозиториям.

В качестве альтернативы, вы можете запустить программу и ввести ключи через интерфейс. Они будут автоматически сохранены в `.env` файл.

### 7. Компиляция грамматик Tree-sitter (для интеллектуального анализа кода)

Для интеллектуального разбиения кода на основе синтаксиса GitGemini Pro использует библиотеку Tree-sitter. Вам необходимо скомпилировать необходимые грамматики один раз.

1.  В корневой папке проекта создайте новую папку с именем `grammars`.
2.  Склонируйте репозитории с нужными грамматиками в папку `grammars`. Рекомендуемый набор включает:
    ```bash
    cd grammars
    git clone https://github.com/tree-sitter/tree-sitter-python
    git clone https://github.com/tree-sitter/tree-sitter-javascript
    git clone https://github.com/tree-sitter/tree-sitter-html
    git clone https://github.com/tree-sitter/tree-sitter-css
    git clone https://github.com/tree-sitter/tree-sitter-json
    git clone https://github.com/tree-sitter/tree-sitter-java
    git clone https://github.com/tree-sitter/tree-sitter-c-sharp
    git clone https://github.com/tree-sitter/tree-sitter-cpp
    git clone https://github.com/tree-sitter/tree-sitter-go
    git clone https://github.com/tree-sitter/tree-sitter-ruby
    git clone https://github.com/tree-sitter/tree-sitter-rust
    git clone https://github.com/tree-sitter/tree-sitter-bash
    git clone https://github.com/ikatyang/tree-sitter-yaml
    # Note: tree-sitter-typescript, tree-sitter-php, tree-sitter-sql are excluded due to compilation issues on Windows.
    cd ..
    ```
3.  Убедитесь, что у вас установлены **инструменты сборки C/C++** для вашей операционной системы:
    *   **Windows:** Установите "Build Tools for Visual Studio" (рабочая нагрузка "Разработка классических приложений на C++"). Затем откройте **"x64 Native Tools Command Prompt for VS 2022"**.
    *   **Linux (Debian/Ubuntu):** `sudo apt-get install build-essential`
    *   **macOS:** `xcode-select --install`
4.  В вашем активированном виртуальном окружении Python, из корневого каталога проекта, запустите скрипт компиляции:
    ```bash
    python build_grammars.py
    ```
5.  Это создаст единый файл библиотеки (например, `languages.dll`) в папке `resources/grammars`. Этот файл необходим для интеллектуального анализа кода.

Если какую-либо грамматику не удается скомпилировать (например, из-за специфических сложностей на Windows), приложение автоматически переключится на более простой метод разбиения по символам для файлов этого языка. Основная функциональность останется неизменной.

### 8. Запуск приложения

После выполнения всех шагов запустите главный файл:
```bash
python main.py
```

Теперь вы готовы к работе с GitGemini Pro! Переходите к разделу [**Первый запуск и начало работы**](Getting-Started) для дальнейших инструкций.
