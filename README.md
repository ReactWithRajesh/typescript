# TypeScript

[![TypeScript](https://img.shields.io/badge/TypeScript-%23478CBF.svg?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)  
[![Docs](https://img.shields.io/badge/docs-readable-brightgreen)](https://www.typescriptlang.org/docs)

Microsoft released TypeScript in 2012 — a typed superset of JavaScript that compiles to plain JavaScript.

---

## Table of contents
- [Benefits](#benefits)
- [When to use TypeScript](#when-to-use-typescript)
- [TS vs JS](#ts-vs-js)
- [VS Code extensions](#vs-code-extensions)
- [Install (local vs global)](#install-local-vs-global)

---

## Benefits

- Improve code quality and maintainability
- Enhance developer experience (editor autocompletion, refactors)
- Better collaboration via explicit types and contracts
- Scalability for large applications
- Rich ecosystem and tooling

## When to use TypeScript

- Large or complex apps with multiple contributors
- Projects that benefit from stricter type-checking and faster refactoring
- Libraries and public APIs where clear contracts reduce user errors

## TS vs JS

TypeScript adds optional static typing and compile-time checks to JavaScript. It helps catch many common bugs earlier while remaining compatible with existing JS.

<p align="center">
  <img src="image.png" alt="TS vs JS 1" width="360" />
  <img src="image-1.png" alt="TS vs JS 2" width="360" />
</p>

### Ecosystem

<p align="center">
  <img src="image-2.png" alt="Ecosystem" width="640" />
</p>

## VS Code extensions

- ESLint — enforce coding standards and catch potential errors
- js & ts Nightly — access latest TypeScript/JavaScript builds (for experimentation)
- Live Server — launch a local dev server with live reload
- Material Icon Theme — nicer file icons in the explorer
- Prettier — automatic code formatter
- Prettier + ESLint integration — keep formatting consistent with lint rules
- Pretty TypeScript Errors — improves readability of compiler errors in the editor

## Install (local vs global)

- Local install (project only): installs TypeScript into the project's node_modules and is used by scripts in that project.

```powershell
# install as a dev dependency (recommended)
npm install --save-dev typescript
# initialize a tsconfig.json
npx tsc --init
```

- Global install (system-wide): makes the `tsc` command available globally, but is less reproducible across machines.

```powershell
# install globally (if you need a global tsc)
npm install -g typescript
```

---

If you'd like, I can also:

- add a short usage example with a small TS file and npm script, or
- add a CONTRIBUTING or DEVELOPMENT section with recommended editor settings.
# Typescript 
Microsoft in 2012 


# Benifits
   * improve code quality and maintainability 
   * enhance developer experience 
   * better collabration 
   * Scalability  for large app 
   * Strong ecosystem 

# why use ?

 * large/Complex app with multiple contributors
 * robust and scalability 
 * strong framework

# TS vs JS 
 ![alt text](image.png)
 ![alt text](image-1.png)

# VS Code extenstion for ts/js
   ## * ESlint
    - 1.Enforce coding standards and catch potential errors 
    - 2.Maintain code quality and reduce runtime errors in projects 

   ## * js & ts Nightly
    - Provides access to latest builds of js and ts before official release
    - useful for stay updated and testing for new features , bug fixes ehanchments in projects 

   ## * Live server 
        - launches a local dev srever with real time browser chnages and reloads 
        - improves faster developments 
   ## * Material icon theme 
   ## * Prettier_ code formatter - automatic formatter 
   ## * prettier eslint - ensure eslint rules with formatter 
   ## * pretty Typescript errors 
        - improve debuging easier by enhance readibility of error messages 

 ### TS VS JS Ecosystem 
 ![alt text](image-2.png)

 ## local install and global install 
 - local install - it will be localized within this folder only so it will not be accessible out side this folder 
 - global install - it will install in root folder which can accessible in entire folder of computer
