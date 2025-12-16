# Project Laravel 10 E-commerce API

## Overview
Project ini adalah API untuk sistem e-commerce dengan implementasi berbagai jenis JOIN (INNER, LEFT, RIGHT) pada database MySQL.

## Instalasi dan Konfigurasi

1. **Buat project Laravel baru:**
```bash
composer create-project laravel/laravel ecommerce-api
cd ecommerce-api
```

2. **Konfigurasi database di `.env`:**
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ecommerce_db
DB_USERNAME=root
DB_PASSWORD=
```

## Struktur Database

### Migration Files

#### 1. Migration untuk Users
```php
// database/migrations/2024_01_01_000001_create_users_table.php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('users', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('email')->unique();
            $table->string('phone')->nullable();
            $table->timestamp('email_verified_at')->nullable();
            $table->string('password');
            $table->enum('role', ['customer', 'admin'])->default('customer');
            $table->rememberToken();
            $table->timestamps();
            $table->softDeletes();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('users');
    }
};
```

#### 2. Migration untuk Categories
```php
// database/migrations/2024_01_01_000002_create_categories_table.php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('categories', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('slug')->unique();
            $table->text('description')->nullable();
            $table->foreignId('parent_id')->nullable()->constrained('categories')->nullOnDelete();
            $table->boolean('is_active')->default(true);
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('categories');
    }
};
```

#### 3. Migration untuk Products
```php
// database/migrations/2024_01_01_000003_create_products_table.php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('products', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('slug')->unique();
            $table->text('description')->nullable();
            $table->decimal('price', 10, 2);
            $table->decimal('discount_price', 10, 2)->nullable();
            $table->integer('stock')->default(0);
            $table->foreignId('category_id')->constrained('categories')->restrictOnDelete();
            $table->boolean('is_active')->default(true);
            $table->json('images')->nullable();
            $table->timestamps();
            $table->softDeletes();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('products');
    }
};
```

#### 4. Migration untuk Orders
```php
// database/migrations/2024_01_01_000004_create_orders_table.php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('orders', function (Blueprint $table) {
            $table->id();
            $table->string('order_number')->unique();
            $table->foreignId('user_id')->constrained('users')->restrictOnDelete();
            $table->enum('status', ['pending', 'processing', 'completed', 'cancelled'])->default('pending');
            $table->decimal('total_amount', 10, 2);
            $table->decimal('shipping_cost', 10, 2)->default(0);
            $table->decimal('tax_amount', 10, 2)->default(0);
            $table->decimal('grand_total', 10, 2);
            $table->text('shipping_address');
            $table->text('billing_address')->nullable();
            $table->string('payment_method');
            $table->enum('payment_status', ['pending', 'paid', 'failed'])->default('pending');
            $table->timestamp('paid_at')->nullable();
            $table->timestamps();
            $table->softDeletes();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('orders');
    }
};
```

#### 5. Migration untuk Order Items
```php
// database/migrations/2024_01_01_000005_create_order_items_table.php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('order_items', function (Blueprint $table) {
            $table->id();
            $table->foreignId('order_id')->constrained('orders')->cascadeOnDelete();
            $table->foreignId('product_id')->constrained('products')->restrictOnDelete();
            $table->integer('quantity');
            $table->decimal('unit_price', 10, 2);
            $table->decimal('subtotal', 10, 2);
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('order_items');
    }
};
```

#### 6. Migration untuk Reviews
```php
// database/migrations/2024_01_01_000006_create_reviews_table.php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('reviews', function (Blueprint $table) {
            $table->id();
            $table->foreignId('user_id')->constrained('users')->restrictOnDelete();
            $table->foreignId('product_id')->constrained('products')->cascadeOnDelete();
            $table->foreignId('order_item_id')->nullable()->constrained('order_items')->nullOnDelete();
            $table->integer('rating')->checkBetween([1, 5]);
            $table->text('comment')->nullable();
            $table->boolean('is_approved')->default(false);
            $table->timestamps();
            
            $table->unique(['user_id', 'product_id']);
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('reviews');
    }
};
```

## Models

### 1. User Model
```php
// app/Models/User.php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\SoftDeletes;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens, HasFactory, Notifiable, SoftDeletes;

    protected $fillable = [
        'name',
        'email',
        'phone',
        'password',
        'role',
    ];

    protected $hidden = [
        'password',
        'remember_token',
    ];

    protected $casts = [
        'email_verified_at' => 'datetime',
        'password' => 'hashed',
    ];

    public function orders()
    {
        return $this->hasMany(Order::class);
    }

    public function reviews()
    {
        return $this->hasMany(Review::class);
    }
}
```

### 2. Category Model
```php
// app/Models/Category.php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Category extends Model
{
    use HasFactory;

    protected $fillable = [
        'name',
        'slug',
        'description',
        'parent_id',
        'is_active',
    ];

    protected $casts = [
        'is_active' => 'boolean',
    ];

    public function parent()
    {
        return $this->belongsTo(Category::class, 'parent_id');
    }

    public function children()
    {
        return $this->hasMany(Category::class, 'parent_id');
    }

    public function products()
    {
        return $this->hasMany(Product::class);
    }
}
```

### 3. Product Model
```php
// app/Models/Product.php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletes;

