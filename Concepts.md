# Core Concepts

# 📚 Core Concepts

Understanding the fundamental concepts behind Laravel Draftable's architecture and how drafts, versions, and publishing workflows work together.

## 🎯 Overview

Laravel Draftable follows a simple but powerful philosophy: **every change should be tracked, every version should be restorable, and publishing should be intentional**. The system is built around four core concepts:

1. **Drafts** - Saved states of your models
2. **Versions** - Sequential numbering of changes  
3. **Publishing** - Making drafts live
4. **Restoration** - Going back to previous states

## 📝 Draft Management

### What is a Draft?

A **draft** is a snapshot of your model's state at a specific point in time. Unlike traditional "draft" concepts where content is either published or not, Laravel Draftable treats every saved state as a draft version that can be managed independently.

```php
// Each save creates a new draft version
$post = Post::create(['title' => 'Initial']);

$post->title = 'Updated';
$draft1 = $post->saveDraft(); // Version 1

$post->title = 'Final';  
$draft2 = $post->saveDraft(); // Version 2
```

### Draft Storage Structure

Drafts are stored in a separate `drafts` table with this structure:

```json
{
    "id": 1,
    "draftable_type": "App\Models\Post",
    "draftable_id": 123,
    "payload": {
        "title": "My Updated Title",
        "content": "Updated content...",
        "status": "draft"
    },
    "version": 2,
    "created_by": 1,
    "published_at": null,
    "created_at": "2024-01-15 10:30:00",
    "updated_at": "2024-01-15 10:30:00"
}
```

### Draftable Attributes

By default, all `$fillable` attributes are included in drafts. You can customize this:

```php
class Post extends Model
{
    use HasDrafts;
    
    protected $fillable = ['title', 'content', 'status', 'meta_data'];
    
    // Only these will be saved in drafts
    protected $draftable = ['title', 'content', 'status'];
}
```

## 🕒 Version Control

### Sequential Versioning

Every draft gets an auto-incrementing version number per model:

```php
$post = Post::create(['title' => 'Original']);

$post->saveDraft(); // Version 1
$post->saveDraft(); // Version 2  
$post->saveDraft(); // Version 3

echo $post->getCurrentVersion(); // 3
```

### Concurrent Saves

Version numbers stay unique even when two requests save a draft of the same model at the same time:

- A unique index on `(draftable_type, draftable_id, version)` makes the database reject a second draft with an existing version number.
- When `saveDraft()` hits that conflict, it computes the next version again and retries the insert, up to 5 attempts. Each attempt runs in its own transaction (a savepoint when called inside your own transaction), so a rejected insert does not break the surrounding transaction.
- If every attempt conflicts, the `Illuminate\Database\UniqueConstraintViolationException` is thrown and no draft is saved.

Version numbers are unique and increasing, but not guaranteed to be gapless: a number freed by deleting a draft is not reused unless it was the highest one.

### Version Lifecycle

Each version goes through these states:

1. **Created** - Draft is saved
2. **Unpublished** - Draft exists but isn't live
3. **Published** - Draft is applied to the model
4. **Removed** - Old draft deleted by the `max_versions` limit or by `draftable:clear-old`

```php
$draft = $post->saveDraft();

// Check states
$draft->isUnpublished(); // true
$draft->isPublished();   // false

$post->publishDraft($draft);

$draft->fresh()->isPublished(); // true
```

### Version Metadata

Each draft includes rich metadata:

```php
$draft = $post->latestDraft();

echo $draft->version;      // 3
echo $draft->created_by;   // User ID who created it
echo $draft->created_at;   // When it was created
echo $draft->published_at; // When it was published (if ever)
echo $draft->publish_at;   // When it is scheduled to be published (if scheduled)
```

## 🚀 Publishing Workflows

### Manual Publishing

The most common workflow - publish when ready:

```php
// Make changes
$post->title = 'Ready for publication';
$post->content = 'Finalized content';

// Save as draft
$draft = $post->saveDraft();

// Review, approve, then publish
$post->publishDraft($draft);
```

### Partial Publishing

