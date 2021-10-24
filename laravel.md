/*
 * URL Generation
 * Routing
 * Controller
 * Request
 * Response
 * Session
 * Authentication
 * Authorization
 * Validation
 * Database Migrations
 * Eloquent
 * Relation
 * Query Builder
 * Pagination
 * File Storage
 * Blade
 * Mail
 * Notification
 * Event
 * Queue
 * Broadcasting
 * Console
 * Task Scheduling
 * Service Container
 * Error
 */

※blade debugには下記をbladeに挿入
```
<?php xdebug_break(); ?>
```

## URL Generation
```
echo url("/posts/{$post->id}");
// http://example.com/posts/1

// Get the current URL without the query string...
echo url()->current();
// Get the current URL including the query string...
echo url()->full();
// Get the full URL for the previous request...
echo url()->previous();

echo route('post.show', ['post' => 1]);
// http://example.com/post/1
// Any additional array elements that do not correspond to the route's 
// definition parameters will be added to the URL's query string:
echo route('post.show', ['post' => 1, 'search' => 'rocket']);
// http://example.com/post/1?search=rocket

/* Laravel allows you to easily create "signed" URLs to named routes. 
These URLs have a "signature" hash appended to the query string which 
allows Laravel to verify that the URL has not been modified since it was created. */

return URL::signedRoute('unsubscribe', ['user' => 1]);
// generate a temporary signed route URL that expires after a specified amount of time
return URL::temporarySignedRoute(
    'unsubscribe', now()->addMinutes(30), ['user' => 1]
);
// Validating Signed Route Requests
Route::get('/unsubscribe/{user}', function (Request $request) {
    if (! $request->hasValidSignature()) {
        abort(401);
    }

    // ...
})->name('unsubscribe');

// URLs For Controller Actions
$url = action([HomeController::class, 'index']);
$url = action([UserController::class, 'profile'], ['id' => 1]);
```

## Routing
/* The routes/web.php file defines routes that are for your web interface. 
These routes are assigned the web middleware group, which provides features 
like session state and CSRF protection. The routes in routes/api.php are 
stateless and are assigned the api middleware group.*/

use App\Http\Controllers\UserController;
Route::get('/user', [UserController::class, 'index']);

/* register a route that responds to multiple HTTP verbs. You may do so using the match method. 
Or, you may even register a route that responds to all HTTP verbs using the any method*/

Route::match(['get', 'post'], '/', function () {
    //
});

Route::any('/', function () {
    //
});

/* POST, PUT, or DELETE routes that are defined in the web routes file should include a CSRF token field.*/

/* Redirect Routes
If you are defining a route that redirects to another URI, you may use the Route::redirect method. 
This method provides a convenient shortcut so that you do not have to define a full route or controller for performing a simple redirect*/

Route::redirect('/here', '/there');

/* By default, Route::redirect returns a 302 status code. You may customize the status code using the optional third parameter*/

Route::redirect('/here', '/there', 301);

/* You may use the Route::permanentRedirect method to return a 301 status code*/

Route::permanentRedirect('/here', '/there');

/* View Routes
this method provides a simple shortcut so that you do not have to define a full route or controller.*/

Route::view('/welcome', 'welcome');
Route::view('/welcome', 'welcome', ['name' => 'Taylor']);

// Route Parameters
Route::get('user/{id}', function ($id) {
    return 'User '.$id;
});

Route::get('posts/{post}/comments/{comment}', function ($postId, $commentId) {
    //
});

// not contain a - character. Instead of using the - character, use an underscore (_).

/* Optional Parameters
Make sure to give the route's corresponding variable a default value*/
Route::get('user/{name?}', function ($name = null) {
    return $name;
});

Route::get('user/{name?}', function ($name = 'John') {
    return $name;
});

// Regular Expression Constraints
Route::get('user/{name}', function ($name) {
    //
})->where('name', '[A-Za-z]+');

Route::get('user/{id}', function ($id) {
    //
})->where('id', '[0-9]+');

Route::get('user/{id}/{name}', function ($id, $name) {
    //
})->where(['id' => '[0-9]+', 'name' => '[a-z]+']);
// ->whereNumber('id')->whereAlpha('name');
// ->whereAlphaNumeric  ->whereUuid

/* Encoded Forward Slashes
The Laravel routing component allows all characters except /. 
You must explicitly allow / to be part of your placeholder using a where condition regular expression*/

Route::get('search/{search}', function ($search) {
    return $search;
})->where('search', '.*');

// Encoded forward slashes are only supported within the last route segment.

// Named Routes
Route::get('user/profile', 'UserProfileController@show')->name('profile');

// Generating URLs...
$url = route('profile');

// Generating Redirects...
return redirect()->route('profile');

// Route Groups
Route::middleware(['first', 'second'])->group(function () {
    Route::get('/', function () {
        // Uses first & second Middleware
    });

    Route::get('user/profile', function () {
        // Uses first & second Middleware
    });
});

