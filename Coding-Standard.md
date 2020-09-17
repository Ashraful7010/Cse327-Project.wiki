**Coding Standard**

Coding Style
Laravel follows the PSR-2 coding standard and the PSR-4 autoloading standard.
when programming in Laravel, indentation is something that you will definitely use. However, you should be careful with it, as it can lead to syntax errors Laravel is an MVC framework with bundles, migrations, and Artisan CLI. Laravel offers a robust set of tools and an application architecture that incorporates many of the best features of frameworks like CodeIgniter, Yii, ASP.NET MVC, Ruby on Rails, Sinatra, and others.  Laravel is an Open Source framework. It has a very rich set of features that will boost the speed of Web Development. If you are familiar with Core PHP and Advanced PHP, Laravel will make your task easier. It will save a lot of time if you are planning to develop a website from scratch. Not only that, but the website built in Laravel is also secure. It prevents various attacks that can take place on websites.

**StyleCI**
 Don't worry if your code styling isn't perfect! StyleCI will automatically merge any style fixes into the Laravel repository after pull requests are merged. This allows us to focus on the content of the contribution and not the code style.

**Naming Style:**

You will find a number of styles of text that distinguish between different kinds of information. Here are some examples of these styles, and an explanation of their meaning. Code words in the text, database table names, folder names, filenames, file extensions, pathnames, dummy URLs, user input, and Twitter handles are shown as follows:
"They are also known as closures and were introduced in PHP 5.3." A block of code is set as follows:

Route::get('hello/{name}', function($name){
 return "Hello " . $name;
});

When we wish to draw your attention to a particular part of a code block, the relevant lines or items are set in bold:
Route::get('hello/{name}', function($name){
 return "Hello " . $name; })->where('name', '[a-zA-Z]*');

Any command-line input or output is written as follows:
$ PHP artisan routes

When the command-line input is specific to Windows, it is written as follows:
> PHP artisan routes

Laravel, namespaces, and PSR-4
Assuming BaseController.php has a namespace of MyApp\Controllers\Domain
namespace MyApp\Controllers\Domain;

use View;

class DomainController extends BaseController {

    public $layout = 'layouts.default';

    public function home() {
        $this->layout->content = View::make('domain.home');
    }
}
If BaseController.php has other namespace, i.e MyApp\Controllers
namespace MyApp\Controllers\Domain;

use MyApp\Controllers\BaseController;
use View;

class DomainController extends BaseController {

    public $layout = 'layouts.default';

    public function home() {
        $this->layout->content = View::make('domain.home');
    }
}

**Server Requirements**

The Laravel framework has a few system requirements. All of these requirements are satisfied by the Laravel Homestead virtual machine, so it's highly recommended that you use Homestead as your local Laravel development environment.

However, if you are not using Homestead, you will need to make sure your server meets the following requirements:

PHP >= 7.2.5
BCMath PHP Extension
Ctype PHP Extension
Fileinfo PHP extension
JSON PHP Extension
Mbstring PHP Extension
OpenSSL PHP Extension
PDO PHP Extension
Tokenizer PHP Extension
XML PHP Extension

**Server Requirements**

The Laravel framework has a few system requirements. Of course, all of these requirements are satisfied by the Laravel Homestead virtual machine, so it's highly recommended that you use Homestead as your local Laravel development environment. However, if you are not using Homestead, you will need to make sure your server meets the following requirements:
- PHP >= 7.1.3 - OpenSSL PHP Extension - PDO PHP Extension - Mbstring PHP Extension - Tokenizer PHP Extension – XML PHP Extension - Ctype PHP Extension - JSON PHP Extension

**Installing Laravel**

Laravel utilizes Composer to manage its dependencies. So, before using Laravel, make sure you have Composer installed on your machine.

**Via Laravel Installer**

First, download the Laravel installer using Composer:
composer global require laravel/installer
Make sure to place Composer's system-wide vendor bin directory in your $PATH so the laravel executable can be located by your system. This directory exists in different locations based on your operating system; however, some common locations include:
macOS: $HOME/.composer/vendor/bin
Windows: %USERPROFILE%\AppData\Roaming\Composer\vendor\bin
GNU / Linux Distributions: $HOME/.config/composer/vendor/bin or $HOME/.composer/vendor/bin
You could also find the composer's global installation path by running the composer global about and looking up from the first line. Once installed, the laravel new command will create a fresh Laravel installation in the directory you specify. For instance, laravel new blog will create a directory named blog containing a fresh Laravel installation with all of Laravel's dependencies already installed:

**Local Development Server**

If you have PHP installed locally and you would like to use PHP's built-in development server to serve your application, you may use the serve Artisan command. This command will start a development server at http://localhost:8000:

php artisan server
More robust local development options are available via Homestead and Valet.

**Layout:**

