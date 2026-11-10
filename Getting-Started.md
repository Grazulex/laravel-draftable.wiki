# 🏁 Getting Started

This tutorial will guide you through your first draft workflow with Laravel Draftable. You'll learn the core concepts and create a complete blog post management system.

## 📚 Prerequisites

Before starting, make sure you have:
- ✅ [Installed Laravel Draftable](Installation)
- ✅ Run the migrations
- ✅ A basic Laravel application

## � What We'll Build

We'll create a blog post system where authors can:
- Create draft posts
- Make multiple revisions
- Compare different versions
- Publish when ready
- Restore previous versions

## 🚀 Step 1: Create Your Model

First, let's create a `Post` model with the `HasDrafts` trait:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Grazulex\LaravelDraftable\Traits\HasDrafts;

class Post extends Model
{
    use HasDrafts;
    
    protected $fillable = [
        'title',
        'content', 
        'excerpt',
        'status',
        'published_at'
    ];
    
    protected $casts = [
        'published_at' => 'datetime',
    ];
}
```

Create the migration:

```bash
php artisan make:migration create_posts_table
```

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up()
    {
        Schema::create('posts', function (Blueprint $table) {
            $table->id();
            $table->string('title');
            $table->text('content');
            $table->text('excerpt')->nullable();
            $table->enum('status', ['draft', 'published', 'archived'])->default('draft');
            $table->timestamp('published_at')->nullable();
            $table->timestamps();
        });
    }
    
    public function down()
    {
        Schema::dropIfExists('posts');
    }
};
```

Run the migration:

```bash
php artisan migrate
```

## ✏️ Step 2: Create Your First Draft

Now let's create a post and work with drafts:

```php
<?php

use App\Models\Post;

// Create an initial post
$post = Post::create([
    'title' => 'My First Blog Post',
    'content' => 'This is the initial content of my blog post.',
    'excerpt' => 'A great first post',
    'status' => 'draft'
]);

echo "Created post: {$post->title}\\n";
// Output: Created post: My First Blog Post
```

## 📝 Step 3: Save Multiple Draft Versions

Let's make some changes and save them as drafts:

```php
// First revision - improve the title
$post->title = 'My Amazing First Blog Post';
$post->content = 'This is the improved content with more details.';

$draft1 = $post->saveDraft();
echo "Saved draft version: {$draft1->version}\\n";
// Output: Saved draft version: 1

// Second revision - add more content
$post->content = $post->content . "\\n\\nHere's an additional paragraph with more insights.";
$post->excerpt = 'An amazing first post with insights';

$draft2 = $post->saveDraft();
echo "Saved draft version: {$draft2->version}\\n";
// Output: Saved draft version: 2

// Third revision - final polish
$post->title = 'My Amazing First Blog Post - Complete Guide';
$post->content = $post->content . "\\n\\nFinal thoughts and conclusion.";

$draft3 = $post->saveDraft();
echo "Saved draft version: {$draft3->version}\\n";
// Output: Saved draft version: 3
```

## 👀 Step 4: Explore Your Drafts

Check what drafts you have:

```php
// Check if the post has drafts
if ($post->hasDrafts()) {
    echo "Post has {$post->drafts()->count()} draft(s)\\n";
    // Output: Post has 3 draft(s)
}

// Get the current version number
echo "Current version: {$post->getCurrentVersion()}\\n";
// Output: Current version: 3

// Get the latest draft
$latestDraft = $post->latestDraft();
echo "Latest draft title: {$latestDraft->payload['title']}\\n";
// Output: Latest draft title: My Amazing First Blog Post - Complete Guide

// List all drafts
foreach ($post->drafts as $draft) {
    echo "Version {$draft->version}: {$draft->payload['title']}\\n";
}
// Output:
// Version 3: My Amazing First Blog Post - Complete Guide
// Version 2: My Amazing First Blog Post  
// Version 1: My Amazing First Blog Post
```

