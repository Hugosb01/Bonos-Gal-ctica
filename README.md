# 🔭 Galáctica — Generador de Bonos Canjeables

Herramienta desarrollada durante las prácticas curriculares en **AstroAndalus / Galáctica** (Observatorio Astronómico de Javalambre, Arcos de las Salinas, Teruel) para automatizar la generación de bonos compensatorios para clientes afectados por cancelaciones meteorológicas.

---

## ¿Qué hace?

Cuando una observación nocturna se cancela por condiciones atmosféricas adversas, los clientes tienen derecho a un bono canjeable para futuras actividades. Este proceso era manual: revisar el Excel de reservas, calcular importes, rellenar cada documento y enviarlo uno a uno.

Esta herramienta automatiza el proceso completo: lee el Excel exportado desde el panel de reservas, consulta los precios vigentes en la web, agrupa las reservas, genera los bonos en PDF y los empaqueta en un ZIP listo para distribuir — todo en menos de 5 minutos.

---

## Archivos del repositorio

```
├── Bonos_Galáctica.ipynb     # Cuaderno principal (ejecutar en Google Colab)
├── Bonos_Galáctica.html      # Interfaz visual alternativa (abrir en navegador)
├── requirements.txt          # Dependencias Python
└── README.md
```

> **Nota:** La plantilla Word del bono (`BONO_CANJEABLE_PLANTILLA.docx`) no está incluida en el repositorio por contener el diseño corporativo de Galáctica. Debe subirse manualmente a Google Drive la primera vez que se ejecute el notebook (el propio programa lo guarda automáticamente para usos posteriores).

---

## Cómo usar el notebook

### Opción A — Google Colab (recomendada, sin instalar nada)

1. Abre [Google Colab](https://colab.research.google.com)
2. `Archivo → Abrir cuaderno → GitHub` y pega la URL de este repositorio
3. Ejecuta las celdas **en orden** (▶ una a una, o `Entorno de ejecución → Ejecutar todo`)
4. Sigue las instrucciones en pantalla:
   - Sube el Excel de reservas cuando se pida
   - Confirma o corrige los precios extraídos de la web
   - Introduce el número de referencia inicial
5. Descarga el ZIP con todos los PDFs generados

### Opción B — Interfaz visual HTML

Abre `Bonos_Galáctica.html` directamente en cualquier navegador. Reproduce el mismo flujo de 6 pasos en un entorno gráfico sin necesidad de ejecutar código. Útil para usuarios sin familiaridad con Jupyter.

---

## Flujo de trabajo

```
Excel de reservas (.xlsx)
        │
        ▼
[Paso 0] Instalación automática de dependencias
        │
        ▼
[Paso 1] Lectura del Excel y configuración
        │
        ▼
[Paso 2] Carga de plantilla Word desde Google Drive
        │
        ▼
[Paso 3] Scraping de precios desde galactica.org.es
         └─ Confirmación / corrección interactiva
        │
        ▼
[Paso 4] Agrupación de filas por reserva
         └─ Clasificación: BONO / BONO DE TODO / DEV / CAMBIO FECHA
         └─ Verificación de descuadres de precio
        │
        ▼
[Paso 5] Número de referencia inicial (ej: GA1178)
        │
        ▼
[Paso 6] Generación masiva de PDFs + CSV de devoluciones
         └─ ZIP final: Bonos/ + Devoluciones/
```

---

## Dependencias

Ver `requirements.txt`. Instalación automática en el Paso 0 del notebook.

Las dependencias del sistema (LibreOffice) también se instalan automáticamente en el entorno Colab. Si se ejecuta en local, instalar LibreOffice manualmente:

```bash
# Ubuntu / Debian
sudo apt-get install libreoffice libreoffice-writer

# macOS
brew install --cask libreoffice
```

---

## Formato del Excel de entrada

El archivo `.xlsx` debe contener al menos las siguientes columnas (nombres exactos, exportadas desde el panel de reservas de Galáctica):

| Columna | Descripción |
|---|---|
| `Número de pedido` | Identificador único de la reserva |
| `Nombre del cliente` | Nombre completo |
| `Email` | Correo electrónico |
| `Teléfono` | Teléfono de contacto |
| `Nombre del producto` | Actividad reservada |
| `Tipo de entrada` | Tarifa (General, Reducido, etc.) |
| `Número de entradas` | Cantidad de entradas |
| `Precio (tarifa)` | Precio unitario en euros |
| `Suma total de pedidos (€)` | Importe total del pedido |
| `Fecha del evento / reserva` | Fecha de la actividad cancelada |
| `Columna1` | Tipo de gestión: BONO, BONO DE TODO, DEV, CAMBIO FECHA |

---

## Tipos de gestión (`Columna1`)

| Valor | Comportamiento |
|---|---|
| `BONO` | Genera un bono por el importe de esa actividad concreta |
| `BONO DE TODO` | Genera un bono que cubre todas las actividades de esa reserva |
| `DEV` | No genera bono; se registra en el CSV/PDF de devoluciones |
| `CAMBIO FECHA` | No genera bono; se registra en el CSV/PDF de cambios de fecha |

---

## Lógica de agrupación de reservas

Una misma reserva puede ocupar varias filas en el Excel (una por actividad o tarifa). El algoritmo las agrupa comparando tres campos:

- Si **2 o 3 campos** coinciden (teléfono, email, nombre) → misma reserva automáticamente
- Si solo **1 campo** coincide → se pregunta al usuario

---

## Tecnologías

- **Python 3.x** con `pandas`, `openpyxl`, `requests`, `beautifulsoup4`, `reportlab`, `ipywidgets`
- **LibreOffice** (conversión `.docx` → `.pdf`)
- **Google Colab** (entorno de ejecución en la nube)
- **HTML / CSS / JavaScript** (interfaz visual alternativa)

---

## Autor

Hugo Elche Asensio  
Grado en Física — Universidad Europea Valencia  
Prácticas curriculares en AstroAndalus / Galáctica (enero–marzo 2026)
