SareeHub
Inventory and purchasing dashboard for saree retailers



Features · Stock tracking · Local setup · API reference · Testing
Features
Dashboard	What you can do
Products	Browse sarees by category and variety.
Inventory	Check individual pieces and bulk quantities.
Suppliers	Find contact details, edit records and check supplier status.
Purchase orders	Review order status before restocking.
Stock tracking
	Individual pieces	Bulk stock
Best for	One-of-a-kind sarees	Identical sarees
Example	A handwoven silk saree with a unique border	24 cotton sarees in the same design and colour
What to check	Is this specific piece available?	How many pieces are left?
Local setup
Source availability
The frontend submodule link returned 404 during review.
The features, npm scripts and API routes reflect the intended setup and remain unverified.

1. Check requirements
- Git
- Node.js and npm
- Complete frontend source with package.json and src/
- SareeHub backend running at http://localhost:5000
2. Get the frontend
git clone https://github.com/abishake0604/Saree-Hub-Front-end.git
cd Saree-Hub-Front-end/saree-hub-frontend
ls -la
- Already have the source? Open the folder containing the frontend’s package.json.
- Folder empty? Obtain the complete frontend source before running npm.
3. Install dependencies
npm install
npm run
4. Start the app
- Check that npm run lists a dev script.
- Run the command below.
- Open the local URL printed in the terminal.
npm run dev
API reference
- Base URL — http://localhost:5000/api
- Product ID — Replace :productId with an ID from GET /products.
Method	Endpoint	Data
GET	/products	Product catalogue
GET	/inventory/products/:productId/units	Individual pieces
GET	/inventory/bulk/:productId	Bulk quantity
GET	/suppliers	Supplier records
GET	/purchase-orders	Orders and statuses
Check the connection
curl -i http://localhost:5000/api/products
Result	Meaning
200 OK with products	The catalogue is reachable.
200 OK with an empty list	The API returned no products.
Connection refused	Check the backend process and port.
Testing
Project scripts
Use the scripts listed by npm run.
Command	Purpose
npm run lint	Check code quality
npm run build	Create a production build
Manual checks
- [ ] Match a product to its API record.
- [ ] Check availability for one unique saree.
- [ ] Compare a bulk quantity with the API response.
- [ ] Verify a supplier’s contact details and status.
- [ ] Confirm a purchase order’s status.
- [ ] Check that an API error looks different from an empty catalogue.
Back to top