class Product extends Model
{
    use HasFactory, SoftDeletes;

    protected $fillable = [
        'name',
        'slug',
        'description',
        'price',
        'discount_price',
        'stock',
        'category_id',
        'is_active',
        'images',
    ];

    protected $casts = [
        'price' => 'decimal:2',
        'discount_price' => 'decimal:2',
        'is_active' => 'boolean',
        'images' => 'array',
    ];

    public function category()
    {
        return $this->belongsTo(Category::class);
    }

    public function orderItems()
    {
        return $this->hasMany(OrderItem::class);
    }

    public function reviews()
    {
        return $this->hasMany(Review::class);
    }

    public function getFinalPriceAttribute()
    {
        return $this->discount_price ?? $this->price;
    }

    public function getAverageRatingAttribute()
    {
        return $this->reviews()->where('is_approved', true)->avg('rating');
    }
}
```

### 4. Order Model
```php
// app/Models/Order.php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletes;

class Order extends Model
{
    use HasFactory, SoftDeletes;

    protected $fillable = [
        'order_number',
        'user_id',
        'status',
        'total_amount',
        'shipping_cost',
        'tax_amount',
        'grand_total',
        'shipping_address',
        'billing_address',
        'payment_method',
        'payment_status',
        'paid_at',
    ];

    protected $casts = [
        'total_amount' => 'decimal:2',
        'shipping_cost' => 'decimal:2',
        'tax_amount' => 'decimal:2',
        'grand_total' => 'decimal:2',
        'paid_at' => 'datetime',
    ];

    public function user()
    {
        return $this->belongsTo(User::class);
    }

    public function items()
    {
        return $this->hasMany(OrderItem::class);
    }

    public function getFormattedStatusAttribute()
    {
        return ucfirst($this->status);
    }
}
```

### 5. OrderItem Model
```php
// app/Models/OrderItem.php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class OrderItem extends Model
{
    use HasFactory;

    protected $fillable = [
        'order_id',
        'product_id',
        'quantity',
        'unit_price',
        'subtotal',
    ];

    protected $casts = [
        'unit_price' => 'decimal:2',
        'subtotal' => 'decimal:2',
    ];

    public function order()
    {
        return $this->belongsTo(Order::class);
    }

    public function product()
    {
        return $this->belongsTo(Product::class);
    }

    public function review()
    {
        return $this->hasOne(Review::class);
    }
}
```

### 6. Review Model
```php
// app/Models/Review.php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Review extends Model
{
    use HasFactory;

    protected $fillable = [
        'user_id',
        'product_id',
        'order_item_id',
        'rating',
        'comment',
        'is_approved',
    ];

    protected $casts = [
        'rating' => 'integer',
        'is_approved' => 'boolean',
    ];

    public function user()
    {
        return $this->belongsTo(User::class);
    }

    public function product()
    {
        return $this->belongsTo(Product::class);
    }

    public function orderItem()
    {
        return $this->belongsTo(OrderItem::class);
    }
}
```

## API Controllers

### 1. ProductController dengan Berbagai JOIN
```php
// app/Http/Controllers/Api/ProductController.php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Http\Resources\ProductResource;
use App\Models\Product;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;

