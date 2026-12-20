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
| `tools/` | Scripts propios (ej. `prediag.py`, pre-diagnóstico pasivo de un sitio) |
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

**OWASP Juice Shop**
1. [Score Board](writeups/juice-shop/001-score-board.md)
2. [Retos de 1 estrella](writeups/juice-shop/002-retos-1-estrella.md)

**Metasploitable**
1. [Instalación](writeups/metasploitable/001-instalacion.md)

---

## 📈 Progreso (al 20/12/2026)

- PortSwigger Web Security Academy: 8 labs
- OWASP Juice Shop: ~6 retos
- Metasploitable: entorno montado, explotación en curso
- Herramientas propias: 1 en desarrollo (authscan)

_(Actualizo estos números cada domingo.)_
