#Improvements to be made by us or by YOU#

🧼 Cleanup and Resource Management
    - Temporary Directory Usage
       
       Problem: Files are written to fixed directories with uuid, which could clutter disk.

       Suggestion: Use Python's tempfile.TemporaryDirectory() to auto-manage cleanup.

     - Async Cleanup
       
       Problem: finally cleanup may block or get skipped if app crashes.

       Suggestion: Consider using atexit or background jobs for cleanup tasks.



🛡️ Security Enhancements
   - Input Validation
      Problem: Only checks filename extensions.

     Suggestion: Use MIME type checking (python-magic)
 
   - Validate JSON schema for skeleton_json

   - Command Injection Risk

      Problem: External subprocess command is constructed using user input (index).

      Suggestion: Ensure index is sanitized. Even better: use shlex.quote() for all command parts or avoid subprocess by using Python APIs if possible.


🧼 Celery(use a task queue)

   Accepts image + metadata

   Saves input to a temp folder

   Runs the script in the background

   Uploads the GIF to S3

   Returns job status via /status/<job_id>

🧵 Use Threaded or Asynchronous Execution

🏎️ Parallelism and Load Balancing 
