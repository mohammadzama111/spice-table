
## Ek galti jo yahan darj hai (28 Dec)

Pehli baar files download karte waqt Vercel ka `/v7/.../files/{uid}` endpoint JSON envelope deta hai (`{"data":"<base64>"}`), aur maine wo envelope seedha file samajh kar likh diya. Yaani pehla backup asli file nahi, base64 wala JSON tha. Pakda is liye gaya ki local `index.html` browser me kholne par page ki jagah JSON dikha.
Ab har file ko decode karke likha gaya hai, aur size deployment ke record se match kiya gaya hai (13/13 file, 0 mismatch), aur page local browser me khul kar poora render hota hai.
