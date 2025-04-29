# Link Checking with Lychee

We've updated our link checking process to use [lychee](https://github.com/lycheeverse/lychee), a fast link checker written in Rust, via the [lychee-action](https://github.com/lycheeverse/lychee-action) GitHub Action.

## Key Benefits

- **Faster Execution**: Lychee is significantly faster than traditional approaches
- **Issue Creation**: Automatically creates issues for broken links
- **Better Reporting**: Provides detailed markdown reports
- **Scheduled Runs**: Automatically runs daily to catch new broken links

## Customizing Link Checking

### Ignoring Links

You can exclude specific links from being checked by adding patterns to the `.lycheeignore` file in the repository root. This file supports regular expressions, with one pattern per line.

### GitHub Action Configuration

The GitHub Action is configured in `.github/workflows/check-links.yml`. Key configuration options include:

```yaml
uses: lycheeverse/lychee-action@v2
with:
  args: --verbose --no-progress "./**/*.md"  # Check all markdown files
  fail: false  # Don't fail the workflow on broken links
  output: ./lychee/out.md  # Output file path
  token: ${{ github.token }}  # GitHub token to avoid rate limiting
```

For more details on configuration options, see the [lychee-action documentation](https://github.com/lycheeverse/lychee-action).

## Running Manually

The link checker can be run manually from the GitHub Actions tab by selecting the "Check Links" workflow and clicking "Run workflow".

## Local Execution

While the GitHub Action runs automatically, you can also check links locally using the script located at `./scripts/check-links.ps1`. See the [Link Checker documentation](LINK-CHECKER.md) for details.
