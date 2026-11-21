# 📦 Installation & Setup

Get Laravel Draftable up and running in your Laravel application in minutes.

## 📋 Requirements

- **PHP 8.2+**
- **Laravel 11.0+**
- **MySQL 5.7+** / **PostgreSQL 10+** / **SQLite 3.8+**

## 🚀 Installation Steps

### 1. Install via Composer

```bash
composer require grazulex/laravel-draftable
```

> **💡 Auto-Discovery**: The service provider will be automatically registered thanks to Laravel's package auto-discovery.

### 2. Publish and Run Migrations

```bash
# Publish the migration
php artisan vendor:publish --tag="laravel-draftable-migrations"

# Run the migration
php artisan migrate
```

This creates the `drafts` table with the following structure:

```php
Schema::create('drafts', function (Blueprint $table) {
    $table->id();
    $table->morphs('draftable');        // Links to any model
    $table->json('payload');            // Stores draft data
    $table->unsignedBigInteger('version')->default(1);
    $table->foreignId('created_by')->nullable()->constrained('users');
    $table->timestamp('published_at')->nullable();
    $table->timestamps();

    // Performance indexes
    $table->index(['version']);
    $table->index(['published_at']);
    $table->index(['created_by']);
});
```

A second migration adds a unique index on `(draftable_type, draftable_id, version)`, so two drafts of the same model can never share a version number, even when they are saved at the same time:

```php
$table->unique(['draftable_type', 'draftable_id', 'version'], 'drafts_draftable_version_unique');
```

#### Upgrading from an earlier release

Publish the migrations again and run them. Files you already published are kept; only the new migration is added:

```bash
php artisan vendor:publish --tag="laravel-draftable-migrations"
php artisan migrate
```

If your table already holds duplicate versions for a model (possible with concurrent saves on earlier releases), the migration renumbers them before adding the index. Drafts of an affected model are ordered by version, then by id, and each duplicate gets the next free number (for example `1, 2, 2, 5` becomes `1, 2, 3, 5`). Models without duplicates are not touched.

The migration uses the `table_name` configured in `config/laravel-draftable.php` (default `drafts`). It skips the work when the index already exists, and its rollback does nothing if the index is gone, so running or rolling it back twice is harmless.

### 3. Publish Configuration (Optional)

```bash
php artisan vendor:publish --tag="laravel-draftable-config"
```

This creates `config/laravel-draftable.php` with the default configuration.

## ⚙️ Configuration

### Basic Configuration

The `config/laravel-draftable.php` file contains all package settings:

```php
<?php

return [
    /*
    |--------------------------------------------------------------------------
    | Package Enabled
    |--------------------------------------------------------------------------
    |
    | Determine if the Laravel Draftable package is enabled.
    |
    */
    'enabled' => true,

    /*
    |--------------------------------------------------------------------------
    | Draft Table Name
    |--------------------------------------------------------------------------
    |
    | The table name used to store drafts.
    |
    */
    'table_name' => 'drafts',

    /*
    |--------------------------------------------------------------------------
    | User Model
    |--------------------------------------------------------------------------
    |
    | The model used for tracking who created drafts.
    |
    */
    'user_model' => 'App\\Models\\User',

    /*
    |--------------------------------------------------------------------------
    | Auto Save Draft
    |--------------------------------------------------------------------------
    |
    | Automatically save a draft when a model is being saved.
    |
    */
    'auto_save_draft' => false,

    /*
    |--------------------------------------------------------------------------
    | Auto Publish
    |--------------------------------------------------------------------------
    |
    | Publish each new draft immediately after saveDraft() creates it.
    | Can be overridden per model with shouldAutoPublishDraft().
    |
    */
    'auto_publish' => false,

    /*
    |--------------------------------------------------------------------------
    | Max Versions
    |--------------------------------------------------------------------------
    |
    | Maximum number of draft versions to keep per model. Each time a draft
    | is saved, the oldest versions beyond this limit are deleted.
    | Set to 0 for unlimited versions.
    |
    */
    'max_versions' => 10,

    /*
    |--------------------------------------------------------------------------
    | Events
    |--------------------------------------------------------------------------
    |
    | Enable or disable the dispatch of specific events.
    |
    */
    'events' => [
        'draft_created' => true,
        'draft_published' => true,
        'draft_partially_published' => true,
        'scheduled_draft_published' => true,
        'version_restored' => true,
    ],

    /*
    |--------------------------------------------------------------------------
    | Scheduled Publication
    |--------------------------------------------------------------------------
    |
    | Publish scheduled drafts with "draftable:publish-scheduled".
    |
    */
    'scheduled_publication' => [
        'enabled' => false, // Schedule "draftable:publish-scheduled" every minute
    ],

    /*
    |--------------------------------------------------------------------------
    | Cleanup Settings
    |--------------------------------------------------------------------------
    |
    | Settings used by the "draftable:clear-old" command.
    |
    */
    'cleanup' => [
        'enabled' => false,       // Schedule "draftable:clear-old --force" daily
        'days_to_keep' => 90,     // Default value of the --days option
        'keep_published' => true, // Never delete published drafts
    ],

    /*
    |--------------------------------------------------------------------------
    | Authorization
    |--------------------------------------------------------------------------
    |
    | Gate abilities checked before saveDraft(), publishDraft() and
    | restoreVersion(). Set an ability to null to skip its check.
    |
    */
    'authorization' => [
        'enabled' => false,
        'abilities' => [
            'save_draft' => 'saveDraft',
            'publish_draft' => 'publishDraft',
            'restore_version' => 'restoreVersion',
        ],
    ],
];
```

