# Contentful Setup Guide

## Overview

Configure the Beach Resort app with a Contentful space and delivery API token stored in environment variables. Never commit credentials or management API keys.

## 1. Configure Environment Variables

Create `.env` in the project root:

```dotenv
REACT_APP_CONTENTFUL_SPACE=<space-id>
REACT_APP_CONTENTFUL_ACCESS_TOKEN=<delivery-api-token>
```

The app reads these values in `src/contentful.js`:

```javascript
import { createClient } from 'contentful';

export default createClient({
  space: process.env.REACT_APP_CONTENTFUL_SPACE,
  accessToken: process.env.REACT_APP_CONTENTFUL_ACCESS_TOKEN,
});
```

Use a restricted Content Delivery API token. Do not use a management token or other private server credential in a React application. The `REACT_APP_*` values are included in the browser bundle.

Add `.env` and local environment variants to `.gitignore`, and keep only placeholder names in `.env.example`.

## 2. Create Content Types

### `home`

| Field | Type | Required |
|---|---|---|
| `title` | Short text | Yes |
| `description` | Long text | Yes |
| `heroImage` | Media, one file | Yes |

### `room`

| Field | Type | Required |
|---|---|---|
| `title` | Short text | Yes |
| `slug` | Short text, unique | Yes |
| `price` | Integer | Yes |
| `description` | Long text | Yes |
| `images` | Media, multiple files | Yes |
| `type` | Short text | No |
| `capacity` | Integer | No |
| `size` | Integer | No |
| `pets` | Boolean | No |
| `breakfast` | Boolean | No |
| `featured` | Boolean | No |

Example entry values:

```json
{
  "title": "Deluxe Ocean View",
  "slug": "deluxe-ocean-view",
  "price": 299,
  "description": "Spacious room with ocean views, a king-size bed, and a private balcony.",
  "type": "double",
  "capacity": 2,
  "size": 450,
  "pets": false,
  "breakfast": true,
  "featured": true
}
```

## 3. Upload and Link Assets

1. Open **Media** in Contentful and upload the room and hero images.
2. Add descriptive titles and alternative text where appropriate.
3. Create a `home` entry and link an asset to `heroImage`.
4. Create `room` entries and link assets to `images`.
5. Publish all required entries and assets.

Published content is required for the Delivery API unless preview mode is configured separately.

## 4. Start the App

```bash
npm install
npm start
```

Open `http://localhost:3000` and verify the home page, room list, and room detail routes.

Restart `npm start` after changing `.env`.

## 5. Troubleshooting

- **Blank page:** Check the browser console and confirm the environment variables loaded.
- **No entries:** Confirm content type IDs are `home` and `room`, entries are published, and the delivery API token has access to the space.
- **Missing images:** Confirm assets are published and linked to the entry fields.
- **Authentication error:** Verify the environment variable names and values, then restart the development server.
- **Unknown field:** Confirm field IDs match the application code, including `heroImage` and `images`.

## Security Checklist

- Revoke and replace any credential that was committed or shared publicly.
- Never place management credentials in this guide or React environment variables.
- Keep `.env` out of source control.
- Use separate Delivery API tokens for development and production.
- Rotate credentials according to the deployment policy.

## Resources

- [Contentful Documentation](https://www.contentful.com/developers/docs/)
- [Contentful React Tutorial](https://www.contentful.com/developers/docs/tutorials/general/get-started-with-contentful-and-react/)
- [Contentful Images API](https://www.contentful.com/developers/docs/reference/content-delivery-api/#/reference/links)
