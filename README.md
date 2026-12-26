<div align="center">SareeHub
Inventory and purchasing dashboard for saree retailers




Overview · Local setup · API reference · Verification
</div>Overview
SareeHub brings the product catalogue, stock records, supplier details and purchase orders into one dashboard. The frontend is designed around two ways retailers count stock.
- Individual pieces — Track each unique saree separately, such as a handwoven silk saree with a one-of-a-kind border.
- Bulk quantities — Track identical pieces together, such as 24 cotton sarees of the same design and colour.
Dashboard modules
Module	What staff can do
Products	Browse the catalogue by category and variety, then review a product’s details.
Inventory	Check which individual pieces are available or see the remaining quantity of a bulk product.
Suppliers	Look up contact details, update supplier records and check active status.
Purchase orders	Review orders and their current status when planning a restock.
Local setup
[!IMPORTANT]
The public repository currently points to an inaccessible frontend submodule. You’ll need a complete copy of saree-hub-frontend/ to run the app. This guide describes the intended workflows and development configuration. The npm scripts and API routes remain unverified against the published source.

1. Check the project files
Install Git and Node.js with npm. If you already have the full source, skip the clone and open the project directory.
git clone https://github.com/abishake0604/Saree-Hub-Front-end.git
cd Saree-Hub-Front-end/saree-hub-frontend
ls -la
Confirm that both package.json and src/ are present before continuing. The lockfile in the parent directory contains no app dependencies.
2. Connect the backend
Start the SareeHub backend separately. The expected local API base URL is http://localhost:5000/api. Check the catalogue endpoint from a terminal.
curl -i http://localhost:5000/api/products
A 200 OK response with product data or an empty list confirms that the catalogue endpoint is reachable.
3. Start the frontend
Run these commands in the directory containing the frontend’s package.json.
npm install
npm run
The second command lists the available scripts. Use the commands below if their corresponding scripts appear in the list.
Command	Purpose
npm run dev	Start the development server and open the URL it prints in your browser.
npm run build	Create a production build.
npm run lint	Check the source against the project’s lint rules.
API reference
All paths are relative to http://localhost:5000/api. Use a product ID from GET /products in place of :productId. Choose the inventory endpoint that matches how the product is tracked.
Method	Path	Returns
GET	/products	Product catalogue
GET	/inventory/products/:productId/units	Individual stock records for one product
GET	/inventory/bulk/:productId	Bulk quantity for one product
GET	/suppliers	Supplier records
GET	/purchase-orders	Purchase orders and their statuses
Verification
After starting both services, use the following checklist to verify the dashboard against the backend.
- [ ] Compare a product in the catalogue with its API record.
- [ ] Check one individually tracked saree and one bulk product against their respective inventory endpoints.
- [ ] Confirm that a supplier’s contact details and active status match the backend.
- [ ] Compare a purchase order’s status with the API response.
- [ ] Confirm that a failed request displays an error distinct from an empty catalogue.
<details>
<summary><strong>Troubleshooting</strong></summary>Symptom	What to check
npm cannot find package.json	Check the working directory and confirm the frontend source is present.
The API connection is refused	Confirm the backend is running and listening on port 5000.
The API works in the terminal but the dashboard fails	Inspect the request URL and response in the browser’s Network tab. Check the Console for cross-origin errors.
A product appears to have no stock	Verify the product ID and confirm that the request uses the correct inventory endpoint.
</details>
