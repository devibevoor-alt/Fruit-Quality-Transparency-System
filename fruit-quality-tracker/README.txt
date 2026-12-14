VERDANT - FRUIT QUALITY TRANSPARENCY & TRACKING SYSTEM
Frontend prototype only. Uses HTML, CSS, JavaScript, localStorage, QRCode.js, Chart.js and html5-qrcode.

RUN:
1. Extract the ZIP folder.
2. Open the folder in VS Code (File > Open Folder).
3. Install the VS Code extension "Live Server" by Ritwick Dey.
4. Right-click index.html and choose "Open with Live Server".
5. On the first screen, choose Farmer, Retailer or Customer. Each role opens its own login form and workspace. For Customer login, enter a full name; that name is automatically used in the customer review form.
6. This is a frontend prototype: any non-empty Login ID and password are accepted; accounts and passwords are not verified.

NOTES:
- Data is stored in your browser's localStorage. It is not shared across devices.
- QR creation, download and print are supported. Camera scanning requires HTTPS or localhost and browser camera permission.
- QR URLs are local to the development environment. For real-world scanning on another phone, deploy the app and generate QR codes using its public URL.
- AI image analysis is simulated and clearly labelled as a simulated preview; it does not measure internal sweetness/Brix.
- Farmer dashboard includes a Batch ID search and displays price/profit separately for each matching batch.
- Farmer, Retailer and Customer workspaces are separated by the selected role in the interface. This frontend-only role selection is not a security boundary; real account authentication and permissions require a backend.
- Internet is required to load Google Fonts and the CDN libraries used for QR, charts and scanning.
- Clear browser localStorage to reset sample data if required.


