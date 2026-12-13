# New York Times Best Sellers for TRMNL

[![Build and Deploy](https://github.com/stephenyeargin/trmnl-nyt-best-sellers/actions/workflows/build.yml/badge.svg)](https://github.com/stephenyeargin/trmnl-nyt-best-sellers/actions/workflows/build.yml) [![TRMNL Recipe Connections](https://trmnl-badges.gohk.xyz/badge/connections?recipe=121924)](https://trmnl.com/recipes/121924)

> [!IMPORTANT]
> As of December 2026, the New York Times is no longer accepting new account registrations. Existing accounts and API keys will be disabled in January 2027.
>
> [More Information](https://www.reuters.com/business/media-telecom/new-york-times-shut-down-apis-protect-content-unauthorized-use-2026-12-04/)

![promo](assets/promo.png)

### Screenshots

![Cover View](assets/screenshot.png)

![List View](assets/screenshot-2.png)

## Development

### Releasing

This project uses automated releases based on the `VERSION` file. To create a new release:

1. Update the version using the bump script:
   ```bash
   ./bin/bump-version [major|minor|patch]
   ```

2. Commit and push the version change:
   ```bash
   git add VERSION
   git commit -m "Bump version to X.Y.Z"
   git push origin main
   ```

3. The GitHub Action will automatically:
   - Create a git tag for the new version
   - Generate release notes from commits
   - Create a GitHub release
   - Deploy to TRMNL using `trmnlp push`

### Manual Development

For local development and testing:

```bash
# Run development server
./bin/dev

# Push to TRMNL (requires API key configuration)
trmnlp push
```
