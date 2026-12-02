# CNAD Practical Exam — Workflow Cheatsheet

> ET0745 | Labs 1–3 | Node.js / Express / Git / GitHub / cURL / Postman  
> **Exam briefing (interpreted):** clone starter monolith → refactor Service 1 and Service 2 on `master` → create/push user-ID bugfix branch → create/push Service 3 branch → merge both into `master` → push and verify. Two theory questions may also appear.  
> **Important:** Service names, exact routes, the user-ID bug and Service 3 query are **not supplied**. Templates below are examples; preserve the actual starter code and follow any supplied query specification. **Lab 3** supports modular routing and Git branching; **Labs 1–2** support server setup, validation and API testing.

## 0. Workflow checklist

- [ ] Clone repo and identify root + current Git branch
- [ ] Run original monolith; record URLs, ports, request/response behavior
- [ ] Refactor Service 1 and Service 2 on `master`; test both
- [ ] Commit refactor on `master` (push if required)
- [ ] Create `bugfix/user-id` from refactored `master`; fix, test, commit, push
- [ ] Return to `master`; create `feature/service-3` from refactored `master`; add, test, commit, push
- [ ] Checkout `master`, merge both branches, fix conflicts if any
- [ ] Test all services + final Git status; push `master`

## 1. Clone VM project and inspect

**Ubuntu terminal**:

```bash
pwd                         # show current directory
ls -la                      # include hidden files (.env, .gitignore, .git)
git --version               # verify Git
node --version && npm --version
# Replace with lecturer's actual repo URL:
git clone https://github.com/OWNER/REPO.git
cd REPO                     # checkout directory, NOT necessarily 'root'
git status                  # current branch + uncommitted changes
git branch -a               # local/remote branches
git remote -v               # verify GitHub destination
find . -maxdepth 3 -type f -not -path '*/node_modules/*' -not -path '*/.git/*'
cat package.json
code .
```

If cloned while logged in as `root`, the directory is often `/root/REPO`; if logged in as `ubuntu`, it is often `/home/ubuntu/REPO`. `pwd` is authoritative. Avoid working as root unless instructed.

Install dependencies where each `package.json` is located:

```bash
npm install                 # existing package.json: uses declared dependencies
# only if creating a completely new project:
npm init -y
npm install express dotenv
```

Run the existing project (`npm start` only if package.json defines it):

```bash
node app.js
# OR
npm start
```

Open **a second terminal** to test while the server continues running. Stop server with `Ctrl+C`. **Before modifying**, note existing endpoints, HTTP methods, expected JSON, validation, authentication and port(s).

## 2. Master: refactor monolith to two modular services

**Typical exam layout (illustrative; check starter structure):**

```text
REPO/
├── service1/
│   ├── app.js
│   ├── routes/
│   │   └── users.js
│   ├── package.json
│   └── .env             # do not commit
├── service2/
│   ├── app.js
│   ├── routes/
│   │   └── products.js
│   ├── package.json
│   └── .env             # do not commit
├── .gitignore
└── README.md
```

**Alternative**: lecturer may want **one** `app.js` mounting two routers instead of two running servers. Follow the practical specification. Refactoring should preserve the existing behavior, routes and JSON responses.

```bash
git switch master          # if initial branch is master
git status
mkdir -p service1/routes service2/routes  # only if structure required
# Open and edit files in VS Code or with nano
code .
```

**Service 1 `service1/app.js`** (assuming users and port 3000):

```js
require('dotenv').config();
const express = require('express');
const app = express();
const userRoutes = require('./routes/users');
const port = process.env.PORT || 3000;

app.use(express.json()); // MUST precede routes needing req.body
app.get('/health', (req, res) => res.status(200).json({status:'UP'}));
app.use('/api/users', userRoutes); // prefix + router path
app.listen(port, () => console.log(`Service 1 on ${port}`));
```

**Service 1 `service1/routes/users.js`** (demo; copy actual business logic from starter):

```js
const express = require('express');
const router = express.Router();
let users = []; // in-memory storage from Lab 1
router.get('/', (req, res) => res.json(users));
// Move the existing GET /:id handler here unchanged during refactor.
// Correct its bug later on the bugfix/user-id branch.
router.post('/', (req, res) => {
  const {name, email} = req.body;
  if (!name || !email) return res.status(400).json({message:'Name and email required'});
  const id = users.length + 1; // Lab 1 baseline; address if this is the assigned bug
  const user = {id, name, email};
  users.push(user);
  res.status(201).json(user);
});
module.exports = router;
```

