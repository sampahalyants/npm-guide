# Node Package Manager (npm)

---

`npm init -y` initializes a new Node.js project by creating a `package.json` file in the current directory.

- **`npm init`** — starts the initialization process. Normally it asks you a series of questions (project name, version, description, entry point, etc.)
- **`y` flag** — stands for "yes", skipping all the questions and automatically filling in default values

The resulting `package.json` tracks your project's metadata and dependencies — it's the foundation of any Node.js project.

---

## nvm and npm

### npm — Node Package Manager

**npm** is the default package manager for Node.js. It lets you:

- **Install libraries/packages** your project depends on (e.g., `npm install express`)
- **Manage dependencies** via `package.json`
- **Run scripts** like `npm start`, `npm run build`, `npm test`
- **Publish** your own packages to the npm registry (npmjs.com)

Think of it like **Maven or Gradle for Node.js** — it handles dependencies and project lifecycle.

```bash
npm install lodash           # install a package
npm install -g typescript    # install globally
npm run dev                  # run a script from package.json
```

---

### nvm — Node Version Manager

**nvm** is a tool that lets you **install and switch between multiple versions of Node.js** on the same machine. It's not a package manager for libraries — it manages Node.js *itself*.

Why is this useful? Different projects may require different Node versions, and nvm lets you switch instantly:

```bash
nvm install 20          # install Node.js v20
nvm install 18          # install Node.js v18
nvm use 18              # switch to v18 for current session
nvm alias default 20    # set v20 as the default
nvm ls                  # list installed versions

---

### How They Relate

nvm  →  manages Node.js versions
npm  →  comes bundled with Node.js, manages packages
```

So the typical workflow is: use **nvm** to install a specific Node.js version → that Node installation comes with **npm** → use **npm** to manage your project's dependencies.

Since you're on macOS, you likely already have nvm installed if you set up Node.js via Homebrew or the nvm install script. You can check with `nvm --version` and `npm --version` in your terminal.

---

### `package.json`

The **main config file** for your project. It stores:

- Project name, version, description
- **Dependencies** your project uses
- **Scripts** you can run (`npm test`, `npm start`, etc.)

```json
{
  "name": "first-project",
  "version": "1.0.0",
  "devDependencies": {
    "mocha": "^10.x.x"
  },
  "scripts": {
    "test": "mocha"
  }
}
```

You **edit this file manually** when needed.

---

### `package-lock.json`

An **auto-generated** file created by npm. It records the *exact* version of every installed package (including nested dependencies).

- You **never edit it manually**
- It ensures everyone on the team installs the exact same versions
- Gets updated automatically when you run `npm install`

---

### Simple analogy

| File | Analogy |
| --- | --- |
| `package.json` | Your shopping list ("I need mocha") |
| `package-lock.json` | The receipt ("installed mocha 10.7.3 from this exact source") |

---

### One important rule

Always **commit both files** to Git. `package-lock.json` is important for reproducible builds — don't add it to `.gitignore`.

---
