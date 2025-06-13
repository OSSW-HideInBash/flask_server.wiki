🖼️ Flask GIF Generation Server
This Flask server provides an API to convert user-uploaded images into animated GIFs using image_to_animation.py or a custom skeleton file with image_to_animation_custom.py. It supports optional JSON-based skeletons, index configuration, and S3 file uploads.

📌 API Endpoints
🔎 GET /health
Simple health check endpoint.

Response:
{
  "status": "healthy"
}



🌀 POST /gif/inside
Converts an image (and optional skeleton JSON) into a GIF using an animation script and uploads the result to AWS S3.
Success Response:

{
  "gif_url": "https://<your-bucket>.s3.amazonaws.com/<uuid>/video.gif"
}

Error Responses:

400: Missing file or index

413: File too large

408: Script timed out

500: Internal server or S3 error


🧠 How It Works
Receive Upload: Accepts an image and optional skeleton JSON.

Generate UUID: Unique ID used for filenames and directories.

Run Script:

Uses image_to_animation.py for default animation.

Uses image_to_animation_custom.py if skeleton JSON is provided.

Upload to S3: Resulting video.gif is uploaded with public access.

Cleanup: Deletes temporary files/directories after processing.