**Service 2 `service2/app.js`** (assuming products and port 3001):

```js
require('dotenv').config();
const express = require('express');
const app = express();
const productRoutes = require('./routes/products');
const port = process.env.PORT || 3001;
app.use(express.json());
app.get('/health', (req, res) => res.status(200).json({status:'UP'}));
app.use('/api/products', productRoutes);
app.listen(port, () => console.log(`Service 2 on ${port}`));
```

**Service 2 `service2/routes/products.js`** (Lab 3 pattern):

```js
const express = require('express');
const router = express.Router();
let products = [{id:1, name:'Laptop', price:999.99, category:'Electronics'}];
router.get('/', (req,res) => res.json(products));
router.get('/:id', (req,res) => {
  const product = products.find(p => p.id === Number(req.params.id));
  if (!product) return res.status(404).json({message:'Product not found'});
  res.json(product);
});
router.post('/', (req,res) => {
  const {name,price,category} = req.body;
  if (!name || typeof price !== 'number' || price <= 0)
    return res.status(400).json({message:'Valid name and positive price required'});
  const product = {id: Math.max(0, ...products.map(p => p.id)) + 1, name, price, category:category || 'Uncategorized'};
  products.push(product);
  res.status(201).json(product);
});
module.exports = router;
```

**Route mapping** (Lab 3): `app.use('/api/users', userRoutes)` + `router.get('/')` = `GET /api/users`; `router.get('/:id')` = `GET /api/users/1`. In a router file use `router.get` / `router.post`, **not** `app.get` unless creating a separate Express app. Put `module.exports = router` at end; require with correct `./routes/...` relative path.

**Environment files (local only):**

```text
# service1/.env
PORT=3000
SERVICE_NAME=service1

# service2/.env
PORT=3001
SERVICE_NAME=service2
```

**Root `.gitignore`**:

```gitignore
node_modules/
.env
**/.env
```

**Run separately from two terminals**:

```bash
cd REPO/service1 && npm install && node app.js  # terminal A
cd REPO/service2 && npm install && node app.js  # terminal B
```

**Test from terminal C**:

```bash
curl -i http://localhost:3000/health
curl -i http://localhost:3000/api/users
curl -i http://localhost:3001/health
curl -i http://localhost:3001/api/products
curl -i http://localhost:3001/api/products/999  # expect 404
```

**Commit master refactor**:

```bash
git switch master
git status
git add .
git commit -m "Refactor monolith into service routers"
git push origin master  # if instructed / remote exists
```

## 3. Branch 2: resolve user ID bug and push

**Create this from refactored `master`** (do not create from Service 3 branch):

```bash
git switch master
git switch -c bugfix/user-id
git branch --show-current
```

**Find likely bug location**:

```bash
grep -R -n 'req.params.id\|users.length\|findIndex\|parseInt' . --exclude-dir=node_modules --exclude-dir=.git
```

