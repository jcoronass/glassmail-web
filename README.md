# GlassMail — El cliente de correo Liquid Glass para Android

> **Privacidad real, velocidad de Rust y diseño Liquid Glass en modo claro y oscuro.**  
> Sin servidores propios · Sin anuncios · Sin rastreadores · Conexión directa cifrada.

[![Última versión](https://img.shields.io/github/v/release/jcoronass/glassmail-web?label=Versi%C3%B3n&color=0b6ef6)](https://github.com/jcoronass/glassmail-web/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](https://github.com/jcoronass/glassmail-web/releases/latest)
[![Motor Rust](https://img.shields.io/badge/Motor-Rust%20%2B%20UniFFI-DEA584?logo=rust&logoColor=white)](https://jcoronass.github.io/glassmail-web/)
[![Web oficial](https://img.shields.io/badge/Web%20oficial-jcoronass.github.io-7c3aed)](https://jcoronass.github.io/glassmail-web/)

🌐 **[Visita la web comercial completa y guía interactiva →](https://jcoronass.github.io/glassmail-web/)**  
⬇ **[Descargar GlassMail v1.8.0 APK (20,12 MB)](https://github.com/jcoronass/glassmail-web/releases/download/v1.8.0/GlassMail-v1.8.0.apk)**

---

## ✨ Guía visual de características (v1.8.0 · Datos demo)

Todas las capturas han sido tomadas en **GlassMail v1.8.0** en español utilizando un entorno de demostración 100 % sintético (cero correos personales).

### 1. Bandeja Unificada y Dock flotante Liquid Glass
Unifica tus cuentas de **Gmail (OAuth 2.0)**, **Outlook/Hotmail** e **IMAP/SMTP** con categorías inteligentes, filtros rápidos, sección desplegable **Prioritarios (IA)** y copia en 1 toque de códigos OTP (2FA). Al deslizar, la cabecera se compacta en una **cápsula flotante de cristal** con el menú `Todos ▾`, búsqueda y selección múltiple.

| Modo Claro | Modo Oscuro | Dock flotante (Claro) | Dock flotante (Oscuro) |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/light-inbox.png" width="210" alt="Bandeja Unificada Claro" /> | <img src="screenshots/dark-inbox.png" width="210" alt="Bandeja Unificada Oscuro" /> | <img src="screenshots/light-dock.png" width="210" alt="Dock flotante Claro" /> | <img src="screenshots/dark-dock.png" width="210" alt="Dock flotante Oscuro" /> |

---

### 2. Lector avanzado, Privacidad Rust y SPF/DKIM/DMARC
El motor nativo en **Rust** bloquea rastreadores antes de renderizar el correo, muestra el sello **Remitente verificado (SPF/DKIM/DMARC)**, añade botones inteligentes (*Seguir envío*, *Calendario*, *PDF / Imprimir*, *Fijar*), **traducción en ventana flotante** y **respuestas rápidas inline**.

| Modo Claro | Modo Oscuro |
| :---: | :---: |
| <img src="screenshots/light-reader.png" width="240" alt="Lector de correos Claro" /> | <img src="screenshots/dark-reader.png" width="240" alt="Lector de correos Oscuro" /> |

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

## 📦 Descarga e integridad (v1.8.0 · Build 38)

- **APK (GitHub):** [GlassMail-v1.8.0.apk](https://github.com/jcoronass/glassmail-web/releases/download/v1.8.0/GlassMail-v1.8.0.apk) (`20,12 MB`)
- **SHA-256:** `41c1978f0c6e24f0a96a2f074e3c32c7a0bf0cc06624a1c60886f44e901d6c1a`
- **Google Play:** Próximamente como app de pago único (sin autoactualizador ni enlaces externos).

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
