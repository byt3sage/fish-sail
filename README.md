# fish-sail

A simple [Fish shell](https://fishshell.com/) function that provides a convenient `sail` alias for [Laravel Sail](https://laravel.com/docs/sail).

## Installation

Install with [Fisher](https://github.com/jorgebucaran/fisher):

```fish
fisher install byt3sage/fish-sail
```

## What it does

Instead of typing `./vendor/bin/sail` every time, just use `sail`:

```fish
# Before
./vendor/bin/sail up

# After
sail up
```

## Usage

The function wraps all Laravel Sail commands:

```fish
sail up              # Start the containers
sail down            # Stop the containers
sail artisan migrate # Run artisan commands
sail composer install # Run composer
sail npm install     # Run npm
sail test            # Run tests
```

All arguments are passed directly to the Laravel Sail script.

## Requirements

- [Fish shell](https://fishshell.com/)
- A Laravel project with [Sail](https://laravel.com/docs/sail) installed
- Must be run from a Laravel project directory that contains `./vendor/bin/sail`

## License

MIT