class ProductController extends Controller
{
    /**
     * Display a listing of products with INNER JOIN
     * INNER JOIN: Hanya produk dengan kategori aktif
     */
    public function index(Request $request)
    {
        $query = Product::select('products.*', 'categories.name as category_name')
            ->join('categories', 'products.category_id', '=', 'categories.id')
            ->where('categories.is_active', true)
            ->where('products.is_active', true);

        // Filter berdasarkan kategori
        if ($request->has('category_id')) {
            $query->where('products.category_id', $request->category_id);
        }

        // Filter berdasarkan harga
        if ($request->has('min_price')) {
            $query->where('products.price', '>=', $request->min_price);
        }

        if ($request->has('max_price')) {
            $query->where('products.price', '<=', $request->max_price);
        }

        // Search
        if ($request->has('search')) {
            $query->where(function ($q) use ($request) {
                $q->where('products.name', 'like', '%' . $request->search . '%')
                    ->orWhere('products.description', 'like', '%' . $request->search . '%');
            });
        }

        // Sorting
        $sortBy = $request->get('sort_by', 'created_at');
        $sortOrder = $request->get('sort_order', 'desc');
        $query->orderBy($sortBy, $sortOrder);

        $products = $query->paginate($request->get('per_page', 15));

        return ProductResource::collection($products);
    }

    /**
     * Get products with reviews using LEFT JOIN
     * LEFT JOIN: Semua produk, termasuk yang belum ada review
     */
    public function productsWithReviews()
    {
        $products = Product::select(
                'products.id',
                'products.name',
                'products.price',
                DB::raw('AVG(reviews.rating) as average_rating'),
                DB::raw('COUNT(reviews.id) as review_count')
            )
            ->leftJoin('reviews', function ($join) {
                $join->on('products.id', '=', 'reviews.product_id')
                    ->where('reviews.is_approved', true);
            })
            ->groupBy('products.id', 'products.name', 'products.price')
            ->orderBy('average_rating', 'desc')
            ->orderBy('review_count', 'desc')
            ->paginate(15);

        return response()->json([
            'data' => $products->items(),
            'meta' => [
                'current_page' => $products->currentPage(),
                'total' => $products->total(),
                'per_page' => $products->perPage(),
                'last_page' => $products->lastPage(),
            ]
        ]);
    }

    /**
     * Get products with order statistics using multiple JOINs
     */
    public function bestSellingProducts()
    {
        $products = Product::select(
                'products.id',
                'products.name',
                'products.price',
                'categories.name as category_name',
                DB::raw('SUM(order_items.quantity) as total_sold'),
                DB::raw('SUM(order_items.subtotal) as total_revenue')
            )
            ->join('categories', 'products.category_id', '=', 'categories.id')
            ->leftJoin('order_items', 'products.id', '=', 'order_items.product_id')
            ->leftJoin('orders', function ($join) {
                $join->on('order_items.order_id', '=', 'orders.id')
                    ->where('orders.status', 'completed');
            })
            ->where('products.is_active', true)
            ->where('categories.is_active', true)
            ->groupBy('products.id', 'products.name', 'products.price', 'categories.name')
            ->orderBy('total_sold', 'desc')
            ->limit(10)
            ->get();

        return response()->json([
            'data' => $products,
            'message' => 'Best selling products retrieved successfully'
        ]);
    }

    /**
     * Get category with all products using RIGHT JOIN
     * RIGHT JOIN: Semua kategori, termasuk yang belum ada produk
     */
    public function categoriesWithProducts()
    {
        $categories = DB::table('categories')
            ->select(
                'categories.id',
                'categories.name',
                'categories.slug',
                DB::raw('COUNT(products.id) as product_count'),
                DB::raw('COALESCE(AVG(products.price), 0) as average_price')
            )
            ->leftJoin('products', function ($join) {
                $join->on('categories.id', '=', 'products.category_id')
                    ->where('products.is_active', true)
                    ->whereNull('products.deleted_at');
            })
            ->where('categories.is_active', true)
            ->groupBy('categories.id', 'categories.name', 'categories.slug')
            ->orderBy('categories.name')
            ->get();

        return response()->json([
            'data' => $categories,
            'message' => 'Categories with product count retrieved successfully'
        ]);
    }

