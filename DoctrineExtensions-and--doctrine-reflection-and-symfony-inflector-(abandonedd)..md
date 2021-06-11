When you install ```"beberlei/doctrineextensions": "^v1.3"``` composer displays this warnings:
```
* Package doctrine/reflection is abandoned, you should avoid using it. Use roave/better-reflection instead.
* Package symfony/inflector is abandoned, you should avoid using it. Use use `EnglishInflector` from the String component instead instead.
```

Here is packages tree for this case.
```
beberlei/doctrineextensions v1.3.0 A set of extensions to Doctrine 2 that add support for additional query functions available in MySQL, Oracle, PostgreSQL and SQLite.
|--doctrine/orm ^2.7
|  |--composer/package-versions-deprecated ^1.8
|  |  |--composer-plugin-api ^1.1.0 || ^2.0
|  |  `--php ^7 || ^8
|  |--doctrine/annotations ^1.11.1
|  |  |--doctrine/lexer 1.*
|  |  |  `--php ^7.2 || ^8.0
|  |  |--ext-tokenizer *
|  |  |--php ^7.1 || ^8.0
|  |  `--psr/cache ^1 || ^2 || ^3
|  |     `--php >=5.3.0
|  |--doctrine/cache ^1.9.1
|  |  `--php ~7.1 || ^8.0
|  |--doctrine/collections ^1.5
|  |  `--php ^7.1.3 || ^8.0
|  |--doctrine/common ^2.11 || ^3.0
|  |  |--doctrine/annotations ^1.0
|  |  |  |--doctrine/lexer 1.*
|  |  |  |  `--php ^7.2 || ^8.0
|  |  |  |--ext-tokenizer *
|  |  |  |--php ^7.1 || ^8.0
|  |  |  `--psr/cache ^1 || ^2 || ^3
|  |  |     `--php >=5.3.0
|  |  |--doctrine/cache ^1.0
|  |  |  `--php ~7.1 || ^8.0
|  |  |--doctrine/collections ^1.0
|  |  |  `--php ^7.1.3 || ^8.0
|  |  |--doctrine/event-manager ^1.0
|  |  |  `--php ^7.1 || ^8.0
|  |  |--doctrine/inflector ^1.0
|  |  |  `--php ^7.1 || ^8.0
|  |  |--doctrine/lexer ^1.0
|  |  |  `--php ^7.2 || ^8.0
|  |  |--doctrine/persistence ^1.3.3
|  |  |  |--doctrine/annotations ^1.0
|  |  |  |  |--doctrine/lexer 1.*
|  |  |  |  |  `--php ^7.2 || ^8.0
|  |  |  |  |--ext-tokenizer *
|  |  |  |  |--php ^7.1 || ^8.0
|  |  |  |  `--psr/cache ^1 || ^2 || ^3
|  |  |  |     `--php >=5.3.0
|  |  |  |--doctrine/cache ^1.0
|  |  |  |  `--php ~7.1 || ^8.0
|  |  |  |--doctrine/collections ^1.0
|  |  |  |  `--php ^7.1.3 || ^8.0
|  |  |  |--doctrine/event-manager ^1.0
|  |  |  |  `--php ^7.1 || ^8.0
|  |  |  |--doctrine/reflection ^1.2
|  |  |  |  |--doctrine/annotations ^1.0
|  |  |  |  |  |--doctrine/lexer 1.*
|  |  |  |  |  |  `--php ^7.2 || ^8.0
|  |  |  |  |  |--ext-tokenizer *
|  |  |  |  |  |--php ^7.1 || ^8.0
|  |  |  |  |  `--psr/cache ^1 || ^2 || ^3
|  |  |  |  |     `--php >=5.3.0
|  |  |  |  |--ext-tokenizer *
|  |  |  |  `--php ^7.1 || ^8.0
|  |  |  `--php ^7.1 || ^8.0
|  |  |--doctrine/reflection ^1.0
|  |  |  |--doctrine/annotations ^1.0
|  |  |  |  |--doctrine/lexer 1.*
|  |  |  |  |  `--php ^7.2 || ^8.0
|  |  |  |  |--ext-tokenizer *
|  |  |  |  |--php ^7.1 || ^8.0
|  |  |  |  `--psr/cache ^1 || ^2 || ^3
|  |  |  |     `--php >=5.3.0
|  |  |  |--ext-tokenizer *
|  |  |  `--php ^7.1 || ^8.0
|  |  `--php ^7.1 || ^8.0
|  |--doctrine/dbal ^2.9.3
|  |  |--doctrine/cache ^1.0
|  |  |  `--php ~7.1 || ^8.0
|  |  |--doctrine/deprecations ^0.5.3
|  |  |  `--php ^7.1|^8.0
|  |  |--doctrine/event-manager ^1.0
|  |  |  `--php ^7.1 || ^8.0
|  |  |--ext-pdo *
|  |  `--php ^7.1 || ^8
|  |--doctrine/event-manager ^1.1
|  |  `--php ^7.1 || ^8.0
|  |--doctrine/inflector ^1.0
|  |  `--php ^7.1 || ^8.0
|  |--doctrine/instantiator ^1.3
|  |  `--php ^7.1 || ^8.0
|  |--doctrine/lexer ^1.0
|  |  `--php ^7.2 || ^8.0
|  |--doctrine/persistence ^1.3.3 || ^2.0
|  |  |--doctrine/annotations ^1.0
|  |  |  |--doctrine/lexer 1.*
|  |  |  |  `--php ^7.2 || ^8.0
|  |  |  |--ext-tokenizer *
|  |  |  |--php ^7.1 || ^8.0
|  |  |  `--psr/cache ^1 || ^2 || ^3
|  |  |     `--php >=5.3.0
|  |  |--doctrine/cache ^1.0
|  |  |  `--php ~7.1 || ^8.0
|  |  |--doctrine/collections ^1.0
|  |  |  `--php ^7.1.3 || ^8.0
|  |  |--doctrine/event-manager ^1.0
|  |  |  `--php ^7.1 || ^8.0
|  |  |--doctrine/reflection ^1.2
|  |  |  |--doctrine/annotations ^1.0
|  |  |  |  |--doctrine/lexer 1.*
|  |  |  |  |  `--php ^7.2 || ^8.0
|  |  |  |  |--ext-tokenizer *
|  |  |  |  |--php ^7.1 || ^8.0
|  |  |  |  `--psr/cache ^1 || ^2 || ^3
|  |  |  |     `--php >=5.3.0
|  |  |  |--ext-tokenizer *
|  |  |  `--php ^7.1 || ^8.0
|  |  `--php ^7.1 || ^8.0
|  |--ext-pdo *
|  |--php ^7.1
|  `--symfony/console ^3.0|^4.0|^5.0
|     |--php >=7.1.3
|     |--symfony/polyfill-mbstring ~1.0
|     |  `--php >=7.1
|     |--symfony/polyfill-php73 ^1.8
|     |  `--php >=7.1
|     |--symfony/polyfill-php80 ^1.15
|     |  `--php >=7.1
|     `--symfony/service-contracts ^1.1|^2
|        |--php >=7.2.5
|        `--psr/container ^1.0
|           `--php >=5.3.0
`--php ^7.2 || ^8.0
```