Potential bugs (not verified as the exam's actual bug):

- **String vs number**: `req.params.id` is a string; `users.find(u => u.id === req.params.id)` can fail. Convert and validate `Number(req.params.id)` before comparing numeric IDs.
- **Duplicate ID after DELETE**: `users.length + 1` can reuse an ID; `Math.max(0, ...users.map(u => u.id)) + 1` avoids reuse among **currently stored** users (not a durable unique-ID solution if the maximum was deleted). Prefer supplied ID logic or UUID where permitted.
- **Wrong user modified**: use `findIndex` then check `index === -1`; never modify/delete the wrong item.
- **Invalid ID input**: `Number.isInteger(id)` for a numeric-ID API; return 400 for malformed ID and 404 if valid ID not found.

**Example bugfix for GET by ID**:

```js
router.get('/:id', (req,res) => {
  const id = Number(req.params.id);
  if (!Number.isInteger(id) || id <= 0)
    return res.status(400).json({message:'Invalid user ID'});
  const user = users.find(u => u.id === id);
  if (!user) return res.status(404).json({message:'User not found'});
  return res.json(user);
});
```

**Test correct ID, missing ID, invalid ID**:

```bash
curl -i http://localhost:3000/api/users/1
curl -i http://localhost:3000/api/users/999
curl -i http://localhost:3000/api/users/abc
```

**Commit and push branch**:

```bash
git status
git add .
git commit -m "Fix user ID handling"
git push -u origin bugfix/user-id
```

**NOTE:** `git push -u origin bugfix/user-id` pushes **the branch**, not `master`. Do **not** merge yet if lecturer wants both branches done first.

## 4. Branch 3: add Service 3 and push

**Base Service 3 on refactored `master`, not bugfix branch**:

```bash
git switch master
git switch -c feature/service-3
mkdir -p service3/routes
cd service3
npm init -y
npm install express dotenv
```

**Example `service3/app.js`**:

```js
require('dotenv').config();
const express = require('express');
const app = express();
const service3Routes = require('./routes/service3');
const port = process.env.PORT || 3002;
app.use(express.json());
app.get('/health', (req,res) => res.status(200).json({status:'UP',service:'service3'}));
app.use('/api/service3', service3Routes);
app.listen(port, () => console.log(`Service 3 on ${port}`));
```

**Example `service3/routes/service3.js`: placeholder only; REPLACE with lecturer-supplied query and route spec**:

```js
const express = require('express');
const router = express.Router();
router.get('/', (req,res) => {
  const query = req.query.q; // only if the provided spec uses ?q=...
  if (!query) return res.status(400).json({message:'q is required'});
  return res.status(200).json({query, results:[]}); // replace with provided implementation!
});
module.exports = router;
```

**Important ways to read incoming data:**

```js
req.params.id       // /api/items/:id      -> /api/items/5
req.query.q         // /api/items?q=phone   -> "phone"
req.body.name       // POST JSON {"name":"Alice"}; requires express.json()
```

**`service3/.env` (only if third independent server)**:

```text
PORT=3002
SERVICE_NAME=service3
```

**Run/test and push**:

```bash
node app.js
# second terminal:
curl -i http://localhost:3002/health
curl -i 'http://localhost:3002/api/service3?q=test'
# from REPO root:
git status
git add .
git commit -m "Add Service 3 and query route"
git push -u origin feature/service-3
```

If the lecturer requires Service 3 as an added route **inside an existing server** rather than its own server, mount the new router in that server's `app.js` and use the existing port. Never invent a business query: adapt the provided code and test cases.

## 5. Master: merge branches and push final version

```bash
cd /path/to/REPO
git status                     # must be clean before merging
git switch master
git merge bugfix/user-id        # merge branch 2
git merge feature/service-3    # merge branch 3
git status
git log --oneline --graph --all --decorate -12
git push origin master
```

**If merge conflict**:

```bash
git status                     # lists conflicted files
code .                         # open & resolve both sides intentionally
# Search for <<<<<<<, =======, >>>>>>> markers
# Edit to keep correct combined logic, then:
git add path/to/conflicted-file
git commit                      # finishes merge if necessary
git status
```

**If merge was wrong and not committed**: `git merge --abort`. Do not use `git reset --hard` or force push as a default fix.

**Double-check**:

```bash
git branch -a
git status
git log --oneline --graph --all --decorate -12
git remote -v
```

All three services should exist on `master`, the bugfix should still work, and `master` should have been pushed. Creating branches independently prevents accidentally including one feature in another before merging.

## 6. cURL / Postman: verify every use case

**Use a separate terminal. `-i` prints status and response headers; `-X` selects method; `-H` adds a header; `-d` supplies body.**

```bash
# Health / GET all / GET one
curl -i http://localhost:3000/health
curl -i http://localhost:3000/api/users
curl -i http://localhost:3000/api/users/1
curl -i http://localhost:3001/api/products
curl -i http://localhost:3001/api/products/1

# POST user (Lab 1 example)
curl -i -X POST http://localhost:3000/api/users \
  -H 'Content-Type: application/json' \
  -d '{"name":"Alice","email":"alice@example.com"}'

# POST product (Lab 2 example)
curl -i -X POST http://localhost:3001/api/products \
  -H 'Content-Type: application/json' \
  -d '{"name":"Mouse","price":25.50,"category":"Electronics"}'

# PUT product (Lab 3 example: full body required)
curl -i -X PUT http://localhost:3001/api/products/1 \
  -H 'Content-Type: application/json' \
  -d '{"name":"Laptop","price":899.99,"category":"Electronics"}'

# DELETE product (Lab 3 example: expect 204)
curl -i -X DELETE http://localhost:3001/api/products/1

# Failure cases
curl -i http://localhost:3000/api/users/999     # 404 (if no 999)
curl -i http://localhost:3000/api/users/abc     # 400 if ID validation implemented
curl -i -X POST http://localhost:3001/api/products \
  -H 'Content-Type: application/json' -d '{"name":"No price"}'  # 400

# Query route: only IF supplied specification uses ?q=
curl -i 'http://localhost:3002/api/service3?q=test'
```

**API-key protected POST (Lab 2; ONLY if starter has API key middleware)**:

```bash
curl -i -X POST http://localhost:3001/api/products \
  -H 'Content-Type: application/json' \
  -H 'x-api-key: my-secret-key-123' \
  -d '{"name":"Secured Item","price":100}'
```

**Postman**: choose method → enter URL → Headers `Content-Type: application/json` (and `x-api-key` if required) → Body → raw → JSON → paste request body → Send → inspect status, JSON, response headers. Lab 3 demonstrates GET/POST/PUT/DELETE and `X-Request-Id`.

| Code | Meaning | Typical check |
|---|---|---|
| 200 | OK | Successful GET/PUT |
| 201 | Created | Successful POST |
| 204 | No Content | Successful DELETE |
| 400 | Bad Request | Missing or invalid data |
| 403 | Forbidden | Invalid/missing API key (Lab 2) |
| 404 | Not Found | Resource ID missing |
| 500 | Server Error | Unexpected bug |

## 7. Fast debugging checklist

| Symptom | Check / fix |
|---|---|
| `Cannot find module 'express'` | Run `npm install` in folder containing `package.json` |
| `Cannot find module './routes/...'` | Check filename, capitalization, relative require path, `module.exports` |
| `EADDRINUSE` | Two servers using same port; check `.env`, stop old server |
| `req.body` undefined | Add `app.use(express.json())` **before routes**; send JSON header |
| `Cannot GET /api/...` | Check `app.use('/api/...', router)` + `router.get('/')`, correct port |
| GET by ID returns 404 despite existing ID | `req.params.id` string vs numeric stored ID |
| ID unexpectedly duplicated | Check `users.length + 1` after deletions |
| POST returns 403 | Check `x-api-key` and `.env` `API_SECRET` if security middleware is present |
| Git says `not a git repository` | `pwd`; `cd` into cloned repo |
| Git commit says `nothing to commit` | `git status`; check edits and file location |
| Push says `src refspec master does not match` | `git branch --show-current`; ensure branch exists and has a commit |
| Push authentication fails | Use `gh auth login` if available or GitHub credential/PAT flow; no account password over HTTPS |
| Changes missing on `master` | `git switch master`; merge named branches; push master |

## 8. Two theory questions: high-yield answers

**Q: Why modularize a monolith into microservices/Express routers?** Separates business concerns, reduces unrelated edits/merge conflicts, makes services easier to test and maintain, and allows independent changes. `express.Router()` defines routes in modules, then `app.use('/prefix', router)` mounts them in a server. Separate processes with different ports allow independent deployment, whereas merely splitting route files is modularization, **not necessarily independently deployed microservices**. (Lab 3 Exercises 1–2.)

**Q: Why Git branches and merging?** A branch isolates bugfixes/features from stable `master`; commits record changes, `git push -u origin branch` uploads each branch, and `git merge branch` integrates it into current `master`. Pull requests add review/approval before merge. (Lab 3 Exercise 4.)

**Other likely short-answer topics from Labs 1–3:**

- **200 vs 201 vs 204**: success; new resource created; successful request with no response body.
- **400 vs 500**: client invalid data vs server failure.
- **POST vs PUT**: POST commonly creates a resource; PUT replaces/updates a resource at a known URL (usually idempotent).
- **Why `.env`?** Externalize port/secrets; change deployment config without editing source. Ignore `.env` in Git.
- **Why `express.json()`?** Parse incoming JSON so it appears in `req.body`.
- **Middleware + `next()`**: shared processing before route logic; `next()` passes control to next handler.
- **Correlation ID**: UUID attached to a request, logged and returned via `X-Request-Id` to trace errors across services.
- **Why unique ports?** Separate local processes cannot bind the same interface/port concurrently.
- **API key**: verify `x-api-key` header matches configured secret; otherwise 403 in Lab 2 sample.

## 9. Last 60 seconds: quick verification

```bash
# From repo root:
git switch master
git status
git log --oneline --graph --all -10
# In separate terminals, start all required service processes
curl -i http://localhost:3000/health
curl -i http://localhost:3001/health
curl -i http://localhost:3002/health  # if Service 3 is separate
# Re-run one successful user-ID bug case and one Service 3 query from spec
git push origin master
```

**Source alignment:** Lab 1 pp. 3–8 (dotenv, health, JSON, user API, curl, logging); Lab 2 pp. 3–11 (ports, CRUD, validation, API keys, Git/GitHub); Lab 3 pp. 3–4 (routers), 6 (PUT/DELETE), 9–10 (correlation IDs), 11–12 (branch/merge), 14–17 (Postman). Lecturer briefing determines actual exam flow, names, query logic and route details.