    /**
     * Get user order history with multiple JOINs
     */
    public function userOrderHistory($userId)
    {
        $orders = DB::table('orders')
            ->select(
                'orders.order_number',
                'orders.status',
                'orders.grand_total',
                'orders.created_at',
                'users.name as user_name',
                'users.email',
                DB::raw('COUNT(order_items.id) as item_count'),
                DB::raw('SUM(order_items.quantity) as total_quantity')
            )
            ->join('users', 'orders.user_id', '=', 'users.id')
            ->join('order_items', 'orders.id', '=', 'order_items.order_id')
            ->where('orders.user_id', $userId)
            ->groupBy(
                'orders.id',
                'orders.order_number',
                'orders.status',
                'orders.grand_total',
                'orders.created_at',
                'users.name',
                'users.email'
            )
            ->orderBy('orders.created_at', 'desc')
            ->get();

        return response()->json([
            'data' => $orders,
            'message' => 'User order history retrieved successfully'
        ]);
    }

    /**
     * Get product details with reviews and average rating
     */
    public function productDetail($id)
    {
        $product = Product::select(
                'products.*',
                'categories.name as category_name',
                'categories.slug as category_slug',
                DB::raw('AVG(reviews.rating) as average_rating'),
                DB::raw('COUNT(reviews.id) as review_count')
            )
            ->join('categories', 'products.category_id', '=', 'categories.id')
            ->leftJoin('reviews', function ($join) {
                $join->on('products.id', '=', 'reviews.product_id')
                    ->where('reviews.is_approved', true);
            })
            ->where('products.id', $id)
            ->where('products.is_active', true)
            ->where('categories.is_active', true)
            ->groupBy(
                'products.id',
                'products.name',
                'products.description',
                'products.price',
                'products.discount_price',
                'products.stock',
                'products.category_id',
                'products.is_active',
                'products.images',
                'products.created_at',
                'products.updated_at',
                'products.deleted_at',
                'categories.name',
                'categories.slug'
            )
            ->firstOrFail();

        // Get reviews with user information
        $reviews = DB::table('reviews')
            ->select(
                'reviews.rating',
                'reviews.comment',
                'reviews.created_at',
                'users.name as user_name'
            )
            ->join('users', 'reviews.user_id', '=', 'users.id')
            ->where('reviews.product_id', $id)
            ->where('reviews.is_approved', true)
            ->orderBy('reviews.created_at', 'desc')
            ->limit(10)
            ->get();

        return response()->json([
            'data' => [
                'product' => new ProductResource($product),
                'reviews' => $reviews,
                'average_rating' => round($product->average_rating, 2),
                'review_count' => $product->review_count
            ],
            'message' => 'Product detail retrieved successfully'
        ]);
    }

