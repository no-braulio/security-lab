# security-lab

Laboratorio personal de práctica en seguridad web y pentesting ético.
Aquí documento, día a día, lo que voy aprendiendo atacando entornos
deliberadamente vulnerables y construyendo mis propias herramientas.

**Autor:** Braulio Ortiz Castañeda — QFB + Ingeniería en Ciberseguridad
**Contacto:** LinkedIn · correo (ver perfil)

---

## ⚠️ Regla ética

Solo pruebo sistemas que son **míos** o que tienen **autorización explícita**
para practicar (PortSwigger Academy, OWASP Juice Shop, Metasploitable,
TryHackMe). Nunca escaneo ni ataco sistemas de terceros sin permiso por
escrito. Acceder a un sistema sin autorización es delito.

---

## 📂 Estructura

| Carpeta / archivo | Qué contiene |
| --- | --- |
| `writeups/burp/` | Retos resueltos con Burp / PortSwigger Academy |
| `writeups/juice-shop/` | Retos resueltos en OWASP Juice Shop |
| `writeups/metasploitable/` | Prácticas de explotación en Metasploitable |
| `tools/` | Mis scripts propios y su explicación (ej. `authscan_explicado.md`) |
| `reports/` | Informes tipo cliente (versiones demo, con datos reales tapados) |
| `bitácora.md` | Registro diario: fecha · qué hice · minutos · una cosa que aprendí |
| `plantilla_writeup.md` | Plantilla base para cada write-up |

---

## 🧰 Herramientas que uso

- **Burp Suite Community** (gratis) — proxy e interceptación
- **nmap, ffuf, whois, gobuster, nikto** — reconocimiento (Linux)
- **sqlmap** — automatización de pruebas de inyección SQL
- **Metasploit Framework** — explotación en laboratorio
- **Docker** — para levantar OWASP Juice Shop
- **Python** — herramientas propias

---

## 📝 Índice de write-ups

**Burp / PortSwigger**
1. [SQL injection: retrieval of hidden data](writeups/burp/001-sqli-hidden-data.md)
2. [SQL injection: login bypass](writeups/burp/002-sql-login-bypass.md)
3. [XSS: reflected, stored y DOM](writeups/burp/003-xss-reflected-stored-dom.md)
4. [Control de acceso: admin y user role](writeups/burp/004-Unprotected-admin-and-user-role.md)
5. [SSRF básico](writeups/burp/005-ssrf-basic.md)

**OWASP Juice Shop**
1. [Score Board](writeups/juice-shop/001-score-board.md)
2. [Retos de 1 estrella](writeups/juice-shop/002-retos-1-estrella.md)
3. [Retos de 2 estrellas](writeups/juice-shop/003-retos-2-estrellas.md)

**Metasploitable**
1. [Instalación](writeups/metasploitable/001-instalacion.md)
2. [Puerto 21 — vsftpd 2.3.4 (root)](writeups/metasploitable/002-puerto-21.md)

---

## 📈 Progreso (al 31/12/2026)

- PortSwigger Web Security Academy: 9 labs (SQLi, XSS, control de acceso, SSRF)
- OWASP Juice Shop: ~8 retos (1 y 2 estrellas)
- Metasploitable: root conseguido (vsftpd 2.3.4, de forma manual)
- Herramientas propias: authscan (hecho; explicación en curso)

_(Actualizo estos números cada domingo.)_
