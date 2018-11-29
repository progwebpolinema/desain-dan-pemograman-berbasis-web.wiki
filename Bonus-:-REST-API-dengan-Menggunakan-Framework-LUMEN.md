## Tujuan
1. Memahami cara kerja framework PHP Lumen
1. Mengetahui cara membuat REST API sederhana dengan menggunakan framework PHP Lumen

## Prasyarat
1. Database db_barang dari tertemuan minggu ke 10

## Installasi Composer
Sebelum membuat REST API dengan menggunakan Lumen, sebelumnya kita harus menginstall Composer sebagai package manager utama.

### Installasi Composer Pada Windows OS
1. Download versi rilis installer windows dari [https://github.com/composer/windows-setup/releases](https://github.com/composer/windows-setup/releases)
1. Install Composer

### Linux (Debian Based)
Ikut tutorial dari [https://www.digitalocean.com/community/tutorials/how-to-install-and-use-composer-on-ubuntu-18-04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-composer-on-ubuntu-18-04)

### MacOS with Homebrew
1. Install package manager homebrew
1. Buka terminal, ketikkan perintah `brew install composer`

## Installasi Postman
Aplikasi Postman merupakan REST API client yang akan kita gunakan sebagai tool testing REST API yang telah kita buat. Download Postman di [https://www.getpostman.com](https://www.getpostman.com)

## REST API dengan Framework PHP Lumen

### Installasi Lumen
1. Buka cmd/terminal ketikkan perintah berikut `composer create-project laravel/lumen barang`
1. `barang` merupakan project Lumen yang kita buat dengan menggunakan perintah `composer`
1. Selanjutnya, masuk ke direktori `barang` dengan perintah `cd barang`
1. Jalankan build-in web server php dengan perintah `php -S localhost:8000 -t public`
1. Buka browser pada alamat `localhost:8000`

### Aktivasi Library Eloquent dan Facades
Sebelum ketahap selanjutnya, kita perlu mengaktifkan Library Eloquent dan Facades. Eloquent merupakan library object data mapping atau (ORM). Facades merupakan library untuk menghubungkan interface dan service. Keduanya merupakan library dari framework PHP Laravel yang juga diterapkan dalam Lumen. Kedua library tersebut tidak akan kita bahas pada modul ini.

Buka file `bootstrap/app.php`, kemudian uncomment baris `//app->withEloquent` dan `//app-withFacades`. Sehingga kode pada file `bootstrap/app.php` menjadi seperti berikut,
```php
<?php

require_once __DIR__.'/../vendor/autoload.php';

try {
    (new Dotenv\Dotenv(__DIR__.'/../'))->load();
} catch (Dotenv\Exception\InvalidPathException $e) {
    //
}

/*
|--------------------------------------------------------------------------
| Create The Application
|--------------------------------------------------------------------------
|
| Here we will load the environment and create the application instance
| that serves as the central piece of this framework. We'll use this
| application as an "IoC" container and router for this framework.
|
*/

$app = new Laravel\Lumen\Application(
    realpath(__DIR__.'/../')
);

$app->withFacades();

$app->withEloquent();

/*
|--------------------------------------------------------------------------
| Register Container Bindings
|--------------------------------------------------------------------------
|
| Now we will register a few bindings in the service container. We will
| register the exception handler and the console kernel. You may add
| your own bindings here if you like or you can make another file.
|
*/

$app->singleton(
    Illuminate\Contracts\Debug\ExceptionHandler::class,
    App\Exceptions\Handler::class
);

$app->singleton(
    Illuminate\Contracts\Console\Kernel::class,
    App\Console\Kernel::class
);

/*
|--------------------------------------------------------------------------
| Register Middleware
|--------------------------------------------------------------------------
|
| Next, we will register the middleware with the application. These can
| be global middleware that run before and after each request into a
| route or middleware that'll be assigned to some specific routes.
|
*/

// $app->middleware([
//    App\Http\Middleware\ExampleMiddleware::class
// ]);

// $app->routeMiddleware([
//     'auth' => App\Http\Middleware\Authenticate::class,
// ]);

/*
|--------------------------------------------------------------------------
| Register Service Providers
|--------------------------------------------------------------------------
|
| Here we will register all of the application's service providers which
| are used to bind services into the container. Service providers are
| totally optional, so you are not required to uncomment this line.
|
*/

// $app->register(App\Providers\AppServiceProvider::class);
// $app->register(App\Providers\AuthServiceProvider::class);
// $app->register(App\Providers\EventServiceProvider::class);

/*
|--------------------------------------------------------------------------
| Load The Application Routes
|--------------------------------------------------------------------------
|
| Next we will include the routes file so that they can all be added to
| the application. This will provide all of the URLs the application
| can respond to, as well as the controllers that may handle them.
|
*/

$app->router->group([
    'namespace' => 'App\Http\Controllers',
], function ($router) {
    require __DIR__.'/../routes/web.php';
});

return $app;

```

### Membuat Mode Barang
Lumen merupakan framewrok berbasis skema Mode-View-Controller. Oleh karena itu, sebelum mengkases sebuah database, kita harus membuat modelnya terlebih dahulu. Buatlah file `Barang.php` didalam folder `app`, kemudian ketikkan kode dibawah ini,

```php
<?php
namespace App;

use Illuminate\Database\Eloquent\Model;

class Barang extends Model {
    protected $table = 'tb_barang'; //custom table name
    public $timestamps = false; // custom timestamps
    protected $primaryKey = 'id_barang'; //custom id column


    // tb_barang columns
    protected $fillable = [
        'nama_barang', 'harga_barang', 'jml_barang'
    ];

    protected $hidden = [];
}
?>
```

### Membuat Controller Barang
Controller digunakan sebagai logic pemrosesan data pada skema MVC yang akan menghubungkan antara View dan Model. Pada REST API yang kita buat, kita tidak menggunakan View. Namun, controller masih harus dibuat sebagai sarana komunikasi ke Model. Buatlah file `BarangController.php` didalam direktori `app/Http/Controllers`, kemudian ketikkan kode dibawah ini,

```php
<?php
namespace App\Http\Controllers;

use App\Barang;
use Illuminate\Http\Request;

class BarangController extends Controller {

    // Mendapatkan semua data barang -> select
    public function index() {
        $barang = Barang::all();
        return response()->json($barang);
    }

    // Mendapatkan databarang dengan id tertentu -> select where id=
    public function show($id) {
        $barang = Barang::find($id);
        return response()->json($barang);
    }

    // Menambahkan data ke database -> insert into
    public function create(Request $request) {
        $barang = new Barang;

        $barang->nama_barang = $request->nama_barang;
        $barang->harga_barang = $request->harga_barang;
        $barang->jml_barang = $request->jml_barang;
        
        $barang->save();

        return response()->json($barang, 201);
    }

    // Melakukan update data -> update where id=
    public function update(Request $request, $id) { 
        $barang= Barang::findOrFail($id);
        
        $barang->nama_barang = $request->input('nama_barang');
        $barang->harga_barang = $request->input('harga_barang');
        $barang->jml_barang = $request->input('jml_barang');
        $barang->save();

        return response()->json($barang, 200);
    }

    // Menghapus data dari database -> delete from where id=
    public function destroy($id) {
        $barang = Barang::find($id);
        $barang->delete();
        return response()->json('Barang berhasil dihapus', 200);
    }


}
?>
```

### Membuat Routing Path
Routing path merupakan alamat URL yang akan kita gunakan untuk mengakses REST API. Dalam penggunaan sebuah framework, sangat lazim untuk menggunakan routing, termasuk di Lumen. Untuk membuat routing, buka file `web.php` didalam direktori `router/web.php`. Buatlah routing path seperti pada kode dibawah ini,

```php
<?php

/*
|--------------------------------------------------------------------------
| Application Routes
|--------------------------------------------------------------------------
|
| Here is where you can register all of the routes for an application.
| It is a breeze. Simply tell Lumen the URIs it should respond to
| and give it the Closure to call when that URI is requested.
|
*/

$router->get('/', function () use ($router) {
    return $router->app->version();
});

// Routing path for REST API
$router->group(['prefix' => 'api/v1'], function() use($router){
    $router->get('barang',  'BarangController@index');
    $router->get('barang/{id}', 'BarangController@show');
    $router->post('barang', 'BarangController@create');
    $router->put('barang/{id}', 'BarangController@update');
    $router->delete('barang/{id}', 'BarangController@destroy');
});
```

### Seting Konfigurasi Database
Langkah terakhir adalah melakukan konfigurasi ke database. Update file `.env`. Sesuaikan dengan konfigurasi database yang Anda punya.

```text
APP_ENV=local
APP_DEBUG=true
APP_KEY=
APP_TIMEZONE=UTC

LOG_CHANNEL=stack
LOG_SLACK_WEBHOOK_URL=

DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=db_barang
DB_USERNAME=root
DB_PASSWORD=''

CACHE_DRIVER=array
QUEUE_DRIVER=database
```
Pada bagian `CACHE_DRIVER` gunakan value `array`. Sedangakan pada bagian `QUEUE_DRIVER` gunakan value `database`. Sampai tahap ini, REST API kita sudah selesai dibuat. Selanjutnuya adalah melakukan testing dengan menggunakan REST API client Postman.