# 📋 API Reference

Complete documentation of all classes, methods, and interfaces provided by Laravel Draftable.

## 🏗️ Core Classes

### HasDrafts Trait

The main trait that adds draft functionality to your Eloquent models.

```php
use Grazulex\LaravelDraftable\Traits\HasDrafts;

class Post extends Model
{
    use HasDrafts;
}
```

#### Methods

##### `drafts(): MorphMany`
Get all drafts for this model.

```php
$post = Post::find(1);
$allDrafts = $post->drafts; // Returns collection of Draft models
```

##### `latestDraft(): ?Draft`
Get the most recent draft for this model.

```php
$latestDraft = $post->latestDraft();
// Returns Draft model or null if no drafts exist
```

##### `publishedDrafts(): MorphMany`
Get only published drafts.

```php
$publishedDrafts = $post->publishedDrafts;
```

##### `unpublishedDrafts(): MorphMany`
Get only unpublished drafts.

```php
$unpublishedDrafts = $post->unpublishedDrafts;
```

##### `saveDraft(array $attributes = [], ?int $userId = null): Draft`
Save the current model state as a draft.

**Parameters:**
- `$attributes` (array) - Additional attributes to include in the draft
- `$userId` (int|null) - User ID who created the draft (defaults to `Auth::id()`)

**Returns:** `Draft` - The created draft instance

```php
// Basic usage
$draft = $post->saveDraft();

// With additional attributes
$draft = $post->saveDraft(['notes' => 'Work in progress']);

// With specific user
$draft = $post->saveDraft([], $userId);
```

##### `publishDraft(?Draft $draft = null, ?array $fields = null): bool`
Publish a draft by applying it to the model.

**Parameters:**
- `$draft` (Draft|null) - Specific draft to publish (defaults to latest)
- `$fields` (string[]|null) - Only apply these payload fields (defaults to the whole payload)

**Returns:** `bool` - Success status (`false` when there is no draft or it is already published)

**Throws:** `InvalidArgumentException` - When `$fields` is empty or names a field missing from the draft payload

```php
// Publish latest draft
$success = $post->publishDraft();

// Publish specific draft
$draft = $post->drafts()->where('version', 2)->first();
$success = $post->publishDraft($draft);

// Publish only the title of the latest draft
$success = $post->publishDraft(fields: ['title']);
```

**Partial publication:** when `$fields` is given, only those fields are applied to the model. The rest of the draft is kept as is:

- the draft keeps its full payload and stays **unpublished**, so the remaining fields can be published later (`publishDraft($draft)` or another `publishDraft($draft, fields: [...])`);
- a `DraftPartiallyPublished` event is dispatched instead of `DraftPublished`;
- when the given fields cover the whole payload, the call behaves like a full publication: the draft is marked as published and `DraftPublished` is dispatched.

##### `restoreVersion(int $versionId): bool`
Restore the model to a previous version.

**Parameters:**
- `$versionId` (int) - Version number to restore to

**Returns:** `bool` - Success status

```php
$success = $post->restoreVersion(3);
```

##### `hasDrafts(): bool`
Check if the model has any drafts.

```php
if ($post->hasDrafts()) {
    echo "This model has drafts";
}
```

##### `hasUnpublishedDrafts(): bool`
Check if the model has unpublished drafts.

```php
if ($post->hasUnpublishedDrafts()) {
    echo "This model has unpublished changes";
}
```

##### `getCurrentVersion(): int`
Get the current version number.

```php
$currentVersion = $post->getCurrentVersion(); // Returns 0 if no drafts
```

##### `getDraftableAttributes(): array`
Get the attributes that should be included in drafts.

```php
$draftableAttrs = $post->getDraftableAttributes();
// Returns array of attribute names
```

##### `isDraft(): bool`
Check if this model instance represents a draft.

```php
if ($post->isDraft()) {
    echo "This is a draft version";
}
```

##### `getDraftPayload(array $additionalAttributes = []): array`
Get the current state of the model as a draft payload.

**Parameters:**
- `$additionalAttributes` (array) - Additional attributes to include

**Returns:** `array` - Model data formatted for draft storage

```php
$payload = $post->getDraftPayload();
$payloadWithExtra = $post->getDraftPayload(['metadata' => $extraData]);
```

#### Configuration Methods

