# Praktikum API Laravel - Modul 8

**Mata Kuliah:** Pemrograman Berorientasi Platform  
**Pertemuan ke:** 8  
**Topik:** API untuk CRUD pada Framework Laravel  

## Tujuan Praktikum
1. Memahami konsep dasar API (Application Programming Interface) dalam framework Laravel.
2. Membangun API untuk operasi CRUD (Create, Read, Update, Delete) menggunakan Laravel.
3. Menggunakan API untuk mengelola data pada database.
4. Menguji API menggunakan alat seperti Postman atau Insomnia.

## Alat dan Bahan
1. Komputer/Laptop dengan sistem operasi Windows, macOS, atau Linux.
2. XAMPP atau LAMP untuk server lokal.
3. Composer (Dependency Manager untuk PHP).
4. Postman atau Insomnia untuk menguji API.
5. Code Editor (Visual Studio Code, Sublime Text, PHPStorm, dll).

---

## Langkah-langkah Praktikum

### Bagian 1: Pengenalan API di Laravel

1. **Apa itu API?**  
   API (Application Programming Interface) adalah sekumpulan definisi dan protokol yang memungkinkan aplikasi berkomunikasi satu sama lain. API dapat digunakan untuk mengakses data atau fungsionalitas dari aplikasi lain secara programatis.

2. **Membuat Project Laravel Baru**  
   Jalankan perintah berikut untuk membuat project Laravel baru di folder `module-8`:
   ```bash
   composer create-project laravel/laravel .
   ```
   > Pastikan folder `module-8` kosong sebelum menjalankan perintah.

3. **Konfigurasi Database**  
   Edit file `.env` dan sesuaikan dengan database MySQL yang digunakan:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=db_module8
   DB_USERNAME=root
   DB_PASSWORD=
   ```
   Buat database `db_module8` di MySQL.  
   Kemudian jalankan migrasi default:
   ```bash
   php artisan migrate
   ```

---

### Bagian 2: Membuat API untuk Operasi CRUD (Post)

1. **Membuat Migration dan Model untuk Post**  
   - Buat migration dan model untuk Post:
     ```bash
     php artisan make:model Post -m
     ```
   - Buka file migrasi yang baru dibuat di `database/migrations/` dan tambahkan kolom `title` dan `content`:
     ```php
     public function up()
     {
         Schema::create('posts', function (Blueprint $table) {
             $table->id();
             $table->string('title');
             $table->text('content');
             $table->timestamps();
         });
     }
     ```
   - Jalankan migrasi:
     ```bash
     php artisan migrate
     ```

2. **Membuat Controller untuk API**  
   - Buat controller dengan perintah:
     ```bash
     php artisan make:controller Api/PostController --api
     ```
   - Buka `app/Http/Controllers/Api/PostController.php` dan tambahkan metode CRUD (semua response JSON):
     ```php
     <?php

     namespace App\Http\Controllers\Api;

     use App\Http\Controllers\Controller;
     use App\Models\Post;
     use Illuminate\Http\Request;

     class PostController extends Controller
     {
         public function index()
         {
             return response()->json([
                 'success' => true,
                 'data'    => Post::all()
             ], 200);
         }

         public function store(Request $request)
         {
             $request->validate([
                 'title'   => 'required|string|max:255',
                 'content' => 'required|string',
             ]);

             $post = Post::create($request->all());

             return response()->json([
                 'success' => true,
                 'data'    => $post
             ], 201);
         }

         public function show($id)
         {
             $post = Post::find($id);
             if (!$post) {
                 return response()->json([
                     'success' => false,
                     'message' => 'Post not found'
                 ], 404);
             }
             return response()->json([
                 'success' => true,
                 'data'    => $post
             ], 200);
         }

         public function update(Request $request, $id)
         {
             $post = Post::find($id);
             if (!$post) {
                 return response()->json([
                     'success' => false,
                     'message' => 'Post not found'
                 ], 404);
             }

             $request->validate([
                 'title'   => 'sometimes|string|max:255',
                 'content' => 'sometimes|string',
             ]);

             $post->update($request->all());

             return response()->json([
                 'success' => true,
                 'data'    => $post
             ], 200);
         }

         public function destroy($id)
         {
             $post = Post::find($id);
             if (!$post) {
                 return response()->json([
                     'success' => false,
                     'message' => 'Post not found'
                 ], 404);
             }

             $post->delete();
             return response()->json([
                 'success' => true,
                 'message' => 'Post deleted successfully'
             ], 200);
         }
     }
     ```

   - **Penting:** Pada model `Post`, tambahkan properti `$fillable` untuk mengizinkan mass assignment:
     ```php
     // app/Models/Post.php
     protected $fillable = ['title', 'content'];
     ```

3. **Menambahkan Route untuk API**  
   - Buka file `routes/api.php` dan tambahkan route resource:
     ```php
     <?php

     use App\Http\Controllers\Api\PostController;
     use Illuminate\Support\Facades\Route;

     Route::apiResource('posts', PostController::class);
     ```

---

### Bagian 3: Menguji API Tanpa Otentikasi (Menggunakan Postman)

1. **Jalankan server Laravel**:
   ```bash
   php artisan serve
   ```

2. **Uji coba endpoint** dengan Postman (tambahkan header `Accept: application/json` pada semua request):

   - **GET** `http://127.0.0.1:8000/api/posts` → mengambil semua post
   - **POST** `http://127.0.0.1:8000/api/posts` → menambahkan post baru  
     Body (JSON):
     ```json
     {
         "title": "New Post",
         "content": "Content of the new post."
     }
     ```
   - **GET** `http://127.0.0.1:8000/api/posts/{id}` → mengambil post berdasarkan ID
   - **PUT** `http://127.0.0.1:8000/api/posts/{id}` → memperbarui post  
     Body (JSON):
     ```json
     {
         "title": "Updated Post",
         "content": "Updated content of the post."
     }
     ```
   - **DELETE** `http://127.0.0.1:8000/api/posts/{id}` → menghapus post