Route::namespace('Admin')->group(function () {
    // Controllers Within The "App\Http\Controllers\Admin" Namespace
});

/* by default, the RouteServiceProvider includes your route files within a namespace group, 
allowing you to register controller routes without specifying the full  App\Http\Controllers
namespace prefix. So, you only need to specify the portion of the namespace that comes after 
the base App\Http\Controllers namespace. */

Route::domain('{account}.myapp.com')->group(function () {
    Route::get('user/{id}', function ($account, $id) {
        //
    });
});

/* In order to ensure your sub-domain routes are reachable, you should register sub-domain routes 
before registering root domain routes. This will prevent root domain routes from overwriting 
sub-domain routes which have the same URI path. */

Route::prefix('admin')->group(function () {
    Route::get('users', function () {
        // Matches The "/admin/users" URL
    });
});

Route::name('admin.')->group(function () {
    Route::get('users', function () {
        // Route assigned name "admin.users"...
    })->name('users');
});

/* Fallback Routes
define a route that will be executed when no other route matches the incoming request*/

Route::fallback(function () {
    //
});
//The fallback route should always be the last route registered by your application.

// Accessing The Current Route
$route = Route::current();
$name = Route::currentRouteName();
$action = Route::currentRouteAction();

// Route Model Binding
/* If a matching model instance is not found in the database, a 404 HTTP response will automatically be generated.*/

/***** Controller *****/
// middleware
class UserController extends Controller
{
    /**
     * Instantiate a new controller instance.
     *
     * @return void
     */
    public function __construct()
    {
        $this->middleware('auth');
        $this->middleware('log')->only('index');
        $this->middleware('subscribed')->except('store');
    }

    // Controllers also allow you to register middleware using a Closure.
    $this->middleware(function ($request, $next) {
        // ...
        return $next($request);
    });
}

// resource controller
php artisan make:controller PhotoController --resource

// type-hint a model instance
php artisan make:controller PhotoController --resource --model=Photo
Route::resource('photos', 'PhotoController');
Route::resources([
    'photos' => 'PhotoController',
    'posts' => 'PostController'
]);
Route::resource('photos', 'PhotoController')->only([
    'index', 'show'
]);
Route::resource('photos', 'PhotoController')->except([
    'create', 'store', 'update', 'destroy'
]);

// API resource
Route::apiResource('photos', 'PhotoController');
php artisan make:controller API/PhotoController --api


## Request
```
// http://domain.com/foo/bar, the path method will return foo/bar
$request->path();
// verify that the incoming request path matches a given pattern
// 複数OK
if ($request->is('admin/*')) {
    //
}
// Without Query String...
$url = $request->url();
// With Query String...
$url = $request->fullUrl();

// method
$method = $request->method();
if ($request->isMethod('post')) {
    //
}

/* By default, Laravel includes the TrimStrings and ConvertEmptyStringsToNull middleware 
in your application's global middleware stack. These middleware will automatically trim all incoming string fields on the request, 
as well as convert any empty string fields to null */

$input = $request->all(); // may same with $request->input();
// default value 'Sally'
$name = $request->input('name', 'Sally');

// When working with forms that contain array inputs, use "dot" notation to access the arrays:
$name = $request->input('products.0.name');
$names = $request->input('products.*.name');

/* While the input method retrieves values from entire request payload (including the query string), 
the query method will only retrieve values from the query string */
$name = $request->query('name');
$name = $request->name; // dynamic properties

/* When using dynamic properties, Laravel will first look for the parameter's value in the request payload. 
If it is not present, Laravel will search for the field in the route parameters */
if ($request->has('name')) {
    //
}

// If you would like to determine if a value is present on the request and is not empty, you may use the filled method:
if ($request->filled('name')) {
    //
}

// Retrieving Old Input
$username = $request->old('username');
/*
<input type="text" name="username" value="{{ old('username') }}">
*/

$request->file('file')->getSize();
```

/***** Response *****/
// Redirecting With Flashed Session Data
return redirect('dashboard')->with('status', 'Profile updated!');
// display the flashed message from the session.
@if (session('status'))
    <div class="alert alert-success">
        {{ session('status') }}
    </div>
@endif

// JSON Response
// The json method will automatically set the Content-Type header to application/json, 
// as well as convert the given array to JSON using the json_encode PHP function:
return response()->json([
    'name' => 'Abigail',
    'state' => 'CA'
]);

// File downloads
return response()->download($pathToFile);
return response()->download($pathToFile, $name, $headers);
return response()->download($pathToFile)->deleteFileAfterSend();


