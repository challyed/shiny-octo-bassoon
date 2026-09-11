KeepFresh

KeepFresh is a private, browser-based food expiry tracker for items stored in a fridge, freezer, or cupboard. It helps you see what needs attention soon, estimate the value of food at risk, and keep a simple inventory without creating an account.

Features

Add food with a location, category, expiry date, quantity, and optional price

Filter items by storage location and expiry status

Adjust quantities or remove items from the inventory

Review expiry, inventory-value, and category metrics

Customize suggested expiry windows for new items

Scan UPC and EAN barcodes with a device camera

Look up product names and categories through Open Food Facts

Export and import JSON backups

Responsive layout for desktop and mobile browsers

Data and privacy

Inventory and expiry defaults are stored in the browser using localStorage. Data does not automatically sync between browsers or devices. Clearing site data can remove the inventory, so use Export to create backups and Import to restore them.

Barcode scanning requires camera permission. Product lookup sends the scanned barcode to the public Open Food Facts API. KeepFresh does not obtain an expiry date from the barcode; use the date printed on the package.

Using KeepFresh

Select Add Item and enter the food details.

Use the location tabs to view the fridge, freezer, or cupboard.

Use the status filters to find expired or soon-to-expire items.

Open Metrics to review inventory and expiry totals.

Open Expiry Defaults to adjust the dates suggested for new items.

Export a JSON backup periodically, especially before clearing browser data or changing devices.

Project structure

.
├── .openai/hosting.json  # Sites project and static-output configuration
├── dist/index.html       # Complete application: HTML, CSS, and JavaScript
└── README.md

The project is a self-contained static site with no build step or package dependencies. The external barcode-decoding script is loaded from cdnjs, and product data comes from Open Food Facts when barcode lookup is used.

Local preview

Serve the dist directory with any static file server. For example:

python3 -m http.server 8000 --directory dist

Then open http://localhost:8000 in a browser. Camera access may require HTTPS outside localhost.

Limitations

Inventory is specific to the current browser profile unless exported and imported.

Suggested expiry dates are planning estimates. Follow package dates and storage guidance.

Barcode scanning depends on camera support, browser permission, the external decoder, and Open Food Facts availability.

Open Food Facts may not contain every product or may return incomplete product details.
