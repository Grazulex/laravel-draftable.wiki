# 🎨 Artisan Commands

Laravel Draftable includes powerful CLI commands for draft management, debugging, and maintenance. These commands provide essential tools for developers and administrators.

## � Available Commands

| Command | Purpose | Production Safe |
|---------|---------|-----------------|
| `draftable:list` | List and filter drafts | ✅ Yes |
| `draftable:diff` | Compare draft versions | ✅ Yes |
| `draftable:clear-old` | Clean up old drafts | ⚠️ With care |
| `draftable:publish-scheduled` | Publish the drafts whose scheduled date is reached | ✅ Yes |

## 📝 draftable:list

List drafts with powerful filtering and search capabilities.

### Basic Usage

```bash
# List all drafts
php artisan draftable:list

# List drafts for specific model
php artisan draftable:list --model=Post

# List drafts for specific model instance
php artisan draftable:list --model=Post --id=123
```

### Advanced Filtering

```bash
# Show only unpublished drafts
php artisan draftable:list --unpublished

# Show only published drafts  
php artisan draftable:list --published

# Limit results
php artisan draftable:list --limit=50

# Show drafts by specific user
php artisan draftable:list --user=john@example.com

# Combine filters
php artisan draftable:list --model=Post --unpublished --limit=10
```

### Output Formats

```bash
# Default table format
php artisan draftable:list

# JSON output for scripts
php artisan draftable:list --format=json

# CSV for exports
php artisan draftable:list --format=csv
```

### Example Output

```
┌─────┬───────────────┬────────┬─────────┬─────────────┬─────────────────────┬──────────────┐
│ ID  │ Model         │ Model  │ Version │ Created By  │ Created At          │ Published    │
│     │               │ ID     │         │             │                     │              │
├─────┼───────────────┼────────┼─────────┼─────────────┼─────────────────────┼──────────────┤
│ 1   │ App\Post      │ 23     │ 1       │ John Doe    │ 2024-01-15 10:30:00 │ No           │
│ 2   │ App\Post      │ 23     │ 2       │ John Doe    │ 2024-01-15 11:15:00 │ Yes          │
│ 3   │ App\Article   │ 45     │ 1       │ Jane Smith  │ 2024-01-15 14:20:00 │ No           │
└─────┴───────────────┴────────┴─────────┴─────────────┴─────────────────────┴──────────────┘
```

### Scripting Examples

```bash
#!/bin/bash

# Get unpublished drafts count
UNPUBLISHED=$(php artisan draftable:list --unpublished --format=json | jq length)
echo "Unpublished drafts: $UNPUBLISHED"

# Export all drafts to CSV
php artisan draftable:list --format=csv > drafts_export.csv

# Check for conflicts (multiple unpublished per model)
php artisan draftable:list --unpublished --format=json | \
  jq 'group_by(.model_type, .model_id) | map(select(length > 1))'
```

## 🔍 draftable:diff

Compare two draft versions to see exactly what changed.

### Basic Comparison

```bash
# Compare two versions of a model
php artisan draftable:diff Post 123 1 2

# Arguments: [model] [id] [version1] [version2]
```

### Output Formats

```bash
# Table format (default)
php artisan draftable:diff Post 123 1 2

# JSON for programmatic use
php artisan draftable:diff Post 123 1 2 --format=json

# YAML format
php artisan draftable:diff Post 123 1 2 --format=yaml
```

### Example Output (Table)

```
Comparing Post #123: Version 1 → Version 2

┌─────────────┬──────────────┬────────────────────────┬─────────────────────────┐
│ Field       │ Change Type  │ Old Value              │ New Value               │
├─────────────┼──────────────┼────────────────────────┼─────────────────────────┤
│ title       │ modified     │ "Original Title"       │ "Updated Title"         │
│ content     │ modified     │ "Short content"        │ "Much longer content..." │
│ status      │ unchanged    │ "draft"                │ "draft"                 │
│ meta_data   │ added        │ null                   │ {"seo": "optimized"}    │
└─────────────┴──────────────┴────────────────────────┴─────────────────────────┘

Summary: 2 modified, 1 added, 0 removed, 1 unchanged
```

### Example Output (JSON)

```json
{
  "model": "App\\Models\\Post",
  "model_id": 123,
  "version1": 1,
  "version2": 2,
  "changes": {
    "title": {
      "type": "modified",
      "old": "Original Title",
      "new": "Updated Title"
    },
    "content": {
      "type": "modified", 
      "old": "Short content",
      "new": "Much longer content with details..."
    },
    "meta_data": {
      "type": "added",
      "old": null,
      "new": {"seo": "optimized"}
    }
  },
  "summary": {
    "modified": 2,
    "added": 1,
    "removed": 0,
    "unchanged": 1
  }
}
```

