User-facing routes
* [`/users/login`](https://github.com/zduvall/GoodTrees/wiki/Frontend-Routes#login)
* [`/users/logout`](https://github.com/zduvall/GoodTrees/wiki/Frontend-Routes#logout)
* [`/users/signup`](https://github.com/zduvall/GoodTrees/wiki/Frontend-Routes#signup)
* [`/users/:id`](https://github.com/zduvall/GoodTrees/wiki/Frontend-Routes#usersid)

## `/users/login`
Login Page

**Routes Used**
* GET `/users/login` -- _show form to login_
* POST `/users/login` -- _login user_

## `/users/logout`
Logout button in navbar, authentication required to access

**Route Used**
* GET `/users/logout` -- _logout user_

## `/users/signup`
Sign Up page

**Routes Used**
* GET `/users/sign-up` -- _show form to create user_
* POST `/users/sign-up` -- _create user and login user_

## `/users/:id`
Authentication required to access
