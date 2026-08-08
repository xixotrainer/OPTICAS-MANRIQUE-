# Servidor de Ópticas Manrique

Este servidor agrega registro real de clientes con **código de verificación (OTP)**
enviado por correo, y guarda los registros en una base de datos (`db.json`).

## 🧪 Modo prueba (funciona sin configurar nada)

Tal cual descargaste el proyecto, **ya funciona de punta a punta** sin que
configures Gmail ni nada: cuando alguien se registra, el código de
verificación aparece directo en la pantalla (marcado como "MODO PRUEBA") y
también en la consola del servidor. Así puedes probar todo el flujo hoy
mismo. Apenas conectes tu Gmail real en `.env`, el modo prueba se apaga solo
y los códigos empiezan a llegar de verdad al correo.

## ⚠️ Lo que este servidor NO hace (a propósito)

- **No pide ni guarda fotos de DNI.** Guardar documentos de identidad requiere
  cifrado, políticas de retención y cumplimiento legal (Ley de Protección de
  Datos Personales del Perú) que van mucho más allá de este proyecto. No se
  agregó por seguridad tuya y de tus clientes.
- **No envía SMS reales todavía.** Enviar SMS de verdad requiere un servicio de
  pago como Twilio (tiene un plan de prueba gratuito limitado). El código está
  preparado para conectarlo — ver la sección "Agregar SMS" más abajo.

## 1. Instalar dependencias

```bash
cd servidor-opticas-manrique
npm install
```

## 2. Configurar el correo que envía los códigos

1. Copia `.env.example` como `.env`
2. Sigue las instrucciones dentro del archivo para generar una "contraseña de
   aplicación" de Gmail (no uses tu contraseña normal).

## 3. Probar en tu computadora

```bash
npm start
```

Abre `http://localhost:3000` en tu navegador. Los registros verificados se
guardan en `db.json` (puedes abrirlo con cualquier editor de texto).

## 4. Ponerlo en internet de verdad (recomendado: NO uses tu PC)

Usa un hosting gratuito o económico en la nube, por ejemplo:

- **Render.com** (plan gratuito, no pide tarjeta) — sube este mismo código
  desde GitHub y Render lo ejecuta automáticamente.
- **Railway.app** (plan gratuito con límite de horas al mes).

En ambos casos: subes esta carpeta a GitHub, conectas tu cuenta de Render o
Railway, agregas las variables `EMAIL_USER` y `EMAIL_PASS` en su panel (igual
que en tu `.env`), y ellos te dan un link público como
`https://opticas-manrique.onrender.com` que funciona 24/7 sin depender de que
tu computadora esté prendida.

### ¿Por qué no mi PC con la RTX?

La tarjeta gráfica no es el problema — es la **conexión a internet residencial**:
no tiene IP fija, se cae si el router se reinicia, y exponerla a internet
abre tu red doméstica a posibles ataques. Para un negocio real, un hosting en
la nube (gratuito para este tamaño de proyecto) es más seguro y no depende de
que la PC esté encendida.

## 5. Agregar SMS real (opcional, tiene costo)

1. Crea una cuenta en https://www.twilio.com/
2. Instala el paquete: `npm install twilio`
3. En `server.js`, dentro del bloque `else` de `/api/solicitar-codigo`, agrega
   el envío usando el SDK de Twilio con el código ya generado (`codigo`).

## Ver los registros de clientes

Mientras el servidor corre, abre `http://localhost:3000/api/registros` (o la
URL pública + `/api/registros`) para ver la lista en formato JSON.

⚠️ Esa ruta no tiene contraseña todavía — antes de usarla en producción,
protégela con un usuario/contraseña de administrador.