## Session
```
// You may also use the global session PHP function to retrieve and store data in the session  
// Retrieve a piece of data from the session...  
$value = session('key');

// Specifying a default value...  
$value = session('key', 'default');

// Store a piece of data in the session...  
session(['key' => 'value']);

$value = $request->session()->get('key');
$value = $request->session()->get('key', 'default');
$value = $request->session()->get('key', function () {
    return 'default';
});
$request->session()->put('key', 'value');
// The push method may be used to push a new value onto a session value that is an array
$request->session()->push('user.teams', 'developers');
// The pull method will retrieve and delete an item from the session
$value = $request->session()->pull('key', 'default');

$data = $request->session()->all();
// The has method returns true if the item is present and is not null
if ($request->session()->has('users')) {
    //
}
// The exists method returns true if the item is present even if its value is null
if ($request->session()->exists('users')) {
    //
}

// Forget a single key...
$request->session()->forget('key');
// Forget multiple keys...
$request->session()->forget(['key1', 'key2']);
// remove all data from the session
$request->session()->flush();

// Flash Data
$request->session()->flash('status', 'Task was successful!');
Session::flash('status', 'Task was successful!');
// keep the flash data for an additional request
$request->session()->reflash();
$request->session()->keep(['username', 'email']);
```

/***** Authentication *****/
1) When using a web browser, a user will provide their username and password via a login form. 
2) If these credentials are correct, the application will store information about the authenticated 
user in the user's session. 
3) A cookie issued to the browser contains the session ID so that subsequent requests to the application 
can associate the user with the correct session.
4) After the session cookie is received, the application will retrieve the session data based on the session ID, 
5) note that the authentication information has been stored in the session, and will consider the user as "authenticated".

// access the authenticated user
use Illuminate\Support\Facades\Auth;
// Get the currently authenticated user...
$user = Auth::user();
// Get the currently authenticated user's ID...
$id = Auth::id();

// returns an instance of the authenticated user
$request->user()

// loginかどうか
if (Auth::check()) {
    // The user is logged in...
}
// determine if the user was authenticated using the "remember me" cookie
if (Auth::viaRemember()) {
    //
}

/***** Authorization *****/
Gates are most applicable to actions which are not related to any model or resource, such as viewing an administrator dashboard. 
In contrast, policies should be used when you wish to authorize an action for a particular model or resource.

## Validation
```
$validatedData = $request->validate([
    'title' => ['required', 'unique:posts', 'max:255'],
    'body' => ['required'],
]);

public function rules()
{
    return [
        'scene.name'   => 'required|max:255',
        'scene.parent' => [
            'nullable',
            Rule::exists('scenes', 'id')->where(function ($query) {
                $query->where('deleted_at', null);
            })
        ],
        'scene.slug'   => 'max:16',
        'scene.note'   => 'max:65535',
    ];
}

/**
 * Prepare the data for validation.
 *
 * @return void
 */
protected function prepareForValidation()
{
    $this->data = $this->input('product');
    $dataToValid['product'] = $this->input('product');
    $dataToValid['product']['introduction'] = strip_tags($this->input('product.introduction'));
    $this->merge($dataToValid);
}

/* The incoming form request is validated before the controller method is called, 
meaning you do not need to clutter your controller with any validation logic */
public function store(StoreBlogPost $request)
{
    // The incoming request is valid...

    // Retrieve the validated input data...
    $validated = $request->validated();
}

// Manually Creating Validators
$validator = Validator::make($request->all(), [
    'title' => 'required|unique:posts|max:255',
    'body' => 'required',
]);

if ($validator->fails()) {
    return redirect('post/create')
                ->withErrors($validator)
                ->withInput();  // old('input_name')で値を取得
}

// validated inputを取得
$validatedData = $validator->validated();

// After Validation Hook
/* The validator also allows you to attach callbacks to be run after validation is completed. 
This allows you to easily perform further validation and even add more error messages to the 
message collection. To get started, use the after method on a validator instance */
$validator = Validator::make(...);

$validator->after(function ($validator) {
    if ($this->somethingElseIsInvalid()) {
        $validator->errors()->add('field', 'Something is wrong with this field!');
    }
});

/**
 * Configure the validator instance.
 *
 * @param  \Illuminate\Validation\Validator  $validator
 * @return void
 */
public function withValidator($validator)
{
    $validator->after(function ($validator) {
        if ($this->somethingElseIsInvalid()) {
            $validator->errors()->add('field', 'Something is wrong with this field!');
        }
    });
}

if ($validator->fails()) {
    //
}

/* If you would like to create a validator instance manually but still take advantage of the automatic redirection
offered by the requests's validate method, you may call the validate method on an existing validator instance */
Validator::make($request->all(), [
    'title' => 'required|unique:posts|max:255',
    'body' => 'required',
])->validate();


/* :attribute placeholder will be replaced by the actual name of the field under validation. 
You may also utilize other placeholders in validation messages */
$messages = [
    'same'    => 'The :attribute and :other must match.',
    'size'    => 'The :attribute must be exactly :size.',
    'between' => 'The :attribute value :input is not between :min - :max.',
    'in'      => 'The :attribute must be one of the following types: :values',
];

// force validation error
throw new ValidationException($validator);
```