These methods can be overridden in your model for custom behavior:

##### `shouldAutoSaveDraft(): bool`
Determine if a draft should be auto-saved when the model is saved.

```php
public function shouldAutoSaveDraft(): bool
{
    return $this->status === 'draft';
}
```

##### `shouldAutoPublishDraft(): bool`
Determine if a new draft should be published as soon as it is created. Returns the `auto_publish` setting by default.

```php
public function shouldAutoPublishDraft(): bool
{
    return $this->status !== 'review';
}
```

---

## 📄 Draft Model

The `Draft` model represents a stored version of your model's state.

```php
use Grazulex\LaravelDraftable\Models\Draft;
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `id` | `int` | Primary key |
| `draftable_type` | `string` | Model class name |
| `draftable_id` | `int` | Model instance ID |
| `payload` | `array` | Stored model data |
| `version` | `int` | Version number |
| `created_by` | `int\|null` | User who created the draft |
| `published_at` | `Carbon\|null` | When the draft was published |
| `created_at` | `Carbon` | When the draft was created |
| `updated_at` | `Carbon` | When the draft was last updated |

### Methods

##### `draftable(): MorphTo`
Get the parent model this draft belongs to.

```php
$draft = Draft::find(1);
$post = $draft->draftable; // Returns the Post model
```

##### `creator(): BelongsTo`
Get the user who created this draft.

```php
$user = $draft->creator;
```

##### `isPublished(): bool`
Check if this draft has been published.

```php
if ($draft->isPublished()) {
    echo "This draft is published";
}
```

##### `isUnpublished(): bool`
Check if this draft is unpublished.

```php
if ($draft->isUnpublished()) {
    echo "This draft is not yet published";
}
```

##### `markAsPublished(): bool`
Mark this draft as published.

```php
$success = $draft->markAsPublished();
```

##### `getPayloadValue(string $key, mixed $default = null): mixed`
Get a specific value from the draft payload.

**Parameters:**
- `$key` (string) - The payload key to retrieve
- `$default` (mixed) - Default value if key doesn't exist

```php
$title = $draft->getPayloadValue('title');
$status = $draft->getPayloadValue('status', 'draft');
```

##### `setPayloadValue(string $key, mixed $value): void`
Set a specific value in the draft payload.

**Parameters:**
- `$key` (string) - The payload key to set
- `$value` (mixed) - The value to set

```php
$draft->setPayloadValue('title', 'New Title');
$draft->save();
```

##### `applyToModel(): bool`
Apply this draft's payload to its parent model.

```php
$success = $draft->applyToModel();
```

### Static Methods

##### `getNextVersionFor(Model $model): int`
Get the next version number for a model.

```php
$nextVersion = Draft::getNextVersionFor($post); // Returns 1, 2, 3, etc.
```

> The value is computed from the highest existing version and is not reserved. Two concurrent callers can get the same number; the unique index on `(draftable_type, draftable_id, version)` rejects the second insert. Use `saveDraft()`, which retries on that conflict, instead of creating drafts by hand with this number.

### Query Scopes

##### `published()`
Filter to only published drafts.

```php
$publishedDrafts = Draft::published()->get();
```

##### `unpublished()`
Filter to only unpublished drafts.

```php
$unpublishedDrafts = Draft::unpublished()->get();
```

##### `version(int $version)`
Filter by specific version number.

```php
$specificVersion = Draft::version(2)->get();
```

---

## 🔧 DraftManager Service

The `DraftManager` class handles the business logic for draft operations.

```php
use Grazulex\LaravelDraftable\Services\DraftManager;