## 🔍 Step 5: Compare Draft Versions

Let's compare different versions to see what changed:

```php
use Grazulex\\LaravelDraftable\\Services\\DraftDiff;

$draftDiff = app(DraftDiff::class);

// Compare version 1 with version 3
$draft1 = $post->drafts()->where('version', 1)->first();
$draft3 = $post->drafts()->where('version', 3)->first();

$differences = $draftDiff->compare($draft1, $draft3);

foreach ($differences as $field => $change) {
    echo "Field '{$field}' changed:\\n";
    echo "  From: {$change['old']}\\n";
    echo "  To: {$change['new']}\\n";
    echo "  Change: {$change['type']}\\n\\n";
}

// Output:
// Field 'title' changed:
//   From: My Amazing First Blog Post
//   To: My Amazing First Blog Post - Complete Guide
//   Change: modified
//
// Field 'content' changed:
//   From: This is the improved content with more details.
//   To: This is the improved content with more details.
//
//Here's an additional paragraph with more insights.
//
//Final thoughts and conclusion.
//   Change: modified
```

## 📤 Step 6: Publish Your Draft

When you're ready, publish your draft:

```php
// Publish the latest draft
$published = $post->publishDraft();

if ($published) {
    echo "Draft published successfully!\\n";
    
    // Check publication status
    $latestDraft = $post->latestDraft();
    if ($latestDraft->isPublished()) {
        echo "Published at: {$latestDraft->published_at}\\n";
    }
}

// The model now contains the published data
echo "Published post title: {$post->fresh()->title}\\n";
// Output: Published post title: My Amazing First Blog Post - Complete Guide
```

## ⏪ Step 7: Restore Previous Versions

Sometimes you need to go back to a previous version:

```php
// Oops! Let's go back to version 2
$restored = $post->restoreVersion(2);

if ($restored) {
    echo "Restored to version 2\\n";
    echo "Current title: {$post->fresh()->title}\\n";
    // Output: Current title: My Amazing First Blog Post
}

// Create a new draft from the restored version
$post->content = $post->content . "\\n\\nRevised after restoration.";
$newDraft = $post->saveDraft();
echo "Created new version: {$newDraft->version}\\n";
// Output: Created new version: 4
```

## 🎨 Step 8: Use Artisan Commands

Laravel Draftable includes powerful CLI commands:

```bash
# List all drafts for a specific post
php artisan draftable:list --model=Post --id=1

# Compare two specific versions
php artisan draftable:diff Post 1 2 3

# Clean up old drafts (keep last 5 versions)
php artisan draftable:clear-old --days=30
```

## 🎭 Step 9: Preview Without Applying

Preview what a draft would look like without actually applying it:

```php
use Grazulex\\LaravelDraftable\\Services\\DraftManager;

$draftManager = app(DraftManager::class);

// Get a specific draft
$draftToPreview = $post->drafts()->where('version', 2)->first();

// Preview it (returns a model instance with draft data, doesn't save)
$previewModel = $draftManager->previewDraft($post, $draftToPreview);

echo "Preview title: {$previewModel->title}\\n";
echo "Actual model title: {$post->title}\\n";

// The original model is unchanged
// Output:
// Preview title: My Amazing First Blog Post
// Actual model title: My Amazing First Blog Post - Complete Guide
```

## � Step 10: Handle Events

Laravel Draftable fires events during the draft lifecycle:

```php
use Grazulex\\LaravelDraftable\\Events\\{DraftCreated, DraftPublished, VersionRestored};
use Illuminate\\Support\\Facades\\Event;

// Listen for draft creation
Event::listen(DraftCreated::class, function ($event) {
    logger("Draft created for {$event->model->title} - Version {$event->draft->version}");
});

// Listen for draft publication
Event::listen(DraftPublished::class, function ($event) {
    logger("Draft published for {$event->model->title}");
    
    // Maybe send notification, update search index, etc.
});

// Listen for version restoration
Event::listen(VersionRestored::class, function ($event) {
    logger("Restored {$event->model->title} to version {$event->version}");
});
```

