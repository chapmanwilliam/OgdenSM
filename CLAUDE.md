# CLAUDE.md - AI Assistant Guide for OgdenSM

## Project Overview

**OgdenSM** (Ogden Split Multipliers) is a Microsoft Office Excel Add-in that provides custom functions for working with Ogden multipliers in spreadsheets. Ogden tables are actuarial tables used in the UK legal system for calculating personal injury and fatal accident compensation.

- **Website**: https://www.ogdensm.co.uk
- **Add-in ID**: `5b140b1d-549d-4e4a-b21d-fd71369b65e3`
- **Custom Function Namespace**: `OGDEN`

## Repository Structure

```
OgdenSM/
├── manifest.xml          # Office Add-in manifest (deployment configuration)
├── .gitignore           # Git ignore rules
└── CLAUDE.md            # This file
```

### Files Not in Repository (Listed in .gitignore)

The following are typically present in the full development environment but excluded from version control:

```
/.vscode               # VS Code workspace settings
/CONTRIBUTING.md       # Contribution guidelines
/LICENSE               # License file
/README.md             # User-facing documentation
/assets                # Icons and images (16x16, 32x32, 80x80 PNGs)
/dist                  # Webpack build output
/node_modules          # npm dependencies
/package.json          # Node.js project configuration
/package-lock.json     # Dependency lock file
/src                   # Source code (TypeScript/JavaScript)
/webpack.config.js     # Webpack bundler configuration
```

## Technology Stack

- **Platform**: Microsoft Office Add-ins (TaskPaneApp)
- **Target Application**: Excel (Workbook host)
- **Runtime**: Custom Functions Runtime v1.1+
- **Build Tool**: Webpack
- **Development Server**: localhost:3000
- **Permissions**: ReadWriteDocument

## Manifest Configuration

The `manifest.xml` is the core configuration file defining:

### Extension Points

1. **Custom Functions** (`AllFormFactors`)
   - Script: `/dist/functions.js`
   - Metadata: `/dist/functions.json`
   - HTML Page: `/dist/functions.html`
   - Namespace: `OGDEN`

2. **Task Pane** (`DesktopFormFactor`)
   - URL: `/taskpane.html`
   - Ribbon button in Home tab

3. **Commands**
   - Function file: `/commands.html`

### Resource URLs (Development)

| Resource | URL |
|----------|-----|
| Functions Script | `https://localhost:3000/dist/functions.js` |
| Functions Metadata | `https://localhost:3000/dist/functions.json` |
| Functions Page | `https://localhost:3000/dist/functions.html` |
| Task Pane | `https://localhost:3000/taskpane.html` |
| Commands | `https://localhost:3000/commands.html` |

## Development Workflow

### Prerequisites

- Node.js and npm
- Microsoft Excel (desktop or web)
- VS Code (recommended)

### Typical Commands (when source files are present)

```bash
# Install dependencies
npm install

# Start development server
npm start

# Build for production
npm run build

# Sideload add-in for testing
npm run sideload
```

### Testing the Add-in

1. Start the development server on port 3000
2. Sideload the manifest.xml into Excel
3. Use custom functions with the `OGDEN.` prefix (e.g., `=OGDEN.FUNCTION_NAME()`)
4. Access the task pane via Home tab > "Show Taskpane" button

## Key Conventions for AI Assistants

### When Modifying manifest.xml

1. **Preserve XML namespaces** - The manifest uses multiple XML namespaces that must remain intact
2. **Keep ID consistent** - The `<Id>` element should not change unless creating a new add-in
3. **Version format** - Use semantic versioning (e.g., `1.0.0.0`)
4. **Update URLs consistently** - If changing server URLs, update all `<bt:Url>` and `<SourceLocation>` elements

### When Adding Custom Functions

1. Functions are exposed under the `OGDEN` namespace
2. Function definitions go in `/src` (typically `functions.ts` or `functions.js`)
3. Function metadata must be registered in `/dist/functions.json`
4. All functions must be documented for Excel's autocomplete

### Icon Assets Required

- `Original 16 x 16.png` - Ribbon small icon
- `Original 32 x 32.png` - Ribbon medium icon
- `Original 80 x 80.png` - Ribbon large icon
- `Original.png` - Add-in icon

### Code Style

- Follow Microsoft Office Add-in best practices
- Use TypeScript for type safety (if src uses TypeScript)
- Handle Excel API calls asynchronously
- Implement proper error handling for custom functions

## Domain Context: Ogden Multipliers

Ogden tables (officially "Actuarial Tables with explanatory notes for use in Personal Injury and Fatal Accident Cases") provide:

- Multipliers for calculating future loss of earnings
- Multipliers for loss of pension
- Adjustments for mortality, disability, and employment factors
- Split multipliers for different periods (pre/post retirement)

When implementing functions, consider:
- Age-based lookups
- Gender-specific tables
- Discount rate variations
- Mortality assumptions
- Employment status factors

## Troubleshooting

### Common Issues

1. **Add-in not loading**: Ensure development server is running on port 3000
2. **Custom functions not appearing**: Check that `functions.json` metadata is valid
3. **CORS errors**: Verify `AppDomains` includes all required origins
4. **Certificate errors**: Install localhost SSL certificates for HTTPS

### Useful Resources

- [Office Add-ins Documentation](https://docs.microsoft.com/en-us/office/dev/add-ins/)
- [Custom Functions Overview](https://docs.microsoft.com/en-us/office/dev/add-ins/excel/custom-functions-overview)
- [Ogden Tables Official Publication](https://www.gov.uk/government/publications/ogden-tables-actuarial-compensation-tables-for-injury-and-death)

## Git Workflow

- Main branch: `master`
- Feature branches: Use `claude/` prefix for AI-assisted changes
- Commit messages: Use conventional commits format

## Notes for Future Development

1. The manifest currently points to `localhost:3000` - update for production deployment
2. Consider adding production URLs in `AppDomains` for deployed version
3. The `SupportUrl` points to ogdensm.co.uk - ensure this matches deployed documentation
4. Icon URLs have a typo (`Orginal.png` vs `Original.png`) - verify asset filenames match
