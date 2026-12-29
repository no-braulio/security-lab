# 001 — Instalación de VirtualBox y Metasploitable 2

**Fecha:** 24/12/2026
**Objetivo:** Montar un laboratorio local aislado para practicar explotación.

## Entorno
- **Máquina atacante:** Ubuntu sobre WSL2 (v26.04).
- **Máquina víctima (M2):** Metasploitable 2 en VirtualBox — Linux Ubuntu 32-bit, 1024 MB de RAM, 1 núcleo.
- La configuración (RAM y núcleos) se eligió por el límite de mi laptop: 8 GB de RAM (3.69 GB utilizables).

## Pasos
1. Instalé VirtualBox y Metasploitable 2, más herramientas en el atacante (`nmap`, etc.).
2. Levanté ambas máquinas y comprobé la conexión: `ping -c4 192.168.56.107` → respuesta correcta.
3. Descubrimiento de puertos: `nmap 192.168.56.107` para ver los puertos abiertos.

## Nota de entorno (clave para los exploits)
El atacante (WSL2) y la víctima (VirtualBox) quedaron en **redes distintas**: WSL2 puede **enviar** datos a VirtualBox, pero **no recibir** de vuelta. Esto condiciona qué exploits funcionan y cuáles no (ver `002-puerto-21.md`).

## Qué aprendí
Montar el laboratorio ya enseña de redes, sistema operativo y puertos: elegir el SO atacante, configurar RAM y núcleos, direccionar las máquinas y verificar la conectividad.
