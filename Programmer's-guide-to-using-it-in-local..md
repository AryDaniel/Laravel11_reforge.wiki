# Commands for cloning the repository using HTTPS.
```
    git clone https://github.com/AryDaniel/Laravel11_reforge.git
```
Copy and paste the `.env.example` file and rename it to `.env`

Install PHP 8.3.x on your system.

If you cloned an existing project it's very important to run
```
    composer update
    php artisan migrate --seed
    php artisan key:generate
```