**Documentation Tool Sphinx:**

It was originally created for the Laravel documentation, and it has excellent facilities for the documentation of software projects in a range of languages. Of course, this site is also created from reStructuredText sources using Sphinx! The following features should be highlighted:

1.	The preferred method is to install via composer:
composer require scorpio/sphinx-search-laravel "0.1.*"
2.	Enable the service provider in your config/app.php:
// config/app.php \Scorpio\SphinxSearchLaravel\SphinxSearchServiceProvider::class
3.	./artisan vendor:publish
4.	Set the configuration parameters in config/sphinx.php
5.	And map some indexes (see later)


**Getting Started:**

Laravel makes implementing authentication very simple. In fact, almost everything is configured for you out of the box. The authentication configuration file is located at config/auth.php, which contains several well documented options for tweaking the behavior of the authentication services. At its core, Laravel's authentication facilities are made up of "guards" and "providers". Guards define how users are authenticated for each request. For example, Laravel ships with a session guard that maintains state using session storage and cookies. Providers define how users are retrieved from your persistent storage. Laravel ships with support for retrieving users using Eloquent and the database query builder. However, you are free to define additional providers as needed for your application. Don't worry if this all sounds confusing now! Many applications will never need to modify the default authentication configuration.

**Scorpio SphinxSearchBundle**

SphinxSearchBundle adds configuration and service support to Scorpio SphinxSearch, making it easier to use in a Laravel project. Laravel Tinker is a powerful REPL for the Laravel framework, powered by the PsySH package.

**Installation :**

All Laravel applications include Tinker by default. However, you may install it manually if needed using Composer:
composer require laravel/tinker

**Usage**

Tinker allows you to interact with your entire Laravel application on the command line, including the Eloquent ORM, jobs, events, and more. To enter the Tinker environment, run the tinker Artisan command:

**PHP artisan tinker**

You can publish Tinker's configuration file using the vendor: publish command:
PHP artisan vendor:publish --provider="Laravel\Tinker\TinkerServiceProvider"
{note} The dispatch helper function and dispatch method on the Dispatchable class depend on garbage collection to place the job on the queue. Therefore, when using tinker, you should use Bus:: dispatch or Queue:: push to dispatch jobs.

**Command Whitelist**

Tinker utilizes a white-list to determine which Artisan commands are allowed to be run within its shell. By default, you may run the clear compiled, down, env, inspire, migrate, optimize, and up commands. If you would like to white-list more commands you may add them to the commands array in your tinker.php configuration file:
'commands' => [
    // App\Console\Commands\ExampleCommand::class,
],

Classes That Should Not Be Aliased
Typically, Tinker automatically aliases classes as you require them in Tinker. However, you may wish to never alias some classes. You may accomplish this by listing the classes in the dont_alias array of your tinker.php configuration file:
'dont_alias' => [
    App\User::class,
],


**Writing Commands:**

In addition to the commands provided with Artisan, you may also build your own custom commands. Commands are typically stored in the app/Console/Commands directory;
 however, you are free to choose your own storage location as long as your commands can be loaded by Composer.

**Generating Commands and Commands Structure**

To create a new command, use the make: command Artisan command. This command will create a new command class in the app/Console/Commands directory. Don't worry if this directory does not exist in your application, since it will be created the first time you run the make:command Artisan command. The generated command will include the default set of properties and methods that are present on all commands: php artisan make: command Send Emails.  After generating your command, you should fill in the signature and description properties of the class, which will be used when displaying your command on the list screen. The handle method will be called when your command is executed. You may place your command logic in this method. {tip} For greater code reuse, it is good practice to keep your console commands light and let them defer to application services to accomplish their tasks. In the example below, note that we inject a service class to do the "heavy lifting" of sending the e-mails.

**Database Considerations**

By default, Laravel includes an App\User Eloquent model in your app directory. This model may be used with the default Eloquent authentication driver. If your application is not using Eloquent, you may use the database authentication driver which uses the Laravel query builder. When building the database schema for the App\User model, make sure the password column is at least 60 characters in length. Maintaining the default string column length of 255 characters would be a good choice. Also, you should verify that your users (or equivalent) table contains a nullable, string remember_token column of 100 characters. This column will be used to store a token for users that select the "remember me" option when logging into your application. Artisan is the command-line interface included with Laravel. It provides a number of helpful commands that can assist you while you build your application. To view a list of all available Artisan commands, you may use the list command:
php artisan list Every command also includes a "help" screen which displays and describes the command's available arguments and options. To view a help screen, precede the name of the command with help:
php artisan help migrate To use Sphinx Search, you need to configure your indexes and what model it should query. To do so, publish the configuration into your app. 
php artisan vendor:publish --provider=sngrl\SphinxSearch\SphinxSearchServiceProvider --force
This will create the file config/sphinxsearch.php. Modify as needed the host and port, and configure the indexes, binding them to a table and id column. return array ('host'    => '127.0.0.1', 'port'    => 9312,'indexes' => array ('my_index_name' => array ( 'table' => 'my_keywords_table', 'column' => 'id' ),)); Or disable the model querying to just get a list of result id's. return array('host'    => '127.0.0.1','port'    => 9312,'indexes' => array ('my_index_name' => FALSE,));


