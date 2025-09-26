
# Documentación Técnica — Proyecto Integrador (Tkinter MVP)

> **Stack:** Python 3.x (biblioteca estándar), `tkinter`/`ttk`  
> **Estado:** MVP educativo / demo funcional  
> **Entrypoint:** `main.py`

## 1) Resumen del proyecto
Este repositorio implementa una **aplicación de escritorio con Tkinter** orientada a enseñar patrones comunes de interfaz: pantalla principal con navegación y cinco ventanas modulares: *Home*, *Formulario*, *Lista (CRUD básico)*, *Tabla (Treeview con CSV)* y *Canvas (dibujo)*. Cada ventana se abre en un `Toplevel` independiente y se invoca desde el menú principal.

## 2) Estructura sugerida del repo
```
repo-root/
├─ app/
│  ├─ __init__.py           # (recomendado) para tratar 'app' como paquete Python
│  ├─ win_home.py           # Ventana de bienvenida
│  ├─ win_form.py           # Formulario (guardar a .txt)
│  ├─ win_list.py           # Lista + CRUD básico
│  ├─ win_table.py          # Tabla (Treeview) con carga desde CSV
│  └─ win_canvas.py         # Canvas de dibujo
├─ data/
│  └─ sample.csv            # Datos de ejemplo para la tabla
└─ main.py                  # Entrypoint
```

> **Nota:** Aunque `__init__.py` no es obligatorio en Python 3.3+, **sí se recomienda** crearlo para que `from app.win_... import ...` funcione siempre que el proceso se ejecute desde el directorio raíz.

## 3) Módulos y responsabilidades

### `main.py`
- Crea la ventana raíz (`Tk`) y la UI de navegación con `ttk` (botones “1–5” y “Salir”).
- Cada botón llama a un *factory* de ventana: `open_win_home`, `open_win_form`, `open_win_list`, `open_win_table`, `open_win_canvas`.
- Mantiene el *event loop* con `root.mainloop()`.
- **Tamaño inicial:** `420x340`.

### `app/win_home.py`
- Muestra una **pantalla de bienvenida** en un `Toplevel`.
- Presenta un texto de ayuda y un botón que lanza `messagebox.showinfo(...)`.
- Botón **Cerrar** para destruir la ventana.

### `app/win_form.py`
- Implementa un **formulario** con campos *Nombre* (texto) y *Edad* (entero).
- Validación básica:
  - `Nombre` requerido (no vacío).
  - `Edad` debe ser **entero positivo** (`str.isdigit()`).
- Si la validación pasa, abre un **selector de guardado** (`filedialog.asksaveasfilename`) y persiste un `.txt` con el contenido:
  ```
  Nombre: <nombre>
  Edad: <edad>
  ```
- Mensajería de éxito/error con `messagebox`.

### `app/win_list.py`
- Crea una **lista** (`Listbox`) con tres acciones:
  - **Agregar**: inserta el texto del `Entry` si no está vacío.
  - **Eliminar seleccionado**: borra el elemento en el índice seleccionado.
  - **Limpiar**: vacía toda la lista.
- Layout con `grid` y expansión (`rowconfigure/columnconfigure`) para que la lista crezca.
- Mensajes de advertencia en entradas vacías.

### `app/win_table.py`
- Muestra una **tabla** `ttk.Treeview` con columnas: `nombre`, `valor1`, `valor2`.
- **Carga de datos** desde `data/sample.csv` usando `csv.DictReader`.
- **Ruta esperada del CSV**: resuelta como
  `Path(__file__).resolve().parents[2] / "data" / "sample.csv"`
  (dos niveles arriba desde `app/win_table.py`, es decir, el **root del repo**).
- Si el CSV no existe, muestra `messagebox.showwarning` y **no** puebla la tabla.
- Sugerencia de encabezados para el CSV de ejemplo:
  ```csv
  nombre,valor1,valor2
  Alfa,10,20
  Beta,15,30
  ```

### `app/win_canvas.py`
- Crea un `Canvas` de 440×240 (fondo blanco) y dibuja primitivas **demo**:
  - `create_rectangle`, `create_oval`, `create_line`, `create_text`.
- Sirve como ejemplo para añadir visualizaciones interactivas o gráficos simples.

## 4) Cómo ejecutar
1. Tener **Python 3.10+** instalado.
2. Clonar el repo y ubicarse en el **directorio raíz** (donde está `main.py`).
3. (Opcional pero recomendado) Crear entorno virtual:
   ```bash
   python -m venv .venv
   # Activar: Windows: .venv\Scripts\activate  |  macOS/Linux: source .venv/bin/activate
   ```
4. **Dependencias**: No hay paquetes externos; Tkinter viene con la instalación estándar de Python.
5. Ejecutar:
   ```bash
   python main.py
   ```
6. Para que la tabla funcione, crear `data/sample.csv` con los encabezados indicados.

## 5) Decisiones de diseño
- **Modularidad**: cada ventana es una función `open_win_*(parent)` que crea un `Toplevel` y no bloquea la raíz.
- **UI nativa** con `ttk` para una apariencia consistente y mínima configuración.
- **Sin estado global**: las ventanas reciben el `parent` y manejan su propio estado local.
- **Rutas robustas**: `pathlib.Path` para resolver el CSV relativo al repo (funciona en Windows/macOS/Linux).

## 6) Puntos de mejora (roadmap)
- **Paquete `app`**: añadir `app/__init__.py` y mover `main.py` al root (ya lo está en el diseño) para imports estables.
- **Gestión de errores**:
  - En `win_form.py`, envolver E/S de archivos en `try/except` para capturar permisos/IO.
  - En `win_table.py`, validar tipos y convertir `valor1/valor2` a numérico si se van a operar.
- **UX**:
  - Scrollbar en `Listbox` y `Treeview` si hay muchos elementos.
  - Ordenamiento por columna en `Treeview` (bind a `<Button-1>` en encabezados).
- **Theming**: considerar `ttkbootstrap` o tema `clam/alt` para mayor contraste.
- **Internacionalización**: centralizar textos en un módulo de constantes.
- **Tests**: pruebas de humo con `pytest` + `pytest-qt`/`pytest-tkinter` (smoke tests de construcción de widgets).
- **Packaging**: crear `pyproject.toml` y tarea `task.py`/`invoke` para automatizar *lint* (ruff), *format* (black) y *type-check* (mypy).

## 7) Troubleshooting
- **ImportError: No module named 'app'**  
  Ejecute `python main.py` **desde el root** y agregue `app/__init__.py`. También puede exportar `PYTHONPATH=.` al ejecutar.
- **Tabla vacía**  
  Verifique que `data/sample.csv` exista con los encabezados correctos.
- **Permisos al guardar `.txt`**  
  En macOS, otorgue permisos al directorio de destino o pruebe en `~/Documents`.

---

### Autoría y licencia
MVP para fines educativos. Ajustar licencia según necesidades del proyecto.