$draftManager = app(DraftManager::class);
```

### Methods

##### `saveDraft($model, array $additionalAttributes = [], ?int $userId = null): Draft`
Save a model's current state as a draft. Afterwards, versions beyond `max_versions` are deleted, `DraftCreated` is dispatched (unless `events.draft_created` is `false`) and, when `auto_publish` is enabled for the model, the new draft is published.

**Parameters:**
- `$model` (Model&HasDrafts) - The model to save as draft
- `$additionalAttributes` (array) - Additional attributes to include
- `$userId` (int|null) - User ID who created the draft

**Returns:** `Draft` - The created draft

**Throws:** `Illuminate\Database\UniqueConstraintViolationException` - When no free version number is found after 5 attempts (concurrent saves of the same model)

The draft gets the next version number of the model. If a concurrent save takes that number first, the insert is retried with a new number. Each attempt runs in its own transaction (a savepoint inside an existing transaction).

```php
$draft = $draftManager->saveDraft($post);
$draft = $draftManager->saveDraft($post, ['notes' => 'WIP'], $userId);
```

##### `publishDraft($model, ?Draft $draft = null, ?array $fields = null): bool`
Publish a draft by applying it to the model.

**Parameters:**
- `$model` (Model&HasDrafts) - The model to publish
- `$draft` (Draft|null) - Specific draft to publish (defaults to latest)
- `$fields` (string[]|null) - Only apply these payload fields; the draft stays unpublished unless they cover its whole payload (see `HasDrafts::publishDraft()`)

**Returns:** `bool` - Success status

**Throws:** `InvalidArgumentException` - When `$fields` is empty or names a field missing from the draft payload

```php
$success = $draftManager->publishDraft($post);
$success = $draftManager->publishDraft($post, $specificDraft);
$success = $draftManager->publishDraft($post, $specificDraft, ['title']);
```

##### `restoreVersion($model, int $versionId): bool`
Restore a model to a previous version.

**Parameters:**
- `$model` (Model&HasDrafts) - The model to restore
- `$versionId` (int) - Version number to restore to

**Returns:** `bool` - Success status

```php
$success = $draftManager->restoreVersion($post, 3);
```

##### `cleanupOldDrafts($model): int`
Delete the oldest drafts of the model beyond the `max_versions` limit (does nothing when `max_versions` is `0`). Called automatically by `saveDraft()`.

**Parameters:**
- `$model` (Model&HasDrafts) - The model to clean up

**Returns:** `int` - Number of drafts deleted

```php
$deletedCount = $draftManager->cleanupOldDrafts($post);
```

##### `previewDraft($model, Draft $draft): Model`
Preview a draft without applying it to the model.

**Parameters:**
- `$model` (Model&HasDrafts) - The base model
- `$draft` (Draft) - The draft to preview

**Returns:** `Model` - A model instance with draft data (not saved)

```php
$previewModel = $draftManager->previewDraft($post, $draft);
echo $previewModel->title; // Shows draft title
echo $post->title;         // Shows original title (unchanged)
```

##### `hasConflicts($model): bool`
Check if a model has conflicting drafts (multiple unpublished).

**Parameters:**
- `$model` (Model&HasDrafts) - The model to check

**Returns:** `bool` - True if conflicts exist

```php
if ($draftManager->hasConflicts($post)) {
    echo "Multiple unpublished drafts found!";
}
```

##### `autoPublishDrafts($model): bool`
Publish the latest draft of the model if it is unpublished and auto-publishing is enabled for the model (`shouldAutoPublishDraft()`, which reads `auto_publish` by default). `saveDraft()` already does this for each new draft; this method is useful for drafts created while the option was off.

**Parameters:**
- `$model` (Model&HasDrafts) - The model to auto-publish

**Returns:** `bool` - Success status

```php
$success = $draftManager->autoPublishDrafts($post);
```

---

## 🔍 DraftDiff Service

The `DraftDiff` class provides version comparison capabilities.

```php
use Grazulex\LaravelDraftable\Services\DraftDiff;

$draftDiff = app(DraftDiff::class);
```

### Methods

##### `compare(Draft $draft1, Draft $draft2): array`
Compare two drafts and return differences.

**Parameters:**
- `$draft1` (Draft) - First draft to compare
- `$draft2` (Draft) - Second draft to compare

**Returns:** `array` - Structured diff data

```php
$diff = $draftDiff->compare($oldDraft, $newDraft);

// Example return structure:
[
    'title' => [
        'type' => 'modified',
        'old' => 'Original Title',
        'new' => 'Updated Title'
    ],
    'content' => [
        'type' => 'added',
        'old' => null,
        'new' => 'New content here'
    ]
]
```

##### `compareModels(Model $model1, Model $model2): array`
Compare two model instances directly.

**Parameters:**
- `$model1` (Model) - First model to compare
- `model2` (Model) - Second model to compare

**Returns:** `array` - Structured diff data

```php
$diff = $draftDiff->compareModels($post1, $post2);
```

##### `getSummary(array $diff): array`
Get a summary of changes from a diff.

**Parameters:**
- `$diff` (array) - Diff data from compare methods

**Returns:** `array` - Summary statistics

```php
$summary = $draftDiff->getSummary($diff);

