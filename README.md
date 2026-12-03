# CALON Power Bank MQTT Test Website

## Files
- `index.html`: mobile website with Battery 1–6 OPEN buttons.
- `qr-generator.html`: creates a QR after you have your live Vercel URL.

## MQTT configuration
- Browser WSS: `wss://broker.emqx.io:8084/mqtt`
- Device TCP: `broker.emqx.io:1883`
- Request topic: `server/led/req`
- Response topic: `server/led/res`

The page sends this 12-field format:
`CALON$11,date,time,CUSTOMER00000001,BATTERY0000000N,0,SN,1,1,1,0,#`

It uses the dummy battery serials `BATTERY00000001` through `BATTERY00000006` and customer `CUSTOMER00000001`. Confirm these values and all fixed fields against your current STM32 `protocol_payload.h` and actual station data before using hardware.

## GitHub
Create a repository named `calon-powerbank-web`, then upload `index.html`, `qr-generator.html`, and `README.md` to its root. Or run:

```bash
git init
git add .
git commit -m "Add CALON power bank MQTT test website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/calon-powerbank-web.git
git push -u origin main
```

## Vercel
1. Sign in to Vercel with GitHub.
2. Add New → Project → import `calon-powerbank-web`.
3. Choose Other; leave build command blank; output directory `.`.
4. Deploy. Vercel supplies the HTTPS URL.
5. Open `qr-generator.html` locally, paste that exact URL and generate your station QR.

The page is static and needs no backend build. Public EMQX is for testing only; messages may be visible to other users. Do not use for production or sensitive data.


## CALON page structure
- `index.html`: customer Rent / Return portal.
- `testing.html`: direct station battery slot testing (Slots S1-S6).
- `qr-generator.html`: QR generator.

Both pages use the existing MQTT broker `wss://broker.emqx.io:8084/mqtt`, request topic `server/led/req`, response topic `server/led/res`, and the existing `CALON$11` 12-field request frame.
