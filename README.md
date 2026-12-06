# SiGA — Sistema Integral de Gestión Académica

Servidor HTTP y aplicación web para centralizar las calificaciones de una institución de educación superior: sin Excel, sin papel, con roles, auditoría y respaldo.

**C puro en el backend. HTML, CSS y JavaScript puro en el frontend. Cero dependencias externas.**

[![build](https://github.com/diegoale-28/siga/actions/workflows/build.yml/badge.svg)](https://github.com/diegoale-28/siga/actions/workflows/build.yml)
![C](https://img.shields.io/badge/backend-C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Sin dependencias](https://img.shields.io/badge/dependencias-0-2ea44f?style=flat-square)
![Licencia](https://img.shields.io/badge/licencia-MIT-blue?style=flat-square)
![Plataforma](https://img.shields.io/badge/plataforma-Windows%20%7C%20Linux%20%7C%20macOS-555?style=flat-square)

---

## El problema

Las notas de una facultad viven en planillas de Excel sueltas y en papel. Nadie sabe cuál es la versión buena, los cálculos de la nota definitiva se hacen a mano, cualquier persona con el archivo puede cambiar un número y no queda rastro de quién lo cambió. SiGA reemplaza eso con un solo sistema:

| Antes | Con SiGA |
|---|---|
| Planillas duplicadas y desactualizadas | Un único origen de datos, respaldado automáticamente |
| Nota definitiva calculada a mano | Cálculo automático según el plan de evaluación |
| Cualquiera edita cualquier nota | Roles separados: administrador y docente |
| Sin rastro de cambios | Auditoría de cada nota modificada, con motivo obligatorio |
| Actas hechas en Word | Acta generada en CSV y lista para imprimir en PDF |

## Funcionalidades

- **Dos paneles separados** — administrador (docentes y materias) y docente (alumnos, evaluaciones, calificaciones, actas).
- **Autenticación con sesiones** — contraseñas hasheadas con SHA-256, token por sesión con expiración de 8 horas.
- **Plan de evaluación** — cada materia define sus evaluaciones y su ponderación; la definitiva se calcula sola.
- **Validación de notas** — rango 0-20, y toda corrección de una nota existente exige un motivo.
- **Auditoría** — cada cambio queda registrado en `data/log_auditoria.dat`.
- **Acta de la sección** — exportable a CSV y a PDF desde el navegador.
- **Respaldo automático** — copia de los archivos de datos al iniciar el servidor.
- **Sin instalación de base de datos** — la persistencia son archivos binarios `.dat`.

## Arquitectura

```
src/            Backend en C
  main.c          Servidor HTTP, enrutamiento y arranque
  auth.c          Login, sesiones y hashing
  admin.c         Gestión de docentes y materias
  docente.c       Panel del docente
  alumno.c        Alumnos por sección
  evaluacion.c    Plan de evaluación y ponderaciones
  calificacion.c  Carga y corrección de notas
  reporte.c       Actas (CSV / PDF)
  audit.c         Bitácora de cambios
  db.c            Persistencia en archivos .dat
  utils.c         Utilidades comunes

frontend/       Interfaz web sin frameworks
  index.html
  css/siga.css
  js/siga.js

sencillo/       Versión mínima del sistema (una sola pantalla)
data/           Archivos de datos generados en tiempo de ejecución
```

El servidor escucha en `localhost:8080`, sirve el frontend y expone la API JSON. No usa librerías de terceros: solo la librería estándar de C y `winsock2` en Windows.

## Compilar y ejecutar

Requisitos: **GCC** o **MinGW** (en Windows, MSYS2 sirve).

```bash
make clean && make
./siga
```

En Windows con MinGW:

```powershell
mingw32-make clean
mingw32-make
./siga.exe
```

Si solo tienes MSYS2 instalado, compila directo desde PowerShell:

```powershell
$gcc = 'C:\msys64\ucrt64\bin\gcc.exe'
$src = Get-ChildItem .\src\*.c | ForEach-Object { $_.FullName }
& $gcc -std=c11 -Wall -Wextra -pedantic -O2 $src -o .\siga.exe -lws2_32
```

Abre [http://localhost:8080](http://localhost:8080).

### Usuarios de prueba

| Rol | Usuario | Contraseña |
|---|---|---|
| Administrador | `admin` | `1234` |
| Docente | `docente` | `1234` |

Al primer arranque se crean los archivos en `data/` con una materia demo, alumnos, plan de evaluación y notas iniciales. Cambia estas credenciales antes de usar el sistema con datos reales.

## API

Todas las rutas privadas reciben el `token` de sesión como parámetro.

| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/api/login` | Iniciar sesión y obtener token |
| `POST` | `/api/logout` | Cerrar sesión |
| `GET` `POST` | `/api/admin/docentes` | Listar y crear docentes |
| `GET` `POST` | `/api/admin/materias` | Listar y crear materias |
| `GET` | `/api/docente/materias` | Materias del docente |
| `GET` `POST` | `/api/docente/alumnos` | Alumnos de la sección |
| `GET` `POST` | `/api/docente/evaluaciones` | Plan de evaluación |
| `GET` `POST` | `/api/docente/calificaciones` | Notas de los alumnos |
| `GET` | `/api/docente/acta` | Acta de la sección |
| `GET` | `/api/docente/acta.csv` | Acta en CSV |

## Estado

MVP funcional y probado con datos demo. Pendiente: migrar la persistencia a un motor transaccional, agregar pruebas automatizadas del backend y empaquetar el binario por plataforma.

## Documentación

El alcance funcional completo, el modelo de datos y los criterios de aceptación están en [`PRD.md`](PRD.md).