### Model Resolution

The command intelligently resolves model classes:

```bash
# These are all equivalent if Post is in App\Models
php artisan draftable:diff Post 123 1 2
php artisan draftable:diff App\\Models\\Post 123 1 2

# Supports custom namespaces
php artisan draftable:diff MyApp\\Blog\\Post 123 1 2
```

### Error Handling

```bash
# Non-existent model
php artisan draftable:diff NonExistentModel 1 1 2
# Output: Model class 'NonExistentModel' not found. Try with full namespace.

# Non-existent version
php artisan draftable:diff Post 123 1 999
# Output: Version 999 not found for Post #123

# Same version comparison
php artisan draftable:diff Post 123 2 2
# Output: Cannot compare version 2 with itself
```

## 🧹 draftable:clear-old

Clean up old draft versions to maintain database performance.

### ⚠️ Safety First

This command **deletes data permanently**. Always use `--dry-run` first!

### Dry Run Mode

```bash
# See what would be deleted without actually deleting
php artisan draftable:clear-old --dry-run

# Dry run with specific criteria
php artisan draftable:clear-old --days=30 --dry-run
```

### Basic Cleanup

```bash
# Delete drafts older than cleanup.days_to_keep days (90 by default)
php artisan draftable:clear-old

# Delete drafts older than 30 days
php artisan draftable:clear-old --days=30

# Force without confirmation
php artisan draftable:clear-old --force
```

### Options

| Option | Description |
|--------|-------------|
| `--days=` | Delete drafts older than this number of days. Defaults to `cleanup.days_to_keep` (90). |
| `--dry-run` | Show what would be deleted without deleting. |
| `--force` | Delete without asking for confirmation (required for unattended runs). |

### Configuration

The command follows the `cleanup` settings of `config/laravel-draftable.php`:

```php
'cleanup' => [
    'enabled' => false,       // Schedule "draftable:clear-old --force" daily
    'days_to_keep' => 90,     // Default value of --days
    'keep_published' => true, // Published drafts are never deleted
],
```

With `keep_published` set to `true` (the default), only unpublished drafts are deleted. Set it to `false` to delete published drafts as well.

To limit the number of versions per model, use the `max_versions` setting: it is enforced every time a draft is saved.

### Example Output

```bash
$ php artisan draftable:clear-old --days=30 --dry-run --verbose

Laravel Draftable - Clean Old Drafts
=====================================

Configuration:
- Days: 30
- Models: All
- Dry Run: Yes
- Keep Published: Yes

Scanning for old drafts...

Found drafts to clean:
┌─────────────┬──────┬─────────┬─────────────────────┬─────────────┐
│ Model       │ ID   │ Version │ Created             │ Published   │
├─────────────┼──────┼─────────┼─────────────────────┼─────────────┤
│ App\Post    │ 23   │ 1       │ 2023-12-01 10:00:00 │ No          │
│ App\Post    │ 23   │ 2       │ 2023-12-05 14:30:00 │ No          │
│ App\Article │ 45   │ 1       │ 2023-11-15 09:15:00 │ No          │
└─────────────┴──────┴─────────┴─────────────────────┴─────────────┘

Summary:
- Total drafts found: 3
- Would be deleted: 3
- Disk space recovered: ~24 KB

DRY RUN - No drafts were actually deleted.
Run without --dry-run to perform cleanup.
```

### Production Scheduling

The simplest option is to set `cleanup.enabled` to `true`: the package then schedules `draftable:clear-old --force` daily (the Laravel scheduler must be running with `php artisan schedule:run`).

For a custom frequency, leave `cleanup.enabled` to `false` and schedule the command yourself:

```php
// routes/console.php
use Illuminate\Support\Facades\Schedule;

Schedule::command('draftable:clear-old --days=90 --force')
    ->weekly()
    ->sundays()
    ->at('02:00')
    ->withoutOverlapping()
    ->emailOutputOnFailure('admin@yourapp.com');
```

### Backup Strategy

```bash
#!/bin/bash
# Backup before cleanup script

# 1. Backup drafts table
mysqldump yourdb drafts > "drafts_backup_$(date +%Y%m%d).sql"

# 2. Run cleanup with dry-run first
php artisan draftable:clear-old --days=60 --dry-run

# 3. If satisfied, run actual cleanup
read -p "Proceed with cleanup? (y/N): " -n 1 -r
if [[ $REPLY =~ ^[Yy]$ ]]; then
    php artisan draftable:clear-old --days=60 --force
fi
```