    /**
     * Get sales report with complex JOINs
     */
    public function salesReport(Request $request)
    {
        $query = DB::table('orders')
            ->select(
                DB::raw('DATE(orders.created_at) as date'),
                DB::raw('COUNT(DISTINCT orders.id) as order_count'),
                DB::raw('COUNT(order_items.id) as item_count'),
                DB::raw('SUM(order_items.quantity) as total_quantity'),
                DB::raw('SUM(orders.grand_total) as total_revenue'),
                DB::raw('AVG(orders.grand_total) as average_order_value')
            )
            ->join('order_items', 'orders.id', '=', 'order_items.order_id')
            ->where('orders.status', 'completed')
            ->where('orders.payment_status', 'paid')
            ->groupBy(DB::raw('DATE(orders.created_at)'))
            ->orderBy('date', 'desc');

        // Filter by date range
        if ($request->has('start_date')) {
            $query->whereDate('orders.created_at', '>=', $request->start_date);
        }

        if ($request->has('end_date')) {
            $query->whereDate('orders.created_at', '<=', $request->end_date);
        }

        $report = $query->paginate($request->get('per_page', 30));

        return response()->json([
            'data' => $report->items(),
            'meta' => [
                'current_page' => $report->currentPage(),
                'total' => $report->total(),
                'per_page' => $report->perPage(),
                'last_page' => $report->lastPage(),
            ],
            'summary' => [
                'total_revenue' => $report->sum('total_revenue'),
                'total_orders' => $report->sum('order_count'),
                'total_items' => $report->sum('item_count'),
            ]
        ]);
    }
}
```

### 2. Resource Class untuk Product
```php
// app/Http/Resources/ProductResource.php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class ProductResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'slug' => $this->slug,
            'description' => $this->description,
            'price' => (float) $this->price,
            'discount_price' => $this->discount_price ? (float) $this->discount_price : null,
            'final_price' => (float) $this->final_price,
            'stock' => $this->stock,
            'category_id' => $this->category_id,
            'category_name' => $this->category_name ?? $this->category->name ?? null,
            'is_active' => (bool) $this->is_active,
            'images' => $this->images ?? [],
            'average_rating' => $this->average_rating ? round($this->average_rating, 2) : null,
            'created_at' => $this->created_at->toDateTimeString(),
            'updated_at' => $this->updated_at->toDateTimeString(),
        ];
    }
}
```

### 3. OrderController dengan JOIN
```php
// app/Http/Controllers/Api/OrderController.php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Order;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;

class OrderController extends Controller
{
    /**
     * Get orders with user and items information
     */
    public function index(Request $request)
    {
        $query = Order::select(
                'orders.*',
                'users.name as user_name',
                'users.email as user_email',
                DB::raw('COUNT(order_items.id) as item_count')
            )
            ->join('users', 'orders.user_id', '=', 'users.id')
            ->leftJoin('order_items', 'orders.id', '=', 'order_items.order_id')
            ->groupBy(
                'orders.id',
                'orders.order_number',
                'orders.user_id',
                'orders.status',
                'orders.total_amount',
                'orders.shipping_cost',
                'orders.tax_amount',
                'orders.grand_total',
                'orders.shipping_address',
                'orders.billing_address',
                'orders.payment_method',
                'orders.payment_status',
                'orders.paid_at',
                'orders.created_at',
                'orders.updated_at',
                'orders.deleted_at',
                'users.name',
                'users.email'
            );

        // Filter by status
        if ($request->has('status')) {
            $query->where('orders.status', $request->status);
        }

        // Filter by user
        if ($request->has('user_id')) {
            $query->where('orders.user_id', $request->user_id);
        }

        // Filter by date range
        if ($request->has('start_date')) {
            $query->whereDate('orders.created_at', '>=', $request->start_date);
        }

        if ($request->has('end_date')) {
            $query->whereDate('orders.created_at', '<=', $request->end_date);
        }

        // Search by order number or user name
        if ($request->has('search')) {
            $query->where(function ($q) use ($request) {
                $q->where('orders.order_number', 'like', '%' . $request->search . '%')
                    ->orWhere('users.name', 'like', '%' . $request->search . '%')
                    ->orWhere('users.email', 'like', '%' . $request->search . '%');
            });
        }

        $orders = $query->orderBy('orders.created_at', 'desc')
            ->paginate($request->get('per_page', 15));

        return response()->json([
            'data' => $orders->items(),
            'meta' => [
                'current_page' => $orders->currentPage(),
                'total' => $orders->total(),
                'per_page' => $orders->perPage(),
                'last_page' => $orders->lastPage(),
            ]
        ]);
    }

    /**
     * Get order details with all items and products
     */
    public function show($id)
    {
        $order = Order::with(['user', 'items.product'])->findOrFail($id);

        return response()->json([
            'data' => $order,
            'message' => 'Order details retrieved successfully'
        ]);
    }

    /**
     * Get order items with product details using JOIN
     */
    public function orderItems($orderId)
    {
        $items = DB::table('order_items')
            ->select(
                'order_items.*',
                'products.name as product_name',
                'products.slug as product_slug',
                'products.images as product_images',
                'categories.name as category_name'
            )
            ->join('products', 'order_items.product_id', '=', 'products.id')
            ->join('categories', 'products.category_id', '=', 'categories.id')
            ->where('order_items.order_id', $orderId)
            ->orderBy('order_items.id')
            ->get();

        return response()->json([
            'data' => $items,
            'message' => 'Order items retrieved successfully'
        ]);
    }
}
```

## Routes API
```php
// routes/api.php
<?php

