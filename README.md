# Generacy

Generacy helps GitHub teams coordinate AI-assisted changes across repositories. Start with an issue from your backlog, let agents work in isolated environments, and review linked draft pull requests from the affected repositories before merging.

**Trying Generacy?** Follow the [product onboarding guide](https://generacy.ai/docs/onboarding) to connect a GitHub repository and run your first issue. For a first trial, use a disposable repository and review the resulting pull request without merging it.

**Contributing to Generacy?** Use the development instructions below to build and test this repository.

## Contributor Quick Start

### Prerequisites

- Node.js 22 (the version used by CI)
- pnpm 9.15.9 (pinned in `package.json`)

### Build and test

Run these commands from the repository root:

```bash
pnpm install --frozen-lockfile
pnpm -r run --if-present build
pnpm build
pnpm test
```

See the [CI workflow](.github/workflows/ci.yml) for workspace tests, lint, type checking, and integration tests.

## Project Structure

```
generacy/
├── packages/          # Monorepo packages
├── src/              # Core source code
├── tests/            # Test files
├── docs/             # Documentation site (Docusaurus)
├── docker/           # Docker configurations
├── scripts/          # Build and utility scripts
└── specs/            # Feature specifications
```

## Testing

### MCP Testing Tools

For browser automation and UI testing with Playwright:

See [MCP Testing Tools](https://github.com/generacy-ai/tetrad-development/blob/develop/docs/MCP_TESTING_TOOLS.md)

### Running Tests

```bash
# Run all tests
pnpm test

# Watch mode
pnpm test:watch
```

## Publishing

### VS Code Extensions

This repository includes VS Code extension development and publishing infrastructure.

**Publisher Details**:
- Publisher ID: `generacy-ai`
- Marketplace: [https://marketplace.visualstudio.com/publishers/generacy-ai](https://marketplace.visualstudio.com/publishers/generacy-ai)

**Documentation**:
- [VS Code Marketplace Setup Guide](/docs/publishing/vscode-marketplace-setup.md) - Complete guide for publisher account, PAT management, and CI/CD publishing

## Documentation

- **API Documentation**: See `/docs/api/`
- **MCP Testing Tools**: [tetrad-development/docs/MCP_TESTING_TOOLS.md](https://github.com/generacy-ai/tetrad-development/blob/develop/docs/MCP_TESTING_TOOLS.md)
- **Publishing Guide**: [/docs/publishing/vscode-marketplace-setup.md](/docs/publishing/vscode-marketplace-setup.md)

## Architecture

Generacy is built as a monorepo with multiple packages:

- **Message Router**: Core routing engine for Agency-Humancy communication
- **Redis Integration**: Queue management using ioredis
- **Express API**: REST endpoints for message submission and retrieval
- **TypeScript**: Full type safety across the codebase

## Contributing

We welcome contributions! To get started:

1. Create feature branches from `develop`
2. Follow existing code style and linting rules
3. Write tests for new functionality
4. Submit PRs for review before merging

## Environment Variables

Copy `.env.example` to `.env` and configure:

```bash
cp .env.example .env
```

See `.env.example` for required configuration options.

## License

MIT

## Contact

- **GitHub Organization**: [generacy-ai](https://github.com/generacy-ai)
- **Support**: See individual package documentation