## ⏰ draftable:publish-scheduled

Publish every draft whose scheduled publication date is reached. Drafts are scheduled with `$model->scheduleDraft($date, $draft)` (see [API Reference](API-Reference#scheduled-publication)).

### Usage

```bash
# Publish the due drafts
php artisan draftable:publish-scheduled

# List the due drafts without publishing them
php artisan draftable:publish-scheduled --dry-run
```

### Options

| Option | Description |
|--------|-------------|
| `--dry-run` | Show the drafts that would be published (ID, model, version, scheduled date) without publishing them. |

Each due draft is published as with `publishDraft()`, in the order of its scheduled date, and `DraftPublished` then `ScheduledDraftPublished` are dispatched. No ability is checked: authorization happens when the draft is scheduled. Drafts whose model no longer exists, or that fail with an exception (reported through the exception handler), are skipped and counted in a warning.

### Example Output

```bash
$ php artisan draftable:publish-scheduled
Published 3 scheduled drafts.

$ php artisan draftable:publish-scheduled
No scheduled drafts to publish.
```

### Scheduling

Set `scheduled_publication.enabled` to `true` in `config/laravel-draftable.php`: the package then runs `draftable:publish-scheduled` every minute, without overlapping (the Laravel scheduler must be running with `php artisan schedule:run`).

```php
'scheduled_publication' => [
    'enabled' => true,
],
```

For another frequency, or to publish through the queue, leave it to `false` and schedule it yourself:

```php
// routes/console.php
use Grazulex\LaravelDraftable\Jobs\PublishScheduledDrafts;
use Illuminate\Support\Facades\Schedule;

Schedule::command('draftable:publish-scheduled')->everyFiveMinutes()->withoutOverlapping();

// or, on a queue worker
Schedule::job(new PublishScheduledDrafts)->everyMinute();
```

## 🔧 Command Integration

### Using in Scripts

```bash
#!/bin/bash

# Draft monitoring script
echo "=== Draft Status Report ==="

# Count total drafts
TOTAL=$(php artisan draftable:list --format=json | jq length)
echo "Total drafts: $TOTAL"

# Count unpublished
UNPUBLISHED=$(php artisan draftable:list --unpublished --format=json | jq length)
echo "Unpublished: $UNPUBLISHED"

# Check for conflicts
CONFLICTS=$(php artisan draftable:list --unpublished --format=json | \
  jq 'group_by(.model_type, .model_id) | map(select(length > 1)) | length')
echo "Conflicts: $CONFLICTS"

# Recommend cleanup if needed
if [ "$TOTAL" -gt 1000 ]; then
    echo "⚠️  Consider running: php artisan draftable:clear-old --days=30"
fi
```

### CI/CD Integration

```yaml
# GitHub Actions example
name: Draft Maintenance

on:
  schedule:
    - cron: '0 2 * * 0'  # Weekly on Sunday at 2 AM

jobs:
  cleanup:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: 8.2
          
      - name: Install dependencies
        run: composer install
        
      - name: Dry run cleanup
        run: php artisan draftable:clear-old --days=90 --dry-run
        
      - name: Actual cleanup
        run: php artisan draftable:clear-old --days=90 --force
```

### Laravel Forge Scheduled Jobs

```bash
# Add to Forge scheduled jobs

# Daily draft report
0 9 * * * cd /home/forge/yoursite && php artisan draftable:list --unpublished

# Weekly cleanup  
0 2 * * 0 cd /home/forge/yoursite && php artisan draftable:clear-old --days=60 --force
```

## 📊 Monitoring and Alerts

### Draft Health Check

```php
// app/Console/Commands/DraftHealthCheck.php
class DraftHealthCheck extends Command
{
    protected $signature = 'draftable:health-check';
    
    public function handle()
    {
        // Get stats using list command
        $allDrafts = $this->call('draftable:list', ['--format' => 'json']);
        $unpublished = $this->call('draftable:list', ['--unpublished', '--format' => 'json']);
        
        $stats = [
            'total_drafts' => count(json_decode($allDrafts, true)),
            'unpublished' => count(json_decode($unpublished, true)),
            'disk_usage' => $this->calculateDiskUsage(),
        ];
        
        if ($stats['unpublished'] > 100) {
            $this->error("High unpublished draft count: {$stats['unpublished']}");
            return 1;
        }
        
        $this->info("Draft system healthy: " . json_encode($stats));
        return 0;
    }
}
```

### Automated Alerts

```php
// Send alerts for draft issues
class DraftAlert extends Command
{
    protected $signature = 'draftable:alert';
    
    public function handle()
    {
        $conflicts = collect(json_decode(
            $this->call('draftable:list', ['--unpublished', '--format' => 'json']), 
            true
        ))->groupBy(['model_type', 'model_id'])
          ->filter(fn($group) => $group->count() > 1);
          
        if ($conflicts->isNotEmpty()) {
            Mail::to('admin@yourapp.com')->send(
                new DraftConflictAlert($conflicts)
            );
        }
    }
}
```

## 🚀 Best Practices

### Command Usage Guidelines

1. **Always dry-run first** for cleanup commands
2. **Use JSON format** for scripting and automation  
3. **Monitor regularly** with scheduled health checks
4. **Set up alerts** for conflicts and high draft counts
5. **Backup before** major cleanup operations

### Performance Tips

```bash
# For large datasets, use pagination
php artisan draftable:list --limit=100 --offset=0

# Filter early to reduce processing
php artisan draftable:list --model=Post --unpublished

# Use specific time ranges
php artisan draftable:clear-old --days=30  # vs --days=365
```

### Error Recovery

```bash
# If cleanup fails partway through
php artisan draftable:list --format=json > pre_cleanup.json

# After cleanup, compare to identify issues
php artisan draftable:list --format=json > post_cleanup.json
diff pre_cleanup.json post_cleanup.json
```

---

## 🚀 Next Steps

Master the commands and explore:

- [Real Examples](Examples) - See commands in action
- [Core Concepts](Concepts) - Understand the underlying system  
- [API Reference](API-Reference) - Full method documentation

**📚 Quick Navigation:** [Home](Home) • [Installation](Installation) • [Getting Started](Getting-Started) • [Concepts](Concepts) • [Commands](Commands) • [Examples](Examples) • [API Reference](API-Reference) • [Changelog](Changelog)
└─────────┴──────────┴─────────────┴─────────┴─────────────────────┴─────────────────────┘
```

### Filtering Options

```bash
# Filter by model type
php artisan laravel-draftable:list --model=Post
php artisan laravel-draftable:list --model=User

# Filter by status
php artisan laravel-draftable:list --status=published
php artisan laravel-draftable:list --status=unpublished

# Limit results
php artisan laravel-draftable:list --limit=10

# Combine multiple filters
php artisan laravel-draftable:list --model=Post --status=unpublished --limit=5
```

### Advanced Filtering

```bash
# Use partial model names (searches within model class names)
php artisan laravel-draftable:list --model=Blog  # Matches BlogPost, BlogCategory, etc.

# Set limit to 0 to show all results (ignores default pagination)
php artisan laravel-draftable:list --limit=0
```

## 🔍 Diff Command

Compare different versions of drafts to see exactly what changed.

### Basic Usage

```bash
# Compare two versions of a model
php artisan laravel-draftable:diff Post 1 --versions=1,2

# Example table output:
┌─────────┬─────────────┬─────────────┬─────────────────────────────────┐
│ Field   │ Change Type │ Old Value   │ New Value                       │
├─────────┼─────────────┼─────────────┼─────────────────────────────────┤
│ title   │ Modified    │ First Post  │ Updated First Post              │
│ content │ Modified    │ Initial...  │ This content has been updated   │
│ status  │ Added       │             │ published                       │
└─────────┴─────────────┴─────────────┴─────────────────────────────────┘
```

### Output Formats

```bash
# JSON format
php artisan laravel-draftable:diff Post 1 --versions=1,2 --format=json

# Example JSON output:
{
    "title": {
        "type": "modified",
        "old": "First Post",
        "new": "Updated First Post"
    },
    "content": {
        "type": "modified", 
        "old": "Initial content",
        "new": "This content has been updated"
    }
}

# YAML format
php artisan laravel-draftable:diff Post 1 --versions=1,2 --format=yaml

# Example YAML output:
title:
  type: modified
  old: "First Post"
  new: "Updated First Post"
content:
  type: modified
  old: "Initial content"
  new: "This content has been updated"
```

### Model Resolution

```bash
# Using simple model name (searches in App\Models namespace)
php artisan laravel-draftable:diff Post 1 --versions=1,2

# Using full model class name
php artisan laravel-draftable:diff "App\\Models\\BlogPost" 1 --versions=1,2

# Works with any namespace
php artisan laravel-draftable:diff "Custom\\Namespace\\Article" 1 --versions=1,2
```

### Error Handling

The command provides helpful error messages:

```bash
# Non-existent model
$ php artisan laravel-draftable:diff NonExistent 1 --versions=1,2
Error: Model class not found: NonExistent

# Non-existent model ID
$ php artisan laravel-draftable:diff Post 999 --versions=1,2  
Error: Model not found: Post with ID 999

# Non-existent versions
$ php artisan laravel-draftable:diff Post 1 --versions=999,1000
Error: Version not found: 999 for Post ID 1
```

## 🧹 Clear Old Drafts Command

Clean up old drafts to maintain database performance and storage efficiency.

### Basic Usage

```bash
# Clean up drafts older than 90 days (default)
php artisan laravel-draftable:clear-old

# Example output:
Found 15 drafts older than 90 days (before 2025-05-09)

Examples of drafts to be deleted:
- Draft #1: Post #1 (version 1) - created 2025-01-15
- Draft #2: Post #2 (version 1) - created 2025-02-20
- Draft #3: User #5 (version 2) - created 2025-03-10
...

Do you want to continue? (yes/no) [no]: yes
✓ Successfully deleted 15 old drafts.
```

### Custom Time Periods

```bash
# Clean up drafts older than 30 days
php artisan laravel-draftable:clear-old --days=30

# Clean up very old drafts (1 year+)
php artisan laravel-draftable:clear-old --days=365

# Clean up recent drafts (be careful!)
php artisan laravel-draftable:clear-old --days=7
```

### Safety Features

```bash
# Dry run - see what would be deleted without actually deleting
php artisan laravel-draftable:clear-old --days=60 --dry-run

# Example dry run output:
DRY RUN: Found 8 drafts older than 60 days (before 2025-06-08)

The following drafts would be deleted:
- Draft #12: Post #3 (version 2) - created 2025-04-15
- Draft #13: Post #4 (version 1) - created 2025-05-01
...

Total: 8 drafts would be deleted.
No drafts were actually deleted (dry run mode).

# Force deletion without confirmation (use in scripts)
php artisan laravel-draftable:clear-old --days=90 --force
```

### Edge Cases Handled

```bash
# No old drafts found
$ php artisan laravel-draftable:clear-old --days=30
No drafts found older than 30 days.

# Invalid days parameter
$ php artisan laravel-draftable:clear-old --days=-5
Error: Days parameter must be a positive integer.

$ php artisan laravel-draftable:clear-old --days=abc
Error: Days parameter must be a valid integer.

# User cancels operation
$ php artisan laravel-draftable:clear-old --days=30
Found 5 drafts older than 30 days...
Do you want to continue? (yes/no) [no]: no
Operation cancelled.
```

## 🔧 Command Integration

### Using in Scripts

```bash
#!/bin/bash
# Automated cleanup script

echo "Running daily draft maintenance..."

# Clean up drafts older than 30 days
php artisan laravel-draftable:clear-old --days=30 --force

# Generate draft summary report
php artisan laravel-draftable:list --format=json > /tmp/draft-report.json

echo "Maintenance completed."
```

### Scheduling in Laravel

```php
// app/Console/Kernel.php
protected function schedule(Schedule $schedule): void
{
    // Clean up old drafts weekly
    $schedule->command('laravel-draftable:clear-old --days=90 --force')
             ->weekly()
             ->sundays()
             ->at('02:00');
             
    // Generate daily draft reports
    $schedule->command('laravel-draftable:list --limit=100')
             ->daily()
             ->appendOutputTo('/var/log/laravel/draft-reports.log');
}
```

## ⚡ Performance Tips

### Efficient Usage

```bash
# When working with large datasets, use limits
php artisan laravel-draftable:list --limit=50

# For automated processing, use JSON format
php artisan laravel-draftable:list --format=json | jq '.[] | select(.status == "unpublished")'

# Regular cleanup prevents performance issues
php artisan laravel-draftable:clear-old --days=30 --force
```

### Monitoring

```bash
# Check draft counts by model
php artisan laravel-draftable:list | awk '{print $2}' | sort | uniq -c

# Find models with many versions
php artisan laravel-draftable:list --format=json | jq 'group_by(.model_id) | .[] | {model_id: .[0].model_id, count: length}'
```

## 🎯 Testing Commands

All commands are thoroughly tested with 100% coverage:

- **List Command**: 13 comprehensive tests covering filtering, pagination, error handling
- **Diff Command**: 14 tests covering all output formats, error scenarios, and edge cases  
- **Clear Command**: 14 tests covering dry runs, confirmations, edge cases, and error handling

**🚀 These production-ready commands provide everything you need for professional draft management!**
