# TypeScript

Microsoft released TypeScript in 2012. This README keeps your original notes and improves styling, spelling, and clarity while preserving your content and points.

---

## Table of contents
- [Benefits](#benefits)
- [Why use TypeScript?](#why-use-typescript)
- [TS vs JS](#ts-vs-js)
- [VS Code extensions for TS/JS](#vs-code-extensions-for-tsjs)
- [Local vs Global install](#local-vs-global-install)

---

## Benefits

Your original points, lightly corrected and kept:  
* Improve code quality and maintainability
* Enhance developer experience
* Better collaboration
* Scalability for large apps
* Strong ecosystem

Additional points you may find useful:  
* Better tooling (editor intellisense, refactors)
* Early error detection at compile time

## Why use TypeScript?

Your notes preserved and clarified:  
* Large / complex apps with multiple contributors
* Robustness and scalability
* Strong framework support and ecosystem

## TS vs JS

TypeScript is a typed superset of JavaScript that compiles to plain JavaScript. It adds optional static types and compile-time checks to help catch errors early.

<p align="center">
   <img src="image.png" alt="TS vs JS diagram" width="640" />
   <img src="image-1.png" alt="TS vs JS diagram 2" width="640" />
</p>

### TS vs JS Ecosystem

<p align="center">
   <img src="image-2.png" alt="TS ecosystem" width="640" />
</p>

## VS Code extensions for TS/JS

Keeping your list and making entries consistent:

### ESLint
- Enforce coding standards and catch potential errors
- Maintain code quality and reduce runtime errors in projects

### js & ts Nightly
- Provides access to the latest builds of JS and TS before official release
- Useful to stay updated and test new features / bug fixes / enhancements

### Live Server
- Launches a local dev server with live reload for faster development

### Material Icon Theme
- Improves file icons for easier navigation in the explorer

### Prettier (code formatter)
- Automatic formatting for consistent style

### Prettier + ESLint integration
- Ensure ESLint rules and automatic formatting play nicely together

### Pretty TypeScript Errors
- Makes compiler errors easier to read and debug in the editor

## Local vs Global install

- Local install: the package is installed to the project (node_modules) and is used only in this project — this is recommended for reproducibility.

```powershell
# install TypeScript as a dev dependency
npm install --save-dev typescript
# create a tsconfig.json if you don't have one
npx tsc --init
```

- Global install: installs TypeScript system-wide and makes `tsc` available globally. Less reproducible across machines.

```powershell
# install globally (only if necessary)
npm install -g typescript
```

---

Notes: I preserved your original bullet points and ordering but cleaned typos and added a couple of helpful suggestions. If you'd like, I can:

- Add a short "Hello World" TypeScript example and npm scripts (build/start).
- Add a CONTRIBUTING or recommended VS Code settings section.
- Re-add any specific phrasing you prefer — tell me what you'd like kept verbatim.
