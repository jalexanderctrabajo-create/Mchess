# MoneyChess (demo independiente de Claude)

Archivos: `index.html` (todo el juego), `config.js` (backend en línea), `firestore.rules`.
Todo el SOL, la wallet y el escrow son simulados.

## 1. Publicar en GitHub Pages
1. Crea un repositorio y sube estos archivos a la raíz.
2. Settings > Pages > Source: "Deploy from a branch" > `main` / `(root)` > Save.
3. Abre `https://TU-USUARIO.github.io/TU-REPO/`.

## 2. Probar el 1v1 sin backend (un solo navegador)
Abre `.../TU-REPO/#prueba` en **dos pestañas nuevas**. Cada una tiene su wallet e identidad.
Conecta la wallet, pide airdrop, crea un reto en una pestaña y acéptalo en la otra.
Sin `#prueba` las dos pestañas serían la misma persona y no podrías aceptar tu propio reto.

## 3. Jugar entre dispositivos (Firebase gratis)
1. console.firebase.google.com > Crear proyecto (sin Analytics).
2. Build > Firestore Database > Crear base de datos.
3. Pestaña Reglas: pega `firestore.rules` y publica.
4. Configuración del proyecto > Tus apps > Web (`</>`) > copia el objeto de configuración.
5. Pégalo en `config.js` (`window.MC_FIREBASE = {...}`), haz commit y espera el despliegue.
6. Cada tester abre la URL, conecta su wallet, y uno crea el reto y el otro lo acepta. No hace falta cuenta.
Para pruebas en solitario con Firebase, sigue usando `#prueba` en dos pestañas.

## Notas
- Las reglas son abiertas: cualquiera con la URL puede escribir en `games`. Úsalo solo para pruebas y borra el proyecto o cierra las reglas después.
- Cada navegador confía en el otro y no hay reloj; una partida abandonada deja el escrow bloqueado.
- En local, sirve la carpeta con `python3 -m http.server` en vez de abrir el archivo con doble clic.
