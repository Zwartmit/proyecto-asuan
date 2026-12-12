# 🌿 Proyecto Asuán

Sistema web de **inventario, ventas y contabilidad** para el parque ecoturístico Asuán.
Automatiza el trabajo del área administrativa, reduce errores manuales y da reportes al día
para tomar decisiones más rápido.

🔗 **Página del proyecto:** https://zwartmit.github.io/proyecto-asuan/

## ✨ Funcionalidades

- **Inventario:** productos, categorías, marcas y presentaciones.
- **Restaurante:** platos, meseros y cuentas abiertas por mesa.
- **Ventas y facturación:** registro de ventas, detalle por producto y varios métodos de pago.
- **Clientes y usuarios:** administradores, operadores y meseros con roles distintos.
- **Reportes:** exportación a Excel y PDF.
- **Copias de seguridad:** crear y restaurar respaldos de la base de datos desde la app.
- **Dashboard** con indicadores del negocio.
- Manual de uso incluido en `app/static/resources/`.

## 🛠️ Tecnologías

Python · Django · MySQL · django-select2 · openpyxl (Excel) · ReportLab (PDF) · HTML, CSS y JavaScript

## 🚀 Cómo ejecutarlo

Requisitos: Python 3.10+ y MySQL.

```bash
git clone https://github.com/Zwartmit/proyecto-asuan.git
cd proyecto-asuan
python -m venv venv
venv\Scripts\activate          # Windows  (en Linux/Mac: source venv/bin/activate)
pip install -r requirements.txt
```

Crea una base de datos MySQL llamada `asuan_db` y define tus datos de conexión como variables de entorno (`DB_USER`, `DB_PASSWORD`, `DB_HOST`, `SECRET_KEY`). Luego:

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Abre http://127.0.0.1:8000

## 📁 Estructura

```
asuan/      Configuración del proyecto Django
app/        Modelos, vistas y plantillas principales (inventario, ventas, facturas…)
dashboard/  Panel de indicadores
backups/    Copias de seguridad de la base de datos
login/      Autenticación
inicio/     Página de inicio
```

## 👥 Equipo

Brandon Urbano, David Olmos y equipo. _(completar con los nombres y la institución)_
