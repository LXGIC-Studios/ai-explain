# ai-explain

Explain any code file in plain English. Great for onboarding, code reviews, or just understanding unfamiliar code.

## Install

```bash
npm install -g ai-explain
```

## Usage

```bash
npx ai-explain ./src/app.ts
# Explains the file in beginner-friendly terms

npx ai-explain ./src/auth.ts --level expert
# More technical explanation
```

## Setup

```bash
export OPENAI_API_KEY=sk-...
```

## Options

- `-l, --level` - beginner, intermediate, or expert (default: beginner)

## License

MIT
