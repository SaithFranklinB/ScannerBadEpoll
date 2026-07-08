# ScannerBadEpoll
Verificador de Vulnerabilidad: Bad Epoll (CVE-2026-46242)

# Verificador de Vulnerabilidad: Bad Epoll (CVE-2026-46242)

<p align="center">
  <b>Desarrollado por Soluciones & Proyectos Franklin</b><br>
  <i>Soluciones tecnológicas con respaldo profesional</i>
</p>

Este es un script automatizado en Bash diseñado para auditar la versión actual del kernel de Linux y determinar si el sistema se encuentra dentro del rango afectado por la vulnerabilidad **Bad Epoll (CVE-2026-46242)** (Kernels 6.4 a 6.11).

## 🚀 Características
*   **Detección Inmediata:** Extrae de forma precisa los componentes mayor y minor del kernel (`uname -r`).
*   **Alertas Visuales:** Salida formateada con colores ANSI para identificar estados de alerta (Rojo) o seguro (Verde) a primera vista.
*   **Ligero y Seguro:** No requiere instalación de dependencias externas ni privilegios de root para la lectura.

## 🛠️ Requisitos e Instalación

Solo necesitas una terminal Linux con soporte para Bash. Para clonar y ejecutar este proyecto, sigue estos pasos:

```bash
# Clonar el repositorio
git clone [https://github.com/TU_USUARIO/bad-epoll-checker.git](https://github.com/TU_USUARIO/bad-epoll-checker.git)

# Entrar al directorio
cd bad-epoll-checker

# Dar permisos de ejecución al script
chmod +x check_vulnerability.sh

# Ejecutar el validador
./check_vulnerability.sh
