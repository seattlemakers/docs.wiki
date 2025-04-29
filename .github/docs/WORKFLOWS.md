# GitHub Actions Workflows

## Check Links Workflow

The `check-links.yml` workflow automatically runs the lychee link checker to validate all markdown links in the docs.wiki repository.

### Workflow Triggers

The workflow runs in the following scenarios:
- When code is pushed to the main branch
- When a pull request is made to the main branch
- When manually triggered from the GitHub Actions tab
- Once per day via scheduled run (midnight UTC)

### What It Does

1. Checks out the repository
2. Uses the [lychee-action](https://github.com/lycheeverse/lychee-action) to check for broken links
3. Creates an issue if any broken links are found

### Viewing Results

Results can be viewed in:
1. The GitHub Actions tab of the repository
2. An automatically created issue (if any broken links are found)

The issue will contain a detailed report of all broken links found, making it easy to track and fix them.

### Troubleshooting

If broken links are reported:
1. Check the issue created by the workflow for specific details about which links are broken
2. Fix the broken links in your repository
3. Push the changes or re-run the workflow to verify the fix

### Additional Information

This workflow uses [lychee](https://github.com/lycheeverse/lychee), a fast, async link checker written in Rust. For more details about the lychee tool and action, see:
- [lychee GitHub repository](https://github.com/lycheeverse/lychee)
- [lychee-action marketplace page](https://github.com/marketplace/actions/lychee-broken-link-checker)