Almost all web applications share the same layout across pages. For example, this application has a top navigation bar that would be typically present on every page (if we had more than one). Laravel makes it easy to share these common features across every page using Blade layouts. As we discussed earlier, all Laravel views are stored in resources/views. So, let's define a new layout view in resources /views/layouts/app.blade.php. The .blade.php extension instructs the framework to use the blade templating engine to render the view. Of course, you may use plain PHP templates with Laravel. However, Blade provides convenient short-cuts for writing cleaner, terse templates.




**Public Directory**

After installing Laravel, you should configure your web server's document/web root to be the public directory. The index.php in this directory serves as the front controller for all HTTP requests entering your application.

**Configuration Files**

All of the configuration files for the Laravel framework are stored in the config directory. Each option is documented, so feel free to look through the files and get familiar with the options available to you.

**Directory Permissions:**

After installing Laravel, you may need to configure some permissions. Directories within the storage and the bootstrap/cache directories should be writable by your web server or Laravel will not run. If you are using the Homestead virtual machine, these permissions should already be set.

**Application Key:**

The next thing you should do after installing Laravel is set your application key to a random string. If you installed Laravel via Composer or the Laravel installer, this key has already been set for you by the php artisan key:generate command.
Typically, this string should be 32 characters long. The key can be set in the .env environment file. If you have not copied the .env.example file to a new file named .env, you should do that now. If the application key is not set, your user sessions and other encrypted data will not be secure!

**App Directory **

This is the application directory. It contains a variety of additional directories, which are described below: 

 Console: All the artisan commands are stored in this directory. 

 Events: This directory stores event that your application can raise. Events may be used to alert other parts of your application that a given action has occurred, providing a great deal of flexibility and decoupling. 

 Exceptions: This directory contains your application's exception handler and is also a good place to stick any exceptions thrown by your application. 

 Http: This directory contains your controllers, filters, and requests. 

 Jobs: This directory contains the queueable jobs for your application. 

 Listeners: This directory contains the handler classes for your events. Handlers receive an event and perform logic in response to the event being fired. For example, a user registered event might be handled by a SendWelcomeEmail listener. 

 Policies: This directory contains various policies of the application. 

Providers: This directory contains various service providers. 



**Dynamic Rate Limiting:**

When specifying a rate limit on a group of routes in previous releases of Laravel, you were forced to provide a hard-coded number of maximum requests: 
Route::middleware('auth:api', 'throttle:60,1')->group(function () { Route::get('/user', function () {
      // 
     });
     }); 
In Laravel 5.6, you may specify a dynamic request maximum based on an attribute of the authenticated User model. For example, if your User model contains a rate_limit attribute, you may pass the name of the attribute to the throttle middleware so that it is used to calculate the maximum request count: 
Route:: middleware('auth:api', 'throttle:rate_limit,1')->group(function () { 
Route::get('/user', function () { 
            // 
         });
      });
**Additional Configuration:**

Laravel needs almost no other configuration out of the box. You are free to get started developing! However, you may wish to review the config/app.php file and its documentation. It contains several options such as timezone and locale that you may wish to change according to your application.

**Model Serialization Improvements**

In previous releases of Laravel, queued models would not be restored with their loaded relationships intact. In Laravel 5.6, relationships that were loaded on the model when it was queued are automatically re-loaded when the job is processed by the queue.

**Eloquent Date Casting**

You may now individually customize the format of Eloquent date cast columns. To get started, specify the desired date format within the cast declaration. Once specified, this format will be used when serializing the model to an array / JSON:
protected $casts = [
'birthday' => 'date:Y-m-d',
'joined_at' => 'datetime:Y-m-d H:00',
];


**UUID Methods **

Laravel introduces two new methods for generating UUIDs: Str::UUID and Str::orderedUuid. The orderedUuid method will generate a timestamp first UUID that is more easily and efficiently indexed by databases such as MySQL. Each of these methods returns a Ramsey\Uuid\Uuid object: 
use Illuminate\Support\Str; 
return (string) Str::uuid(); 
return (string) Str::orderedUuid();

**Database:**

Directory Configuration
Laravel should always be served out of the root of the "web directory" configured for your web server. You should not attempt to serve a Laravel application out of a subdirectory of the "web directory". Attempting to do so could expose sensitive files present within your application.

**Pretty URLs**

Apache
Laravel includes a public/.htaccess file that is used to provide URLs without the index.php front controller in the path. Before serving Laravel with Apache, be sure to enable the mod_rewrite module so the .htaccess file will be honored by the server.
If the  htaccess file that ships with Laravel does not work with your Apache installation, try this alternative:
Options +FollowSymLinks -Indexes
RewriteEngine On

RewriteCond %{HTTP:Authorization} .
RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]

RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^ index.php [L]
Nginx
If you are using Nginx, the following directive in your site configuration will direct all requests to the index.php front controller:

location / {
    try_files $uri $uri/ /index.php?$query_string;
}
When using Homestead or Valet, pretty URLs will be automatically configured.