/***** Database Migrations *****/
$table->string('name', 100); // VARCHAR equivalent column with a length.
->nullable()->comment('コメント)


## Eloquent
```
// get DB columns name
Schema::getColumnListing($table);
// Each database table has a corresponding "Model" which is used to interact with that table.

php artisan make:model Flight --migration
php artisan make:model Flight -m

protected $table = 'my_flights';
protected $primaryKey = 'flight_id';
public $incrementing = false;
protected $keyType = 'string';

// By default, Eloquent expects created_at and updated_at columns to exist on your tables.

public $timestamps = false;

/* If you need to customize the format of your timestamps, set the $dateFormat property on your model. 
This property determines how date attributes are stored in the database */

protected $dateFormat = 'U';
const CREATED_AT = 'creation_date';
const UPDATED_AT = 'last_update';

// Default Attribute Values
protected $attributes = [
        'delayed' => false,
    ];

App\Flight::all();
$flights = App\Flight::find([1, 2, 3]);
$flights = App\Flight::where('active', 1)
               ->orderBy('name', 'desc')
               ->take(10)
               ->get();
$flight = App\Flight::where('active', 1)->first();
// Not Found Exceptions
$model = App\Flight::findOrFail(1);
$model = App\Flight::where('legs', '>', 100)->firstOrFail();

/* If the exception is not caught, a 404 HTTP response is automatically sent back to the user. 
It is not necessary to write explicit checks to return 404 responses when using these methods */

// with関数を用いて子テーブルから一覧を取得する
$order = Order::with('items')->findOrFail($id);

/* Retrieving Aggregates
You may also use the count, sum, max, and other aggregate methods provided by the query builder. 
These methods return the appropriate scalar value instead of a full model instance */
$count = App\Flight::where('active', 1)->count();
$max = App\Flight::where('active', 1)->max('price');

// Inserts
$flight = new Flight;
$flight->name = $request->name;
$flight->save();

// Updates
$flight = App\Flight::find(1);
$flight->name = 'New Flight Name';
$flight->save();

App\Flight::where('active', 1)
          ->where('destination', 'San Diego')
          ->update(['delayed' => 1]);

/* Mass Assignment
You may also use the create method to save a new model in a single line. 
before doing so, you will need to specify either a fillable or guarded attribute on the model, 
as all Eloquent models protect against mass-assignment by default */
protected $fillable = ['name'];
$flight = App\Flight::create(['name' => 'Flight 10']);
// If you already have a model instance, you may use the fill method to populate it with an array of attributes:
$flight->fill(['name' => 'Flight 22']);

protected $guarded = ['price'];
protected $guarded = [];
// you should use either  $fillable or $guarded - not both. 

// If there's a flight from Oakland to San Diego, set the price to $99.
// If no matching model exists, create one.
$flight = App\Flight::updateOrCreate(
    ['departure' => 'Oakland', 'destination' => 'San Diego'],
    ['price' => 99]
);

// Deleting Models
$flight = App\Flight::find(1);
$flight->delete();

App\Flight::destroy(1);
App\Flight::destroy(1, 2, 3);
App\Flight::destroy([1, 2, 3]);
App\Flight::destroy(collect([1, 2, 3]));

$deletedRows = App\Flight::where('active', 0)->delete();

// Local scopes
public function scopePopular($query)
{
    return $query->where('votes', '>', 100);
}
// Once the scope has been defined, you may call the scope methods when querying the model
$users = App\User::popular()->active()->orderBy('created_at')->get();

// accessor
// The accessor will automatically be called by Eloquent when attempting to retrieve the value of the first_name attribute:
class User extends Model
{
    /**
     * Get the user's first name.
     *
     * @param  string  $value
     * @return string
     */
    public function getFirstNameAttribute($value)
    {
        return ucfirst($value); // もともとfirst_nameコラムが必要
    }
}

$user = App\User::find(1);
$firstName = $user->first_name;

// return new, computed values from existing attributes
public function getFullNameAttribute()
{
    return "{$this->first_name} {$this->last_name}";
}

// mutator
class User extends Model
{
    /**
     * Set the user's first name.
     *
     * @param  string  $value
     * @return void
     */
    public function setFirstNameAttribute($value)
    {
        $this->attributes['first_name'] = strtolower($value);
    }
}

$user = App\User::find(1);
$user->first_name = 'Sally';

/* By default, Eloquent will convert the created_at and updated_at columns to instances of Carbon, 
which extends the PHP DateTime class and provides an assortment of helpful methods. You may add 
additional date attributes by setting the $dates property of your model */
class User extends Model
{
    /**
     * The attributes that should be mutated to dates.
     *
     * @var array
     */
    protected $dates = [
        'seen_at',
    ];
}

// soft delete
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletes;

class Flight extends Model
{
    use SoftDeletes;
}

Schema::table('flights', function (Blueprint $table) {
    $table->softDeletes();
});

// To determine if a given model instance has been soft deleted
if ($flight->trashed()) {
    //
}

// Including Soft Deleted Models
withTrashed()
// Retrieving Only Soft Deleted Models
onlyTrashed()
// Restoring Soft Deleted Models
App\Flight::withTrashed()
        ->where('airline_id', 1)
        ->restore();
// Permanently Deleting Models
// Force deleting a single model instance...
$flight->forceDelete();
// Force deleting all related models...
$flight->history()->forceDelete();
```

/***** Relation *****/
class User extends Model
{
    /**
     * Get the phone record associated with the user.
     */
    public function phone()
    {
        return $this->hasOne('App\Phone');
    }
}

/* one to one
hasOne/belongsTo

one to many
hasMany/belongsTo */

/* many to many
belongsToMany/belongsToMany */
// 中間テーブル名指定できる
return $this->belongsToMany('App\Role', 'role_user', 'user_id', 'role_id');
$shop = Shop::find($shop_id);
$shop->products()->attach($product_id);
$shop->products()->detach($product_id);

// we may access the intermediate table using the pivot attribute on the models:
foreach ($user->roles as $role) {
    echo $role->pivot->created_at;
}
/* Notice that each Role model we retrieve is automatically assigned a PIVOT attribute. 
This attribute contains a model representing the intermediate table, and may be used like any other Eloquent model */

// Filtering Relationships Via Intermediate Table Columns
return $this->belongsToMany('App\Role')->wherePivot('approved', 1);
return $this->belongsToMany('App\Role')->wherePivotIn('priority', [1, 2]);

// Inserting & Updating Related Models
// setting the post_id attribute on the Comment
$comment = new App\Comment(['message' => 'A new comment.']);
$post = App\Post::find(1);
$post->comments()->save($comment);
$post->comments()->saveMany([
    new App\Comment(['message' => 'A new comment.']),
    new App\Comment(['message' => 'Another comment.']),
]);

$post = App\Post::find(1);
$post->comments[0]->message = 'Message';
$post->comments[0]->author->name = 'Author Name';
$post->push();

// the difference between save and create is that save accepts a full Eloquent model instance while create accepts a plain PHP array:
$post = App\Post::find(1);
$comment = $post->comments()->create([
    'message' => 'A new comment.',
]);
$post->comments()->createMany([
    [
        'message' => 'A new comment.',
    ],
    [
        'message' => 'Another new comment.',
    ],
]);

// Belongs To Relationships
// When updating a belongsTo relationship, you may use the associate method. This method will set the foreign key on the child model:
$account = App\Account::find(10);
$user->account()->associate($account);
$user->save();

$user->account()->dissociate();
$user->save();

// Many To Many Relationships
$user = App\User::find(1);
$user->roles()->attach($roleId);

// When attaching a relationship to a model, you may also pass an array of additional data to be inserted into the intermediate table:
$user->roles()->attach($roleId, ['expires' => $expires]);

$user->roles()->detach($roleId);
// Detach all roles from the user...
$user->roles()->detach();

// When working with a many-to-many relationship, the save method accepts an array of additional intermediate table attributes as its second argument:
App\User::find(1)->roles()->save($role, ['expires' => $expires]);

// updateExistingPivot method. This method accepts the pivot record foreign key and an array of attributes to update:

$user = App\User::find(1);
$user->roles()->updateExistingPivot($roleId, $attributes);


/***** Query Builder *****/
// Query BuilderのSQL確認方法

$builder->toSql();
$builder->getBindings();

/* The Laravel query builder uses PDO parameter binding to protect your application against SQL injection attacks. 
There is no need to clean strings being passed as bindings */

// extract a single value
$email = DB::table('users')->where('name', 'John')->value('email');

// Retrieving A List Of Column Values
$roles = DB::table('roles')->pluck('title', 'name');
foreach ($roles as $name => $title) {
    echo $title;
}

// aggregate methods
->count()/max('price')/min('price')/avg('price')/sum('price')
->exists()/doesntExist()

// Select Clause
$users = DB::table('users')->select('name', 'email as user_email')->get();
->distinct()

// add a column to its existing select clause
$query = DB::table('users')->select('name');
$users = $query->addSelect('age')->get();

// Raw Expressions
$users = DB::table('users')
                     ->select(DB::raw('count(*) as user_count, status'))
                     ->where('status', '<>', 1)
                     ->groupBy('status')
                     ->get();
/*
selectRaw/whereRaw / orWhereRaw/havingRaw / orHavingRaw/orderByRaw
*/

// Where Clauses
$users = DB::table('users')->where([
    ['status', '=', '1'],
    ['subscribed', '<>', '1'],
])->get();

->where('votes', '>', 100)
->orWhere('name', 'John')

// and where中の or where
$query->where(function($query) use($orQuery) {
    $query->orWhere('column', $orQuery);
});

// whereNotXxxx/orWhereXxxx
->whereBetween('votes', [1, 100])
->whereIn('id', [1, 2, 3])
->whereNull('updated_at')
->whereDate('created_at', '2016-12-31')
->whereMonth('created_at', '12')
->whereDay('created_at', '31')
->whereYear('created_at', '2016')
->whereTime('created_at', '=', '11:20:45')

// The whereColumn method may be used to verify that two columns are equal:
->whereColumn('first_name', 'last_name')
// You may also pass a comparison operator to the method:
->whereColumn('updated_at', '>', 'created_at')

// Parameter Grouping
DB::table('users')
            ->where('name', '=', 'John')
            ->where(function ($query) {
                $query->where('votes', '>', 100)
                      ->orWhere('title', '=', 'Admin');
            })
            ->get();
// The example above will produce the following SQL:
// select * from users where name = 'John' and (votes > 100 or title = 'Admin')

// order by
->orderBy('name', 'desc')
->latest ()/ oldest()
// By default, result will be ordered by the created_at column.

// groupBy/having/skip/take/offset/limit

// Conditional Clauses
/* The when method only executes the given Closure when the first parameter is true. 
If the first parameter is false, the Closure will not be executed */
$role = $request->input('role');

$users = DB::table('users')
                ->when($role, function ($query, $role) {
                    return $query->where('role_id', $role);
                })
                ->get();

// Insert
DB::table('users')->insert([
    ['email' => 'taylor@example.com', 'votes' => 0],
    ['email' => 'dayle@example.com', 'votes' => 0]
]);

$id = DB::table('users')->insertGetId(
    ['email' => 'john@example.com', 'votes' => 0]
);

// Update
DB::table('users')
    ->where('id', 1)
    ->update(['votes' => 1]);

/* The updateOrInsert method will first attempt to locate a matching database record using the 
first argument's column and value pairs. If the record exists, it will be updated with the values 
in the second argument. If the record can not be found, a new record will be inserted with the 
merged attributes of both arguments */
DB::table('users')
    ->updateOrInsert(
        ['email' => 'john@example.com', 'name' => 'John'],
        ['votes' => '2']
    );

// Delete
DB::table('users')->delete();
DB::table('users')->where('votes', '>', 100)->delete();
DB::table('users')->truncate();

// Join
$users = DB::table('users')
            ->join('contacts', 'users.id', '=', 'contacts.user_id')
            ->join('orders', 'users.id', '=', 'orders.user_id')
            ->select('users.*', 'contacts.phone', 'orders.price')
            ->get();


/***** Relation *****/
class User extends Model
{
    /**
    * Get the phone record associated with the user.
    */
    public function phone()
    {
        return $this->hasOne('App\Phone');
    }
}

// one to one
hasOne/belongsTo
// one to many
hasMany/belongsTo
// many to many
belongsToMany/belongsToMany

$shop = Shop::find($shop_id);
$shop->products()->attach($product_id); //追加
$shop->products()->detach($product_id); //削除

// we may access the intermediate table using the pivot attribute on the models
foreach ($user->roles as $role) {
    echo $role->pivot->created_at;
}
/* Notice that each Role model we retrieve is automatically assigned a pivot attribute. 
This attribute contains a model representing the intermediate table, and may be used like any other Eloquent model */

// Filtering Relationships Via Intermediate Table Columns
return $this->belongsToMany('App\Role')->wherePivot('approved', 1);
return $this->belongsToMany('App\Role')->wherePivotIn('priority', [1, 2]);

/* Inserting & Updating Related Models
setting the post_id attribute on the Comment */
$comment = new App\Comment(['message' => 'A new comment.']);
$post = App\Post::find(1);
$post->comments()->save($comment);
$post->comments()->saveMany([
    new App\Comment(['message' => 'A new comment.']),
    new App\Comment(['message' => 'Another comment.']),
]);

$post = App\Post::find(1);
$post->comments[0]->message = 'Message';
$post->comments[0]->author->name = 'Author Name';
$post->push();

// the difference between save and create is that save accepts a full Eloquent model instance while create accepts a plain PHP array
$post = App\Post::find(1);
$comment = $post->comments()->create([
    'message' => 'A new comment.',
]);

$post->comments()->createMany([
    [
        'message' => 'A new comment.',
    ],
    [
        'message' => 'Another new comment.',
    ],
]);

/* Belongs To Relationships
When updating a belongsTo relationship, you may use the associate method. 
This method will set the foreign key on the child model */
$account = App\Account::find(10);
$user->account()->associate($account);
$user->save();

$user->account()->dissociate();
$user->save();

// Many To Many Relationships
$user = App\User::find(1);
$user->roles()->attach($roleId);

// When attaching a relationship to a model, you may also pass an array of additional data to be inserted into the intermediate table
$user->roles()->attach($roleId, ['expires' => $expires]);
$user->roles()->detach($roleId);

// Detach all roles from the user...
$user->roles()->detach();

// When working with a many-to-many relationship, the save method accepts an array of additional intermediate table attributes as its second argument
App\User::find(1)->roles()->save($role, ['expires' => $expires]);

// updateExistingPivot method. This method accepts the pivot record foreign key and an array of attributes to update
$user = App\User::find(1);
$user->roles()->updateExistingPivot($roleId, $attributes);

/* The sync method accepts an array of IDs to place on the intermediate table. 
Any IDs that are not in the given array will be removed from the intermediate table. 
So, after this operation is complete, only the IDs in the given array will exist in the intermediate table */
$user->roles()->sync([1, 2, 3]);

// If you do not want to detach existing IDs, you may use the syncWithoutDetaching method:
$user->roles()->syncWithoutDetaching([1, 2, 3]);


/***** Pagination *****/
/* Laravel's paginator is integrated with the query builder and Eloquent ORM.
By default, the current page is detected by the value of the page query string 
argument on the HTTP request. This value is automatically detected by Laravel, 
and is also automatically inserted into links generated by the paginator. */
$users = DB::table('users')->paginate(15);
$users = App\User::paginate(15);
$users = User::where('votes', '>', 100)->paginate(15);

/* If you only need to display simple "Next" and "Previous" links in your pagination view, 
you may use the simplePaginate method to perform a more efficient query. This is very useful 
for large datasets when you do not need to display a link for each page number when rendering 
your view */
$users = DB::table('users')->simplePaginate(15);
$users = User::where('votes', '>', 100)->simplePaginate(15);

// Displaying Pagination Results
/* When calling the paginate method, you will receive an instance of Illuminate\Pagination\LengthAwarePaginator. 
When calling the simplePaginate method, you will receive an instance of Illuminate\Pagination\Paginator.
the paginator instances are iterators and may be looped as an array. */
<div class="container">
    @foreach ($users as $user)
        {{ $user->name }}
    @endforeach
</div>

{{ $users->links() }}

// Appending To Pagination Links
{{ $users->appends(['sort' => 'votes'])->links() }} // append sort=votes to each pagination link
{{ $users->fragment('foo')->links() }} // to append #foo to the end of each pagination link
// Adjusting The Pagination Link Window
{{ $users->onEachSide(5)->links() }}

// Customizing The Pagination View
{{ $paginator->links('view.name') }}
// Passing data to the view...
{{ $paginator->links('view.name', ['foo' => 'bar']) }}


/***** File Storage *****/
/* The public disk is intended for files that are going to be publicly accessible. 
By default, the public disk uses the local driver and stores these files in storage/app/public. 
To make them accessible from the web, you should create a symbolic link from public/storage to storage/app/public */
// create the symbolic link
php artisan storage:link

/* You may use the url method to get the URL for the given file. 
If you are using the local driver, this will typically just prepend /storage 
to the given path and return a relative URL to the file */
$url = Storage::url('file.jpg');

// File Metadata
$size = Storage::size('file.jpg');
$time = Storage::lastModified('file.jpg');

// Storing Files
Storage::put('file.jpg', $contents);

// Copying & Moving & Delete Files
Storage::copy('old/file.jpg', 'new/file.jpg');
Storage::move('old/file.jpg', 'new/file.jpg');
Storage::delete('file.jpg');
Storage::delete(['file.jpg', 'file2.jpg']);


/***** Blade *****/
<!-- resources/views/layouts/app.blade.php -->
<html>
    <head>
        <title>App Name - @yield('title')</title>
    </head>
    <body>
        @section('sidebar')
            This is the master sidebar.
        @show

        <div class="container">
            @yield('content')
        </div>
    </body>
</html>

<!-- resources/views/child.blade.php -->
@extends('layouts.app')

@section('title', 'Page Title')

@section('sidebar')
    @parent

    <p>This is appended to the master sidebar.</p>
@endsection

@section('content')
    <p>This is my body content.</p>
@endsection

@extends
@section
@show:define and immediately yield the section
@yield:display the contents of a given section
@parent
@component
@slot
@inculde, @includeIf, @includeWhen, @includeFirst

Hello, @{{ name }}.
/* In this example, the @ symbol will be removed by Blade; however, {{ name }} expression will remain untouched by the Blade engine,
 allowing it to instead be rendered by your JavaScript framework */

@verbatim
    <div class="container">
        Hello, {{ name }}.
    </div>
@endverbatim

@if, @elseif, @else

@unless

@isset, @empty

@auth, @guest

@switch, @case, @break, @default

@for, @foreach, @forelse/@empty, @while
@continue, @break

@php

@csrf, @method

@error directive may be used to quickly check if validation error messages exist for a given attribute. Within an @error directive, you may echo the $message variable to display the error message:
<input id="title" type="text" class="@error('title') is-invalid @enderror">

@error('title')
    <div class="alert alert-danger">{{ $message }}</div>
@enderror

You may combine loops and includes into one line with Blade's @each directive:
@each('view.name', $jobs, 'job')
@each('view.name', $jobs, 'job', 'view.empty')

@inject directive may be used to retrieve a service from the Laravel service container.
@inject('metrics', 'App\Services\MetricsService')
<div>
    Monthly Revenue: {{ $metrics->monthlyRevenue() }}.
</div>

laravel7以降、componentへ変数を渡す方法
1)slot
<x-slot name="header">
    // $headerの内容