// Example return:
[
    'modified' => 2,
    'added' => 1,
    'removed' => 0,
    'unchanged' => 3
]
```

### Change Types

The diff service identifies these change types:

- **`modified`** - Field value changed
- **`added`** - New field added to second version
- **`removed`** - Field removed from second version
- **`unchanged`** - Field value is identical

---

## 🎭 Events

Laravel Draftable fires several events during the draft lifecycle.

### DraftCreated

Fired when a new draft is created.

```php
use Grazulex\LaravelDraftable\Events\DraftCreated;

Event::listen(DraftCreated::class, function (DraftCreated $event) {
    $draft = $event->draft;  // The created Draft model
    $model = $event->model;  // The parent model
});
```

### DraftPublished

Fired when a draft is published.

```php
use Grazulex\LaravelDraftable\Events\DraftPublished;

Event::listen(DraftPublished::class, function (DraftPublished $event) {
    $draft = $event->draft;  // The published Draft model
    $model = $event->model;  // The updated parent model
});
```

### DraftPartiallyPublished

Fired when only some fields of a draft are published with `publishDraft($draft, fields: [...])`. The draft stays unpublished. Can be disabled with the `events.draft_partially_published` configuration key.

```php
use Grazulex\LaravelDraftable\Events\DraftPartiallyPublished;

Event::listen(DraftPartiallyPublished::class, function (DraftPartiallyPublished $event) {
    $draft = $event->draft;   // The draft, still unpublished
    $model = $event->model;   // The updated parent model
    $fields = $event->fields; // The fields applied to the model, e.g. ['title']
});
```

### VersionRestored

Fired when a version is restored.

```php
use Grazulex\LaravelDraftable\Events\VersionRestored;

Event::listen(VersionRestored::class, function (VersionRestored $event) {
    $model = $event->model;    // The restored model
    $version = $event->version; // Version number restored to
    $draft = $event->draft;    // The new draft created from restoration
});
```

---

## ⚙️ Configuration

All configuration options available in `config/laravel-draftable.php`.

### Configuration Keys

##### `enabled`
**Type:** `bool`  
**Default:** `true`  
Enable or disable the package globally.

##### `table_name`
**Type:** `string`  
**Default:** `'drafts'`  
The database table name for storing drafts.

##### `user_model`
**Type:** `string`  
**Default:** `'App\\Models\\User'`  
The model class used for tracking draft creators.

##### `auto_save_draft`
**Type:** `bool`  
**Default:** `false`  
Automatically save drafts when models are saved.

##### `auto_publish`
**Type:** `bool`  
**Default:** `false`  
Publish every draft created by `saveDraft()` (including the draft created by `restoreVersion()`) immediately. Can be overridden per model with `shouldAutoPublishDraft()`.

##### `max_versions`
**Type:** `int`  
**Default:** `10`  
Maximum number of draft versions to keep per model. Enforced after each `saveDraft()`: the oldest versions beyond the limit are deleted. Set to `0` for unlimited.

##### `events`
**Type:** `array<string, bool>`  
**Default:** `['draft_created' => true, 'draft_published' => true, 'version_restored' => true]`  
Enable or disable the dispatch of `DraftCreated`, `DraftPublished` and `VersionRestored`.

##### `cleanup.enabled`
**Type:** `bool`  
**Default:** `false`  
Schedule `draftable:clear-old --force` daily through the Laravel scheduler.

##### `cleanup.days_to_keep`
**Type:** `int`  
**Default:** `90`  
Default value of the `--days` option of `draftable:clear-old`.

##### `cleanup.keep_published`
**Type:** `bool`  
**Default:** `true`  
When `true`, `draftable:clear-old` never deletes published drafts.

---

## 🔌 Interfaces

### Draftable Interface

Models using `HasDrafts` automatically implement this interface.

```php
use Grazulex\LaravelDraftable\Contracts\Draftable;

