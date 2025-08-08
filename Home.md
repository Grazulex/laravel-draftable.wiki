# 🚀 Laravel Draftable

A modern, production-ready package for managing drafts, versioning, and publication workflows in Laravel applications.

**Laravel Draftable** transforms complex content lifecycle management into simple, elegant code. Add comprehensive draft functionality to any Eloquent model with complete version tracking, diff analysis, and publication workflows.

## 🌟 Why Laravel Draftable?

- 📝 **Draft-First**: Save changes without publishing immediately  
- 🕒 **Complete Versioning**: Track every change with detailed history
- 🔍 **Smart Comparison**: Advanced diff analysis between any versions
- ⏪ **Time Travel**: Restore to any previous version instantly
- 🚀 **Flexible Publishing**: Manual or automatic publication workflows
- 👁️ **Preview Mode**: See changes before making them live
- 🛡️ **Production Ready**: 128/128 tests passing with 93.6% coverage

## ⚡ Quick Start

### 1. Install the Package

```bash
composer require grazulex/laravel-draftable
```

### 2. Add the Trait to Your Model

```php
use Grazulex\LaravelDraftable\Traits\HasDrafts;

class Post extends Model
{
    use HasDrafts;
    
    protected $fillable = ['title', 'content', 'status'];
}
```

### 3. Start Using Drafts

```php
$post = Post::create(['title' => 'My First Post']);

// Make changes and save as draft
$post->title = 'Updated Title';
$post->content = 'Draft content here...';
$post->saveDraft();

// Publish when ready
$post->publishDraft();

// View version history
$versions = $post->drafts;
```

## 📚 Documentation

### Getting Started
- [Installation & Setup](Installation) - Get up and running in minutes
- [Core Concepts](Concepts) - Understanding the draft system
- [Your First Draft](Getting-Started) - Step-by-step tutorial

### Core Features
- [Draft Management](Concepts#draft-management) - Create, save, and manage drafts
- [Version Control](Concepts#version-control) - Complete version tracking
- [Publishing Workflows](Concepts#publishing) - Manual and automatic publishing
- [Version Comparison](Concepts#comparison) - Detailed diff analysis

### Advanced Features  
- [Artisan Commands](Commands) - Powerful CLI tools for draft management
- [Events System](Concepts#events) - Laravel events for draft lifecycle
- [Configuration](Installation#configuration) - Complete configuration reference

### Examples & Use Cases
- [Real-World Examples](Examples) - Complete implementation examples
- [Best Practices](Examples#best-practices) - Production-ready patterns

### API Reference
- [Complete API Reference](API-Reference) - Full method documentation

## 🎯 Example: Blog Post Management

Here's what a complete blog post workflow looks like:

```php
// Create initial post
$post = Post::create([
    'title' => 'Laravel Tips & Tricks',
    'content' => 'Draft content...',
    'status' => 'draft'
]);

// Save multiple draft versions
$post->title = 'Advanced Laravel Tips';
$post->saveDraft();

$post->content = 'Complete article content...';
$post->saveDraft();

// Compare versions
$diff = app(\Grazulex\LaravelDraftable\Services\DraftDiff::class);
$changes = $diff->compare($post->drafts[1], $post->drafts[0]);

// Publish when ready
$post->publishDraft();
```

## 🔗 Quick Links

- [GitHub Repository](https://github.com/Grazulex/laravel-draftable)
- [Installation Guide](Installation)
- [Getting Started Tutorial](Getting-Started)


Laravel Draftable is built for developers who want to create maintainable, scalable content management without sacrificing code quality or Laravel conventions.

---

### 📚 Laravel Draftable Wiki

**Laravel Draftable** - Production-ready drafts and versioning for any Eloquent model

**GitHub:** [Laravel Draftable Repository](https://github.com/Grazulex/laravel-draftable) | **Support:** [GitHub Issues](https://github.com/Grazulex/laravel-draftable/issues)

**📚 Quick Navigation:** [Home](Home) • [Installation](Installation) • [Getting Started](Getting-Started) • [Concepts](Concepts) • [Commands](Commands) • [Examples](Examples) • [API Reference](API-Reference) • [Changelog](Changelog)

> 🔧 Developed by [Grazulex](https://github.com/Grazulex)
