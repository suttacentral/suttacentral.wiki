### 1. User enters text in Bilara, it is saved to the `unpublished` branch of `bilara-data`

⏬

### 2. User is ready to publish, hits <kbd>publish</kbd> button on Bilara, the relevant work is copied to a new branch branch of `bilara-data`

This also triggers a message for the Admins, who will review the work. 

- If there is a problem with the work, contact the translator and help them fix it.
- If there is no problem, proceed!

⏬

### 3. Admin moves work to `published` branch of `bilara-data`.

- At this point, automatically apply spacing/punctuation fixes: https://github.com/suttacentral/bilara/issues/21
- Once anything is in `published` it is available for apps to consume.

⏬

### 4. Making any changes to `published` triggers automatic copying of data to `sc-data/sc_bilara_data`.

- If something is in `published` it should be on the website.
- At this point, apply transformation of nilakkhana: https://github.com/suttacentral/suttacentral/issues/1590

⏬

### 5. Load `sc-data/sc_bilara_data` to ArangoDB

⏬

### 6. Query ArangoDB for REST API

⏬

### 7. Front-end consumes REST API

Eg. `https://suttacentral.net/api/suttas/sn1.24/sujato`

⏬

### 8. Reader enjoys the result!