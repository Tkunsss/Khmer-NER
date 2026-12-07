# Khmer NER Annotator

The live application is hosted on a rented Ubuntu VPS from DPdatacenter. Nginx
serves the React and Vite frontend over HTTPS and proxies API requests to a
Node.js/Express backend; MySQL stores application records and document text.
Cloudflare Worker/D1/R2, Render/Aiven, and Vercel files remain in the repository
from previous deployment configurations, but are not used by the live site.

## Tools and methodology

### Tools

- **Frontend:** React, Vite, JavaScript, and CSS
- **Live backend:** Node.js, Express, MySQL, and bcrypt
- **VPS hosting:** DPdatacenter rented Ubuntu VPS, Nginx, systemd, and Let's Encrypt
- **Unused deployment files:** Cloudflare Worker/D1/R2, Render/Aiven, and Vercel
- **Verification:** Vite production build; no automated backend test suite is defined

### Annotation methodology

The application supports a human-reviewed annotation workflow:

1. Import text or upload a text-based document.
2. Admins create users and entity labels, then assign documents or specific rows.
3. Annotators select text spans and apply labels; the API enforces role and row
   assignment permissions.
4. Suggestions can be based on accessible previous annotations and structured
   patterns. Annotators review suggestions before saving them.
5. The app tracks annotation progress and supports JSON export.
6. Admins can preview bulk prefix cleanup; exact matches can be applied in
   batches, while typo suggestions require manual review.

Suggestions are intended to assist annotators, not replace human judgment. In
the live VPS deployment, MySQL stores application records and document text.

## Current hosting: DPdatacenter rented Ubuntu VPS

This is the project's live deployment. The frontend, Express API, and MySQL
database run on the VPS rented from DPdatacenter. Nginx serves the built
frontend over HTTPS and proxies API requests to Express bound to localhost.
The configuration expects the repository at `/home/ubuntu/khmer-ner`, the
`ubuntu` system account, and a valid Let's Encrypt certificate for
`khmer-ner-app.duckdns.org`. Adjust `deploy/nginx/khmer-ner.conf` and
`deploy/khmer-ner.service` if your VPS uses different values. Cloudflare Worker
and Render/Vercel configurations in the repository are not part of this deployment.

For a complete teammate guide covering a clean Ubuntu VPS installation,
backups and recovery, and future code updates, see
[deploy/TEAMMATE-DEPLOYMENT.md](./deploy/TEAMMATE-DEPLOYMENT.md).

1. Install the backend and frontend dependencies and build the frontend:

   ```bash
   cd /home/ubuntu/khmer-ner
   npm ci --prefix backend
   npm ci --prefix frontend
   npm run build --prefix frontend
   ```

2. Create `/etc/khmer-ner.env` as root with these settings. Put the existing
   MySQL app user's password in `MYSQL_PASSWORD`; generate fresh, unique values
   for `JWT_SECRET` and `ADMIN_PASSWORD` (at least 12 characters). Do not commit
   this file or paste its contents into chat.

   ```ini
   MYSQL_HOST=localhost
   MYSQL_USER=khmer_ner_app
   MYSQL_PASSWORD=replace-with-your-mysql-password
   MYSQL_DATABASE=khmer_ner
   JWT_SECRET=replace-with-a-long-random-secret
   ADMIN_USER=admin
   ADMIN_PASSWORD=replace-with-a-unique-admin-password
   ```

   Restrict the file to root and the service account:

   ```bash
   sudo chown root:ubuntu /etc/khmer-ner.env
   sudo chmod 640 /etc/khmer-ner.env
   ```

3. Install and start the API service. On its first start, it creates the MySQL
   tables, default labels, and the admin account. Once the service is running,
   remove the `ADMIN_PASSWORD` line from `/etc/khmer-ner.env` and restart the
   service; the account remains in MySQL.

   ```bash
   sudo cp deploy/khmer-ner.service /etc/systemd/system/khmer-ner.service
   sudo systemctl daemon-reload
   sudo systemctl enable --now khmer-ner
   sudo systemctl status khmer-ner --no-pager
   ```

4. Configure Nginx to serve the frontend and proxy `/api/` to the local API:

   ```bash
   sudo mkdir -p /var/www/khmer-ner
   sudo cp -a frontend/dist/. /var/www/khmer-ner/
   sudo cp deploy/nginx/khmer-ner.conf /etc/nginx/sites-available/khmer-ner
   sudo ln -s /etc/nginx/sites-available/khmer-ner /etc/nginx/sites-enabled/khmer-ner
   sudo unlink /etc/nginx/sites-enabled/default
   sudo nginx -t
   sudo systemctl reload nginx
   ```

5. Verify `https://khmer-ner-app.duckdns.org/health` returns `ok`, then open
   the site and sign in with the admin account created above. Keep MySQL
   restricted to localhost; do not open port 3306 in the firewall.

The live VPS backend stores document text and application records in MySQL.
The API automatically creates an `annotation_progress` table and stores each
user's latest row for each document. Navigation saves progress and reopening a
document restores the latest saved row, if it is still within the user's
assignment. The progress dashboard uses that saved row to show reached assigned
rows out of the total assigned rows and their percentage.

## VPS runtime and deployment scope

The production stack runs entirely on the DPdatacenter VPS: Nginx serves the
frontend over HTTPS, proxies API traffic to the Express process on localhost,
and MySQL stores user, document, assignment, annotation, and progress data.
The VPS deployment and operating procedures are documented in
[deploy/TEAMMATE-DEPLOYMENT.md](./deploy/TEAMMATE-DEPLOYMENT.md).

Cloudflare Worker/D1/R2 files and the Render/Vercel configurations remain in
the repository from earlier deployment work. They are not used by the live
application; no Cloudflare account, Wrangler deployment, D1 database, or R2
bucket is needed to run the current production site.

## Features

Admins can delete any document; annotators can permanently delete documents
assigned to them. Deleting a document also deletes its annotations.

Admins can assign whole documents or specific newline-delimited row ranges to
annotator accounts. Row-range assignments let annotators highlight only rows
assigned to them; the API enforces the same row-level access. Admins can view
each annotator's assigned, completed, and annotated-document totals, plus
reached assigned rows as a percentage of all assigned rows.
Annotators can view their own assigned, completed, remaining, and entity
totals and row-based completion percentage in My progress, and can annotate
using any available label. Only admins can create or manage user accounts.

Import accepts text-based files and text typed or pasted into the import box.
Files larger than 4 MB upload in small chunks, so 100 MB text files do not
need to fit in a single API request. Export downloads the available documents
and annotations as a JSON file. After a file import finishes, the file picker
resets so the same file can be selected again.