---

### Bagian 4: Mengamankan API dengan Otentikasi (Laravel Sanctum)

1. **Instal Laravel Sanctum**:
   ```bash
   composer require laravel/sanctum
   ```

2. **Publikasikan konfigurasi Sanctum**:
   ```bash
   php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
   ```

3. **Jalankan migration** untuk membuat tabel tokens:
   ```bash
   php artisan migrate
   ```

4. **Tambahkan Sanctum middleware di `bootstrap/app.php`** (Laravel 11):
   ```php
   ->withMiddleware(function (Middleware $middleware) {
       $middleware->api(prepend: [
           \Laravel\Sanctum\Http\Middleware\EnsureFrontendRequestsAreStateful::class,
       ]);
   })
   ```

5. **Implementasikan Sanctum pada model `User`**:
   ```php
   // app/Models/User.php
   use Laravel\Sanctum\HasApiTokens;

   class User extends Authenticatable
   {
       use HasApiTokens, HasFactory, Notifiable;
       // ...
   }
   ```

6. **Buat controller untuk otentikasi**:
   ```bash
   php artisan make:controller Api/AuthController
   ```

   Isi `app/Http/Controllers/Api/AuthController.php`:
   ```php
   <?php

   namespace App\Http\Controllers\Api;

   use App\Http\Controllers\Controller;
   use App\Models\User;
   use Illuminate\Http\Request;
   use Illuminate\Support\Facades\Hash;
   use Illuminate\Validation\ValidationException;

   class AuthController extends Controller
   {
       public function register(Request $request)
       {
           $request->validate([
               'name'     => 'required|string|max:255',
               'email'    => 'required|string|email|max:255|unique:users',
               'password' => 'required|string|min:8',
           ]);

           $user = User::create([
               'name'     => $request->name,
               'email'    => $request->email,
               'password' => Hash::make($request->password),
           ]);

           $token = $user->createToken('auth_token')->plainTextToken;

           return response()->json([
               'access_token' => $token,
               'token_type'   => 'Bearer',
           ], 201);
       }

       public function login(Request $request)
       {
           $request->validate([
               'email'    => 'required|email',
               'password' => 'required',
           ]);

           $user = User::where('email', $request->email)->first();

           if (!$user || !Hash::check($request->password, $user->password)) {
               throw ValidationException::withMessages([
                   'email' => ['The provided credentials are incorrect.'],
               ]);
           }

           $token = $user->createToken('auth_token')->plainTextToken;

           return response()->json([
               'access_token' => $token,
               'token_type'   => 'Bearer',
           ]);
       }

       public function logout(Request $request)
       {
           $request->user()->currentAccessToken()->delete();
           return response()->json(['message' => 'Logged out']);
       }
   }
   ```