Publish the validated fields of a draft while the others are still in progress:

```php
$draft = $post->saveDraft([
    'title' => 'Validated title',
    'content' => 'Still being written...',
]);

// Only the title goes live
$post->publishDraft($draft, fields: ['title']);

$post->fresh()->title;           // 'Validated title'
$draft->fresh()->isPublished();  // false - the content is still pending

// Later, publish the rest
$post->publishDraft($draft);
$draft->fresh()->isPublished();  // true
```

The rest of the draft is left untouched: the draft keeps its full payload and stays unpublished, so it can still be reviewed, compared, restored or published later. It is marked as published only when the selected fields cover its whole payload. A partial publication dispatches `DraftPartiallyPublished` (with the list of published fields) instead of `DraftPublished`. Naming a field that is not in the draft payload, or passing an empty list, throws an `InvalidArgumentException`.

### Scheduled Publishing

Publish a draft automatically at a given date:

```php
$draft = $post->saveDraft(['title' => 'Monday announcement']);

$post->scheduleDraft(Carbon::parse('2026-12-07 08:00'), $draft);

$draft->fresh()->isScheduled(); // true
$post->scheduledDrafts()->count(); // 1

// Changed your mind?
$post->unscheduleDraft($draft);
```

The date is stored in the draft's `publish_at` column. Due drafts are published by the `draftable:publish-scheduled` command, run every minute by the package when `scheduled_publication.enabled` is `true`, or by the `PublishScheduledDrafts` job (see [Commands](Commands)). The publication is a full `publishDraft()`: `DraftPublished` is dispatched, followed by `ScheduledDraftPublished`. With authorization enabled, `scheduleDraft()` and `unscheduleDraft()` check the `publish_draft` ability; the publication itself runs without a user.

### Auto-Publishing

When `auto_publish` is enabled, every draft created by `saveDraft()` is published right away: its payload is applied to the model, the draft is marked as published and `DraftPublished` is dispatched. This also applies to the draft created by `restoreVersion()`.

```php
// config/laravel-draftable.php
'auto_publish' => true,

$draft = $post->saveDraft(['title' => 'Live now']);

$draft->isPublished();   // true
$post->fresh()->title;   // 'Live now'
```

Decide per model by overriding `shouldAutoPublishDraft()` (it returns the `auto_publish` setting by default):

```php
class Post extends Model
{
    use HasDrafts;

    public function shouldAutoPublishDraft(): bool
    {
        // Only posts that are not under review go live immediately
        return $this->status !== 'review';
    }
}
```

Combined with `auto_save_draft`, a single draft is created for each `save()` and it is published immediately.

`DraftManager::autoPublishDrafts($model)` publishes the latest unpublished draft of a model when auto-publishing is enabled for it, which is useful for drafts created while the option was off.

### Conditional Publishing

Implement business logic for publishing:

```php
class Post extends Model 
{
    use HasDrafts;
    
    public function publishDraft(?Draft $draft = null): bool
    {
        // Custom validation before publishing
        if (!$this->isReadyForPublication()) {
            return false;
        }
        
        return parent::publishDraft($draft);
    }
    
    private function isReadyForPublication(): bool
    {
        return strlen($this->title) > 10 && 
               strlen($this->content) > 100;
    }
}
```

## 🔍 Version Comparison

### Diff Analysis

Laravel Draftable provides powerful diff capabilities:

```php
use Grazulex\LaravelDraftable\Services\DraftDiff;

$draftDiff = app(DraftDiff::class);

$diff = $draftDiff->compare($oldDraft, $newDraft);

// Results in structured format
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
    ],
    'status' => [
        'type' => 'removed',
        'old' => 'published',
        'new' => null
    ]
]
```

### Change Types

The diff engine detects these change types:

- **`modified`** - Field value changed
- **`added`** - New field added
- **`removed`** - Field was removed
- **`unchanged`** - No change detected

### Model Comparison

Compare any two models directly:

```php
$model1 = Post::find(1);
$model2 = Post::find(2);

$diff = DraftDiff::compareModels($model1, $model2);
```

## ⏪ Restoration System

