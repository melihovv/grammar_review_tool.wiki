Required soft:
- php>=5.6.4
- mysql or postgresql or sqlite
- apache or hginx

Additional soft for install and build:
- node.js (`>=v6`), npm, yarn (yarn is not mandatory, but it more faster than npm)
- composer

Installation:
- `git clone https://github.com/melihovv/grammar_review_tool/` or download project archive
- `cd grammar_review_tool`
- `cp .env.example .env`
- set `APP_ENV=production` in .env file
- set database related variables in .env file
- `composer install`
- `php artisan key:generate`
- `php artisan migrate`
- `yarn` (if you have not installed it yet, type `npm i -g yarn`)
- `npm run build`
- `php artisan serve`
- go to [http://localhost:8000](http://localhost:8000)

Create admin user:
- `php artisan create:user {name} {email} --admin`