# Demonstration: Cursor bug with Loro and two ProseMirror editor instances

This is a minimal reproduction of a cursor bug when using two [ProseMirror](https://prosemirror.net/) editor instances with [Loro](https://github.com/loro-dev/loro-prosemirror).

When user A is typing in one ProseMirror editor instance, his cursor is visible in all ProseMirror editor instances of user B.

## Setup

1. Clone the repository
2. Install the dependencies via `bun install`

## Get started

Start the dev server:

```bash
bun dev
```

Build the app for production:

```bash
bun run build
```

Preview the production build locally:

```bash
bun preview
```

## Maintenance

Update dependencies:

```bash
bun update
```