### Version Restoration

Go back to any previous version:

```php
// Restore to version 2
$restored = $post->restoreVersion(2);

if ($restored) {
    echo "Successfully restored to version 2";
}
```

### Restoration Process

When you restore a version:

1. The specified draft's payload is loaded
2. The model is updated with that data
3. A new draft is created (new version number)
4. Events are fired for tracking

```php
// Before restoration: versions 1, 2, 3
$post->restoreVersion(2);
// After restoration: versions 1, 2, 3, 4 (where 4 = copy of 2)
```

### Smart Restoration

Restoration creates a new version to maintain history:

```php
$post->getCurrentVersion(); // 3

$post->restoreVersion(1);   
$post->getCurrentVersion(); // 4 (new version with content from v1)

// Version 1 still exists unchanged
// Version 4 is a new draft with v1's content
```

## 📊 Events System

### Available Events

Laravel Draftable fires events throughout the lifecycle:

```php
use Grazulex\LaravelDraftable\Events\{
    DraftCreated,
    DraftPublished, 
    VersionRestored
};
```

### Event Payloads

Each event includes rich context:

```php
// DraftCreated
Event::listen(DraftCreated::class, function ($event) {
    $event->draft;  // The created draft
    $event->model;  // The parent model
});

// DraftPublished  
Event::listen(DraftPublished::class, function ($event) {
    $event->draft;  // The published draft
    $event->model;  // The updated model
});

// VersionRestored
Event::listen(VersionRestored::class, function ($event) {
    $event->model;   // The restored model
    $event->version; // Version number restored to
    $event->draft;   // The new draft created
});
```

### Event-Driven Workflows

Build powerful workflows with events:

```php
Event::listen(DraftPublished::class, function ($event) {
    // Update search index
    SearchIndex::update($event->model);
    
    // Send notifications
    Mail::to($event->model->author)
        ->send(new PostPublishedMail($event->model));
        
    // Clear cache
    Cache::forget("post.{$event->model->id}");
});
```

## 🔧 Advanced Configuration

### Cleanup Strategies

Control how old drafts are handled:

```php
// config/laravel-draftable.php
'max_versions' => 10, // After each saveDraft(), keep only the last 10 versions (0 = unlimited)

'cleanup' => [
    'enabled' => false,       // Run "draftable:clear-old --force" daily through the scheduler
    'days_to_keep' => 90,     // Default --days value of draftable:clear-old
    'keep_published' => true, // draftable:clear-old never deletes published drafts
],
```

`max_versions` is enforced every time a draft is saved: the oldest versions beyond the limit are deleted, whether or not they were published. `DraftManager::cleanupOldDrafts($model)` applies the same rule on demand.

### Performance Optimization

For high-volume applications:

```php
// Disable specific events for bulk operations
config([
    'laravel-draftable.events.draft_created' => false,
    'laravel-draftable.events.draft_published' => false,
    'laravel-draftable.events.version_restored' => false,
]);

// Use database transactions
DB::transaction(function () {
    $post->saveDraft();
    $post->publishDraft();
});
```

### Custom User Tracking

Track who creates drafts:

```php
// Automatic (uses Auth::id())
$post->saveDraft();

// Manual user assignment
$post->saveDraft([], $userId);

// Custom logic in model
class Post extends Model
{
    use HasDrafts;
    
    protected function getCurrentUserId(): ?int
    {
        return Auth::check() ? Auth::id() : null;
    }
}
```

## 🎭 Preview System

### Non-Destructive Previews

Preview drafts without applying changes:

```php
use Grazulex\LaravelDraftable\Services\DraftManager;

$draftManager = app(DraftManager::class);

// Get a preview model (doesn't modify original)
$preview = $draftManager->previewDraft($post, $draft);

echo $preview->title;   // Draft title
echo $post->title;      // Original unchanged
```

### Preview Use Cases

Perfect for:
- **Admin interfaces** - Show changes before approval
- **Content review** - Preview content in different states  
- **A/B testing** - Compare different versions
- **Rollback planning** - See what restoration would look like