interface Draftable
{
    public function getKey();
    public function fill(array $attributes);
    public function save(array $options = []);
    public function drafts(): MorphMany;
    public function latestDraft(): ?Draft;
    public function publishedDrafts(): MorphMany;
    public function unpublishedDrafts(): MorphMany;
    public function saveDraft(array $attributes = [], ?int $userId = null): Draft;
    public function publishDraft(?Draft $draft = null): bool;
    public function restoreVersion(int $versionId): bool;
    public function hasDrafts(): bool;
    public function hasUnpublishedDrafts(): bool;
    public function getCurrentVersion(): int;
    public function getDraftableAttributes(): array;
    public function isDraft(): bool;
    public function getDraftPayload(array $additionalAttributes = []): array;
}
```

---

## 🚀 Helper Methods

### Global Helpers

Laravel Draftable doesn't provide global helper functions, but you can create your own:

```php
// In a service provider or helper file

if (!function_exists('draft_diff')) {
    function draft_diff(Draft $draft1, Draft $draft2): array
    {
        return app(\Grazulex\LaravelDraftable\Services\DraftDiff::class)
            ->compare($draft1, $draft2);
    }
}

if (!function_exists('save_draft')) {
    function save_draft($model, array $attributes = [], ?int $userId = null): Draft
    {
        return app(\Grazulex\LaravelDraftable\Services\DraftManager::class)
            ->saveDraft($model, $attributes, $userId);
    }
}
```

### Model Macros

You can add custom functionality using Eloquent macros:

```php
// In a service provider boot method

Builder::macro('withDraftCounts', function () {
    return $this->withCount([
        'drafts',
        'drafts as unpublished_drafts_count' => function ($query) {
            $query->whereNull('published_at');
        }
    ]);
});

// Usage:
$posts = Post::withDraftCounts()->get();
foreach ($posts as $post) {
    echo "Total drafts: {$post->drafts_count}";
    echo "Unpublished: {$post->unpublished_drafts_count}";
}
```

---

## 📊 Database Schema

### Drafts Table

The migration creates this table structure:

```sql
CREATE TABLE `drafts` (
  `id` bigint unsigned NOT NULL AUTO_INCREMENT,
  `draftable_type` varchar(255) NOT NULL,
  `draftable_id` bigint unsigned NOT NULL,
  `payload` json NOT NULL,
  `version` bigint unsigned NOT NULL DEFAULT '1',
  `created_by` bigint unsigned NULL,
  `published_at` timestamp NULL DEFAULT NULL,
  `created_at` timestamp NULL DEFAULT NULL,
  `updated_at` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `drafts_draftable_type_draftable_id_index` (`draftable_type`,`draftable_id`),
  KEY `drafts_version_index` (`version`),
  KEY `drafts_published_at_index` (`published_at`),
  KEY `drafts_created_by_index` (`created_by`),
  UNIQUE KEY `drafts_draftable_version_unique` (`draftable_type`,`draftable_id`,`version`),
  CONSTRAINT `drafts_created_by_foreign` FOREIGN KEY (`created_by`) REFERENCES `users` (`id`)
);
```

---

**📚 Quick Navigation:** [Home](Home) • [Installation](Installation) • [Getting Started](Getting-Started) • [Concepts](Concepts) • [Commands](Commands) • [Examples](Examples) • [API Reference](API-Reference) • [Changelog](Changelog)

// Check if model has any drafts
public function hasDrafts(): bool

// Get count of drafts for this model
public function getDraftCount(): int

// Get current version number
public function getCurrentVersion(): int
```

#### Version Control

```php
// Restore model to a specific version
public function restoreVersion(int $versionId): bool

// Compare two drafts and return differences
public function compareDrafts(Draft $draft1, Draft $draft2): array
```

### Relationships

```php
// Get all drafts (published and unpublished)
public function drafts(): MorphMany

// Get only unpublished drafts
public function unpublishedDrafts(): Builder

// Get only published drafts  
public function publishedDrafts(): Builder
```

### Configuration Properties

```php
// Enable automatic draft saving on model updates
protected bool $autoSaveDrafts = false;

// Specify which attributes to include in drafts
protected array $draftableAttributes = [];

// Include additional data in draft payload
protected array $additionalDraftData = [];
```

## 🗃️ Draft Model

The Eloquent model representing individual draft versions.

### Properties

