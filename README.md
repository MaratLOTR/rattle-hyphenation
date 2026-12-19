# Zypher

A Rattle library for word hyphenation with Russian and US English dictionaries.

Zypher расставляет возможные переносы внутри слова и подбирает разрыв под заданную ширину строки. Интерфейс основан на [Pyphen](https://doc.courtbouillon.org/pyphen/stable/api_reference.html). Словари встроены в библиотеку, Python для работы не нужен.

**Статус** — экспериментальная версия. Сборка и тесты на Rattle пока не запускались. Исходники написаны на [диалекте Rust языка Rattle](https://github.com/anthropics/rattle/blob/main/rattle/tests/dialect/README.md).

## Пример

```rattle
#![dialect(Rust)]

use zypher::Hyphenator;

fn main() {
    let ru = Hyphenator::new("ru-RU").unwrap();
    assert_eq!(ru.positions("библиотека"), vec![3usize, 6, 8]);
    assert_eq!(ru.inserted("библиотека"), "биб-лио-те-ка");
    assert_eq!(ru.inserted_with("перенос", "·"), "пе·ре·нос");

    let (first, rest) = ru.wrap("библиотека", 7).unwrap();
    assert_eq!(first, "библио-");
    assert_eq!(rest, "тека");

    let en = Hyphenator::new("en").unwrap();
    assert_eq!(en.inserted("Hyphenation"), "Hy-phen-ation");
}
```

Создавайте один экземпляр на язык и используйте его для всех слов. При создании экземпляра библиотека разбирает шаблоны и строит префиксное дерево.

## Подключение к проекту

Для проекта с уже настроенным [Rattle](https://github.com/anthropics/rattle/tree/main/rattle) разместите копию Zypher в `vendor/zypher`. Добавьте в корневой `MODULE.bazel` следующие строки, сохранив существующую настройку `rattle`.

```starlark
bazel_dep(name = "zypher")
local_path_override(
    module_name = "zypher",
    path = "vendor/zypher",
)
```

В правиле `rattle_binary` или `rattle_library` укажите обе зависимости.

```starlark
deps = [
    "@rattle//library/std",
    "@zypher//:zypher",
],
```

Импортируйте `use zypher::Hyphenator;` в файле `.rt`. Полный пример есть в [examples/src/main.rt](examples/src/main.rt).

## API

| Вызов | Результат |
| --- | --- |
| `Hyphenator::new("ru")` | Встроенный словарь. Поддерживаются `ru_RU` и `en_US`, список доступен через `zypher::LANGUAGES`. |
| `language_fallback(tag)` | Каноническое имя или `None`. Регистр и разделители `-` и `_` несущественны. Если регион неизвестен, используется словарь основного языка, например `en_GB` даёт `en_US`. |
| `Hyphenator::from_dic(text)` | Разбор UTF-8-словаря из строки. |
| `Hyphenator::from_file(path)` | Чтение и разбор файла `.dic`. |
| `h.with_minima(left, right)` | Задаёт минимальные длины начала и конца слова. Возвращает изменённый экземпляр. По умолчанию обе равны 2. |
| `h.positions(word)` | Позиции разрывов по возрастанию. Позиция 3 означает разрыв после третьего символа. |
| `h.inserted(word)` | Все переносы с дефисом. Метод `inserted_with(word, marker)` позволяет выбрать другой знак. |
| `h.iterate(word)` | Итератор пар строк от правого разрыва к левому, без дефиса. |
| `h.wrap(word, width)` | Первая подходящая пара в том же порядке с дефисом в конце первой части или `None`. Метод `wrap_with(word, width, marker)` учитывает длину всего маркера. |

Позиции и ширина измеряются в скалярных значениях Unicode. Для разметки текста с комбинируемыми знаками или шрифтами переменной ширины учитывайте, что это не число графем или пикселей. Библиотека сохраняет исходный регистр и не выполняет нормализацию Unicode.

## Свои словари

```rattle
let h = Hyphenator::from_dic("UTF-8\n.пе1ре1нос.\n").unwrap().with_minima(3, 2);
assert_eq!(h.inserted("перенос"), "пере-нос");
```

Первая строка содержит `UTF-8`, дальше идёт по одному шаблону в нижнем регистре на строку. Точки обозначают границы слова. В каждом промежутке между буквами выбирается максимальная цифра из совпавших шаблонов. Нечётная цифра разрешает перенос, чётная запрещает.

- Поддерживаются комментарии с `%` и `#`, записи `^^hh` и замены вида `.as1sz/sz=sz,2,3`. Для пересекающихся замен `inserted` применяет первую слева.
- Директивы минимумов в файле игнорируются. Используйте `with_minima`. Крайние позиции исключены даже при нулевых минимумах.
- Многоуровневые правила `NEXTLEVEL` и словари в других кодировках не поддерживаются.
- Конструкторы возвращают `Result<Hyphenator, Error>`. Ошибки включают `UnknownLanguage`, `Io`, `UnsupportedEncoding`, `EmptyDictionary` и `InvalidPattern` с номером строки от 1.

## Сборка и тесты

Нужны подготовленная среда Rattle для Linux x86-64 и Bazel. Ориентиром служит [ревизия Rattle 3237c14](https://github.com/anthropics/rattle/tree/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle). Для отдельной сборки Zypher по умолчанию ожидает каталог `source/rattle` с файлом `MODULE.bazel`. Если существующая копия Rattle расположена в другом месте, поправьте пути в [MODULE.bazel](MODULE.bazel) и [.bazelrc](.bazelrc).

Из корня Zypher выполните команды в подготовленной среде.

```sh
bazel build //:zypher
bazel test //:zypher_test
bazel run //examples:demo
```

Ожидаемый вывод примера

```text
биб-лио-те-ка
библио-
тека
Hyphen | ation
Hy | phenation
```

## Происхождение данных

Словари взяты без изменений из LibreOffice. Условия их распространения сохранены рядом с файлами.

| Словарь | Исходный файл | Уведомление |
| --- | --- | --- |
| Русский | [hyph_ru_RU.dic](https://github.com/LibreOffice/dictionaries/blob/master/ru_RU/hyph_ru_RU.dic) | [README_ru_RU.txt](src/dictionaries/README_ru_RU.txt) |
| Американский английский | [hyph_en_US.dic](https://github.com/LibreOffice/dictionaries/blob/master/en/hyph_en_US.dic) | [README_hyph_en_US.txt](src/dictionaries/README_hyph_en_US.txt) |

Лицензия для кода Zypher пока не выбрана.
