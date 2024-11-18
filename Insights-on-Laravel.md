# Laravel Eloquent ORM (Object Relational Mapper)
## Getting Started 
## [Starter Kits](https://laravel.com/docs/11.x/starter-kits)
Initial project scaffolding for a typical app.

Forms: Registration, Log In, Forgot Password, Reset Password, Profile.

`Important` Starter kids are intended to be used at the start of a new project.
What happent if you don't care? Breeze assume that you have a welcome view, it's going to overwrite the routes file, it's going to overwrite the layout file, it's going to pull in a bunch of Blade components that might conflict with components already created

### Soft Deleting
https://laravel.com/docs/11.x/eloquent#soft-deleting

### Query Scope
https://laravel.com/docs/11.x/eloquent#query-scopes

### Global Scope
https://laravel.com/docs/11.x/eloquent#global-scopes

## Eloquent: Relationships
https://laravel.com/docs/11.x/eloquent-relationships
### [Many to Many Relationships](https://laravel.com/docs/11.x/eloquent-relationships#many-to-many)
* The table is derived from the alphabetical order of the related model names
* The first argument passed to the hasManyThrough method is the name of the final model we wish to access, while the second argument is the name of the intermediate model.

https://laravel.com/docs/11.x/eloquent-relationships#many-to-many

# The basics
## CRUD (Create, Read, Update, Delete)
### Binding
https://laravel.com/docs/11.x/routing#route-model-binding

# DB
## Migrations
###  [Columns](https://laravel.com/docs/11.x/migrations#columns)
https://laravel.com/docs/11.x/migrations#column-method-foreignIdFor

## N+1 Problem & Eager Loading
https://laravel-news.com/laravel-n1-query-problems

#Forms 
## (CSRF) cross site request forgery
https://laravel.com/docs/11.x/csrf

# package to integrate
## Debugbar for Laravel
[barryvdh / laravel-debugbar](https://github.com/barryvdh/laravel-debugbar?tab=readme-ov-file)

