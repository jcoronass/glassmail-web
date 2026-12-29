# GlassMail — El cliente de correo Liquid Glass para Android

> **Privacidad real, velocidad de Rust y diseño Liquid Glass en modo claro y oscuro.**  
> Sin servidores propios · Sin anuncios · Sin rastreadores · Conexión directa cifrada.

[![Última versión](https://img.shields.io/github/v/release/jcoronass/glassmail-web?label=Versi%C3%B3n&color=0b6ef6)](https://github.com/jcoronass/glassmail-web/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](https://github.com/jcoronass/glassmail-web/releases/latest)
[![Motor Rust](https://img.shields.io/badge/Motor-Rust%20%2B%20UniFFI-DEA584?logo=rust&logoColor=white)](https://jcoronass.github.io/glassmail-web/)
[![Web oficial](https://img.shields.io/badge/Web%20oficial-jcoronass.github.io-7c3aed)](https://jcoronass.github.io/glassmail-web/)

🌐 **[Visita la web comercial completa y guía interactiva →](https://jcoronass.github.io/glassmail-web/)**  
⬇ **[Descargar GlassMail v1.9.4 APK (20,14 MB)](https://github.com/jcoronass/glassmail-web/releases/download/v1.9.4/GlassMail-v1.9.4.apk)**

---

## ✨ Guía visual de características (v1.9.4 · Modo demostración)

Todas las capturas han sido tomadas en **GlassMail v1.9.4** en español utilizando el modo de demostración integrado (cero correos personales).

### 1. Bandeja Unificada y Dock flotante Liquid Glass
Unifica tus cuentas de **Gmail (OAuth 2.0)**, **Outlook/Hotmail** e **IMAP/SMTP** con categorías inteligentes, filtros rápidos, sección desplegable **Prioritarios (IA)** y copia en 1 toque de códigos OTP (2FA). Al deslizar, la cabecera se compacta en una **cápsula flotante de cristal** con el menú `Todos ▾`, búsqueda y selección múltiple.

| Modo Claro | Modo Oscuro | Dock flotante (Claro) | Dock flotante (Oscuro) |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/light-inbox.png" width="210" alt="Bandeja Unificada Claro" /> | <img src="screenshots/dark-inbox.png" width="210" alt="Bandeja Unificada Oscuro" /> | <img src="screenshots/light-dock.png" width="210" alt="Dock flotante Claro" /> | <img src="screenshots/dark-dock.png" width="210" alt="Dock flotante Oscuro" /> |

---

### 2. Lector avanzado con cápsula superior Liquid Glass y SPF/DKIM/DMARC
Cápsula superior flotante unificada (`< Bandeja`, Resumir, Traducir, VIP, navegación y desplegable `⋯`), bloqueo de rastreadores en **Rust**, sello táctil **Remitente verificado (SPF/DKIM/DMARC)**, **tarjeta de código de recogida** con código de barras a pantalla completa, autoajuste proporcional de correos HTML y **respuestas rápidas inline**.

| Modo Claro | Modo Oscuro |
| :---: | :---: |
| <img src="screenshots/light-reader.png" width="240" alt="Lector de correos Claro" /> | <img src="screenshots/dark-reader.png" width="240" alt="Lector de correos Oscuro" /> |

---

### 3. Compositor profesional con formato HTML, IA neutra y Plantillas
Cuenta `De:` separada de `Cc/Cco`, menú desplegable neutro `IA · Mejorar texto ▾`, barra de formato enriquecido, plantillas rápidas y firma separada en gris debajo del cuerpo.

| Modo Claro | Modo Oscuro |
| :---: | :---: |
| <img src="screenshots/light-compose.png" width="240" alt="Compositor Claro" /> | <img src="screenshots/dark-compose.png" width="240" alt="Compositor Oscuro" /> |

---

### 3. Búsqueda instantánea SQLite FTS5
Encuentra cualquier correo, factura o adjunto en milisegundos gracias al índice **FTS5** local en Rust, con filtros combinables por cuenta, estado (*No leídos*, *Con indicador*, *Con adjuntos*) y rango de fechas (*Hoy*, *7 días*, *30 días*, *Este año*).

<p align="center">
  <img src="screenshots/light-search.png" width="250" alt="Búsqueda instantánea FTS5" />
</p>

---

### 4. Notificaciones interactivas y Xiaomi HyperIsland en vivo
Personaliza los botones de las notificaciones tocándolos directamente sobre la vista previa en tiempo real. Incluye integración nativa con la **Xiaomi HyperIsland (HyperOS 3/4)** y **Android 16 Live Updates**.

| Modo Claro | Modo Oscuro |
| :---: | :---: |
| <img src="screenshots/light-hyperisland.png" width="240" alt="HyperIsland y notificaciones Claro" /> | <img src="screenshots/dark-hyperisland.png" width="240" alt="HyperIsland y notificaciones Oscuro" /> |

---

### 5. Control Antispam profesional
Escudo antispam local con **4 niveles de sensibilidad**, penalización automática para fallos SPF/DKIM/DMARC, bloqueo por remitente/dominio/asunto/palabra clave, lista blanca **VIP** y análisis silencioso automático tras sincronizar.

| Modo Claro | Modo Oscuro |
| :---: | :---: |
| <img src="screenshots/light-antispam.png" width="240" alt="Control Antispam Claro" /> | <img src="screenshots/dark-antispam.png" width="240" alt="Control Antispam Oscuro" /> |

---

### 6. Editor de Firmas HTML por cuenta
Plantillas *Corporativa*, *Minimalista* y *En blanco* con tipografías, formato enriquecido, asignación por cuenta y selección de modo (*Correos nuevos*, *Contestaciones* o *Todos*).

<p align="center">
  <img src="screenshots/light-signatures.png" width="250" alt="Editor de firmas HTML" />
</p>

---

### 7. Actualizaciones OTA y apoyo al desarrollo
La edición de GitHub integra comprobador de actualizaciones firmadas con R8 activado (**20,12 MB**) y notas de versión.

| Modo Claro | Modo Oscuro |
| :---: | :---: |
| <img src="screenshots/light-updates.png" width="240" alt="Actualizaciones Claro" /> | <img src="screenshots/dark-updates.png" width="240" alt="Actualizaciones Oscuro" /> |

---

## 🔒 Seguridad y arquitectura

- **0 servidores propios:** conexión directa TLS/IMAP/SMTP y OAuth 2.0 (PKCE).
- **Motor Rust (UniFFI):** parseo MIME, FTS5, antispam y red con seguridad de memoria.
- **AES-256-GCM + Android Keystore:** credenciales y tokens cifrados localmente.
- **Limpieza de rastreadores:** eliminación automática de `utm_*`, `fbclid`, `gclid` y aviso ante enlaces engañosos.

---

## 📦 Descarga e integridad (v1.9.4 · Build 44)

- **APK (GitHub):** [GlassMail-v1.9.4.apk](https://github.com/jcoronass/glassmail-web/releases/download/v1.9.4/GlassMail-v1.9.4.apk) (`20,14 MB`)
- **SHA-256:** `b5349077c8228c3fc2640ef58557fa10633f5f757c289a06b7673c9ec2783ac8`
- **Google Play:** Precio previsto **4,99 € (pago único)**, sin autoactualizador ni enlaces externos.
- **Aviso OAuth Gmail:** Mientras Google finaliza la verificación de permisos de Gmail, puede mostrarse el aviso temporal de «App no verificada» y un límite de 100 usuarios de Gmail. Outlook/Hotmail e IMAP/SMTP funcionan sin límite.

---

## 💙 Apoya el desarrollo

Si GlassMail te resulta útil, puedes apoyar el proyecto de forma voluntaria:
- [PayPal](https://paypal.me/JorgeCoronas)
- [Ko-fi](https://ko-fi.com/jorgecoronas)
- [GitHub Sponsors](https://github.com/sponsors/jcoronass)

---

## 📄 Enlaces
- [Web oficial y guía visual](https://jcoronass.github.io/glassmail-web/)
- [Política de privacidad (Limited Use)](https://jcoronass.github.io/glassmail-web/privacy.html)
- [Contacto](mailto:jcoronassd@gmail.com)
