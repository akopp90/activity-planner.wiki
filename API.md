# Activity Planner API Documentation

## Custom Document Setup
Located in `pages/_document.js`, the application uses a custom Next.js Document class that:
- Configures styled-components for server-side rendering
- Sets HTML language to English
- Handles style sheet collection and sealing

## API Reference

### Image Upload Endpoint

`POST /api/upload`

Handles image uploads and stores them in Cloudinary cloud storage.

#### Request
- **Method:** POST
- **Content-Type:** multipart/form-data
- **Body:** Form data with image file (field name: "image")

#### Response

**Success Response**
- **Code:** 200 OK
- **Content Example:**
```json
{
  "public_id": "string", 
  "url": "string",
  "secure_url": "string"
}
```
Configuration
Required environment variables:
```
CLOUDINARY_CLOUD_NAME
CLOUDINARY_API_KEY
CLOUDINARY_SECRET
```