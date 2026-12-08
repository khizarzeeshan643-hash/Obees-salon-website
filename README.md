# Obee's Salon & Spa Website

Premium one-page website for Obee's Salon & Spa, DHA Phase 1, Rawalpindi.

## Files
- `index.html` : page structure and content
- `style.css` : design, colours, animations, mobile layout
- `script.js` : WhatsApp booking, menu, gallery, and the embedded photos
- `README.md` : this guide

## How to run
Put the 3 code files in the same folder and double-click `index.html`. No installation needed.
Internet is needed only for Google Fonts and the Google Map.

## WhatsApp booking
Number is set at the top of `script.js` (`WHATSAPP = "923258999230"`). Every Book button and the booking form open WhatsApp with a ready message.

## Photos
The photos are embedded inside `script.js` (`IMAGES` object), so there is no image folder. To swap one, replace its base64 string.

## Edit content
- Services, text, address, hours: `index.html`
- Colours: `:root` variables at the top of `style.css`
- Service names are general (Hair, Nails, Skin, Bridal, Spa, Makeup). Edit them to match the real menu and add prices if wanted.

## Deploy
Upload the 3 code files to Netlify, Vercel, or any hosting.
