# Guía: conectar wacrm a WhatsApp (Meta)

Qué hace falta y en qué orden. Para entender un error al guardar la
configuración, ver [whatsapp-connection-troubleshooting.md](./whatsapp-connection-troubleshooting.md).

## Antes de empezar: qué necesitás

- **Un número de teléfono que no esté en la app de WhatsApp.** La API oficial
  usa el número en exclusiva: si ya está en WhatsApp o WhatsApp Business (la
  app), hay que borrar esa cuenta de la app primero o usar un número nuevo.
- **Un portfolio de empresa en Meta** (business.facebook.com).
- **Un proyecto de Supabase** y un lugar donde publicar la app con HTTPS
  (Vercel, Hostinger, un servidor propio). Meta solo manda los mensajes a una
  dirección con HTTPS.
- **Un medio de pago cargado en Meta** para los mensajes que se pagan (ver
  "Costos" abajo).

## Paso 1 — Base de datos (Supabase)

1. Creá un proyecto en Supabase.
2. En el editor SQL, aplicá en orden todos los archivos de
   `supabase/migrations/` (001, 002, …).
3. Anotá tres datos de *Project Settings → API*: la URL, la clave `anon` y la
   clave `service_role`.

## Paso 2 — App en Meta

1. En developers.facebook.com → **Create app** → tipo **Business**, vinculada
   a tu portfolio de empresa.
2. Agregale el producto **WhatsApp**.
3. En **WhatsApp → API Setup** vas a ver:
   - **Phone Number ID** (un número largo, no tu teléfono)
   - **WhatsApp Business Account ID (WABA ID)**
   
   Meta te da un número de prueba. Para usar el tuyo: **Add phone number**,
   verificalo por SMS o llamada y definí un **PIN de 6 dígitos** (verificación
   en dos pasos). Guardá ese PIN: wacrm lo pide.
4. En **App settings → Basic** copiá el **App Secret**. Va en `META_APP_SECRET`.

## Paso 3 — Token permanente

El token que aparece en *API Setup* vence a las 24 horas. No lo uses.

1. business.facebook.com → **Configuración del negocio → Usuarios del
   sistema** → creá uno con rol **Admin**.
2. **Asignar activos**: la app del paso 2 y tu cuenta de WhatsApp (WABA).
3. **Generar token** para esa app, con los permisos
   `whatsapp_business_management` y `whatsapp_business_messaging`, sin
   vencimiento.

## Paso 4 — Publicar wacrm

Cargá estas variables en tu hosting (modelo completo en `.env.example`):

| Variable | De dónde sale |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Paso 1 |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Paso 1 |
| `SUPABASE_SERVICE_ROLE_KEY` | Paso 1 (secreta) |
| `ENCRYPTION_KEY` | Generala con `openssl rand -hex 32` y no la pierdas: sin ella no se pueden leer los tokens guardados |
| `META_APP_SECRET` | Paso 2.4 |
| `NEXT_PUBLIC_SITE_URL` | La dirección pública de tu CRM, p. ej. `https://crm.tudominio.com` |
| `NEXT_PUBLIC_APP_LOCALE` | `es` para la interfaz en español |

Si vas a usar automatizaciones programadas, sumá también
`AUTOMATION_CRON_SECRET` (ver `.env.example`).

## Paso 5 — Conectar el número en wacrm

1. Entrá al CRM, creá tu usuario y andá a **Configuración → WhatsApp**.
2. Pegá **Phone Number ID**, **WABA ID**, el **token permanente** y el
   **PIN**.
3. En **Verify token** inventá una palabra secreta cualquiera (la vas a
   repetir en Meta).
4. **Guardar configuración**. Copiá la **Webhook URL** que muestra la
   pantalla (termina en `/api/whatsapp/webhook`).

## Paso 6 — Que Meta le mande los mensajes al CRM

1. En la app de Meta → **WhatsApp → Configuration → Webhook → Edit**.
2. **Callback URL**: la Webhook URL del paso 5. **Verify token**: la palabra
   del paso 5. → **Verify and save**.
3. En **Webhook fields**, suscribí:
   - `messages` (obligatorio: mensajes entrantes y estados de entrega)
   - `message_template_status_update`, `message_template_quality_update`,
     `message_template_components_update` (para que el CRM se entere cuando
     Meta aprueba o rechaza tus plantillas)
4. Pasá la app a modo **Live** (arriba en el panel de la app).
5. En wacrm, **Test API Connection**. Mandá un WhatsApp a tu número desde otro
   teléfono: tiene que aparecer en la bandeja.

## Costos y reglas de Meta

- **Responder es gratis** mientras estés dentro de las 24 horas desde el
  último mensaje del cliente. Ahí podés escribir texto libre.
- **Fuera de esas 24 horas, o para escribir primero** (difusiones,
  recordatorios), solo podés mandar **plantillas aprobadas por Meta**, y Meta
  cobra por cada una según el país y el tipo (marketing, utilidad,
  autenticación). Las plantillas se crean desde wacrm y Meta las revisa.
- **Límite de envío:** un número nuevo empieza con un tope de destinatarios
  por día que Meta sube solo a medida que mandás con buena calidad.
  **Verificar la empresa** en Meta (Centro de seguridad del portfolio) es lo
  que habilita subir de nivel y mostrar el nombre del negocio.

Las tarifas y los límites cambian: confirmalos en la página de precios de
WhatsApp Business de Meta antes de presupuestar.