</x-slot>
2)dependency injection
// component's class
public $header;
public function __construct($header)
{
    $this->header = $header;
}
// using component
<x-app-layout header="$headerの内容">
</x-app-layout>

/***** Mail *****/
each type of email sent by your application is represented as a "mailable" class. These classes are stored in the app/Mail directory.

php artisan make:mail OrderShipped
public function build()
{
    return $this->from('example@example.com')
                ->subject('title')
                ->view('emails.orders.shipped');
}

Mail::to($request->user())
    ->cc($moreUsers)
    ->bcc($evenMoreUsers)
    ->send(new OrderShipped($order)); // or queue by ->queue(new OrderShipped($order))

// specify the connection and queue name for the message
$message = (new OrderShipped($order))
                ->onConnection('sqs')
                ->onQueue('emails');

Mail::to($request->user())
    ->cc($moreUsers)
    ->bcc($evenMoreUsers)
    ->queue($message);

## Notification
```
php artisan make:notification InvoicePaid
```
Notifications may be sent in two ways: using the notify method of the Notifiable trait or using the Notification facade.  
The Notifiable trait is included on your application's App\Models\User model by default  
```
use Illuminate\Support\Facades\Notification;
Notification::send($users, new InvoicePaid($invoice));
```

## Event
Laravel's events provide a simple observer implementation, 
allowing you to subscribe and listen for various events that occur in your application. 
Event classes are typically stored in the app/Events directory, 
while their listeners are stored in app/Listeners. 
Events serve as a great way to decouple various aspects of your application, 
since a single event can have multiple listeners that do not depend on each other.

