# Battalion 383 Portal

An internal home-page portal for a battalion: a single place that brings together quick links to the unit's systems and document libraries, an image gallery, a rotating announcements carousel and a searchable contact directory that can be exported to Excel.

Built with **Vue 3 and Quasar** and designed to run on an organizational **SharePoint** site, using SharePoint lists as the content source (managed by non-developers). In development it runs against a local mock API (`json-server`).

## Features

- **Navigation bar** with quick links to the unit's sites and shared document libraries
- **Image carousel** for unit photos and highlights
- **Link cards** for the unit's main systems and services, each opening in a new tab
- **Announcements carousel** with the latest messages
- **Contact directory** with an **export to Excel** button (ExcelJS generates a styled `.xlsx` file in the browser)
- **Contact info** section and an Instagram modal
- Loading spinner on start-up, Hebrew RTL layout
- Environment-based data source: SharePoint REST API in production, `json-server` locally

## Tech Stack

- **Vue 3** + Vue Router 4
- **Quasar 2** (UI components, RTL support)
- Axios
- ExcelJS
- Bootstrap 5, jQuery
- Sass
- json-server (mock REST API)

## Project Structure

```
gdud383website/
├── db.json                    # Mock data: links, headLinks, images, messages, moreLinks, contactList
└── src/
    ├── App.vue                # Page layout
    ├── main.js                # Quasar setup and API base URL
    └── components/
        ├── navbar.vue
        ├── imagesCarousel.vue
        ├── cards.vue          # Quick-link cards
        ├── MessagesCarousel.vue
        ├── contactList.vue    # Contact directory + Excel export
        ├── info.vue           # Contact details
        └── instaModal.vue
```

## Getting Started

Requires **Node.js 16+**.

```bash
npm install

# terminal 1: mock API on http://localhost:3000
npx json-server --watch db.json --port 3000

# terminal 2: development server
npm run serve
```

Build for production:

```bash
npm run build
```

## Author

**Noam Lavi** · [GitHub](https://github.com/nlnl03)
