# Nett · app del iPhone

App instalable (PWA) con el dashboard de finanzas personales.

- `data.enc.json` va **cifrado** (AES-256-GCM, clave envuelta con RSA-OAEP para cada dispositivo autorizado). Sin la llave privada del iPhone, guardada en el propio dispositivo y protegida con PIN o Face ID, no se puede leer.
- Se actualiza en cada carga mensual (día 11).
