📌 Overview
This Flask server provides an API that accepts an uploaded image, converts it into an animated GIF using an animation script (e.g., from [Meta's AnimatedDrawings](https://github.com/facebookresearch/AnimatedDrawings)), uploads the result to AWS S3, and returns a public URL to the client.

It is intended for use in character animation workflows, such as rendering hand-drawn or synthetic figures into dynamic, animated GIFs.

⚙️ Features
POST /gif/inside:
Converts an image to an animated GIF and uploads it to S3.

GET /health:
Basic health check endpoint.

Server-side validation:

File size limit (16MB)

Allowed image formats (png, jpg, jpeg, gif, bmp, webp)

Uses UUIDs for file uniqueness

Automatically cleans up local temp files and folders after processing

S3 support for storage and public access

📂 Directory Structure
bash
복사
편집
project/
├── app.py                      # Main Flask application
├── image_to_animation.py       # Animation processing script
├── examples/
│   └── drawings/               # Where uploaded images are temporarily saved
├── .env                        # Environment variables (not committed)

🧪 API Endpoints
✅ GET /health
Check if the server is running properly.
{
  "status": "healthy"
}

🎞️ POST /gif/inside
Converts a user-provided image to an animated GIF.
Response Example (Success):
{
  "gif_url": "https://your-bucket.s3.amazonaws.com/<uuid>/video.gif"
}

Response Example (Error):
{
  "error": "No image file provided"
}
🧰 How It Works
The user uploads an image via POST /gif/inside.

The server:

1. Checks the file type and size.

2. Saves it to a temporary drawings/ directory.

3. Runs the image_to_animation.py script via subprocess.

4. Generates the output GIF in a UUID-based directory.

5. The resulting GIF is uploaded to S3 under a unique path.

6. The server responds with the S3 GIF URL.

7. Temporary files and folders are deleted.