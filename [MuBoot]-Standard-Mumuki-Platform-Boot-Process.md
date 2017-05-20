## Introduction

Starting with platform version 4.2, all Mumuki Platform applications follow a **Standard Mumuki Platform Boot Process**, _aka_ `MuBoot`, which states a generic interface to boot Mumuki Platform applications. 

The goal of `MuBoot` is to unify the boot process of all apps, regardless of their particularities - different thread configs, different servers, different languages, etc. Specific goals are: 

* unification of puma config
* unification of configuration of RACK_ENV, app ports and process and threading configs 
* providing a simple way to start apps in development
* decoupling production from development configuration
* allowing production configuration to be overriden using environment variables
* preventing non-shared environment variables name-clashing
* ensuring shared environment variables have the same values

## An Informal Spec

### Ruby apps

1. Process - workers - count, threads count and application ports **must** be declared in `config/puma.rb`
2. `puma.rb` **must** rely on environment-variables, prefixed with `MUMUKI_`
3. `puma.rb` **must** provide development-sensitive defaults
4. Environment-variables configuration **must** have more priority than harcoded defaults, and server-boot command like `rackup` and `puma` **must** have more priority than environment-variables. 
   1. As an exception, `rackup` command will not honor port declaration using env-variables. 
5. Production server **must** be started with `rackup` or `puma`
6. Production servers **should** control application configuration using environment-variables, but using specific arguments to server-boot commands is ok.
 
### All apps

1. All apps **must** be able to start in development mode without declaring specific environment variables
2. All apps **must** be able to start without doing changes to host environment, like `/etc/hosts`
3. All apps **must** provide a `devstart` bash script that:   
   1. installs dependencies
   2. starts application in development mode. 
      1. Rails applications **should** start server using `rails s -p`, overriding port 
      2. Non-rails ruby applications **should** start server using `bundle exec puma`
4. Default development port for each app should not collide
5. `README.md` should describe how to start application in development and override default processes count, threads count and port. 
6. processes count, threads count and port should be named using the following schema: 
    * `MUMUKI_<APP>_WORKERS` of type `int`
    * `MUMUKI_<APP>_THREADS` of type `int`
    * `MUMUKI_<APP>_PORT` of type `int`