use App\Http\Controllers\Api\OrderController;
use App\Http\Controllers\Api\ProductController;
use Illuminate\Support\Facades\Route;

Route::prefix('v1')->group(function () {
    // Product routes
    Route::get('/products', [ProductController::class, 'index']);
    Route::get('/products/reviews', [ProductController::class, 'productsWithReviews']);
    Route::get('/products/best-selling', [ProductController::class, 'bestSellingProducts']);
    Route::get('/categories/products', [ProductController::class, 'categoriesWithProducts']);
    Route::get('/products/{id}', [ProductController::class, 'productDetail']);
    
    // Sales report
    Route::get('/sales-report', [ProductController::class, 'salesReport']);
    
    // Order routes
    Route::get('/orders', [OrderController::class, 'index']);
    Route::get('/orders/{id}', [OrderController::class, 'show']);
    Route::get('/orders/{id}/items', [OrderController::class, 'orderItems']);
    
    // User order history
    Route::get('/users/{userId}/orders', [ProductController::class, 'userOrderHistory']);
});
```

## Contoh Penggunaan JOIN

### 1. INNER JOIN
```php
// Contoh: Hanya ambil produk dengan kategori aktif
Product::select('products.*', 'categories.name as category_name')
    ->join('categories', 'products.category_id', '=', 'categories.id')
    ->where('categories.is_active', true)
    ->where('products.is_active', true);
```

### 2. LEFT JOIN
```php
// Contoh: Semua produk dengan review (termasuk yang belum ada review)
Product::select('products.*', DB::raw('AVG(reviews.rating) as average_rating'))
    ->leftJoin('reviews', 'products.id', '=', 'reviews.product_id')
    ->groupBy('products.id');
```

### 3. RIGHT JOIN
```php
// Contoh: Semua kategori termasuk yang belum ada produk
DB::table('categories')
    ->select('categories.*', DB::raw('COUNT(products.id) as product_count'))
    ->rightJoin('products', 'categories.id', '=', 'products.category_id')
    ->groupBy('categories.id');
```

### 4. Multiple JOINs dengan Kondisi
```php
// Contoh: Order dengan items dan produk
Order::select('orders.*', 'users.name', 'products.name as product_name')
    ->join('users', 'orders.user_id', '=', 'users.id')
    ->join('order_items', 'orders.id', '=', 'order_items.order_id')
    ->join('products', 'order_items.product_id', '=', 'products.id')
    ->where('orders.status', 'completed');
```

## Seeder untuk Testing
```php
// database/seeders/DatabaseSeeder.php
<?php

namespace Database\Seeders;

use App\Models\Category;
use App\Models\Order;
use App\Models\OrderItem;
use App\Models\Product;
use App\Models\Review;
use App\Models\User;
use Illuminate\Database\Seeder;
use Illuminate\Support\Facades\Hash;

