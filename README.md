![SareeHub — Inventory and purchasing for saree retailers](./![Uploading sareehub.png…]()
)

**Frontend** · React · TypeScript · Tailwind CSS &nbsp; **Integration** · REST API

## What store teams can check

| Business question | Dashboard | Key information |
| --- | --- | --- |
| Which sarees match a customer’s request? | **Products** | Category and variety |
| Is a specific piece still available? | **Inventory** | Individual stock records |
| How many matching sarees are left? | **Inventory** | Quantity by product |
| Who supplies this range? | **Suppliers** | Contact details and supplier status |
| Has a restock order been placed? | **Purchasing** | Purchase orders and status |

## Two ways to track stock

- **By piece** — Check a unique handwoven saree by its individual record.
- **By quantity** — Check the remaining count for 24 identical cotton sarees.

## Developer guide

> **Source status** · The frontend submodule link returned 404 during review. The workflows, scripts and API routes describe the intended setup and remain unverified.

<details>
<summary><strong>Local setup</strong></summary>

### 1. Check requirements

- **Git**
- **Node.js and npm**
- **Complete frontend source** with `package.json` and `src/`
- **SareeHub backend** running at `http://localhost:5000`

### 2. Get the frontend

```bash
git clone https://github.com/abishake0604/Saree-Hub-Front-end.git
cd Saree-Hub-Front-end/saree-hub-frontend
ls -la
```

- **Already have the source?** Open the folder containing the frontend’s `package.json`.
- **Folder empty?** Obtain the complete frontend source before running npm.

### 3. Install dependencies

```bash
npm install
npm run
```

### 4. Start the app

- Check that `npm run` lists a **`dev` script**.
- Run the command below.
- Open the **local URL** printed in the terminal.

```bash
npm run dev
```

</details>

<details>
<summary><strong>REST API and connection check</strong></summary>

- **Base URL** — `http://localhost:5000/api`
- **Product ID** — Replace `:productId` with an ID from `GET /products`.

| Method | Endpoint | Data |
| --- | --- | --- |
| GET | `/products` | **Product catalogue** |
| GET | `/inventory/products/:productId/units` | **Individual pieces** |
| GET | `/inventory/bulk/:productId` | **Bulk quantity** |
| GET | `/suppliers` | **Supplier records** |
| GET | `/purchase-orders` | **Orders and statuses** |

### Check the connection

```bash
curl -i http://localhost:5000/api/products
```

| Result | Meaning |
| --- | --- |
| `200 OK` **with products** | The catalogue is reachable. |
| `200 OK` with **an empty list** | The API returned no products. |
| **Connection refused** | Check the backend process and port. |

</details>

<details>
<summary><strong>Build, lint and manual tests</strong></summary>

### Project scripts

Use the scripts listed by `npm run`.

| Command | Purpose |
| --- | --- |
| `npm run lint` | Check **code quality** |
| `npm run build` | Create a **production build** |

### Manual checks

- [ ] Match a product to its **API record**.
- [ ] Check availability for one **unique saree**.
- [ ] Compare a **bulk quantity** with the API response.
- [ ] Verify a supplier’s **contact details and status**.
- [ ] Confirm a **purchase order’s status**.
- [ ] Check that an **API error** looks different from an **empty catalogue**.

</details>