The EventServiceProvider included with your Laravel application 
provides a convenient place to register all of your application's event listeners. 

php artisan event:generate
This command will generate any events or listeners that are listed in your EventServiceProvider. 
Events and listeners that already exist will be left untouched

Alternatively, you may use the make:event and make:listener Artisan commands to generate individual events and listeners:

php artisan make:event PodcastProcessed
php artisan make:listener SendPodcastNotification --event=PodcastProcessed

An event class is a data container which holds the information related to the event.
event class can contain no logic.

Event listeners receive the event instance in their handle method.

// Register Event
1) via the EventServiceProvider $listen array <-- Typically
2) register class or closure based event listeners manually in the boot method of your EventServiceProvider
3) Instead of registering events and listeners manually in the $listen array of the EventServiceProvider, 
you can enable automatic event discovery. When event discovery is enabled, Laravel will automatically find 
and register your events and listeners by scanning your application's Listeners directory. 
In addition, any explicitly defined events listed in the EventServiceProvider will still be registered.
When Laravel finds any listener class method that begins with handle, Laravel will register those methods 
as event listeners for the event that is type-hinted in the method's signature
Event discovery is disabled by default, but you can enable it by overriding the shouldDiscoverEvents method 
of your application's EventServiceProvider

public function shouldDiscoverEvents()
{
    return true;
}

// enent helper
// The event function dispatches the given event to its listeners:
event(new UserRegistered($user));

## Broadcasting
"broadcast" your server-side Laravel events over a WebSocket connection.
Broadcasting your Laravel events allows you to share the same event names and data 
between your server-side Laravel application and your client-side JavaScript application.

## Service Container
// access to the container in service provider
$this->app

// We can register a binding $app in closure is container itself
$this->app->bind('HelpSpot\API', function ($app) {
    return new \HelpSpot\API($app->make('HttpClient'));
});

$this->app->singleton('HelpSpot\API', function ($app) {
    return new \HelpSpot\API($app->make('HttpClient'));
});

// bind an existing object instance into the container 
$api = new \HelpSpot\API(new HttpClient);
$this->app->instance('HelpSpot\API', $api);

$this->app->bind(
    'App\Contracts\EventPusher',
    'App\Services\RedisEventPusher'
);
This statement tells the container that it should inject the RedisEventPusher 
when a class needs an implementation of EventPusher. 
Now we can type-hint the EventPusher interface in a constructor, 
or any other location where dependencies are injected by the service container.

## Error
abort(404);
