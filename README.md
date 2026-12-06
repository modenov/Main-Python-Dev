# Main Python Development

**Vladimir Modenov · Учебный репозиторий Python / Python learning repository**

[Русский](#russian) · [English](#english)

<a id="russian"></a>
## Русский

### О проекте

**Main Python Dev** — личная коллекция упражнений, небольших консольных программ, конспектов и справочных материалов для изучения Python, алгоритмов и статистики.

Это **не единое приложение и не устанавливаемая библиотека**: большинство файлов запускаются независимо, читают данные из стандартного ввода через `input()` и выводят результат через `print()`. Файлы `main.py` в разных каталогах не образуют общую точку входа.

В текущей структуре — **258 файлов `.py`**, **3 Jupyter Notebook** и учебные материалы в PDF, PNG и Markdown. Часть примеров — эксперименты и учебные решения с ограниченной проверкой входных данных.

### Содержание

- [Структура репозитория](#ru-structure)
- [Программы и принципы работы](#ru-programs)
- [Статистические ноутбуки](#ru-notebooks)
- [Учебные материалы](#ru-materials)
- [Установка и запуск](#ru-run)
- [Ограничения и безопасность](#ru-limitations)
- [Авторство и лицензия](#ru-license)

<a id="ru-structure"></a>
### Структура репозитория

```text
Main-Python-Dev/
├── Python Works/
│   ├── Stepik Basic/                  # 227 скриптов: основы и мини-проекты
│   ├── Stepik Advanced/               # 6 скриптов: числа, списки, матрицы
│   ├── Good, good Python - Beginner/  # 1 вводный пример
│   ├── To Do Project/                 # 2 скрипта: менеджер задач и бот
│   └── Wing Projects/                 # 22 базовых упражнения
├── Notebooks/                        # 3 ноутбука по статистике
├── Materials/
│   └── Algorithms/                   # 4 PDF по алгоритмам
├── .idea/                            # Настройки IDE JetBrains
├── .gitignore                        # Исключения для Git
├── LICENSE.md                        # Текст GNU GPL v3
└── README.md
```

<a id="ru-programs"></a>
### Программы и принципы работы

#### 1. Stepik Basic — основы Python

Каталог: [Python Works/Stepik Basic](Python%20Works/Stepik%20Basic). Выборочные решения курса [«Поколение Python»: курс для начинающих](https://stepik.org/course/58852), а также небольшие проекты.

Здесь собраны упражнения на арифметику, условия, циклы, строки, списки и функции. Таблица ниже — тематический указатель с примерами, а не перечень всех 227 файлов. Условия и ожидаемый формат ввода часто приведены в комментариях соответствующего скрипта.

| Направление | Примеры файлов | Что делают и как работают |
| --- | --- | --- |
| Арифметика и преобразование единиц | `SelfWrittenCalculator.py`, `CentimetersToMeters.py`, `MinutesToHours.py`, `451degreesFahrenheit.py` | Читают числа и применяют формулы. Калькулятор принимает два целых числа и знак операции на отдельных строках, обрабатывает неверную операцию и деление на ноль. |
| Условия и прикладные проверки | `LeapYear.py`, `AgeGroup.py`, `ColorMixer.py`, `KingMove.py`, `Rook Move.py` | Выбирают результат с помощью сравнений и ветвлений `if` / `elif` / `else`. |
| Математика и геометрия | `QuadraticEquation.py`, `AreaAndLength.py`, `Dist.py`, `RegularPolygon.py`, `Factorial.py` | Вычисляют корни, площади, расстояния и другие величины; часть использует стандартный модуль `math`. Квадратное уравнение решается через дискриминант при ненулевом старшем коэффициенте. |
| Цифры и последовательности | `DigitalRoot.py`, `FibonacciSequence.py`, `ReverseNumber.py`, `SumOfDigitsDef.py` | Разбирают число через `% 10` и `// 10`, накапливают суммы или строят последовательности. `DigitalRoot.py` повторяет суммирование цифр до получения одной цифры; `FibonacciSequence.py` выводит первые `n` чисел, начиная с `1 1`. |
| Простые числа и делители | `PrimeNumbers.py`, `IsNumberPrime.py`, `NextPrime.py`, `ListOfDivisors.py` | Используют перебор делителей. `PrimeNumbers.py` ищет простые числа в заданном диапазоне; `NextPrime.py` рекурсивно проверяет следующие числа. |
| Строки и Unicode | `StringMethods.py`, `Palindrome.py`, `CapitalLetters.py`, `SnakeRegister.py`, `SimpleCipher.py` | Демонстрируют срезы, регистр, поиск и преобразование текста. `SimpleCipher.py` выводит Unicode-коды символов через `ord()` — это не защищённое шифрование. |
| Списки, поиск и фильтрация | `Lists.py`, `ListsAppendExtend.py`, `NoDuplicates.py`, `RemoveOutliers.py`, `GoogleSearch1.py`, `GoogleSearch2.py` | Создают и преобразуют списки, отбирают элементы и строки, удаляют повторы или крайние значения. |
| Учебные валидаторы | `CorrectEmail.py`, `CorrectIpAddress.py`, `GoodPassword.py`, `CorrectBracketSequence.py` | Проверяют отдельные свойства ввода. Пароль должен иметь длину от 8 символов, строчные и прописные буквы и цифры. Скобочная последовательность проверяется последовательным удалением пар `()`. |
| Сортировки | `BubbleSort.py`, `SelectionSort.py`, `InsertionSort.py` | Сортируют встроенные списки: обменом соседних элементов, выбором минимума и вставкой в отсортированную часть соответственно. Пузырьковая сортировка завершается раньше, если обменов не было. |
| Объединение списков | `MergeLists1.py`, `MergeLists2.py` | Объединяют введённые числа и вызывают `sorted()`. Несмотря на название `quick_merge`, отдельный линейный алгоритм слияния здесь не реализован. |
| Системы счисления | `DecimalToBinary.py`, `NumberSystemsCalculator.py` | Первый скрипт переводит положительное целое число в двоичную запись последовательным делением на 2. Второй содержит фиксированные примеры `int(..., base)`, `bin()` и `hex()`, а не интерактивный универсальный калькулятор. |
| Циклы и текстовые фигуры | `MultiplicationTable.py`, `Table1.py`–`Table3.py`, `StarTriangle.py`, `NumberTriangle1.py` | Используют обычные и вложенные циклы для вывода таблиц, числовых и символьных узоров. |

**Игры и интерактивные примеры в этом же каталоге:**

| Файл | Что делает | Как устроен |
| --- | --- | --- |
| `GallowsGame.py` | Игра «Виселица» на русских словах. | Выбирает случайное слово из встроенного списка, показывает скрытые буквы и принимает букву или слово целиком. Есть подсказка с первой и последней буквами, ASCII-оформление и повторная игра. Счётчик из шести попыток в текущем коде уменьшается и при правильной новой букве. |
| `NumericalGuessingGame.py` | Числовая угадайка с виртуальными ставками. | Выбирает случайное число в диапазоне `1–100`, `1–1000` или `1–10000`, даёт подсказки «больше/меньше», учитывает ставку, коэффициент и балансы игрока и бота. Следующий раунд запускается рекурсивно. |
| `Random.py` | Бросок двух игральных костей. | Дважды вызывает `random.randint(1, 6)` и предлагает повторить бросок командой `y`. |
| `CaesarsCipher.py` | Декодирование учебного шифра Цезаря. | Читает сдвиг и строку, сдвигает коды строчных латинских букв назад с переходом через начало алфавита. |
| `CaesarCipher1.py` | Учебное кодирование и декодирование текста. | По выбранному режиму прибавляет или вычитает сдвиг из Unicode-кодов букв. Полноценного циклического перехода по алфавиту нет. |
| `CaesarCipher2.py` | Шифрование английских слов с переменным сдвигом. | Для каждого слова использует его длину как сдвиг, обрабатывает латинские буквы с сохранением регистра и оставляет прочие символы. Рассчитан на учебный формат строки. |

#### 2. Stepik Advanced — числа, списки и матрицы

Каталог: [Python Works/Stepik Advanced](Python%20Works/Stepik%20Advanced). Выборочные задания [продвинутого курса «Поколение Python»](https://stepik.org/course/68343).

| Файл | Назначение и принцип работы |
| --- | --- |
| `DivisibilityPredicate.py` | Функция-предикат проверяет `num1 % num2 == 0` и печатает, делится ли первое число на второе. Делитель должен быть ненулевым. |
| `Easy.py` | Для двух целых чисел выводит сумму, разность, произведение, результаты `/`, `//`, `%` и квадратный корень из суммы их десятых степеней. Второе число должно быть ненулевым. |
| `MatrixCreation.py` | Читает число строк `N` и столбцов `M`, создаёт матрицу нулей как список отдельных списков и печатает её целиком и построчно. |
| `Matrix!.py` | На встроенной матрице `5 × 5` находит максимум главной диагонали и минимум побочной, затем выводит их сумму. Ввод не требуется. |
| `testfile.py` | Перебирает делители введённого числа по убыванию и проверяет их простоту вложенным циклом. Печатает простые делители меньше самого числа, без повторений; это не полное разложение на множители. |
| `main.py` | Набор независимых демонстраций: подсчёт нечётных чисел больше единицы, арифметика с `True`, индексация, срезы и изменение списков. |

#### 3. Good, good Python — Beginner

Каталог: [Python Works/Good, good Python - Beginner](Python%20Works/Good%2C%20good%20Python%20-%20Beginner). В README каталога указан курс [«Добрый, добрый Python»](https://stepik.org/course/100707).

Пока содержит только `test.py`: переменные `a = 2`, `b = 54` складываются, результат `56` выводится в консоль. Это вводный пример, а не набор автоматических тестов.

#### 4. To Do Project — менеджер задач и Telegram-бот

Каталог: [Python Works/To Do Project](Python%20Works/To%20Do%20Project). Несмотря на общее расположение, это **две независимые программы**.

**`main.py` — консольный менеджер задач (Too Doo Manager).**

- Главный цикл читает русскоязычные команды.
- Задачи хранятся в словаре: ключ — введённая пользователем строка даты, значение — список задач.
- `добавить` запрашивает дату и текст задачи; `показать` — дату для просмотра списка.
- `рандом` выбирает задачу из встроенного списка и добавляет её под ключом `Сегодня`.
- `помощь` показывает команды, `выйти` завершает программу.
- Даты не разбираются и не проверяются: `Сегодня` и календарная дата — разные ключи. Данные живут только в памяти и теряются после выхода. Удаление, отметка выполнения и сохранение на диск не реализованы.

**`YouTooBot.py` — шуточный Telegram-бот.**

- Использует пакет `pyTelegramBotAPI` (импорт `telebot`).
- Обработчик текстовых сообщений приводит сообщение к нижнему регистру, добавляет случайную фразу и случайное окончание, затем отправляет ответ в тот же чат.
- Получает сообщения через непрерывный polling: `bot.polling(none_stop=True)`.
- Не управляет задачами. Встроенные ответы содержат грубые выражения.
- Требует подключения к Telegram и собственного токена; перед запуском обязательно прочитайте раздел о безопасности ниже.

#### 5. Wing Projects — дополнительные базовые упражнения

Каталог: [Python Works/Wing Projects](Python%20Works/Wing%20Projects). Содержит 22 небольших скрипта по вводу/выводу, арифметике, условиям, единицам измерения и обработке цифр числа.

Примеры: `Basics.py`, `Division.py`, `IfEvenNumber.py`, `GeometryProgression.py`, `MinutesToHours.py`, `NumberPermutation.py`, `ReverseNumber.py`, `SeparateNumber.py`, `SumOfNumber.py`. Все 22 имени встречаются также в `Stepik Basic`, но содержимое файлов не полностью совпадает; это отдельные учебные версии, а не обязательная зависимость других каталогов.

<a id="ru-notebooks"></a>
### Статистические ноутбуки

Каталог: [Notebooks](Notebooks). Ноутбуки сочетают исполняемые ячейки Python, формулы, текст и визуализации.

| Ноутбук | Содержание и принцип работы |
| --- | --- |
| [Конспект по статистике.ipynb](Notebooks/Конспект%20по%20статистике.ipynb) | Конспект по описательной статистике, распределениям, доверительным интервалам, проверке гипотез, t-критерию, ANOVA, корреляции и регрессии. Примеры вычисляют статистики и строят графики с NumPy, SciPy, pandas, Matplotlib, seaborn, Plotly и statsmodels. В самом конспекте указаны автор лекций Анатолий Карпов и составитель Михаил Курочкин. Некоторые разделы представлены только заголовками. |
| [Коэффициент корреляции в выборке.ipynb](Notebooks/Коэффициент%20корреляции%20в%20выборке.ipynb) | Вычисляет коэффициент Пирсона для встроенных пар значений, затем генерирует случайные данные, строит диаграмму рассеяния и подгоняет прямую через `numpy.polyfit`. |
| [Множественные сравнения в ANOVA.ipynb](Notebooks/Множественные%20сравнения%20в%20ANOVA.ipynb) | Моделирует ложноположительные результаты множественных попарных t-сравнений: генерирует нормальные выборки, перебирает пары, повторяет эксперимент 1000 раз и строит столбчатую диаграмму. Это иллюстрация проблемы множественных сравнений, а не реализация полного ANOVA или post-hoc-процедуры. |

**Важно:** большой конспект ссылается на `data/states.csv` и изображения в `img/`. Этих файлов и каталогов в репозитории нет. Зависимые от CSV ячейки не выполнятся без исходного набора данных, а локальные иллюстрации не отобразятся. В ноутбуках сохранены метаданные Python 3.8/3.9, версии библиотек не закреплены; при работе с новыми версиями могут потребоваться изменения, например замена `from scipy.stats import stats` на актуальный импорт `pearsonr` из `scipy.stats`.

<a id="ru-materials"></a>
### Учебные материалы

Каталог [Materials](Materials) содержит:

- `Python Start.pdf`, `Python cheat sheet.pdf` — вводные материалы и шпаргалка;
- `Python roadmap.png`, `Line slices.png`, `TCP Client on Python.png` — схема обучения и иллюстрации по Python;
- `Algorithms/1-intro-1-intro.pdf`, `1-intro-2-fibonacci.pdf`, `1-intro-3-GCD.pdf`, `1-intro-4-bigonotation.pdf` — материалы по введению в алгоритмы, числам Фибоначчи, НОД и асимптотике;
- `Main info.md` — информация о курсе алгоритмов, формате заданий, проверке решений и рекомендованной литературе.

Это документы для чтения, а не исполняемые программы. В частности, картинка про TCP-клиент не является готовым сетевым приложением в репозитории.

<a id="ru-run"></a>
### Установка и запуск

#### Обычные скрипты

Нужен **Python 3**. Для обычных упражнений и консольного менеджера задач достаточно стандартной библиотеки (`math`, `random`, `datetime`); устанавливать зависимости для всего репозитория не требуется. Официальный диапазон поддерживаемых версий Python не задан.

```bash
git clone https://github.com/modenov/Main-Python-Dev.git
cd Main-Python-Dev

python3 "Python Works/Stepik Basic/SelfWrittenCalculator.py"
python3 "Python Works/Stepik Basic/GallowsGame.py"
python3 "Python Works/Stepik Advanced/MatrixCreation.py"
python3 "Python Works/To Do Project/main.py"
```

Запускайте **один выбранный скрипт за раз**. Кавычки вокруг путей нужны из-за пробелов и специальных символов в именах. Если в системе интерпретатор называется `python` или `py`, используйте его вместо `python3`.

Пример для `SelfWrittenCalculator.py`: введите три строки

```text
12
3
/
```

Результат:

```text
4.0
```

Пример для `DigitalRoot.py`: ввод `9875` даёт `2` (`9 + 8 + 7 + 5 = 29`, затем `11`, затем `2`). У большинства упражнений нет приглашений к вводу: формат смотрите в исходном файле.

#### Jupyter Notebook

Рекомендуется отдельное виртуальное окружение. Следующий набор пакетов покрывает импорты трёх ноутбуков, но не восстанавливает отсутствующие данные и не гарантирует совместимость старых ячеек с последними версиями библиотек.

```bash
python3 -m venv .venv
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1

python -m pip install jupyterlab numpy scipy pandas matplotlib seaborn plotly statsmodels
python -m jupyterlab Notebooks
```

Откройте нужный `.ipynb` и выполняйте ячейки последовательно. На GitHub ноутбуки можно просматривать без локального запуска.

#### Telegram-бот

В виртуальном окружении установите зависимость:

```bash
python -m pip install pyTelegramBotAPI
```

**Не запускайте бот с токеном из исходника.** Сначала отзовите опубликованный токен, получите собственный и измените загрузку настройки в `YouTooBot.py`, например на `token = os.environ["TELEGRAM_BOT_TOKEN"]` с добавлением `import os`. Чтение переменной окружения **пока не реализовано** в текущем коде: простая установка переменной без изменения файла ничего не изменит. Не записывайте новый токен в Git.

После безопасной настройки токена в локальном окружении:

```bash
python "Python Works/To Do Project/YouTooBot.py"
```

Для работы требуется сетевой доступ к Telegram API. Остановить polling или интерактивную программу можно через `Ctrl+C`.

<a id="ru-limitations"></a>
### Ограничения и безопасность

- В `YouTooBot.py` присутствует жёстко заданный токен. Его следует считать скомпрометированным и отозвать через BotFather, даже если он уже не используется. Удаление строки из текущего файла не удаляет её из истории Git.
- Учебные валидаторы не предназначены для production: `CorrectEmail.py` проверяет только наличие `@` и `.`, а `CorrectIpAddress.py` ожидает числовые части и может завершиться с ошибкой на произвольной строке.
- Шифры Цезаря и вывод Unicode-кодов — упражнения, не средства защиты информации.
- В играх есть особенности и ошибки логики. Например, числовая угадайка проверяет исчерпание попыток до проверки ответа на последней попытке и рекурсивно запускает раунды; в «Виселице» попытка расходуется и на правильную букву.
- Многие скрипты исполняют код сразу при импорте, запрашивают ввод или запускают цикл. Изучайте их как самостоятельные программы, а не как готовый пакет функций.
- В репозитории нет общего `requirements.txt` / `pyproject.toml`, единого CLI, настроенного набора автоматических тестов или CI. Файлы `test.py` и `testfile.py` — учебные примеры, а не тестовый комплект.

<a id="ru-license"></a>
### Авторство и лицензия

Автор репозитория — **Vladimir Modenov**. В корне находится текст [GNU General Public License v3.0](LICENSE.md). У конспектов и сторонних учебных материалов могут быть собственные указания авторства и условия использования — учитывайте их при распространении.

---

<a id="english"></a>
## English

### About

**Main Python Dev** is a personal collection of exercises, small console programs, notes and reference materials for learning Python, algorithms and statistics.

This is **not a single application or an installable library**. Most files run independently, read standard input with `input()` and print results with `print()`. The `main.py` files in different directories are not a shared entry point.

The current layout contains **258 `.py` files**, **3 Jupyter notebooks**, and learning materials in PDF, PNG and Markdown. Some examples are experiments or educational solutions with limited input validation.

### Contents

- [Repository structure](#en-structure)
- [Programs and how they work](#en-programs)
- [Statistics notebooks](#en-notebooks)
- [Learning materials](#en-materials)
- [Setup and execution](#en-run)
- [Limitations and security](#en-limitations)
- [Authorship and license](#en-license)

<a id="en-structure"></a>
### Repository structure

```text
Main-Python-Dev/
├── Python Works/
│   ├── Stepik Basic/                  # 227 scripts: fundamentals and mini-projects
│   ├── Stepik Advanced/               # 6 scripts: numbers, lists and matrices
│   ├── Good, good Python - Beginner/  # 1 introductory example
│   ├── To Do Project/                 # 2 scripts: a task manager and a bot
│   └── Wing Projects/                 # 22 basic exercises
├── Notebooks/                        # 3 statistics notebooks
├── Materials/
│   └── Algorithms/                   # 4 algorithm PDFs
├── .idea/                            # JetBrains IDE settings
├── .gitignore                        # Git exclusions
├── LICENSE.md                        # GNU GPL v3 text
└── README.md
```

<a id="en-programs"></a>
### Programs and how they work

#### 1. Stepik Basic — Python fundamentals

Directory: [Python Works/Stepik Basic](Python%20Works/Stepik%20Basic). Selected solutions from the [Python Generation beginner course](https://stepik.org/course/58852), alongside small projects.

The exercises cover arithmetic, conditionals, loops, strings, lists and functions. The table is a thematic guide with examples, not an exhaustive list of all 227 files. Task descriptions and expected input formats are often included in source comments.

| Topic | Example files | Purpose and implementation |
| --- | --- | --- |
| Arithmetic and unit conversion | `SelfWrittenCalculator.py`, `CentimetersToMeters.py`, `MinutesToHours.py`, `451degreesFahrenheit.py` | Read numbers and apply formulas. The calculator accepts two integers and an operator on separate lines, handling invalid operators and division by zero. |
| Conditionals and practical checks | `LeapYear.py`, `AgeGroup.py`, `ColorMixer.py`, `KingMove.py`, `Rook Move.py` | Select results using comparisons and `if` / `elif` / `else` branches. |
| Mathematics and geometry | `QuadraticEquation.py`, `AreaAndLength.py`, `Dist.py`, `RegularPolygon.py`, `Factorial.py` | Calculate roots, areas, distances and other quantities; some use the standard `math` module. The quadratic solver uses the discriminant and requires a nonzero quadratic coefficient. |
| Digits and sequences | `DigitalRoot.py`, `FibonacciSequence.py`, `ReverseNumber.py`, `SumOfDigitsDef.py` | Extract digits with `% 10` and `// 10`, accumulate sums or build sequences. `DigitalRoot.py` repeatedly sums digits until one remains; `FibonacciSequence.py` prints the first `n` terms starting with `1 1`. |
| Prime numbers and divisors | `PrimeNumbers.py`, `IsNumberPrime.py`, `NextPrime.py`, `ListOfDivisors.py` | Use trial division. `PrimeNumbers.py` finds primes within an input range; `NextPrime.py` recursively checks subsequent numbers. |
| Strings and Unicode | `StringMethods.py`, `Palindrome.py`, `CapitalLetters.py`, `SnakeRegister.py`, `SimpleCipher.py` | Demonstrate slicing, case conversion, searching and text transformations. `SimpleCipher.py` prints Unicode character codes with `ord()`; it is not secure encryption. |
| Lists, searching and filtering | `Lists.py`, `ListsAppendExtend.py`, `NoDuplicates.py`, `RemoveOutliers.py`, `GoogleSearch1.py`, `GoogleSearch2.py` | Create and transform lists, filter elements and strings, remove duplicates or extreme values. |
| Educational validators | `CorrectEmail.py`, `CorrectIpAddress.py`, `GoodPassword.py`, `CorrectBracketSequence.py` | Check specific input properties. Passwords require at least 8 characters, uppercase and lowercase letters, and digits. The bracket validator repeatedly removes `()` pairs. |
| Sorting algorithms | `BubbleSort.py`, `SelectionSort.py`, `InsertionSort.py` | Sort hard-coded lists using adjacent swaps, minimum selection or insertion into a sorted prefix. Bubble sort exits early if a pass makes no swaps. |
| Combining lists | `MergeLists1.py`, `MergeLists2.py` | Combine input numbers and call `sorted()`. Despite the name `quick_merge`, there is no separate linear-time merge implementation. |
| Number systems | `DecimalToBinary.py`, `NumberSystemsCalculator.py` | The former converts a positive integer to binary by repeated division by 2. The latter contains fixed examples of `int(..., base)`, `bin()` and `hex()`, rather than a general interactive calculator. |
| Loops and text patterns | `MultiplicationTable.py`, `Table1.py`–`Table3.py`, `StarTriangle.py`, `NumberTriangle1.py` | Use single and nested loops to print tables and numeric or character patterns. |

**Games and interactive examples in the same directory:**

| File | Purpose | How it works |
| --- | --- | --- |
| `GallowsGame.py` | Russian-language Hangman. | Picks a word from a built-in list, displays hidden letters and accepts letters or whole-word guesses. Includes an optional first/last-letter hint, ASCII output and replay. In the current implementation, the six-attempt counter also decreases for a correct new letter. |
| `NumericalGuessingGame.py` | Number guessing with virtual bets. | Picks a number in `1–100`, `1–1000` or `1–10000`, gives higher/lower hints and tracks stakes, multipliers and player/bot balances. Starts subsequent rounds recursively. |
| `Random.py` | Two-dice simulator. | Calls `random.randint(1, 6)` twice and offers another roll with `y`. |
| `CaesarsCipher.py` | Educational Caesar-cipher decoding. | Reads a shift and a string, moving lowercase Latin character codes backwards with alphabet wraparound. |
| `CaesarCipher1.py` | Educational text encoding and decoding. | Adds or subtracts a shift from Unicode letter codes according to the selected mode. Does not implement proper alphabet wraparound. |
| `CaesarCipher2.py` | English word encryption with variable shifts. | Uses each word's length as its shift, processes Latin letters while preserving case, and leaves other characters unchanged. Assumes the exercise's input format. |

#### 2. Stepik Advanced — numbers, lists and matrices

Directory: [Python Works/Stepik Advanced](Python%20Works/Stepik%20Advanced). Selected exercises from the [Python Generation advanced course](https://stepik.org/course/68343).

| File | Purpose and implementation |
| --- | --- |
| `DivisibilityPredicate.py` | A predicate checks `num1 % num2 == 0` and prints whether the first number is divisible by the second. The divisor must be nonzero. |
| `Easy.py` | For two integers, prints their sum, difference, product, `/`, `//`, `%` results, and the square root of the sum of their tenth powers. The second number must be nonzero. |
| `MatrixCreation.py` | Reads row count `N` and column count `M`, builds a zero matrix as separate nested lists, and prints both the full list and individual rows. |
| `Matrix!.py` | Finds the main-diagonal maximum and secondary-diagonal minimum of a hard-coded `5 × 5` matrix, then prints their sum. No input required. |
| `testfile.py` | Iterates over divisors of an input number in descending order and tests each for primality with a nested loop. Prints distinct prime divisors smaller than the number itself; not a complete prime factorization. |
| `main.py` | Independent demonstrations of counting odd numbers greater than one, arithmetic with `True`, indexing, slicing and list modification. |

#### 3. Good, good Python — Beginner

Directory: [Python Works/Good, good Python - Beginner](Python%20Works/Good%2C%20good%20Python%20-%20Beginner). Its README references the [Добрый, добрый Python course](https://stepik.org/course/100707).

Currently contains only `test.py`: adds `a = 2` and `b = 54`, then prints `56`. This is an introductory example, not an automated test suite.

#### 4. To Do Project — task manager and Telegram bot

Directory: [Python Works/To Do Project](Python%20Works/To%20Do%20Project). These are **two independent programs**, despite sharing a directory.

**`main.py` — console task manager (Too Doo Manager).**

- A main loop reads Russian-language commands.
- Tasks live in a dictionary mapping user-entered date strings to lists of tasks.
- `добавить` (add) asks for a date and task; `показать` (show) asks which date to display.
- `рандом` (random) chooses a predefined task and stores it under the key `Сегодня` (Today).
- `помощь` (help) displays commands; `выйти` (exit) ends the program.
- Dates are not parsed or validated: `Сегодня` and a calendar date are different keys. Data exists only in memory and is lost on exit. Deletion, completion tracking and disk persistence are not implemented.

**`YouTooBot.py` — humorous Telegram bot.**

- Uses `pyTelegramBotAPI`, imported as `telebot`.
- Its text-message handler lowercases incoming text, adds a random prefix and ending, then sends the reply to the same chat.
- Receives updates through continuous polling: `bot.polling(none_stop=True)`.
- Does not manage tasks. Built-in responses include rude language.
- Requires Telegram connectivity and your own token; read the security notes before running it.

#### 5. Wing Projects — additional basic exercises

Directory: [Python Works/Wing Projects](Python%20Works/Wing%20Projects). Contains 22 small scripts covering input/output, arithmetic, conditionals, unit conversion and digit manipulation.

Examples include `Basics.py`, `Division.py`, `IfEvenNumber.py`, `GeometryProgression.py`, `MinutesToHours.py`, `NumberPermutation.py`, `ReverseNumber.py`, `SeparateNumber.py` and `SumOfNumber.py`. All 22 filenames also occur in `Stepik Basic`, but their contents are not identical; these are separate learning versions, not a required dependency of other directories.

<a id="en-notebooks"></a>
### Statistics notebooks

Directory: [Notebooks](Notebooks). The notebooks combine executable Python cells, formulas, prose and visualizations.

| Notebook | Content and implementation |
| --- | --- |
| [Конспект по статистике.ipynb](Notebooks/Конспект%20по%20статистике.ipynb) — Statistics notes | Notes on descriptive statistics, distributions, confidence intervals, hypothesis testing, t-tests, ANOVA, correlation and regression. Examples calculate statistics and plot results with NumPy, SciPy, pandas, Matplotlib, seaborn, Plotly and statsmodels. The notebook credits Anatoly Karpov for the lectures and Mikhail Kurochkin for the notes. Some sections contain headings only. |
| [Коэффициент корреляции в выборке.ipynb](Notebooks/Коэффициент%20корреляции%20в%20выборке.ipynb) — Sample correlation coefficient | Computes Pearson correlation for built-in value pairs, then generates random data, draws a scatter plot and fits a line with `numpy.polyfit`. |
| [Множественные сравнения в ANOVA.ipynb](Notebooks/Множественные%20сравнения%20в%20ANOVA.ipynb) — Multiple comparisons in ANOVA | Simulates false positives from multiple pairwise t-comparisons: generates normal samples, checks pairs, repeats the experiment 1,000 times and plots counts. Illustrates the multiple-comparisons problem; does not implement a complete ANOVA or post-hoc procedure. |

**Important:** the large statistics notebook references `data/states.csv` and images under `img/`. These files and directories are absent from the repository. CSV-dependent cells require the original dataset, and local illustrations will not render. Notebook metadata records Python 3.8/3.9, but library versions are not pinned. Modern versions may require edits, such as replacing `from scipy.stats import stats` with a current `pearsonr` import from `scipy.stats`.

<a id="en-materials"></a>
### Learning materials

The [Materials](Materials) directory contains:

- `Python Start.pdf` and `Python cheat sheet.pdf` — introductory material and a cheat sheet;
- `Python roadmap.png`, `Line slices.png` and `TCP Client on Python.png` — a learning roadmap and Python illustrations;
- `Algorithms/1-intro-1-intro.pdf`, `1-intro-2-fibonacci.pdf`, `1-intro-3-GCD.pdf` and `1-intro-4-bigonotation.pdf` — algorithm introduction, Fibonacci numbers, greatest common divisor and asymptotic notation;
- `Main info.md` — algorithm-course information, assignment format, solution checking and recommended reading.

These are reading materials, not executable programs. In particular, the TCP-client image is not a runnable networking application in this repository.

<a id="en-run"></a>
### Setup and execution

#### Regular scripts

Use **Python 3**. Regular exercises and the console task manager need only the standard library (`math`, `random`, `datetime`); no repository-wide dependency installation is necessary. An official supported Python version range is not specified.

```bash
git clone https://github.com/modenov/Main-Python-Dev.git
cd Main-Python-Dev

python3 "Python Works/Stepik Basic/SelfWrittenCalculator.py"
python3 "Python Works/Stepik Basic/GallowsGame.py"
python3 "Python Works/Stepik Advanced/MatrixCreation.py"
python3 "Python Works/To Do Project/main.py"
```

Run **one selected script at a time**. Quote paths because filenames contain spaces and special characters. If your interpreter command is `python` or `py`, use that instead of `python3`.

For `SelfWrittenCalculator.py`, enter three lines:

```text
12
3
/
```

Output:

```text
4.0
```

For `DigitalRoot.py`, input `9875` produces `2` (`9 + 8 + 7 + 5 = 29`, then `11`, then `2`). Most exercises do not display input prompts; check the source for the expected format.

#### Jupyter notebooks

A separate virtual environment is recommended. The following packages cover imports in all three notebooks, but do not restore missing datasets or guarantee compatibility of old cells with the latest library releases.

```bash
python3 -m venv .venv
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1

python -m pip install jupyterlab numpy scipy pandas matplotlib seaborn plotly statsmodels
python -m jupyterlab Notebooks
```

Open an `.ipynb` file and run its cells in sequence. GitHub can also display the notebooks without a local setup.

#### Telegram bot

Install the dependency inside your virtual environment:

```bash
python -m pip install pyTelegramBotAPI
```

**Do not run the bot with the token from the source file.** First revoke the published token, obtain your own, and change configuration loading in `YouTooBot.py`, for example to `token = os.environ["TELEGRAM_BOT_TOKEN"]` with an added `import os`. Environment-variable loading is **not implemented** in the current source: setting the variable alone will have no effect. Do not commit the replacement token.

After configuring the token securely in your local environment:

```bash
python "Python Works/To Do Project/YouTooBot.py"
```

The bot requires network access to the Telegram API. Stop polling or an interactive program with `Ctrl+C`.

<a id="en-limitations"></a>
### Limitations and security

- `YouTooBot.py` contains a hard-coded token. Treat it as compromised and revoke it through BotFather, even if it is no longer used. Removing it from the current file does not remove it from Git history.
- Educational validators are not production-ready: `CorrectEmail.py` only checks for `@` and `.`, while `CorrectIpAddress.py` expects numeric components and may fail on arbitrary strings.
- Caesar ciphers and Unicode-code output are exercises, not information-security tools.
- Games contain implementation quirks and logic errors. The number-guessing game checks for exhausted attempts before checking the final answer and starts rounds recursively; Hangman also spends an attempt on a correct letter.
- Many scripts execute immediately when imported, prompting for input or entering loops. Treat them as standalone programs, not a ready-to-use function package.
- There is no shared `requirements.txt` / `pyproject.toml`, unified CLI, configured automated test suite or CI. Files named `test.py` and `testfile.py` are learning examples, not a test suite.

<a id="en-license"></a>
### Authorship and license

Repository author: **Vladimir Modenov**. The root includes the [GNU General Public License v3.0](LICENSE.md) text. Notes and third-party learning materials may carry their own authorship notices and usage terms; check these before redistribution.
