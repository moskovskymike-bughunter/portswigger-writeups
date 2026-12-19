# Lab: Web shell upload via Content-Type restriction bypass

**Difficulty:** Apprentice  
**Topic:** File Upload Vulnerabilities / Web Shell  
**Status:** ✅ Solved  
**Lab:** `https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-content-type-restriction-bypass`

## Goal
The avatar upload function blocks unexpected file types by checking client-controllable input. Upload a PHP web shell, read `/home/carlos/secret`, and submit it.

## Vulnerability
The server validates the uploaded file by looking at the **MIME type** in the `Content-Type` header of the multipart request:

```http
Content-Type: image/jpeg
```

That header is sent by the client and can be changed freely in Burp. The server trusts it and never verifies the actual file content or extension server-side.

Additionally, the server **appends `.txt` to the uploaded filename** (e.g. `exploit.php` is stored as `exploit.php.txt`). That is another weak client-side-ish restriction: the filename in the multipart request can be edited in Burp before sending.

## Exploit

1. Log in as `wiener:peter` and upload a normal image as the avatar.
2. In **Proxy > HTTP history**, find the `GET /files/avatars/<image>` request and send it to **Repeater**.
3. Create `exploit.php`:

   ```php
   <?php echo file_get_contents('/home/carlos/secret'); ?>
   ```

4. Upload it as the avatar. The server rejects it: only `image/jpeg` or `image/png` are allowed.
5. Find the `POST /my-account/avatar` request in the history and send it to **Repeater**.
6. In the multipart body, change the `Content-Type` of the file part to `image/jpeg`.
7. **Remove the `.txt` extension** that the server appends to the uploaded filename (change the `filename=` field so it stays `exploit.php`). If you leave it, the stored file will be `exploit.php.txt` and PHP will not execute it.
8. Send the request — the response says the file was uploaded successfully.
9. In the other Repeater tab, change the path from your image to `exploit.php`:

   ```
   GET /files/avatars/exploit.php
   ```

10. The response contains Carlos's secret. Submit it.

### Alternative bypass I used
Instead of sending `exploit.php` with `Content-Type: image/jpeg` directly, I uploaded the shell **disguised as a JPEG** (filename `exploit.jpeg`), then changed the filename back to `exploit.php` in the Repeater request. The server accepted the upload because the MIME type matched, and then served the file as `.php`.

## Why it worked
- The MIME type check relies on the `Content-Type` header, which is fully controlled by the client.
- The `.txt` suffix is appended to the filename but can be stripped in Burp before sending.
- The server never validates the file content, magic bytes, or extension after the upload.
- Uploaded files are stored inside `/files/avatars/` and executed as PHP.

## Fix
- Do not trust the client-supplied `Content-Type`.
- Validate the file **on the server**: check magic bytes (file signatures), re-encode images, and enforce an extension whitelist.
- Generate the stored filename server-side and do not let the client control the extension.
- Store uploads outside the webroot, or disable script execution in the upload directory.
- Serve uploaded files with a static `Content-Type` and `Content-Disposition: attachment`.

## Takeaway
A MIME type check is not validation — it is a header the attacker controls. The appended `.txt` suffix is also bypassable because the filename travels in the request and is editable in Burp. Both changing `Content-Type` to `image/jpeg` and disguising `.php` as `.jpeg` bypass the same weak check.