7. **Tambahkan route registrasi, login, dan proteksi route posts** di `routes/api.php`:
   ```php
   <?php

   use App\Http\Controllers\Api\AuthController;
   use App\Http\Controllers\Api\PostController;
   use Illuminate\Support\Facades\Route;

   // Route publik
   Route::post('/register', [AuthController::class, 'register']);
   Route::post('/login', [AuthController::class, 'login']);

   // Route yang membutuhkan autentikasi
   Route::middleware('auth:sanctum')->group(function () {
       Route::apiResource('posts', PostController::class);
       Route::post('/logout', [AuthController::class, 'logout']);
   });
   ```

8. **Bersihkan cache dan restart server**:
   ```bash
   php artisan optimize:clear
   php artisan serve
   ```

---

### Bagian 5: Menguji API dengan Otentikasi (Postman)

Gunakan Postman untuk menguji endpoint yang sudah dilindungi.

1. **Registrasi user baru**  
   - Method: POST  
   - URL: `http://127.0.0.1:8000/api/register`  
   - Headers: `Accept: application/json`, `Content-Type: application/json`  
   - Body (raw JSON):
     ```json
     {
         "name": "Mahasiswa",
         "email": "mahasiswa@example.com",
         "password": "password123"
     }
     ```

2. **Login**  
   - Method: POST  
   - URL: `http://127.0.0.1:8000/api/login`  
   - Body: `{"email": "mahasiswa@example.com", "password": "password123"}`  
   - Response akan memberikan `access_token`. **Simpan token ini.**

3. **Mengakses endpoint posts dengan token**  
   - **GET** `http://127.0.0.1:8000/api/posts`  
     Header: `Authorization: Bearer <access_token>`  
     Tanpa token atau token salah akan menghasilkan `401 Unauthorized`.

4. **Membuat post baru** (memerlukan token)  
   - Method: POST  
   - URL: `http://127.0.0.1:8000/api/posts`  
   - Headers: `Authorization: Bearer <token>`, `Content-Type: application/json`, `Accept: application/json`  
   - Body:
     ```json
     {
         "title": "Postingan Pertama",
         "content": "Ini adalah konten postingan."
     }
     ```

5. **Mengupdate post** (PUT atau PATCH)  
   - Method: PUT  
   - URL: `http://127.0.0.1:8000/api/posts/1`  
   - Header: `Authorization: Bearer <token>`  
   - Body: `{"title": "Judul Diubah"}`

6. **Menghapus post**  
   - Method: DELETE  
   - URL: `http://127.0.0.1:8000/api/posts/1`  
   - Header: `Authorization: Bearer <token>`

7. **Logout**  
   - Method: POST  
   - URL: `http://127.0.0.1:8000/api/logout`  
   - Header: `Authorization: Bearer <token>`

---

## Kesimpulan

Setelah menyelesaikan praktikum ini, Anda diharapkan mampu:
- Memahami konsep dasar API dan implementasinya di Laravel.
- Membangun API untuk operasi CRUD (Create, Read, Update, Delete).
- Mengamankan API menggunakan Laravel Sanctum (otentikasi token).
- Menguji API menggunakan Postman.