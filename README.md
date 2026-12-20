# MediDesk — Offline-First Medical Store PWA

An offline-first pharmacy / medical store web app (PWA) built for both **mobile phones** and **desktop PCs with USB barcode scanners**. Default language is **English**, with a working **English ↔ हिन्दी** toggle in the top header.

## Included Features
- **Dual-Mode Barcode Scanner:** Global USB handheld scanner capture + mobile camera (`BarcodeDetector` API) + built-in test barcodes.
- **Salt / Composition & Substitute Price Comparison:** Scanning any product shows its intro, company, salt composition, and cheaper/higher-margin substitutes sorted by MRP.
- **POS Billing & GST Invoices:** FEFO (First Expiry First Out) batch selection, printable invoice, and WhatsApp bill copy.
- **Purchase Entry, Inventory & Expiry Alerts:** 30/90-day and expired batch filters, low-stock alerts, rack location tracking.
- **Credit / Payment Ledger:** Customer receivable and supplier payable tracking with WhatsApp reminder copy.
- **Offline-First & Backup Center:** Saves instantly to IndexedDB (`medidesk_pharmacy_db_v2`) with a pending sync queue, JSON backup/restore, and CSV export.

## Connecting Live Cloud Sync (Optional)
This bundle is currently a local/offline-first prototype. To enable worldwide live access, authentication, and automatic cloud backup, wire `syncNow()` to Firebase Auth + Firestore.
