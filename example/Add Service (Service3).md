### Step 1: Create a New Branch

First, make sure you are on your main branch, then create and switch to a new branch for Service 3.

```bash
git checkout main
git checkout -b feature-service3
```

*(This isolates your new work so it doesn't break the main code until it's ready.)*

---

### Step 2: Create the Folder Structure

Create a new folder called `Service3`, and inside it, an `App.js` file and a `Routes` folder.

Run these commands in your terminal:

```bash
mkdir -p Service3/Routes
touch Service3/App.js
touch Service3/Routes/products.js
```

---

### Step 3: Write the Code

Open your VS Code (or nano/vim) and paste the following code.

**1. Code for `Service3/Routes/products.js`**

*(This is the sample query implementation your teacher mentioned.)*

```javascript
const express = require('express');
const router = express.Router();

// Mock data for products
const products = [
    { id: "1", name: "Laptop", price: 1000 },
    { id: "2", name: "Smartphone", price: 500 },
    { id: "3", name: "Headphones", price: 100 }
];

// GET a specific product by ID (Query Implementation)
router.get('/:id', (req, res) => {
    const productId = req.params.id;
    const product = products.find(p => p.id === productId);

    if (!product) {
        return res.status(404).json({ error: "Product not found" });
    }

    res.json(product);
});

module.exports = router;
```

**2. Code for `Service3/App.js`**

*(This is the entry point for Service 3.)*

```javascript
const express = require('express');
const app = express();
const productRoutes = require('./Routes/products');

// Middleware
app.use(express.json());

// Mount the routes
app.use('/api/service3/products', productRoutes);

// Start the service
const PORT = 3003;
app.listen(PORT, () => {
    console.log(`Service 3 is running on port ${PORT}`);
});
```

---

### Step 4: Add Service 3 to your Main `app.js`

Your main application needs to know that Service 3 exists. Open your **root `app.js`** (the main one in the top folder) and add the proxy routing.

Find the section where Service 1 and Service 2 are routed and add this:

```javascript
// In your main app.js
const { createProxyMiddleware } = require('http-proxy-middleware');

app.use('/api/service3', createProxyMiddleware({
    target: 'http://localhost:3003',
    changeOrigin: true
}));
```

---

### Step 5: Test Locally (Optional but Recommended)

Before pushing, run Service 3 to make sure it works.

1. Open a new terminal tab.
2. Run: `node Service3/App.js`
3. Test it: `curl http://localhost:3003/api/service3/products/1`
4. You should see: `{"id":"1","name":"Laptop","price":1000}`

*(Press `Ctrl+C` to stop the service.)*

---

### Step 6: Push to GitHub

Now that the code is written, commit and push it to your new branch.

```bash
git add .
git commit -m "feat: add Service 3 with query implementation for specific products"
git push origin feature-service3
```

---

### Step 7: Merge into Main (For Part 5)

During the final part of your test, you will need to merge this branch into main. Do this:

```bash
git checkout main
git merge feature-service3
git push origin main
```

Now your `main` branch has Service 1, Service 2 (with the bug fix), and Service 3 (the new query service).