class DatabaseSeeder extends Seeder
{
    public function run(): void
    {
        // Create users
        $admin = User::create([
            'name' => 'Admin User',
            'email' => 'admin@example.com',
            'password' => Hash::make('password'),
            'role' => 'admin',
        ]);

        $user = User::create([
            'name' => 'Customer User',
            'email' => 'customer@example.com',
            'password' => Hash::make('password'),
            'role' => 'customer',
        ]);

        // Create categories
        $electronics = Category::create([
            'name' => 'Electronics',
            'slug' => 'electronics',
            'description' => 'Electronic devices and accessories',
            'is_active' => true,
        ]);

        $clothing = Category::create([
            'name' => 'Clothing',
            'slug' => 'clothing',
            'description' => 'Fashion and clothing items',
            'is_active' => true,
        ]);

        // Create products
        $products = [
            [
                'name' => 'Smartphone X',
                'slug' => 'smartphone-x',
                'description' => 'Latest smartphone with advanced features',
                'price' => 999.99,
                'discount_price' => 899.99,
                'stock' => 50,
                'category_id' => $electronics->id,
                'is_active' => true,
                'images' => json_encode(['phone1.jpg', 'phone2.jpg']),
            ],
            [
                'name' => 'Laptop Pro',
                'slug' => 'laptop-pro',
                'description' => 'High-performance laptop for professionals',
                'price' => 1499.99,
                'stock' => 30,
                'category_id' => $electronics->id,
                'is_active' => true,
                'images' => json_encode(['laptop1.jpg']),
            ],
            [
                'name' => 'T-shirt Casual',
                'slug' => 't-shirt-casual',
                'description' => 'Comfortable cotton t-shirt',
                'price' => 24.99,
                'discount_price' => 19.99,
                'stock' => 100,
                'category_id' => $clothing->id,
                'is_active' => true,
                'images' => json_encode(['tshirt1.jpg']),
            ],
        ];

        foreach ($products as $productData) {
            Product::create($productData);
        }

        // Create orders
        $order = Order::create([
            'order_number' => 'ORD-' . strtoupper(uniqid()),
            'user_id' => $user->id,
            'status' => 'completed',
            'total_amount' => 924.98,
            'shipping_cost' => 10.00,
            'tax_amount' => 74.00,
            'grand_total' => 1008.98,
            'shipping_address' => '123 Main St, City, Country',
            'payment_method' => 'credit_card',
            'payment_status' => 'paid',
            'paid_at' => now(),
        ]);

        // Create order items
        $smartphone = Product::where('slug', 'smartphone-x')->first();
        $tshirt = Product::where('slug', 't-shirt-casual')->first();

        OrderItem::create([
            'order_id' => $order->id,
            'product_id' => $smartphone->id,
            'quantity' => 1,
            'unit_price' => $smartphone->final_price,
            'subtotal' => $smartphone->final_price,
        ]);

        OrderItem::create([
            'order_id' => $order->id,
            'product_id' => $tshirt->id,
            'quantity' => 2,
            'unit_price' => $tshirt->final_price,
            'subtotal' => $tshirt->final_price * 2,
        ]);

        // Create reviews
        Review::create([
            'user_id' => $user->id,
            'product_id' => $smartphone->id,
            'order_item_id' => $order->items()->first()->id,
            'rating' => 5,
            'comment' => 'Excellent phone!',
            'is_approved' => true,
        ]);

        Review::create([
            'user_id' => $user->id,
            'product_id' => $tshirt->id,
            'rating' => 4,
            'comment' => 'Good quality, fits well',
            'is_approved' => true,
        ]);
    }
}
```

## Testing API Endpoints

### 1. Get Products with Category
```
GET /api/v1/products
```

### 2. Get Products with Reviews
```
GET /api/v1/products/reviews
```

### 3. Get Best Selling Products
```
GET /api/v1/products/best-selling
```

### 4. Get Categories with Product Count
```
GET /api/v1/categories/products
```

### 5. Get Product Detail with Reviews
```
GET /api/v1/products/{id}
```

### 6. Get Sales Report
```
GET /api/v1/sales-report?start_date=2024-01-01&end_date=2024-12-31
```

### 7. Get User Order History
```
GET /api/v1/users/{userId}/orders
```

## Kelengkapan Instalasi dan Konfigurasi

1. **Jalankan migration dan seeder:**
```bash
php artisan migrate
php artisan db:seed
```

2. **Install Laravel Sanctum (untuk authentication jika diperlukan):**
```bash
composer require laravel/sanctum
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
php artisan migrate
```

## Kesimpulan

Project ini menunjukkan implementasi berbagai jenis JOIN dalam Laravel 10 untuk aplikasi e-commerce:

1. **INNER JOIN**: Untuk data yang harus ada di kedua tabel
2. **LEFT JOIN**: Untuk mengambil semua data dari tabel utama meskipun tidak ada relasi
3. **RIGHT JOIN**: Untuk mengambil semua data dari tabel kedua meskipun tidak ada relasi
4. **Multiple JOINs**: Untuk query kompleks dengan banyak tabel