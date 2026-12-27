# Example: file upload that never runs code

## The problem story

One photo was uploaded, and the server became the attacker's.

The app only read the file name: `photo.jpg`. Inside the file was code, not a photo. The file was saved in a public folder on the server. The link was opened, and the code ran with the server's permissions.

The lesson: a file name proves nothing. Anyone can rename a script to `photo.jpg`. Uploaded files must be treated as untrusted until checked, and stored where they can never execute.

## Step by step

### Step 1: Check the real type, not the name

Read the file's actual content type on the server. Allow only the types your app truly needs, for example JPEG, PNG, and WebP for photos. Reject everything else, whatever the name says.

```text
Allowed photo types: image/jpeg, image/png, image/webp
Check: detect type from file bytes on the server
Reject: anything else, even if named .jpg
```

### Step 2: Limit the size on the server

Set a clear maximum, for example 5 MB for a profile photo. Check it on the server before processing. Screen side checks are only for user experience. Attackers call the API directly.

### Step 3: Rename every file

Never keep the user's file name. Generate a random name and set the extension yourself from the verified type.

```text
User sends:  photo.jpg        (name is untrusted)
Server saves: 9f2c1a7e4b.webp  (random name, extension from verified type)
```

This also stops name tricks like double extensions and path tricks like `../../` in a file name.

### Step 4: Re-encode photos

Rebuild the image on the server: decode it and save a fresh image file. Hidden code tucked inside the original file does not survive this. As a bonus, you can resize and convert to WebP here, which also makes the app faster.

Keep the image library updated. In the GitLab case CVE-2021-22205, the bug was in ExifTool, the tool that reads photo metadata. A fix was released in April 2021, but thousands of servers stayed unpatched and were attacked through uploaded images. Updating libraries is part of upload safety, not a separate chore.

### Step 5: Store files where code cannot run

Keep uploads in separate object storage, like S3 or R2, not in a public folder of the app server. Object storage serves files. It does not execute them. Even if a bad file slips through, there is nothing to run it.

For private files, serve them through signed URLs that expire. A link that lives forever will eventually leak.

### Step 6: A safe upload flow, end to end

```text
1. App sends the file to the server (or to a signed upload URL).
2. Server checks size. Too big: reject.
3. Server detects real type from bytes. Not allowed: reject.
4. Server re-encodes the image, resizes, converts to WebP.
5. Server saves it to object storage with a random name.
6. Server stores only the file reference in the database.
7. App displays the file from storage, through an expiring
   signed URL if the file is private.
```

### Step 7: Test the bad cases

- Rename a text or script file to `photo.jpg` and upload it. It must be rejected.
- Upload a file above the size limit. It must be rejected by the server, not only by the screen.
- Upload a valid photo with a strange name, including path characters. The saved name must be random and safe.
- Open the stored file link. It should display as an image or download. It must never execute.
- Check that private file links stop working after they expire.

## Common mistakes

- Checking only the extension in the app screen.
- Saving uploads inside the web server's public folder.
- Keeping the user's file name.
- Trusting the content type header sent by the client. Detect the type yourself.
- Forgetting to update the image library for years.
