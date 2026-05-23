# Validatorbei

Validatorbei is a reusable Composer package (`djanym/validatorbei`) that provides a lightweight static validation rule engine.

## Features

- Rule-based field validation via `Validatorbei::validate(...)`.
- Supports scalar, key/value, and argument-array rule declarations.
- Returns strict validation output: `true` on success or a single error string on failure.
- Supports conditional validation via `when` rules.
- Includes file-level Composer autoload support for package helper functions via `packages/functions.php`.

## Usage

Install with Composer:

```bash
composer require djanym/validatorbei
```

Use the class:

```php
<?php

use Ricubai\Validatorbei\Validatorbei as Validator;

$result = Validator::validate(
    'john@example.com',
    ['not_empty', 'is_email']
);

if ($result !== true) {
    // Handle error message string.
}
```
