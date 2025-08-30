# Wiki Bidirectional Sync System

This document describes the automated bidirectional synchronisation system between the B-Scan repository's wiki submodule and the GitHub wiki.

## Overview

The B-Scan project maintains its wiki content in two locations:
- **Wiki Submodule** (`/wiki`): Version-controlled wiki content as part of the main repository
- **GitHub Wiki**: The native GitHub wiki accessible via the "Wiki" tab

The bidirectional sync system ensures these two locations remain in sync automatically.

## Architecture

### Components

1. **Wiki Submodule** (`/wiki`)
   - Git submodule pointing to `https://github.com/ExaDev/b-scan.wiki.git`
   - Version-controlled alongside the main codebase
   - Enables wiki editing through standard Git workflows (PRs, reviews)

2. **GitHub Actions Workflow** (`.github/workflows/wiki-sync.yml`)
   - Automated bidirectional synchronisation
   - Runs on push to main branch, scheduled intervals, and manual triggers
   - Handles conflict prevention and change detection

3. **GitHub Wiki Repository**
   - Native GitHub wiki accessible at `https://github.com/ExaDev/b-scan/wiki`
   - Allows direct editing through GitHub's web interface
   - Automatically synced with submodule content

### Sync Flow

```mermaid
graph TD
    A[Main Repo /wiki] -->|Push to main| B[GitHub Actions]
    B --> C[Sync to GitHub Wiki]
    D[GitHub Wiki] -->|Scheduled check| B
    B --> E[Sync to Submodule]
    E -->|Auto-commit| A
```

## Trigger Conditions

### Automatic Triggers

1. **Push to Main Branch** (`/wiki/**` changes)
   - Triggers: `submodule-to-wiki` job
   - Syncs submodule changes to GitHub wiki
   - Runs immediately after push

2. **Scheduled Sync** (daily at midnight UTC)
   - Triggers: Both sync jobs
   - Checks GitHub wiki for changes
   - Syncs changes bidirectionally

### Manual Triggers

Use GitHub's "Actions" tab → "Wiki Bidirectional Sync" → "Run workflow" with options:

- **Force Sync**: Ignores change detection, syncs everything
- **Sync Direction**: Choose `both`, `submodule-to-wiki`, or `wiki-to-submodule`

## Usage Workflows

### Method 1: Edit Wiki via Repository (Recommended)

1. **Clone with Submodules**:
   ```bash
   git clone --recurse-submodules https://github.com/ExaDev/b-scan.git
   cd b-scan
   ```

2. **Edit Wiki Content**:
   ```bash
   cd wiki
   # Edit markdown files
   vim Home.md
   vim New-Page.md
   ```

3. **Commit and Push**:
   ```bash
   # In wiki/ directory
   git add .
   git commit -m "docs: update wiki content"
   git push origin main
   
   # In main repository root
   cd ..
   git add wiki
   git commit -m "chore: update wiki submodule"
   git push origin main
   ```

4. **Automatic Sync**: Changes automatically sync to GitHub wiki within minutes, and wiki changes sync back daily at midnight

### Method 2: Edit via GitHub Wiki Interface

1. **Direct Editing**: Visit `https://github.com/ExaDev/b-scan/wiki`
2. **Edit Pages**: Use GitHub's web editor
3. **Automatic Sync**: Changes sync back to repository submodule daily at midnight UTC
4. **Manual Trigger**: For immediate sync, manually trigger the workflow

## File Structure

```
/wiki/
├── Home.md              # Main wiki page
├── Installation.md      # Setup instructions  
├── Configuration.md     # Configuration guide
├── API-Reference.md     # API documentation
├── Troubleshooting.md   # Common issues
└── images/             # Wiki images and assets
    ├── architecture.png
    └── screenshot.png
```

## Conflict Resolution

### Automatic Conflict Prevention

1. **Change Detection**: Only syncs when actual changes are detected
2. **One-Way Operations**: Each sync job runs in one direction only
3. **Commit Tracking**: Tracks last sync commits to avoid loops
4. **Skip CI Tags**: Uses `[skip ci]` to prevent recursive workflow triggers

### Manual Conflict Resolution

If conflicts occur (rare):

