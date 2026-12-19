# ShopEasy – PHP/MySQL shopping platform + Android WebView app

```
server/    PHP site (customer app, admin, seller, delivery, REST API)  -> upload to your hosting
android/   Android Studio project (WebView wrapper)                    -> build the APK
.github/   GitHub Actions workflow that builds the APK for you
```

## 1. Install the server (PHP 8.0+, MySQL 5.7+/MariaDB 10.4+, Apache with .htaccess)
1. Upload the **contents of `server/`** to e.g. `public_html/shop/`.
2. Create an empty MySQL database + user (cPanel: *MySQL Databases*). 
3. Edit `server/includes/config.php`: DB_HOST / DB_NAME / DB_USER / DB_PASS, SITE_NAME, UPI_ID, optional Razorpay keys.
4. Make `uploads/` writable (chmod 755 or 775).
5. Open `https://yourdomain.com/shop/install.php`, enter the admin email + password. This creates all 17+ tables and locks the installer. Delete `install.php` afterwards.
6. Use HTTPS (free via Let's Encrypt / cPanel AutoSSL).

URLs: shop `/shop/` · admin `/shop/admin/` · seller `/shop/seller/` · delivery `/shop/delivery/`

## 2. First-run walkthrough (this is also the test plan)
1. **Admin** → Categories (5 defaults exist) → Delivery agents → add an agent. Settings → set your real UPI ID.
2. **Seller** page → *Register* → back in **Admin → Sellers → Approve** → seller logs in → adds a product with images.
   (Admin can also add products directly.)
3. **Customer** → register → browse/search → product → add to cart / wishlist / Buy now → add address → coupon `WELCOME10` → place order (COD / UPI / online).
4. **Seller** → Orders → Confirm → Mark packed.
5. **Admin** → Orders → *Update / assign* → pick the delivery agent.
6. **Delivery agent** → Out for delivery → Mark delivered (COD is marked paid automatically).
7. **Customer** → order tracking, review the product, request refund/return (within 7 days).
8. **Admin** → Refunds → approve/reject. Payments → verify UPI references. Sales reports.

## 3. Payments
* **COD** – works out of the box.
* **UPI** – customer pays via a UPI deep link and enters the UTR/transaction ID; **an admin verifies it** under *Payments → Mark paid*. (UPI can't be auto-confirmed without a payment aggregator.)
* **Online gateway** – Razorpay is implemented (order creation + HMAC signature verification). Put `RAZORPAY_KEY_ID` / `RAZORPAY_KEY_SECRET` in `config.php`. Without keys the option returns "not configured". Card data never touches your server.

## 4. Security implemented
bcrypt password hashing · PDO prepared statements everywhere · server-side input validation · role-based route guard (user/admin/seller/agent) · session cookies (HttpOnly, SameSite, Secure on HTTPS, regenerated on login) · CSRF token required on every POST · login throttling · uploads limited to real images (MIME + getimagesize), random filenames, script execution disabled in `uploads/` · all output HTML-escaped in the front-ends · stock locked with `SELECT … FOR UPDATE` during checkout.

## 5. Build the APK
Edit `android/gradle.properties`: `SHOP_URL=https://yourdomain.com/shop/` (trailing slash).

**A. Android Studio (easiest)** – *File → Open* the `android/` folder, let Gradle sync, then *Build → Build Bundle(s)/APK(s) → Build APK(s)*. Output: `android/app/build/outputs/apk/debug/app-debug.apk` – copy to a phone and install (allow "unknown sources").

**B. No install needed – GitHub Actions** – push this folder to a GitHub repo, add a repository *variable* `SHOP_URL` (Settings → Secrets and variables → Actions → Variables), open the *Actions* tab → *Build APK* → download the `ShopEasy-apk` artifact.

**C. Command line** – JDK 17 + Android SDK 34 + Gradle 8.7: `cd android && gradle assembleDebug -PSHOP_URL=https://yourdomain.com/shop/`

For Play Store release: *Build → Generate Signed Bundle/APK* with your own keystore. App name/icon: `res/values/strings.xml`, `res/drawable/ic_bag*.xml`. The manifest allows cleartext HTTP for testing – remove `usesCleartextTraffic` once you're on HTTPS.

The app: splash screen, back-button navigation, file upload (seller/admin images), UPI/tel/mailto deep links, offline page with retry, cookies/session persistence, dark mode follows the site's theme toggle.