### Option Reference

| Option | Default | Effect |
|--------|---------|--------|
| `auto_save_draft` | `false` | A draft is saved every time the model is saved (override with `shouldAutoSaveDraft()`). |
| `auto_publish` | `false` | Every draft created by `saveDraft()` (including the one created by `restoreVersion()`) is published immediately: its payload is applied to the model and it is marked as published (override with `shouldAutoPublishDraft()`). |
| `max_versions` | `10` | After each `saveDraft()`, only the latest N versions of the model are kept; older ones are deleted. `0` keeps every version. |
| `events.draft_created` | `true` | Dispatch `DraftCreated`. |
| `events.draft_published` | `true` | Dispatch `DraftPublished`. |
| `events.draft_partially_published` | `true` | Dispatch `DraftPartiallyPublished`. |
| `events.scheduled_draft_published` | `true` | Dispatch `ScheduledDraftPublished` when a scheduled draft is published. |
| `events.version_restored` | `true` | Dispatch `VersionRestored`. |
| `scheduled_publication.enabled` | `false` | Registers `draftable:publish-scheduled` in the Laravel scheduler, every minute and without overlapping, to publish the drafts scheduled with `scheduleDraft()`. The scheduler (`php artisan schedule:run`) must be running. |
| `cleanup.enabled` | `false` | Registers `draftable:clear-old --force` in the Laravel scheduler, once a day. The scheduler (`php artisan schedule:run`) must be running. |
| `cleanup.days_to_keep` | `90` | Default value of the `--days` option of `draftable:clear-old`. |
| `cleanup.keep_published` | `true` | `draftable:clear-old` never deletes drafts that have been published. |
| `authorization.enabled` | `false` | `saveDraft()`, `publishDraft()` and `restoreVersion()` check their ability through the Gate (model policy) for the authenticated user and throw `AuthorizationException` when denied. See [API Reference › Authorization](API-Reference#authorization). |
| `authorization.abilities.save_draft` | `'saveDraft'` | Ability checked by `saveDraft()` (`null` = no check). |
| `authorization.abilities.publish_draft` | `'publishDraft'` | Ability checked by `publishDraft()`, `scheduleDraft()` and `unscheduleDraft()` (`null` = no check). |
| `authorization.abilities.restore_version` | `'restoreVersion'` | Ability checked by `restoreVersion()` (`null` = no check). |

> ⚠️ `max_versions` defaults to `10`: models that already have more than 10 drafts lose their oldest versions the next time a draft is saved. Set it to `0` before upgrading if you want to keep the full history.

### Environment Variables

The package configuration does not read environment variables by itself. If you need per-environment values, publish the configuration file and use `env()` in it:

```php
// config/laravel-draftable.php
'max_versions' => (int) env('DRAFTABLE_MAX_VERSIONS', 10),
'auto_publish' => (bool) env('DRAFTABLE_AUTO_PUBLISH', false),
```

## 🔧 Model Setup

### Add the HasDrafts Trait

Add the `HasDrafts` trait to any model you want to make draftable:

```php
<?php

use Illuminate\Database\Eloquent\Model;
use Grazulex\LaravelDraftable\Traits\HasDrafts;

class Post extends Model
{
    use HasDrafts;
    
    protected $fillable = [
        'title', 
        'content', 
        'status', 
        'published_at'
    ];
    
    protected $casts = [
        'published_at' => 'datetime',
    ];
}
```

### Configure Draftable Attributes (Optional)

By default, all `$fillable` attributes are included in drafts. You can customize this:

```php
class Post extends Model
{
    use HasDrafts;
    
    protected $fillable = ['title', 'content', 'status', 'meta_data'];
    
    // Only these attributes will be saved in drafts
    protected $draftable = ['title', 'content', 'status'];
}
```

### Custom Auto-Save Logic (Optional)

Control when drafts are automatically saved:

```php
class Post extends Model
{
    use HasDrafts;
    
    /**
     * Determine if a draft should be auto-saved
     */
    public function shouldAutoSaveDraft(): bool
    {
        // Only auto-save for unpublished posts
        return $this->status === 'draft';
    }
}
```

## 🧪 Testing the Installation

Create a simple test to verify everything is working:

```php
<?php

use App\Models\Post;

// Create a test post
$post = Post::create([
    'title' => 'Test Post',
    'content' => 'Original content',
    'status' => 'draft'
]);

// Save a draft
$post->title = 'Updated Test Post';
$draft = $post->saveDraft();

echo "Draft created with version: " . $draft->version;
// Output: Draft created with version: 1

// Check if model has drafts
if ($post->hasDrafts()) {
    echo "Model has " . $post->drafts()->count() . " draft(s)";
}

// Publish the draft
$post->publishDraft();
echo "Draft published successfully!";
```

## 🐛 Troubleshooting

### Common Issues

#### Migration Fails
```bash
# If you get foreign key constraint errors
php artisan migrate:fresh
```

#### Service Provider Not Loaded
```bash
# Clear application cache
php artisan config:clear
php artisan cache:clear
```

#### Trait Not Found
Make sure your model imports the correct namespace:
```php
use Grazulex\LaravelDraftable\Traits\HasDrafts;
```

### Database Specific Notes

#### MySQL
- Requires MySQL 5.7+ for JSON column support
- Uses `utf8mb4` charset by default

#### PostgreSQL  
- Requires PostgreSQL 10+ for improved JSON support
- Uses `jsonb` columns for better performance

#### SQLite
- Requires SQLite 3.8+ for JSON functions
- Perfect for testing and development

## ✅ Verification Checklist

- [ ] Package installed via Composer
- [ ] Migrations published and run
- [ ] Configuration published (if needed)
- [ ] `HasDrafts` trait added to models
- [ ] Test draft creation works
- [ ] Test draft publishing works

## 🔗 Next Steps

✅ **Installation Complete!** 

Continue with:
- [Getting Started Guide](Getting-Started) - Your first draft workflow
- [Core Concepts](Concepts) - Understanding the system
- [Examples](Examples) - Real-world implementations

---

**📚 Quick Navigation:** [Home](Home) • [Installation](Installation) • [Getting Started](Getting-Started) • [Concepts](Concepts) • [Commands](Commands) • [Examples](Examples) • [API Reference](API-Reference) • [Changelog](Changelog)
composer require grazulex/laravel-draftable
```

## Service Provider

The package will automatically register its service provider.

## Configuration

Publish the configuration file:

```bash
php artisan vendor:publish --tag="laravel-draftable-config"
```

This will create a `config/laravel-draftable.php` file where you can customize the package behavior.

## Environment Variables

You can configure the package using the following environment variables:

```env
laravel-draftable_ENABLED=true
```
