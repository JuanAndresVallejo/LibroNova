# LibroNova

Aplicación de escritorio (Swing) para **gestión de biblioteca**.  
Soporta **persistencia local en CSV**, **reportes** y **logging**.

---

## ✨ Funcionalidades

- Gestión de **Usuarios**, **Socios**, **Libros** y **Préstamos** (alta, listado, edición, eliminación).
- **Préstamos** y devolución con validaciones (fechas, IDs).
- **Exportación CSV**:
  - `reports/catalogo_libros.csv`
  - `reports/prestamos_vencidos.csv`
- **Configuración** vía `config/config.properties`.
- **Registro** de actividad y errores en `app.log`.

---

## 🧰 Requisitos

- **Java 17+** (JDK).
- (Opcional) **PlantUML** para renderizar diagramas en `docs/`.

---

## 📁 Estructura del proyecto

```
LibroNova/
├─ app/                     # UI (Swing) y Main
│  └─ src/app/Main.java
├─ model/                   # Entidades (POJOs)
├─ dao/                     # Interfaces DAO y persistencia CSV
│  └─ src/dao/
│     ├─ csv/              # UserCsvDAO, MemberCsvDAO, BookCsvDAO, LoanCsvDAO
│     ├─ UserDAO.java
│     ├─ MemberDAO.java
│     ├─ BookDAO.java
│     └─ LoanDAO.java
├─ service/                 # Reglas de negocio y ReportService
├─ util/                    # Ui, Validator, CsvIO, Config, AppLogger
├─ config/                  # config.properties (parámetros)
├─ data/                    # Archivos CSV (se crean al correr)
├─ reports/                 # Reportes exportados (se crean al exportar)
├─ docs/                    # Diagramas PlantUML (.puml)
└─ README.md
```

---

## ⚙️ Configuración

Crea (o edita) `config/config.properties`:

```properties
# Persistencia
data.dir=data

# Reportes
reports.dir=reports

# Reglas de negocio
loan.default.days=14

# Logging
log.file=app.log
log.level=INFO
```

> Si no existe, la app cargará valores por defecto equivalentes.

---

## 🚀 Compilación y ejecución

### IntelliJ IDEA (recomendado)
1. **Project SDK**: Java 17.  
2. Marca cada `src` como **Sources Root** (azul).  
3. Crea una configuración **Application** con:
   - *Main class*: `app.Main`
   - *Use classpath of module*: `app`
4. Run ▶️

### Terminal (Linux/macOS/WSL)

Compilar:
```bash
mkdir -p build/classes
javac -d build/classes $(find app/src dao/src service/src util/src model/src exception/src -name "*.java")
```

Ejecutar:
```bash
java -cp build/classes app.Main
```

---

## 🧪 Uso rápido

- Al iniciar verás un **menú principal** con opciones:
  - Usuarios / Socios / Libros / Préstamos
  - Exportar reportes (si añadiste las opciones en tu menú)
  - Salir
- Navega por los submenús. Las entradas se validan (no vacías, longitudes, números).

**Archivos CSV** (se crean automáticamente al primer uso):
```
data/users.csv       # id,name,email
data/members.csv     # id,name,email
data/books.csv       # id,title,author
data/loans.csv       # id,memberId,bookId,loanDate,dueDate,returnDate
```

**Formato de fechas:** `YYYY-MM-DD`.

---

## 🧾 Reportes

- **Catálogo de libros:** `reports/catalogo_libros.csv`  
  Columnas: `id,title,author`
- **Préstamos vencidos:** `reports/prestamos_vencidos.csv`  
  Incluye préstamos con `returnDate == null` y `dueDate` anterior a “hoy”.  
  Columnas: `id,memberId,bookId,loanDate,dueDate`

> El directorio de salida se define en `reports.dir` (por defecto `./reports`).

---

## 🪵 Logging

- Archivo: configurado por `log.file` (por defecto `app.log`).
- Nivel: `log.level` (`INFO`, `WARNING`, `SEVERE`, etc.).  
- Se registran eventos clave y errores de la app.

---

## 🧩 Componentes clave

- **Modelos:** `User`, `Member`, `Book`, `Loan`
- **DAO (interfaces):** `UserDAO`, `MemberDAO`, `BookDAO`, `LoanDAO`
- **DAO CSV:** `UserCsvDAO`, `MemberCsvDAO`, `BookCsvDAO`, `LoanCsvDAO`
- **Servicios:** `UserService`, `MemberService`, `BookService`, `LoanService`, `ReportService`
- **Utilidades:**  
  `Ui` (diálogos Swing), `Validator` (validaciones),  
  `CsvIO` (I/O CSV seguro con temp file),  
  `Config` (lectura de `config.properties`),  
  `AppLogger` (java.util.logging centralizado).

---

## 📘 Diagramas (PlantUML)

- `docs/class-diagram.puml`: diagrama de clases.  
- `docs/usecases.puml`: diagrama de casos de uso.

Renderiza con PlantUML o extensiones de tu IDE.

---

## ❗ Solución de problemas

- **No compila / clases duplicadas en `src`:** verifica que la **salida de compilación** no apunte a `src`. Usa `build/classes` o `out/`.
- **`ClassNotFoundException app.Main`:** asegúrate de compilar todos los módulos y usar `-cp build/classes`.  
- **No se guardan datos:** revisa permisos de escritura en `data/`.  
- **Fechas inválidas:** usa formato `YYYY-MM-DD`.  
- **Reportes vacíos:** verifica que existan libros/préstamos y que haya préstamos vencidos (sin devolución y con `dueDate` anterior a hoy).

---

## 📄 Licencia

Uso educativo/demostrativo. Adáptalo libremente para tus necesidades.