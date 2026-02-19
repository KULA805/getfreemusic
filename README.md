## Music Streaming App (PHP + MySQL + HTML/CSS/JS)

This is a **JioSaavn-like music streaming web app template** built with:

- **Frontend**: HTML, CSS, JavaScript (Vanilla)
- **Backend**: PHP (Core PHP, JSON APIs, sessions)
- **Database**: MySQL

### Setup (XAMPP)

1. **Create database**
   - Create a MySQL database named `music_app`

2. **Import schema**
   - Import `backend/sql/schema.sql` into `music_app`

3. **Configure DB credentials**
   - Edit `backend/config.php` (host/user/password/db)

4. **Run**
   - Start Apache + MySQL in XAMPP
   - Open `index.html` in: `http://localhost/music/`

### Default subscription plans

The schema seeds `free` and `premium` plans in `subscriptions`.

### Admin panel

After you register a user, you can promote them to admin by updating `users.role` to `admin` in phpMyAdmin.

Admin panel URL: `http://localhost/music/admin/`

