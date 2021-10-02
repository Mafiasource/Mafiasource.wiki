Please note that this tutorial is outdated and has not been tested since 2016 the whole essence behind it should however still count.

Greetings visitor,

I once wrote this tutorial which is based on the application Mafiasource itself.
You should not proceed if you do not have a basic knowledge of PHP and an expert knowledge of HTML, this tutorial will learn some more advanced web development that is simply not meant for starters.
In this tutorial I will assume you know HTML and CSS perfectly, also PHP should not be new for you, if so this tutorial will fit you perfectly!
This tutorial will include a lot copy paste work, by the end you should have a working structure though i do recommend reading every single word in this tutorial to understand what is going on exactly.

As you will see by the end of this tutorial your structure will have many files in opposition of plain 1 file PHP writing, but it has a nice structure to process any kind of action.
After that it's all about creating pages implementing a controller and a view where our controller would interact with the desired model(s).
This method will reduce allot of time spent in the future, because in opposition of working with single PHP files mixed with html and more you will be able to seperate those layers which will result in clearer code simply put you will know what to edit / add and where to do it.
Annother great advantage is that you can re-use any previous written code from your model or view layers. For example a single login process (PHP sided) on multiple pages, or even a single login form (HTML/CSS) on multiple pages.
As you will advance your skills working with this method you will also start to notice allot of other great advantages with many other open-source vendors you can use, even your client sided code will be completly programmable.

**What is MVC ?**
My explenation would be a Model: class where we handle all of the logic related to a page or action, a View: template ie. HTML/CSS and some resources and a Controller: PHP file where we process all of the page's routes and actions then let the model take care of its logic before returning a corresponding view.
I'm also going to introduce people to using a one index controller for their web application, and using a templating engine like twig for faster and understandable twig code template rendering.

Some would recommend using a class for your controllers as well (which you can perfectly do by the end of this tutorial) but i write what the controller has to do and let the model class(es) take care of its logic.
The model(s) than may or may not interact with our database classes or even entity classes if we'd like to store data inside an object.

Using a class for your controllers is perfectly fine but quite unnecessary because the controller just needs to do one thing imo. (Interact with its model and generate the corresponding view)