1. **Check Workflow Logs**: GitHub Actions → Wiki Sync workflow
2. **Manual Sync**: Use workflow dispatch with force sync option
3. **Reset Submodule**: If needed, reset submodule to wiki state:
   ```bash
   cd wiki
   git fetch origin
   git reset --hard origin/main
   git push --force-with-lease origin main
   ```

## Permissions and Security

### Required Permissions

The workflow requires:
- `contents: write` - Update repository and submodule
- `pages: read` - Access GitHub wiki content

### Authentication

- Uses `${{ secrets.GITHUB_TOKEN }}` (automatically provided)
- No additional secrets or PATs required
- Commits appear from `github-actions[bot]`

### Security Considerations

- Wiki content is public (matches repository visibility)
- No sensitive information should be stored in wiki
- All changes are version-controlled and auditable

## Monitoring and Troubleshooting

### Workflow Status

Monitor sync status via:
- **GitHub Actions Tab**: View workflow run history
- **Commit History**: Check for sync commit messages
- **Step Summary**: Each workflow run provides detailed summary

### Common Issues

#### 1. Wiki Repository Doesn't Exist
```
Error: Wiki repository doesn't exist yet
```
**Solution**: The workflow automatically creates the wiki structure on first run.

#### 2. Sync Loop Detection
```
No changes to sync - preventing loop
```
**Solution**: Normal behaviour - the system prevents infinite sync loops.

#### 3. Git Authentication Issues
```
Failed to push to wiki repository
```
**Solution**: Check repository permissions and GitHub token scope.

#### 4. Submodule Not Initialised
```
ERROR: Wiki submodule not found
```
**Solution**: 
```bash
git submodule update --init --recursive
```

### Debugging Commands

```bash
# Check submodule status
git submodule status

# Update submodule to latest
cd wiki
git pull origin main
cd ..
git add wiki
git commit -m "chore: update wiki submodule"

# Force sync via GitHub Actions
# Go to Actions tab → Wiki Sync → Run workflow → Force sync: true
```

## Best Practices

### Content Guidelines

1. **Use Markdown**: All wiki pages should use `.md` extension
2. **Link Format**: Use relative links for internal pages: `[Page](Page.md)`
3. **Images**: Store images in `wiki/images/` directory
4. **Naming**: Use kebab-case for filenames: `api-reference.md`

### Workflow Best Practices

1. **Prefer Repository Editing**: Use Git workflow for better version control
2. **Review Changes**: Use pull requests for significant wiki updates  
3. **Test Links**: Verify internal links work in both environments
4. **Monitor Syncs**: Check workflow status after major changes

### Performance Optimisation

1. **Large Files**: Avoid large binary files in wiki (use Git LFS if needed)
2. **Change Detection**: Only commit actual changes to trigger minimal syncs
3. **Scheduled Timing**: Daily sync balances freshness with resource usage

## Maintenance

### Regular Tasks

- **Monthly**: Review workflow logs for any recurring issues
- **Quarterly**: Validate sync bidirectionality with test changes  
- **As Needed**: Update workflow if GitHub Actions syntax changes

### Workflow Updates

When updating the workflow:

1. Test changes on a fork first
2. Use workflow dispatch to test specific sync directions  
3. Monitor initial runs closely
4. Update documentation to reflect any behavioural changes

## Advanced Configuration

### Custom Sync Intervals

Modify the cron schedule in `.github/workflows/wiki-sync.yml`:

```yaml
schedule:
  # Every hour: '0 * * * *'
  # Every 6 hours: '0 */6 * * *' 
  # Daily at 9 AM: '0 9 * * *'
  - cron: '0 0 * * *'  # Current: daily at midnight UTC
```

### Excluding Files

Add patterns to the `rsync` exclude list:

```bash
rsync -av --delete \
  --exclude='.git' \
  --exclude='.gitmodules' \
  --exclude='*.tmp' \        # Add custom excludes here
  --exclude='draft-*' \      # Exclude draft files
```

### Custom Commit Messages

Modify commit message templates in the workflow:

```yaml
git commit -m "docs: sync from main repository submodule ($(echo '${{ steps.check-changes.outputs.last_commit }}' | cut -c1-7))"
```

---

For questions or issues with the wiki sync system, please:
1. Check the GitHub Actions workflow logs
2. Review this documentation
3. Open an issue in the main repository with `wiki-sync` label