# Finance — Simulador de Portafolio de Acciones

Aplicación web full-stack que permite a los usuarios gestionar un portafolio de acciones virtual con precios reales del mercado. Construida con Python, Flask, SQLite y Bootstrap.

## Funcionalidades
- **Registro / Login / Logout** — Autenticación basada en sesiones, contraseñas almacenadas con hash
- **Consulta de cotizaciones** — Buscar cualquier símbolo bursátil y ver precio actual y nombre de la empresa
- **Compra** — Comprar acciones con saldo virtual, validación de saldo suficiente y cantidad entera positiva
- **Venta** — Vender acciones en posesión, validación de cantidad no mayor a la tenencia
- **Portafolio** — Vista general de tenencias, precio actual, valor por posición, saldo en efectivo y valor total
- **Historial** — Registro cronológico completo de todas las transacciones de compra y venta
- **Personal touch** —  cambio de contraseña 

## Stack Tecnológico
| Capa | Tecnología |
|---|---|
| Backend | Python, Flask |
| Base de datos | SQLite |
| Plantillas | Jinja2 |
| Estilos | Bootstrap 5, CSS |
| Autenticación | Werkzeug password hashing |

## Cómo ejecutar localmente
```bash
# 1. Clonar el repositorio
git clone [tu-url-del-repo]
cd finance

# 2. Instalar dependencias
pip install -r requirements.txt

# 3. Inicializar la base de datos (si es necesario)
[comando específico, ej. sqlite3 finance.db < schema.sql]

# 4. Ejecutar
flask run
