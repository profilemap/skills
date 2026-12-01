Photos and product files go straight to storage: add_product_photos or start_product_file_upload returns an upload_url, a method (PUT) and headers.
Send the file's bytes with exactly those headers before the link expires, then call complete_upload (kind photo with image_id, or kind document with asset_id).
An agent that cannot send files (a chat without file access) gives the person the web_url instead. URLs and typed details work everywhere (create_product_from_url, create_product_manually).