## The setup:
Before we begin we will need all of the following resources:
- An editor for both PHP / HTML and CSS code is recommended (May show you errors before you even debug)
- Twig library to implement in our source later: [download the latest version](https://github.com/twigphp/Twig/tags) and extract **/Twig(version)/lib/Twig** somewhere save for later use.
- Autoloading class which is included in doctrine common files: [download](https://github.com/doctrine/common) and extract **/common_master/lib/Doctrine** somewhere save.
- Last but not least a session manager to stop session hijackers: [download](https://raw.githubusercontent.com/Mafiasource/Mafiasource/main/public_html/vendor/SessionManager.php)

## Starting off:
In public_html we will now create our application tree for example:
```
/app                 Here we keep our application cache, configurations and standard base templates.
/src                 Here we can find our source code where our Models, Views and Controllers will be present maybe even Language packets.
/vendor              An easy way to keep all of our 3rd library files for example doctrine and facebook api (We will not place Twig in there)
/web                 The directory where our front-controller is present (index.php) and we have 2 sub directories: one for web/lib and one for web/public.
/web/lib             Here we wil upload our extracted Twig map.
/web/public          Where every resource that has to be accessible from the web application is present. (ex: ajax, images, css, bootstrap, js)
.htaccess
robots.txt
sitemap.xml
```

Good to know that thoughout this whole tutorial when we're discussing the model layer we're talking about everything in the src/ directory except src/Controllers/ and src/Views/

## Step 1:
Creating the .htacces file to link all browser users to the same page on every request. (our front controller in /web/index.php )
This step is very important, we don't want our users the browse every single page itself why don't we create one single page to proccess all of our actions?

So mmediatly in public_html you create a new file (if not already exsist) and name it .htaccess write following code:
```apacheconf
DirectoryIndex /web/index.php
Options -Indexes
DirectoryIndex /web/index.php
Options -Indexes
<IfModule mod_rewrite.c>
    RewriteEngine On
    #RewriteCond %{REQUEST_URI} /sitemap.xml #These are lines that have to be manualy accessible for SEO optimalisation / Remove comment if not working local
    #RewriteRule .* - [S=99999999999999]     #These are lines that have to be manualy accessible for SEO optimalisation / Remove comment if not working local
    #RewriteCond %{REQUEST_URI} /robots.txt  #These are lines that have to be manualy accessible for SEO optimalisation / Remove comment if not working local
    #RewriteRule .* - [S=99999999999999]     #These are lines that have to be manualy accessible for SEO optimalisation / Remove comment if not working local
    RewriteCond %{REQUEST_URI}::$1 ^(/.+)/(.*)::\2$
    RewriteRule ^(.*) - [E=BASE:%1]
    RewriteCond %{ENV:REDIRECT_STATUS} ^$
    RewriteRule ^web\index\.php(/(.*)|$) %{ENV:BASE}/$2 [R=301,L]
    RewriteRule .? %{ENV:BASE}/web/index.php [L]
</IfModule>
 
<IfModule !mod_rewrite.c>
    <IfModule mod_alias.c>
        RedirectMatch 302 ^/$ /web/index.php/
    </IfModule>
</IfModule>
```

This code literaly says when the reqquest uri is /sitemap.xml ignore next 99999999999999 lines of code than it checks if the request uri is /robots.txt, and yes you already guessed it.
If none of these matches so any other possible URI, it will direct the user to /web/index.php.

## Step 2:
Creating the front controller /web/index.php.

In our front-controller we will setup:
- strict error reporting for debuging.
- We will make classes that can be autoloaded in our whole application source using the autoloading vendors.
- Setup the session manager
- Setup a routing system with mapped routes and their controllers.

Before we can start writing the index controller we need to make sure we can use the session manager, the autoloading class and the twig engine, to do so please upload the previously saved Doctrine map to **/public_html/vendor** you now have: public_html/vendor/Doctrine.
Now for the session Manager you can upload it directly to **/public_html/vendor** make sure to save it as a PHP extension and not a TXT (like i uploaded).
At last upload the previously saved Twig map to **/public_html/web/lib**

Index.php front controller:

```php
<?PHP
/**
 * Front controller - all requests  GET / POST are processed here
 * @author Michael Carrein
 **/
 
//Error reporting
ini_set('display_errors',1);
ini_set('display_startup_errors',1);
error_reporting(-1);
 
//Use statements
use Doctrine\Common\ClassLoader;
use app\config\Routing;
 
/** Session manager  **/
require_once __DIR__.'/../vendor/sessionManager.php';
SessionManager::sessionStart('Website name', 0, '/', $_SERVER['HTTP_HOST'], false); // Does the same as session_start(); but in a more secure way. **/
 
/** Routing & controllers **/
require_once __DIR__.'/../app/config/routing.php';
$route = new Routing();
if($route->getController() != FALSE) //If we get a valid controller it will execute following code
{
    define("DOC_ROOT", $_SERVER['DOCUMENT_ROOT']); 
    
    /** Autoloading with doctrine so we never have to include or require again (Just use statements)**/
    require_once DOC_ROOT . '/vendor/Doctrine/Common/ClassLoader.php';
    $classLoader = new ClassLoader('src'   ,   DOC_ROOT);
    $classLoader->register();
    
    /** Twig engine  **/
    require_once __DIR__.'/lib/Twig/Autoloader.php';
    Twig_Autoloader::register();
    $loader = new Twig_Loader_Filesystem(DOC_ROOT); //Load Twig templates from root
    $twig = new Twig_Environment($loader, array(
        'cache' => FALSE //DOC_ROOT . '/app/cache/TwigCompilation/', //Cache or no cache ?
    ));
 
    $_SESSION['DOC_ROOT'] = DOC_ROOT;
    
    /** Get requested controller **/
    if(file_exists(__DIR__.'/../src/Controllers/'.$route->getController()))
    {
        if($route->getController() != "notfound.php" && $route->getController() != "languageSelect.php") // Pages where we don't save the previous route for redirects (ex. notfound with button -> go back, or language select where we handle the reqest and redirect the user to the same page he was on. If you have allot of these pages, pleasy simplyfy this process)
        {
            $route->setPrevRoute(); //Save previous route
        }
        include __DIR__.'/../src/Controllers/'.$route->getController();
    }
}
```

And again, the user will always be browsing on this page no mather what.
This index file is the only file we will be using require or include functions (PHP) because this is our front-controller and our autoloading class will only be triggered once there's an exsisting route.
In the rest of the application we can use the use statements to autoload a class instead of require / include every time. (Because when a user reaches another part of the application (Ex. a controller) he requested an exsisting route)
Autoloading has less impact on server load especialy for large web application with lots of logic because any PHP file just use's what it needs while it doesn't have to include or require anything or everything physicaly, classes are "autoloaded" this allows us to dynamicaly obtain what we need in parts of our application and nothing more nothing less without "loading" a class more than once in one runtime cycle.
Remember: you can only autoload classes and no plain PHP files.
Important to notice is that every class that needs to be able to be autoloaded is going to get a namespace. This namespace is the directory the class is in. and don't mis it's \ instead of / for both namespace and use statements to jump directories.

And this is however a bunch to remember for autoloading, but after all it's pretty easy to setup while you don't need to mind what it is realy doing for you.

If you have read the code you saw some incompleted code which is routing and controllers. (we'll handle that later on this tutorial)

Now for this setup to work we need to add one more .htaccess file in our web directory.
So this goes in **/public_html/web** as .htaccess:
```apacheconf
Options +FollowSymLinks
Options -Indexes
IndexIgnore */*
# Turn on the RewriteEngine
RewriteEngine On
#  Rules
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . index.php
```

Explanation: We have pointed our public_html .htaccess file to always go to web/index.php but now in our web directory we need to confirm that whatever we do server sided we browse on index.php
We have a server side and a client side to our web application, client side is everything that the eye sees, simply the website itself.
Server side on the other hand are logic and inputing and retrieving data.

## Step 3:
Creating the routing class and seting up the routes and controllers.
You might ask yourself what the * are routes?
As we don't direct our user to every single page anymore we need some kind of routing system te determine wheter a users is loggin in or reading the news or registering ...
Routes are the URI's requested in our browser as we can create every route ourselfs we can create beautifull SEO applications too.
Example of a route (bold): https://mafiasource.nl**/game/summary/info**

Now before we can setup the routes and controllers we need a routing class i have written quite a good routing class for you already:
```php
<?PHP
 
namespace app\config;
 
use src\Data\seoDAO;
 
/**
 * Routing class
 **/
 
class Routing
{
    
    private $route;
    
    private $routeName;
    
    private $controller;
    
    public $routeMap = array();
    
    public $prevRoute;
    
    public function __construct() //If class is requested this function is called immediatly
    {
        include __DIR__.'/routes/routes.php'; //Where we define our routes see Step 4 of this tutorial. And yes we use include because an array is not a class and can not be autoloaed.
        
        $this->routeMap = $applicationRoutes; //Put our defined routes in the routeMap
        /**
         * At the for loop you define from which directory the routes start.
         * Caution: as we root our web app in public_html/web/ we use $i = 1;
         **/
        $requestURI = explode('/', $_SERVER['REQUEST_URI']);
        $routes = array();
        for($i = 1; $i < count($requestURI); $i++)
        {
            $val = $requestURI[$i];
            array_push($routes,$val);
        }
        $endRoute = "";
        foreach($routes AS $value)
        {
            $endRoute .= '/'.$value;
        }
        
        $controller = false;
        
        //Now check wheter a user requested a route defined in routes.php (Step 4)
        foreach($this->routeMap AS $key => $value)
        {
            if(preg_match('{^'.$value['route'].'$}', $endRoute))
            {
                $controller = $value['controller'];
                $routeName = $key;
            }
        }
        
	//Now check if the route exsist depending on what controller you retrieve.
        if($controller != false)
        {
	    //Setup page parameters
            $this->route = $endRoute;
            $this->controller = $controller;
            $this->routeName = $routeName;
        }
        else
        {
   	    //Generate not found page
            $this->route = '/notfound';
            $this->controller = 'notfound.php';
        }
    }
    
    //Get previous route for redirects $route->getPrevRoute();
    public function getPrevRoute()
    {
        if(isset($_SESSION['PREV_ROUTE']))
        {
            return $_SESSION['PREV_ROUTE'];
        }
        else
        {
            return $_SESSION['PREV_ROUTE'] = $_SERVER['REQUEST_URI'];
        }
    }
    
    //Set prev route happens on every request already
    public function setPrevRoute()
    {
        $_SESSION['PREV_ROUTE'] = $_SERVER['REQUEST_URI'];
    }
    
    public function headTo($routeName)
    {
        /**
         * Replaces the header('Location: '); function now you can use $route->headTo("ROUTENAME (see Step 4)");
         * **/
        foreach($this->routeMap AS $key => $value)
        {
            if($key == $routeName)
            {
                header("Location: " . $value['route']);
                exit(0);
            }
        }
    }
    
    public function getRouteByRouteName($routeName)
    {
        foreach($this->routeMap AS $key => $value)
        {
            if($key == $routeName)
            {
                return $value['route'];
            }
        }
    }
    
    public function getRoute()
    {
        return $this->route;
    }
    
    public function getRouteName()
    {
        return $this->routeName;
    }
    
    public function getController()
    {
        return $this->controller;
    }
}
```

And as you can see in index.php (front controller) you see this belongs in **/public_html/app/config** as: routing.php
Now we need to keep in mind that we have aleady setup a routing and if the route doesn't exsist we throw a not found page, so in step 4 we will create the routes and in step 5 we will create our not found page.

## Step 4
Defining the routes in a PHP array file.
For SEO optimalisation many search engines state that you have "beautiful" urls, those urls don't contain any special characters like &,? which is common used in form submit.
With our own routing we can setup the routes the way we want it i will give some great examples allong the way.

This array goes into **/public_html/app/config/routes** as routes.php:
```php
<?PHP
        /** 
         * Define all possible routes
         * 
         * @RouteName = The name you want to give the route for ex. $route->headTo("@RouteName");
         * @RoutePath = The requested URI
         * @Controller = The controller to execute when Route matches. (remember in our index.php front controller we have defined the controller map to be at /public_html/src/Controllers there is where we handle our controllers.)
         * 
         * A little example with / (root)
         * Routes with random PHP vals can be found by preg_match(); which routing already does, here we just need to use the regex. (check example 1 and 2 below)
         **/
        $applicationRoutes =
        array(
            /**
             * @RouteName
             **/
            'home'
            => 
            array(
                /**
                 * @RoutePath
                 **/
                'route' => '/',
                
                /**
                 * @Controller
                 **/
                'controller' => 'index.php'
            ),
   
   	    'index'
   	    =>
   	    array(
		'route' => '/index',
		'controller' => 'index.php'
   	    ),
 
	    'not_found'
            => 
            array(
                'route' => '/notfound',
                'controller' => 'notfound.php'
            )//,
   
   	    //Example 1: Working with page numbers
      	    //'news_page'
   	    //=>
   	    //array(
   	    // 'route' => '/news/page/[1-9][0-9]*',
   	    // 'controller' => 'news.php'
   	    //),
   
   	    //Example 2: working with news titels
   	    //'news_article'
   	    //=>
   	    //array(
   	    // 'route' => '/news/article/[A-Za-z0-9-]{3,200}',
   	    // 'controller' => 'news_article.php'
   	    //)
	);
```

Now it's up to you to define all routes needed for your web application and link them with the correct controllers.
A good rule that I follow myself is to define routes with a fixed name ('home' => array(..)) in case the URL or controller should change in the future, changing the name is not advised if you want to use your assigned routes throughout the entire application.

## Step 5:
Creating the not found page with 2 sub steps. (Now it's actualy all about creating the pages)
You have successfully finished your initial setup so far!

### Step 5.1:
Creating the controller
Now once we create the controller we can handle every possible action for that page. Depending on what action you do you might get another page..
This is where we start to notice the benefits of seperatating our views.

Our not_found controller which should be in **/public_html/src/Controllers** as notfound.php: (Like defined in the routes)
```php
<?PHP
/*
 * This code are examples of how logic should be processed in the controller using layers which get autoloader by our Doctrine autoloading class using the use statements.
use src\Business\UserService;
 
$user = new UserService();
$userProfile = $user->getUserProfile();
 
$loggedIn = false;
if($userProfile) $loggedIn = true;
*/
 
//We don't want to render our PHP variables inside the template so we simply convert them to Twig variables (which is actualy a simple array with data) with folowing line of code:
$twigVars = array('docRoot' => "http://".$_SERVER['HTTP_HOST']."",'routing' => $route);
//Render notfound template and include all variables needed to render the template so for us the $twigVars
echo $twig->render('/src/Views/notfound.twig',$twigVars);
```

Yes, our controller can be as simple as that because we just need to render a template which says that the page was not found.

### Step 5.2:
Creating the not_found View. (The html page the user sees)
Now in our view we will be learning nothing more than HTML and a little bit of Twig (for advanced twig options please refer to their website)
Simply create **notfound.twig** in **/public_html/src/Views** with following code:
```twig
{% extends "/app/Resources/Views/base.twig" %}
 
{% block content %}
{#
    Example of how if else block works in twig
    {% if loggedIn == true %}
        {% include "/app/Resources/Views/base_ingame_static_nav.twig" %}
    {% else %}
        {% include "/app/Resources/Views/base_outgame_static_nav.twig" %}
    {% endif %}
#}
        <section id="top" class="notFound">
            <div class="not-found-page">
                <div class="container">
                    <div class="row not-found-kol">
                        <div class="col-md-4">
                            <img class="img-rounded img-responsive" alt="Company Logo" src="/web/public/images/logo.png"/>
                        </div>
                        <div class="col-md-8">
                            <!--
                            <div class="not-found">
                                <div class='alert alert-warning'>
                                    <h4><span class="glyphicon glyphicon-ban-circle"></span>Page doens't exsist!</h4>
                                </div>
                            </div>
                            -->
                            <iframe src="http://notfound-static.fwebservices.be/404/index.html?&amp;key=c3246892335c83e0a507e07c4f824a45" width="100%" height="650" frameborder="0"></iframe>
                        </div>
                    </div>
                </div>
            </div>
        </section>
{% endblock content %}
{% block footer %}{% endblock footer %}
```

Note: as you can see my HTML mockup is already styled and has used some bootstrap classes.
It's totaly up to you to code your HTML the way you want it.
Now the realy IMPORTANT part here is notice the first line of code ?

The not found template actualy extends another template, so in simple terms my not_found content actualy gets included in my base HTML mockup.

## Step 6:
Creating the base template as required by step 5.2.
Now head over to the **/public_html/app/Resources/Views** directory (Create if needed DUH!) and create the file: **base.twig**
Note: The code bellow is code of my web application as i said before HTML and CSS is all up to you:
```twig
{% spaceless %}
<!DOCTYPE html>
<html lang="en">
    <!-- SEO WORD ENKEL TOEGEPAST OP DE OUTGAME PAGINA'S! -->
    <head>
        <meta charset="utf-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
        <base href="{{ docRoot }}"/>
        <title>{{ PAGE_TITLE }}</title>
        <meta property="og:title" content="{{ PAGE_TITLE }}" /> <!-- FB -->
        <meta property="og:type" content="game" /> <!-- FB -->
        <meta property="og:image" content="{{ docRoot }}{{ PAGE_IMAGE }}" /> <!-- FB -->
        <meta property="og:url" content="{{ PAGE_URL }}" /> <!-- FB -->
        <meta property="og:description" content="{{ PAGE_DESCRIPTION }}" />
        <meta property="og:site_name" content="Mafiasource" />
        <meta property="DC.title" content="{{ PAGE_TITLE }}" /> 
        <meta property="DC.subject" content="{{ PAGE_SUBJECT }}" /> 
        <meta property="DC.description" content="{{ PAGE_DESCRIPTION }}" />
        <meta property="DC.format" content="text/html" />
        <meta property="DC.publisher" content="{{ AUTHOR }}" />
        <meta property="DC.language" content="nl-BE" />  
        <meta name="description" content="{{ PAGE_DESCRIPTION }}" />
        <meta name="keywords" content="{{ PAGE_KEYWORDS }}" />
        <meta name="google-site-verification" content="1pdpzSKdcZBpNYkkzZ0z3Sqxb9FXcZz4eJmolTUHFU8" />
        <meta name="geo.region" content="nl-BE" /> 
        <meta name="geo.placename" content="Deerlijk,Belgium" /> 
        <meta name="geo.position" content="50.8683762,3.2712771" /> 
        <meta name="ICBM" content="50.8683762,3.2712771" />
        <link rel="publisher" href="https://plus.google.com/u/0/117401061808919535014"/>
        <link rel="icon" href="{{ docRoot }}/web/public/images/favicon.ico" type="image/x-icon" />
        <link rel="shortcut icon" href="{{ docRoot }}/web/public/images/favicon.ico" type="image/x-icon" />
        <link rel="apple-touch-icon" href="{{ docRoot }}/web/public/images/favicon.ico" />
        <link href="{{ docRoot }}/web/public/bootstrap/css/bootstrap.min.css" rel="stylesheet" />
        <link href="{{ docRoot }}/web/public/css/homepage.css" rel="stylesheet" />
        <link href='http://fonts.googleapis.com/css?family=Pathway+Gothic+One' rel='stylesheet' type='text/css' />
        <!-- Twig stylesheets -->
        {% block stylesheets %} {% endblock stylesheets %}
    </head>
    <body>
        <!-- Header -->
        {% block header %}
        <header id="top" class="header">
            <div class="container">
                {% block message %}{% endblock message %}
            </div>
        </header>
        {% endblock header %}
        <!-- /Header -->
        <!-- Navigation -->
        {% block navigation %}
        <aside id="nav">
            <nav class="navbar navbar-new" role="navigation">
                <div class="container">
                   
                </div>
            </nav>
        </aside>
        {% endblock navigation %}
        <!-- /Navigation -->
 
        {% block content %}
        {% endblock content %}
 
        {% block footer %}
        <!-- Footer -->
        <footer>
            <div class="container">
                <div class="row">
                    <div class="col-md-6 col-md-offset-3 text-center">
                        <em>Copyright &copy; 2014 Mafiasource.be</em>
                    </div>
                </div>
            </div>
        </footer>
        <!-- /Footer -->
        {% endblock footer %}
        <!-- Bootstrap core JavaScript -->
        <script src="{{ docRoot }}/web/public/js/default/bootstrap.jquery.min.js"></script>
        <!-- Google Analytics -->
        <script>
          (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
          (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
          m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
          })(window,document,'script','//www.google-analytics.com/analytics.js','ga');
        
          ga('create', 'UA-49957889-1', 'mafiasource.be');
          ga('send', 'pageview');
        </script>
        <!-- End Google Analytics -->
        <!-- Twig javascripts -->
        {% block javascripts %} {% endblock %}
    </body>
</html>
{% endspaceless %}
```

Now important to know is that in our not found view we extended this above view.
But in our base view we will see something like: block content notice that we also used block content in our not_found view but there we inserted the content we needed.

not_found view inherits from base view while not_found view inserts content in the base view.
Also you see that in our not_found view we used the block footer too, but it's empty. This means the footer will not be visible on the page not_found.
However if you do add content in the footer block in your not_found view it wil simply replace the base footer.
And this is a great way of templating your HTML / CSS with twig cause you can actualy build HTML programaticly:
```twig
{% %} Are logic statements ex: if else construction, a loop but can also form a block as explained above.
{{ }} Are variables to be printed out (Variables you have defined in the controller with $twigVars().
{# #} Makes comments possible
Also make sure to check out Twigs documentation, you wil get a much better understanding of it all.
```

In the above base.twig code you see i require some twig varables (ex: {{ PAGE_TITLE }} ) to be printed, if you have followed this tutorial from the beginning you would know how to fix it.
Note that Twig has everything needed to replace PHP for templating! If you realy get stuck with outputing data you are doing it wrong.

Also important is that when you have created the base template it should never be changed again unless you want to change your whole layout.
You can simply build your blocks with standard content like a header and a navigation and a footer but all you ever have to change is the content of the page and the SEO tags of the page.
That's why i work with the {{ }} print out's in my header tag. Depending on what page i might get another title, description, keywords, image, og,dc tags ...

## Final step:
Handle logic after setting up a database connection, a great view of what you can do to start building your application.
Remember this ?
```php
/*
use src\Business\UserService;
 
$user = new UserService();
$userProfile = $user->getUserProfile();
 
$loggedIn = false;
if($userProfile) $loggedIn = true;
*/
```

That was an example of a controller interacting with its model. Just create the Model in it's right directory: **/public_html/src/Business** as UserService.php
Now our controller "Uses" this class. 
In this class we can handle all our users logic wheter someone is logging in or out, or writing a post or even changing their password.
Note: we have not yet written any HTML form to interact with users so don't start dreaming.

Now Me Myself and I like to get my business and data seperate.
For that i create another folder in src/ named Data.
Every business class wil have it's own Data class if the class need's to interact with a database.

En example of UserService.php could be:
```php
<?PHP
 
namespace src\Business;
 
use src\Data\UserDAO;
 
class UserService
{
    private $data;
    
    public function __construct()
    {
        $this->data = new UserDAO(); //Get class where data is handled opens connection.
    }
    
    public function __destruct()
    {
        $this->data = null; //Close connection on destruct.
    }
    
    public static function errorMessage($msg)
    {
        $message = "<div id='alert' class='alert fade in alert-danger'><button type='button' class='close' data-dismiss='alert' aria-hidden='true'>&times;</button><span class='glyphicon glyphicon-exclamation-sign'></span> ".$msg."</div>";
        return $message;
    }
    
    public static function successMessage($msg)
    {
        $message = "<div id='alert' class='alert fade in alert-success'><button type='button' class='close' data-dismiss='alert' aria-hidden='true'>&times;</button><span class='glyphicon glyphicon-ok-circle'></span> ".$msg."</div>";
        return $message;
    }
}
```

As you can see our Business layer for UserService also uses the UserDAO data class.
In that class there will be all functions to edit, insert, select,... anything related to our database table user.

Also i have made 2 functions in the UserService already which is showing a error message or success message to the user.
For simplicity reasons i have included HTML inside the functions, but note: HTML should never be written except in the view layer.

Now for the data class in **/public_html/src/Data** as UserDAO.php for example:
```php
<?PHP
 
namespace src\Data;
 
use src\Data\config\DBConfig;
 
//User Data class
 
class UserDAO extends DBConfig
{
    private $dbh = '';
    
    public function __construct()
    {
        parent::__construct();
        $connection = new DBConfig();
        $this->dbh = $connection->con;
    }
    
    public function __destruct()
    {
        $this->dbh = null;
    }
}
```

Everything seems done now but we still have one more class to make which is connecting to our database.
After that we can start creating functions in the DAO class with PDO in mind (Better way to handle MySQL) You can look it up online.

So our DBConfig.php file goes into **/public_html/src/Data/config** with following code:
```php
<?PHP
 
namespace src\Data\config;
 
use PDO;
 
class DBConfig
{
    protected $dbConstring = "mysql:host=DatabaseHost;dbname=DatabaseName"; // Fill-in
    protected $dbUser = "DatabaseUser"; // Fill-in
    protected $dbPass = "DatabasePass"; // Fill-in
    public $con = null;
    public $error;
    
    public function __construct()
    {
        $this->connect();
    }
    
    public function __destruct()
    {
        $this->disConnect();
    }
    
    public function connect()
    {
        //Only connect when connection is null to prevent multiple connections and lag.
        if($this->con == null)
        {
            try
            {
                $this->con = new PDO($this->dbConstring,$this->dbUser,$this->dbPass);
                $this->con->setAttribute(PDO::ERRMODE_SILENT,PDO::ERRMODE_EXCEPTION);
            }
            catch(\PDOException $e)
            {
                $this->error = $e->getMessage();
                die('An error occured while connecting to the database. Please try again later.');
            }
        }
    }
    
    public function disConnect()
    {
        $this->con = null;
    }
}
```

Congratulations you have have a working MVC pattern.
I have still not explained how to query though so here's the thing i'm going to check if a username exsist in my database.

The following code goes in the UserService class as a function:
```php
    public function checkUsernameExsists($username)
    {
        return $this->data->checkUsernameExsists($username);
    }
```

As you can see it returns a function from the data class which does not exsist yet. Up to us to create the function and the query.

The next code goes into UserDAO class as a function,** It is very important to query anything through this method by using PDO and prepared statements to avoid any sql injection!** (Always bind ALL USER INPUT)):
```php
    public function checkUsernameExsists($username)
    {
        $statement = $this->dbh->prepare("SELECT `id` FROM `users` WHERE `username` = :username ");
        $statement->execute(array(':username' => $username)); //Remember to handle all user input this way to prevent SQL injection!
        if($statement->fetchColumn() > 0)
        {
            return TRUE;
        }
        else
        {
            return FALSE;
        }
    }
```

And this is how we query in our application.

So te get back to our not_found controller we can actualy interact with our model layer, where our model layer can interact with the database itself with a seperate class.
If we now edit our not_found controller like so:
```php
<?PHP
use src\Business\UserService;
 
$user = new UserService();
$username = "MiCa";
$bool = $user->checkUsernameExsists($username);
 
//We can't use any PHP variables inside our (Twig) view, so all variabes needed to print data will be included inside a single array:
$twigVars = array('docRoot' => "http://".$_SERVER['HTTP_HOST']."",'routing' => $route, 'usernameExsists' => $bool);
//Render notfound template and include all variables needed to render the template so for us the $twigVars
echo $twig->render('/src/Views/notfound.twig',$twigVars);
```

The only variables we can now use in our Twig rendered page are: 'docRoot' => "http://".$_SERVER['HTTP_HOST']."",'routing' => $route,'usernmeExsists' => $bool  (as listed above)
If we echo them in our notfound.twig page like so:
```twig
{% extends "/app/Resources/Views/base.twig" %}
 
{% block content %}
        <section id="top" class="notFound">
            <div class="not-found-page">
                <div class="container">
                    {{ docRoot }}<br />
                    {{ routing.getRoute }}<br />
                    {% if UsernameExsists %}
                            True
                    {% else %}
                            False
                    {% endif %}
                </div>
            </div>
        </section>
{% endblock content %}
{% block footer %}{% endblock footer %}
```

Now if we browse to our websiteurl.ex/notfound 
We will get the right results first line echoes the website url, the second echoes the current route and the last line echoes true or false.
However if you output {{ routing }} it would give you an twig error as you cannot convert a class into a string.
Also good to know is that {{ var|raw }} can output HTML data too. So for example our success or error message to the user if we print it we use |raw next to our variable.

However if we now just browse to websiteurl.ex or websiteurl.ex/index we will get a PHP error including index.php from Controllers as it does not exsist yet.
But we did setup a route for it already, that's why it give's us the error. You could now try browse any other possible url you didn't setup yet, it would direct you to not found page.
Up to you to code the controller and style the view template (Step 5.1 & Step 5.2). Goodluck!

## Update 1:
Looping with Twig instead of PHP.

Another great code for twig is:
```twig
{% for charType in charTypes %}
  {% if registerForm.charType == charType.getId %}
    <option value="{{ charType.getId }}" title="{{ charType.getDescription }}" selected="selected">{{ charType.getName }}</option>
  {% else %}
    <option value="{{ charType.getId }}" title="{{ charType.getDescription }}">{{ charType.getName }}</option>
  {% endif %}
{% endfor %}
```

This is an example of printing an array of data, for example in PHP we would use the for loop and the echo / print function.
And yes, this is how we loop in twig so in twig vars:
```php
$twigVars['charTypes'] = array(); // And fill it with all data nedded to print on your view side.
```

As simple as that, i think i have included the most important twig statements now.

### Update 1.1:
Binding any function to a twig filter to use in our view.

Here's a great way of binding any PHP or own made function into a twig filter, the possibilities are endless as long as you always return any value in the function.
First of all create a new file in **app/config/** with name** twig.filters.php** and paste the following code:
```php
<?PHP
/** Nodige functies toevoegen **/
function isstr($str)
{
    if(!is_numeric($str))
    {
        return TRUE;
    }
    else
    {
        return FALSE;
    }
}

/** Filters initialiseren **/
$twig->addFilter('var_dump', new Twig_Filter_Function('var_dump'));
$twig->addFilter('isstr', new Twig_Filter_Function('isstr'));
$twig->addFilter('ucfirst', new Twig_Filter_Function('ucfirst'));
```

Now we have our file that binds our filters but we still have to require the file in our front controller (Initialize twig first, than bind filters.), it should look something like this:
```php
...

    /** Load Twig **/
    require_once __DIR__.'/lib/Twig/Autoloader.php';
    Twig_Autoloader::register();
    $loader = new Twig_Loader_Filesystem(DOC_ROOT); //Twig templates kunnen laden vanaf de root applicatie (PHP)
    $twig = new Twig_Environment($loader, array(
        'cache' => FALSE, 'debug' => true, 'autoescape' => false //DOC_ROOT . '/app/cache/TwigCompilation/', //Cache uit tijen DEVELOPMENT MODE
    ));
    require_once __DIR__.'/../app/config/twig.filters.php';

...
```

These are a small example of how to bind your functions into twig filters, in our view side we can use them like so:
```twig
{# inside a statement: #}
{% if key|isstr %}
  {# Do something #}
{% endif %}

{# Or a simple print/echo: #}
{{ key|isstr }}
```

Another great way to expand your view functions and filters, before adding a function please make sure it doesn't already exsist therefore you can visit Twig's official website for any [info and documentation](http://twig.sensiolabs.org)

## Update 2:
Starting to work very safe, not just database sided where we made sure any user input is binded in prepared statements.

Now we also have to make sure we protect ourselves from several other kinds of attacks where mostly the client side is used as a hacking method either by hijacking sessions or manipulating our view contents.
Our sessions are already protected from hijacking inside the session manager (again feel free to change any settings inside the session manager) but still our view content needs protection too especialy when working with forms to submit any user input.
Also if we would store any user input for exmple to our database we will have to xss escape the user's value first, this way we can prevent View printing manipulation where the attacker can execute anything to his own liking.
First of all add this line on top of the front-controller script as a use satetement:
```php
use app\config\Security;
```

And these 2 lines of code just under the session initialisation of your front-conroller:
```php
require_once __DIR__.'/../app/config/security.php';
$security = new Security();
```

Add these 2 functions in the routing class for action messages:
```php
    public function createActionMessage($msg)
    {
        $_SESSION['message'] = $msg;
    }
    
    public function setActionMessage()
    {
        $message = "";
        if(isset($_SESSION['message'])) $message = $_SESSION['message'];
        unset($_SESSION['message']);
        return $message;
    }
```

A Security class to initialize in your front-controller and use anywhere in your application.
With this class you can prevent CSRF and XSS examples will follow bellow, create it in it's rightfull directory as shown above:
```php
<?PHP

/** Security class om XSS en CSRF tegen te gaan **/

namespace app\config;

class Security
{
    
    /**
     * CSRF
     * */
     
    protected $token;
    
    public function __construct()
    {
        if(!isset($_SESSION['security_token']))
        {
            $_SESSION['security_token'] = self::createToken();
        }
        $this->token = $_SESSION['security_token'];
    }
    
    private function createToken()
    {
        $string = md5(uniqid(rand(), true));
        $hash = hash('sha256', $string);
        return $hash;
    }
    
    public function getToken()
    {
        return $this->token;
    }
    
    public function generateNewToken()
    {
        $_SESSION['security_token'] = self::createToken();
        $this->token = $_SESSION['security_token'];
    }

    /*
     * Use this function on any form submit to check the inputed hidden token (on any form submit) with the user's session token
     * */
    public function checkToken($input)
    {
        $validToken = $_SESSION['security_token'];
        if($validToken === $input)
        {
            return TRUE;
        }
        else
        {
            return FALSE;
        }
    }
    
    /**
     * XSS
     * */
     
    public function xssEscape($input)
    {
        $output = htmlspecialchars(strip_tags($input));
        return $output;
    }
    
    /**
     * Captcha use to increment the captcha count on any action.
     * */
    public function setCaptcha($count = false)
    {
        if(!isset($_SESSION['captcha_security'])) $_SESSION['captcha_security'] = 0;//Initialiseren
        if($count) $_SESSION['captcha_security'] += $count;
        $_SESSION['captcha_security'] += 1;
    }
    
    public function resetCaptcha()
    {
        $_SESSION['captcha_security'] = 0; 
    }
    /*
     * Checks if the user has to validate a captcha or not
     * */
    public function checkCaptcha()
    {
        if(isset($_SESSION['captcha_security']) && $_SESSION['captcha_security'] > 4) //Change the number if the captcha has to be shown after more actions.
        {
            return TRUE;
        }
        else
        {
            return FALSE;
        }
    }
}
```

So how do we use this ?
In realy any form on your website you would need to protect yourself from these other kind of attacks.
So basicaly our view content starting from the form should look something like this:
```twig
	{# ... Any other mockup and maybe extending #}
		    <form action="{{ routing.getRouteByRouteName('maffia_home') }}" method="post" id="some-form" class="form-horizontal">
                        <fieldset>
                            <div class="form-group">
                                <label class="col-sm-4 control-label" for="name">{{ langs.HOME_USER_INPUT }}</label>
                                    <div class="col-sm-8">
                                        <input type="text"  placeholder="{{ langs.HOME_USER_INPUT_PLACEHOLDER }}" class="form-control" name="user_input" id="user_input" />
                                    </div>
                            </div>
                            {% if captcha_security == true %}
                            <div class="form-group">
                                <label class="col-sm-4 control-label" for="captcha">{{ langs.CAPTCHA_CODE_LABEL }}</label>
                                <div class="col-sm-8">
                                    {{ langs.CAPTCHA_CODE|raw }}
                                    <br /><br />
                                    <input type="text" placeholder="{{ langs.CAPTCHA_CODE_PLACEHOLDER }}" class="form-control" name="captcha" id="captcha" />
                                </div>
                            </div>
                            {% endif %}
                            <div class="col-sm-offset-4 col-sm-8">
                                <input type="hidden" name="security_token" value="{{ security_token }}" />
                                <button type="submit" name="submit" id="submit" class="btn btn-success">{{ langs.HOME_SUBMIT }}</button>
        		    </div>
                        </fieldset>
                    </form>
```

- As you can see this is a simple example of a form that we have inserted in our view.
- Our action tag is our homepage note how using the routing class we obtain our path for that route and include it in our action tag. So in simple terms, need to change a route? Change it once in routes.php array and structure your program in a smart way so you don't have to change a bunch of files for one route / url.
As you need to notice you can really apply a lot of these techniques to make your web application more reliable for future use.
- Than we have a user input field that we handle in our controller below.
- Also our hidden security token to prevent CSRF attacks, and last our button to submit the action.

Now for example in our controller we would have something like this:
```php
use src\Business\UserService;

$user = new UserService();
$langs = new Lang(); //You would need to create that yourself. & $route also included in twig tags is already initialized in our front-controller remember? no need to re-add it.

if(isset($_POST['submit']))
{
    $userInput = $security->xssEscape($_POST['user_input']); //Make sure the users input is safe, if not make it safe.(If we would store it for our view)
    if($security->checkToken($_POST['security_token']))
    {
        //No CSRF Attack process inputs and who knows what else, make sure to handle as much logic you can inside your model layer and maybe eventualy redirect the user to another or the same page.
        if($user->submitUserAction($userInput)) //You would also need to create that yourself.
        {
            $route->createActionMessage($user::succesMessage("No errors, our form is submitted")); //And a action message to be displayed after the user gets headed.
            $route->headTo("mafia_home"); //As i wil mention below this is important the heading part. (the session PREV_ROUTE wil not be saved on any form submit for security reasons too. There's no way to go to a previous route that submits a form)
            exit(0)://After heading always exit, exit does not execute any other code in the script: ex twig rendering. (which can slow down the heading process)
        }
        else
        {
            $route->createActionMessage($user::errorMessage("Oops, form was not submitted due to errors")); //And a action message to be displayed after the user gets headed.
            $route->headTo("mafia_home"); //As i wil mention below this is important the heading part. (the session PREV_ROUTE wil not be saved on any form submit for security reasons too. There's no way to go to a previous route that submits a form)
            exit(0)://After heading always exit, exit does not execute any other code in the script: ex twig rendering. (which can slow down the heading process)
        }
    }
}

/** Just always do that when you have a form on that controller, it generates a action message to be shown to the user and gets deactivated automaticly when seen. **/
$message = $route->setActionMessage();
$twigVars = array('langs' => $langs, 'security_token' => $security->getToken(), 'message' => $message, 'routing' => $route);

echo $twig->render('/src/Views/index.twig',$twigVars);
```

And this is our controller, it has some incompleted code view sided to be initialised in the controller as you've guesed the langs variable.
Also everything should work fine except for the submitUserAction function that doesn't exsist yet.
It is important to head the user to the same or another url after any action either valid or invalid, this is to avoid spam submitting forms.
And with the exit tag we make sure the script stops immediatly after heading the user, this to avoid saving the previous route also for security reasons.
And of course you can find yourself a way to simplify this process, like handling the action messages and heading also in the model however you like.

If you however forget to apply these security measures your application can be vulnerable for these web hacking technologies.

Here is a complete package in zip format starting from the start-off to step 6. (Username search and other final step's and updates not included)
I have made this in about 15 minutes following this tutorial till it was a working pattern both localy and online, you can [download it here](http://mafiasource.nl/web/downloads/Package.zip).

Thank you for reading this tutorial!
Remember that you now have to power to contain your whole code:
- If you know whats wrong you now know how to fix it and where to fix it.
- No more messy one script editting since it can bug up the rest of your application.
- Logic handling with classes and objects. (Java alike)
- You can now use the same functions code everywhere you want instead of copy pasting / where eventualy you get bugs too because of editting one and forgetting the other... (Class functions ex: UserService.php)

Excuse me for any misspelling.
Is there something wrong with this tutorial or do you need help? Please message me.



Kind regards
Michael