## 🚀 What's Next?

Congratulations! You've successfully created your first draft workflow. Here's what to explore next:

### Core Concepts
- [Understanding Draft Management](Concepts#draft-management)
- [Version Control System](Concepts#version-control)
- [Publishing Workflows](Concepts#publishing)

### Advanced Features
- [Artisan Commands](Commands) - Powerful CLI tools
- [Event System](Concepts#events) - Laravel events integration
- [Configuration Options](Installation#configuration)

### Real-World Examples
- [Blog Management System](Examples#blog-system)
- [E-commerce Product Catalog](Examples#ecommerce)
- [Documentation Site](Examples#documentation)

### API Reference
- [Complete Method Documentation](API-Reference)

## 💡 Tips for Success

1. **Start Simple**: Begin with basic draft/publish workflows
2. **Use Events**: Leverage Laravel events for side effects
3. **Monitor Versions**: Set up cleanup strategies for old drafts
4. **Test Thoroughly**: Use the provided test helpers
5. **Read the Code**: The package follows SOLID principles

## 🐛 Troubleshooting

### Common Issues

**Draft not saving?**
- Check that your model uses the `HasDrafts` trait
- Verify the `fillable` attributes include the fields you're changing

**Events not firing?**
- Make sure event listeners are registered
- Check that the event is not disabled in the `events` config (`draft_created`, `draft_published`, `version_restored`)

**Performance concerns?**
- Use the `max_versions` config to limit stored versions (enforced on each `saveDraft()`)
- Enable `cleanup.enabled` to run `draftable:clear-old` daily
- Consider indexing strategies for large datasets

---

🎉 **Congratulations!** You've mastered the basics of Laravel Draftable.
- 🚀 **Flexible Publishing**: Manual or automatic publication
- 🔒 **Access Control**: Laravel policies integration
- ⚡ **High Performance**: Optimized database queries and indexes

## 🚀 Quick Start

### 1. Installation

```bash
composer require grazulex/laravel-draftable
```

### 2. Add to Your Model

```php
<?php

use Illuminate\Database\Eloquent\Model;
use Grazulex\LaravelDraftable\Traits\HasDrafts;

class Post extends Model
{
    use HasDrafts;
    
    protected $fillable = ['title', 'content', 'status'];
}
```

### 3. Start Using Drafts

```php
// Create a post
$post = Post::create(['title' => 'My First Post']);

// Make changes and save as draft
$post->title = 'Updated Title';
$post->content = 'This is draft content';
$post->saveDraft();

// Publish when ready
$post->publishDraft();

// View draft history
$drafts = $post->drafts;

// Compare versions
$diff = $post->compareDrafts($draft1, $draft2);
```

### 4. Artisan Commands

```bash
# List all drafts
php artisan laravel-draftable:list

# Compare versions
php artisan laravel-draftable:diff Post 1 --versions=1,2

# Clean up old drafts
php artisan laravel-draftable:clear-old --days=30
```

## 📊 Production Ready

✅ **128/128 tests passing** (100% success rate)  
✅ **93.6% code coverage** - Enterprise grade  
✅ **PHPStan level 5** - Zero static analysis errors  
✅ **PSR-12 compliant** - Clean, maintainable code  

## Next Steps

* [Installation](Installation) - Detailed installation and configuration
* [Concepts](Concepts) - Deep dive into architecture and features  
* [Examples](Examples) - Real-world usage patterns and best practices

**🎯 Ready to revolutionize your content management? Let's dive in!**

---

**📚 Quick Navigation:** [Home](Home) • [Installation](Installation) • [Getting Started](Getting-Started) • [Concepts](Concepts) • [Commands](Commands) • [Examples](Examples) • [API Reference](API-Reference) • [Changelog](Changelog)
