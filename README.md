SareeHub Frontend
SareeHub is a dashboard for saree retailers to manage their product catalogue, check stock and keep supplier records in one place. It supports two ways of tracking stock. A shop can track a one-of-a-kind saree individually or record a single quantity for several identical pieces.

The frontend uses React, TypeScript and Tailwind CSS. A separate REST API supplies the business data.
Source availability
The public repository currently lists saree-hub-frontend as a Git submodule without a working source link. A fresh clone may leave that directory empty. The sections below describe the intended workflow and local development setup. The published files are insufficient to verify the app or its npm scripts.

What the dashboard covers
Area	Everyday task
Products	Organise sarees by category and variety, then review product details.
Inventory	Check individual pieces or the available quantity for a bulk product.
Suppliers	Find a supplier, update contact details and check whether the supplier is active.
Purchasing	Review purchase orders and their status alongside current stock.
Run locally
You’ll need Git, Node.js with npm, the frontend source and a running SareeHub backend. The local API address used during development is http://localhost:5000.
1. Get the source
git clone https://github.com/abishake0604/Saree-Hub-Front-end.git
cd Saree-Hub-Front-end
ls -la saree-hub-frontend
Look for package.json and src/ inside the frontend directory. If they are missing, obtain the complete frontend source before continuing. The root package-lock.json contains no application dependencies.
2. Install dependencies and check the available scripts
From the repository root, run the following once the source is present.
cd saree-hub-frontend
npm install
npm run
If the script list includes dev, start the frontend with npm run dev. Open the local URL printed in the terminal. Use npm run build and npm run lint for production builds and code checks if those scripts are listed.
3. Check the API connection
Start the backend separately. To check the product endpoint, run this in a second terminal.
curl -i http://localhost:5000/api/products
A successful response with an empty list means the API is reachable and returned no products. A connection error means you should check the backend process and port. If the request works in the terminal but fails in the dashboard, inspect the request URL and response in the browser’s Network tab.
API reference
These are the expected read endpoints for local development. Replace :productId with the ID of a product returned by the catalogue.
Request	Data
GET /api/products	Product catalogue
GET /api/inventory/products/:productId/units	Individually tracked pieces
GET /api/inventory/bulk/:productId	Bulk stock for a product
GET /api/suppliers	Supplier records
GET /api/purchase-orders	Purchase orders
Manual checks
- Open Products and confirm the catalogue matches the backend response.
- Compare one individually tracked product and one bulk product with their respective inventory endpoints.
- Open Suppliers and check that an existing supplier’s contact details match the API.
- Check that an empty product list and a failed request produce different messages.