```php
// Fillable attributes
protected $fillable = [
    'draftable_type',
    'draftable_id', 
    'payload',
    'version',
    'created_by',
    'published_at'
];

// Casts
protected $casts = [
    'payload' => 'array',
    'version' => 'integer',
    'published_at' => 'datetime'
];
```

### Methods

#### Status Checks

```php
// Check if draft is published
public function isPublished(): bool

// Check if draft is unpublished
public function isUnpublished(): bool

// Mark draft as published
public function markAsPublished(): void
```

#### Payload Operations

```php
// Get value from payload
public function getPayloadValue(string $key, mixed $default = null): mixed

// Set value in payload
public function setPayloadValue(string $key, mixed $value): void
```

#### Model Operations

```php
// Apply draft data to the draftable model
public function applyToModel(): bool

// Get next version number for this model
public function getNextVersion(): int
```

### Relationships

```php
// Get the model this draft belongs to
public function draftable(): MorphTo

// Get the user who created this draft
public function creator(): BelongsTo
```

### Scopes

```php
// Filter published drafts
public function scopePublished(Builder $query): Builder

// Filter unpublished drafts  
public function scopeUnpublished(Builder $query): Builder

// Filter by version number
public function scopeVersion(Builder $query, int $version): Builder
```

## 🔍 DraftDiff Service

Service for comparing draft versions and models.

### Methods

#### Draft Comparison

```php
// Compare two drafts
public function compare(Draft $draft1, Draft $draft2): array

// Compare draft with its draftable model
public function compareWithModel(Model $model, Draft $draft): array

// Compare two models directly
public function compareModels(Model $model1, Model $model2): array
```

#### Analysis

```php
// Get summary of differences
public function getSummary(array $differences): string

// Check if there are any differences
public function hasDifferences(array $differences): bool

// Get count of changed fields
public function getChangeCount(array $differences): int
```

#### Formatting

```php
// Format differences for human reading
public function formatForHumans(array $differences): array

// Format differences as table data
public function formatAsTable(array $differences): array
```

### Return Format

Comparison methods return arrays in this format:

```php
[
    'field_name' => [
        'type' => 'added|removed|modified',
        'old' => 'previous_value',  // null for 'added'
        'new' => 'new_value'        // null for 'removed'
    ]
]
```

## 🎛️ DraftManager Service

Central service for managing draft operations.

### Methods

#### Core Operations

```php
// Save model as draft
public function saveDraft(Model $model, array $additionalData = []): Draft

// Publish latest draft for model
public function publishDraft(Model $model): bool

// Restore model to specific version
public function restoreVersion(Model $model, int $versionId): bool
```

#### Querying

```php
// Get all drafts for a model
public function getDrafts(Model $model): Collection

// Get unpublished drafts for a model
public function getUnpublishedDrafts(Model $model): Collection

// Get published drafts for a model
public function getPublishedDrafts(Model $model): Collection

// Check if model has drafts
public function hasDrafts(Model $model): bool

// Get draft count for model
public function getDraftCount(Model $model): int
```

#### Comparison

```php
// Compare two drafts
public function compareDrafts(Draft $draft1, Draft $draft2): array

// Compare model with draft
public function compareWithDraft(Model $model, Draft $draft): array
```

#### Maintenance

```php
// Delete versions beyond max_versions for a model
public function cleanupOldDrafts($model): int

// Delete specific draft
public function deleteDraft(Draft $draft): bool
```

## 🎪 Events

Laravel Draftable fires several events during operations.

### DraftCreated

Fired when a new draft is created.

```php
use Grazulex\LaravelDraftable\Events\DraftCreated;

class DraftCreated
{
    public function __construct(
        public Draft $draft
    ) {}
}
```

### DraftPublished

Fired when a draft is published.

```php
use Grazulex\LaravelDraftable\Events\DraftPublished;

class DraftPublished
{
    public function __construct(
        public Draft $draft
    ) {}
}
```

### DraftPartiallyPublished

Fired when only some fields of a draft are published. The draft stays unpublished.

```php
use Grazulex\LaravelDraftable\Events\DraftPartiallyPublished;

class DraftPartiallyPublished
{
    public function __construct(
        public Draft $draft,
        public Model $model,
        public array $fields
    ) {}
}
```

### VersionRestored

Fired when a model is restored to a previous version.