## 🛡️ Conflict Resolution

### Detecting Conflicts

Multiple unpublished drafts indicate conflicts:

```php
use Grazulex\LaravelDraftable\Services\DraftManager;

$draftManager = app(DraftManager::class);

if ($draftManager->hasConflicts($post)) {
    echo "Multiple unpublished drafts found!";
    
    $conflicts = $post->unpublishedDrafts;
    foreach ($conflicts as $draft) {
        echo "Version {$draft->version} by User {$draft->created_by}";
    }
}
```

### Resolution Strategies

Handle conflicts appropriately:

```php
// Strategy 1: Publish latest and archive others
$latest = $post->latestDraft();
$post->publishDraft($latest);

// Strategy 2: Manual merge
$draft1 = $post->drafts()->where('version', 5)->first();
$draft2 = $post->drafts()->where('version', 6)->first();

$mergedContent = $this->mergeContent($draft1->payload, $draft2->payload);
$post->fill($mergedContent);
$post->saveDraft(); // Creates new merged version

// Strategy 3: User choice interface
return view('admin.resolve-conflicts', compact('post', 'conflicts'));
```

## 🔍 Querying and Filtering

### Advanced Queries

Find drafts efficiently:

```php
// All drafts for a model
$drafts = $post->drafts()->orderBy('version', 'desc')->get();

// Published drafts only
$published = $post->publishedDrafts;

// Unpublished drafts only  
$unpublished = $post->unpublishedDrafts;

// Drafts by specific user
$userDrafts = $post->drafts()
    ->where('created_by', $userId)
    ->get();

// Drafts within date range
$recentDrafts = $post->drafts()
    ->where('created_at', '>=', now()->subDays(7))
    ->get();
```

### Cross-Model Queries

Find drafts across different models:

```php
// All unpublished drafts in the system
$allUnpublished = Draft::unpublished()->get();

// Drafts by specific user across all models
$userDrafts = Draft::where('created_by', $userId)->get();

// Recent drafts across all models
$recentDrafts = Draft::where('created_at', '>=', now()->subHour())
    ->with('draftable')
    ->get();
```

## 📈 Performance Considerations

### Database Optimization

Optimize for your use case:

```php
// Index strategies (already included in migration)
$table->index(['draftable_type', 'draftable_id']);
$table->index(['version']);
$table->index(['published_at']);
$table->index(['created_by']);
$table->unique(['draftable_type', 'draftable_id', 'version'], 'drafts_draftable_version_unique');

// Custom indexes for specific queries
$table->index(['draftable_type', 'created_at']);
$table->index(['created_by', 'published_at']);
```

### Memory Management

For large payloads:

```php
// Limit payload size in model
class Post extends Model
{
    use HasDrafts;
    
    public function getDraftPayload(array $additionalAttributes = []): array
    {
        $payload = parent::getDraftPayload($additionalAttributes);
        
        // Exclude large fields from drafts if needed
        unset($payload['large_binary_field']);
        
        return $payload;
    }
}
```

### Cleanup Automation

Automate old draft cleanup by enabling it in the configuration. The package then schedules `draftable:clear-old --force` daily, using `cleanup.days_to_keep` and `cleanup.keep_published` (the Laravel scheduler must be running):

```php
// config/laravel-draftable.php
'cleanup' => [
    'enabled' => true,
    'days_to_keep' => 30,
    'keep_published' => true,
],
```

Or schedule the command yourself for a custom frequency:

```php
// routes/console.php
Schedule::command('draftable:clear-old --days=30 --force')
    ->weekly()
    ->withoutOverlapping();
```

---

## 🚀 Next Steps

Now that you understand the core concepts:

- [See Real Examples](Examples) - Complete implementation examples
- [Explore Commands](Commands) - Powerful CLI tools
- [API Reference](API-Reference) - Complete method documentation

**📚 Quick Navigation:** [Home](Home) • [Installation](Installation) • [Getting Started](Getting-Started) • [Concepts](Concepts) • [Commands](Commands) • [Examples](Examples) • [API Reference](API-Reference) • [Changelog](Changelog)
