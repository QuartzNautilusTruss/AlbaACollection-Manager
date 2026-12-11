# AlbaACollection-Manager

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0369a1?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-0891b2?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-65a30d?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-16a34a?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-9333ea?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

AlbaACollection-Manager is a comprehensive, open‑source tool designed to help collectors, archivists, and hobbyists manage digital and physical collections with precision and ease. Whether you’re cataloguing rare books, artwork, vintage memorabilia, or any other items that require meticulous tracking, this application provides a clean, user‑friendly interface and a robust back‑end that scales with your growing needs. The project follows modern development practices, making it easy to contribute, customize, and extend.

---

## Overview

The core idea behind AlbaACollection-Manager is to bring the power of structured data and automation to the everyday life of a collector. The application offers:

- **Intuitive data entry** with auto‑suggestions and validation.
- **Advanced search** and filtering across multiple criteria.
- **Batch processing** for bulk imports and exports.
- **Audit trails** and versioning for every change.
- **Custom reporting** to generate PDF, CSV, or HTML summaries.
- **Cross‑platform compatibility** (Windows, macOS, Linux) via Electron.
- **Extensibility** through a plugin system that allows integration with external APIs (e.g., ISBN lookup, art database, auction house feeds).

The codebase is written in TypeScript for the front‑end and Go for the back‑end, ensuring type safety, performance, and maintainability. The UI leverages React and Material‑UI for a consistent look and feel, while the back‑end exposes a RESTful API that can also be used by other applications.

---

## Key Features

- **Unified Data Model**
 All items share a single, flexible schema that can be extended with custom fields. This keeps the database normalized and prevents duplication.

- **Smart Import/Export**
 - Import CSV, JSON, or XML files with mapping wizard.
 - Export to CSV, JSON, PDF, or Markdown.
 - Automatic generation of barcode/QR codes for physical items.

- **Barcode & QR Code Integration**
 Generate, print, and scan barcodes or QR codes directly within the app. Supports standard UPC, EAN, and Data Matrix formats.

- **Version Control & Audit Log**
 Every edit, delete, or add action is recorded with timestamp, user, and change details. Revert to previous states if needed.

- **Advanced Search & Filters**
 Combine multiple criteria (date range, location, status, tags, custom fields) using AND/OR logic. Save frequently used queries for quick access.

- **Tagging & Hierarchical Organization**
 Create nested tags to build a taxonomy that matches your collection’s structure. Drag‑and‑drop to reorder items within categories.

- **User Management & Permissions**
 Define roles (Admin, Editor, Viewer) and assign granular permissions on collections, tags, and reports.

- **Responsive Design**
 The UI adapts to desktop, tablet, and mobile browsers. A dedicated mobile view ensures that you can manage your collection on the go.

- **Plugin Architecture**
 Write plugins in JavaScript or TypeScript to pull data from external services, automate tagging, or add custom export formats. The plugin API is documented and versioned.

- **Data Integrity Checks**
 Periodic scans detect missing fields, duplicate entries, or broken references. Fixes can be applied automatically or manually.

- **Backup & Restore**
 Export the entire database as an encrypted archive. Restore from a backup with a single click, ensuring no data loss.

- **Localization**
 Support for multiple languages, with all strings stored in JSON resource files. Community contributions to translation are encouraged.

---

## Configuration

AlbaACollection-Manager is configured through a combination of a local configuration file and environment variables. The default configuration file is located at:

```
~/.albaacollection/config.json
```

### Sample Configuration

```json
{
 "database": {
    "type": "sqlite",
    "path": "~/albaacollection.db"
 },
 "server": {
    "port": 8080,
    "host": "localhost",
    "corsAllowedOrigins": ["http://localhost:3000"]
 },
 "security": {
    "enableHttps": false,
    "sslCertPath": "",
    "sslKeyPath": ""
 },
 "plugins": [
    {
      "name": "isbnLookup",
      "enabled": true,
      "config": {
        "apiKey": "YOUR_API_KEY"
      }
    }
 ],
 "logging": {
    "level": "info",
    "file": "~/albaacollection.log"
 }
}
```

- **database.type** – Supported values: `sqlite`, `postgresql`, `mysql`.
- **server.port** – Port on which the REST API listens.
- **security.enableHttps** – Set to `true` to serve over HTTPS. Provide paths to certificate and key.
- **plugins** – Array of plugin definitions. Each plugin must be installed in the `plugins/` directory.

Environment variables can override any of the above settings. For example:

```
ALBAA_DATABASE_TYPE=postgresql
ALBAA_SERVER_PORT=9090
```

---

## Usage

Below is a step‑by‑step guide to get AlbaACollection‑Manager running and start managing your collection.

### 1. Install Dependencies

```bash
# Clone the repository
git clone https://github.com/yourusername/AlbaACollection-Manager.git
cd AlbaACollection-Manager

# Install back‑end dependencies
go mod download

# Install front‑end dependencies
npm install
```

### 2. Build the Application

```bash
# Build the back‑end
go build -o bin/server ./cmd/server

# Build the front‑end
npm run build
```

### 3. Run the Server

```bash
# Start the API server
./bin/server
```

The server will listen on the port defined in the configuration file (default 8080).

### 4. Launch the Client

Open your browser and navigate to:

```
http://localhost:3000
```

If you prefer a native desktop experience, run the Electron wrapper:

```bash
npm run electron
```

### 5. Create an Admin Account

Upon first launch, the application will prompt you to create an administrator account. This account has full privileges to manage users, collections, and settings.

### 6. Import a Collection

1. From the **File** menu, choose **Import**.
2. Select the file format (CSV, JSON, XML).
3. Map the columns or fields to the internal schema.
4. Review the preview and confirm the import.
5. The items will appear in the **Collections** view.

### 7. Add Tags and Organize

- Click on an item, then use the **Tags** panel to add or create new tags.
- Drag items between tags to reorganize.
- Use the **Hierarchy** view to build nested categories.

### 8. Generate Reports

1. Open the **Reports** tab.
2. Select a report type (Summary, Inventory, Value Report).
3. Set filters (date range, tags, location).
4. Click **Generate**.
5. Choose the desired output format (PDF, CSV, Markdown).

### 9. Export Data

From the **Export** menu, choose the file format and destination. The export will include all relevant metadata, ensuring that the archive can be re‑imported later.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Server fails to start with “cannot open database” | Wrong database path or permissions | Verify the path in `config.json` and ensure the user has read/write rights. |
| Client cannot connect to API | CORS or firewall blocking | Update `corsAllowedOrigins` in the config or open the port in your firewall. |
| Import process aborts with “unknown field” | Mismatch between CSV columns and schema | Use the mapping wizard to align columns. |
| Reports show missing values | Incomplete data entry | Run **Data Integrity Check** from the Settings menu. |
| Barcode scanning returns “unrecognized format” | Scanner not configured | Check scanner settings or use the built‑in scanner in the app. |

If the issue persists, enable debug logging by setting `logging.level` to `debug` and review the log file for detailed stack traces.

---