```php
use Grazulex\LaravelDraftable\Events\VersionRestored;

class VersionRestored
{
    public function __construct(
        public Model $model,
        public Draft $draft,
        public int $versionId
    ) {}
}
```

### Event Listeners

```php
// In EventServiceProvider
protected $listen = [
    DraftCreated::class => [
        NotifyEditorsOfNewDraft::class,
        UpdateSearchIndex::class,
    ],
    DraftPublished::class => [
        ClearModelCache::class,
        UpdateSitemap::class,
    ],
    VersionRestored::class => [
        LogVersionRestore::class,
        NotifyModelOwner::class,
    ],
];
```

## ⚙️ Configuration

### Config File

```php
// config/laravel-draftable.php
return [
    'enabled' => true,

    // Table name for storing drafts
    'table_name' => 'drafts',

    // Model used for tracking who created drafts
    'user_model' => 'App\\Models\\User',

    // Automatically save a draft when the model is saved
    'auto_save_draft' => false,

    // Publish each draft as soon as saveDraft() creates it
    'auto_publish' => false,

    // Versions kept per model after each saveDraft() (0 = unlimited)
    'max_versions' => 10,

    // Dispatch of each package event
    'events' => [
        'draft_created' => true,
        'draft_published' => true,
        'version_restored' => true,
    ],

    // Settings of the draftable:clear-old command
    'cleanup' => [
        'enabled' => false,       // Schedule "draftable:clear-old --force" daily
        'days_to_keep' => 90,     // Default --days value
        'keep_published' => true, // Never delete published drafts
    ],
];
```

### Service Registration

The package automatically registers these services:

```php
// Available through dependency injection
app(DraftManager::class)
app(DraftDiff::class)

// Or using the container
$this->app->make(DraftManager::class)
$this->app->make(DraftDiff::class)
```

## 📋 Artisan Commands

### laravel-draftable:list

List and filter drafts.

```php
// Command signature
laravel-draftable:list
    {--model= : Filter by model type}
    {--status= : Filter by status (published/unpublished)}
    {--limit=20 : Limit number of results}
```

### laravel-draftable:diff

Compare draft versions.

```php
// Command signature  
laravel-draftable:diff
    {model : Model class name}
    {id : Model ID}
    {--versions= : Comma-separated version numbers}
    {--format=table : Output format (table/json/yaml)}
```

### draftable:clear-old

Clean up old drafts. Published drafts are kept unless `cleanup.keep_published` is `false`.

```php
// Command signature
draftable:clear-old
    {--days= : Delete drafts older than X days (defaults to cleanup.days_to_keep, 90)}
    {--dry-run : Show what would be deleted without deleting}
    {--force : Skip confirmation prompt}
```

## 🔒 Draftable Interface

Contract that draftable models can implement.

```php
interface Draftable
{
    // Get attributes that should be included in drafts
    public function getDraftableAttributes(): array;
    
    // Get additional data to include in draft payload  
    public function getAdditionalDraftData(): array;
    
    // Determine if auto-save is enabled
    public function shouldAutoSaveDrafts(): bool;
}
```

## 🗄️ Database Schema

### Drafts Table

```sql
CREATE TABLE `drafts` (
  `id` bigint unsigned NOT NULL AUTO_INCREMENT,
  `draftable_type` varchar(255) NOT NULL,
  `draftable_id` bigint unsigned NOT NULL,
  `payload` json NOT NULL,
  `version` bigint unsigned NOT NULL DEFAULT '1',
  `created_by` bigint unsigned DEFAULT NULL,
  `published_at` timestamp NULL DEFAULT NULL,
  `created_at` timestamp NULL DEFAULT NULL,
  `updated_at` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `drafts_draftable_type_draftable_id_index` (`draftable_type`,`draftable_id`),
  KEY `drafts_published_at_index` (`published_at`),
  KEY `drafts_version_index` (`version`),
  KEY `drafts_created_by_foreign` (`created_by`),
  CONSTRAINT `drafts_created_by_foreign` FOREIGN KEY (`created_by`) REFERENCES `users` (`id`)
);
```

### Performance Indexes

- `draftable_type` + `draftable_id`: Fast model lookups
- `published_at`: Quick published/unpublished filtering  
- `version`: Efficient version queries
- `created_by`: User-based filtering

**🎯 This comprehensive API provides everything needed for enterprise-grade draft management!**
