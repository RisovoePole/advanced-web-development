# Основы синтаксиса PHP

## Типы данных

### Динамическая типизация в PHP

PHP является динамически _типизированным языком программирования_. Это означает, что при объявлении переменной мы не обязаны указывать её тип. Тип определяется автоматически на основе присвоенного значения.

_Пример_. Определение переменных разных типов:

```php
<?php

$name = "Alice";        // Строка
$age = 30;              // Целое число
$height = 1.75;         // Число с плавающей точкой
$isStudent = true;      // Логическое значение
```

Мы не указали тип данных явно, однако PHP автоматически определил:

- `$name` как строку (`string`)
- `$age` как целое число (`integer`)
- `$height` как число с плавающей точкой (`float`)
- `$isStudent` как логическое значение (`boolean`)

То есть типы данных существуют, но их не нужно объявлять вручную при создании переменной.

### Как определить тип переменной

Для определения типа данных переменной можно использовать встроенные функции:

- `gettype($variable)`. Возвращает тип переменной в виде строки [^1].
- `var_dump($variable)`. Выводит тип данных и значение переменной. Очень полезна при отладке [^2].
- `is_string($variable)`, `is_int($variable)`, `is_float($variable)`, `is_bool($variable)`. Проверяют соответствие переменной определённому типу и возвращают `true` или `false` [^3].

_Пример_. Проверка типов данных:

```php
<?php

$name = "Alice";
$age = 30;

echo gettype($name); // string
echo gettype($age);  // integer

var_dump($name); // string(5) "Alice"
var_dump($age);  // int(30)

var_dump(is_string($name)); // bool(true)
var_dump(is_int($age));     // bool(true)
```

> [!NOTE]
> При использовании `echo` для вывода результата функций `is_*` вы увидите 1 вместо `true`, потому что `echo` приводит логическое значение к строке. Для наглядности лучше использовать `var_dump()`.

[^1]: _gettype_. php.net [online resource]. Available at: https://www.php.net/manual/en/function.gettype.php

[^2]: _vardump_. php.net [online resource]. Available at: https://www.php.net/manual/en/function.var-dump.php

[^3]: _Variable handling Functions_. php.net [online resource]. Available at: https://www.php.net/manual/en/ref.var.php#function.is-string
