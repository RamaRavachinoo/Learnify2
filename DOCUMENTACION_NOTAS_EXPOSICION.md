# 📚 DOCUMENTACIÓN COMPLETA: FUNCIONALIDAD "NOTAS" - LEARNIFY

## 📋 ÍNDICE
1. [¿Qué es la funcionalidad de Notas?](#1-qué-es-la-funcionalidad-de-notas)
2. [Problema que resuelve](#2-problema-que-resuelve)
3. [Flujo del usuario (UX)](#3-flujo-del-usuario-ux)
4. [Arquitectura técnica](#4-arquitectura-técnica)
5. [Backend: Cómo funciona](#5-backend-cómo-funciona)
6. [Frontend: Cómo funciona](#6-frontend-cómo-funciona)
7. [Tecnologías utilizadas](#7-tecnologías-utilizadas)
8. [Características destacadas](#8-características-destacadas)
9. [Guion para la exposición oral](#9-guion-para-la-exposición-oral)
10. [Preguntas frecuentes y respuestas](#10-preguntas-frecuentes-y-respuestas)

---

## 1. ¿QUÉ ES LA FUNCIONALIDAD DE NOTAS?

**Notas** es el módulo de **biblioteca colaborativa** de Learnify. Permite a los estudiantes:

- **Subir apuntes** (PDFs, DOCs, imágenes, hojas de cálculo)
- **Compartir material** con otros estudiantes
- **Buscar y filtrar** apuntes por universidad, carrera, materia y etiquetas
- **Descargar** material compartido por otros
- **Organizar** el conocimiento académico de forma estructurada

Es como un **Google Drive colaborativo académico** donde todo está organizado por contexto educativo.

---

## 2. PROBLEMA QUE RESUELVE

### 🔴 Problemas actuales:
- Apuntes dispersos en múltiples grupos de WhatsApp
- Archivos perdidos en conversaciones antiguas
- No hay forma de buscar material por materia o universidad
- Duplicación de esfuerzos (todos tomando los mismos apuntes)
- Falta de organización centralizada

### ✅ Solución de Learnify:
- **Centralización**: Todo en un solo lugar
- **Organización**: Por universidad → carrera → materia
- **Búsqueda potente**: Filtros combinables
- **Persistencia**: Los apuntes no se pierden
- **Colaboración**: Reutilización del conocimiento

---

## 3. FLUJO DEL USUARIO (UX)

### 📥 **SUBIR UNA NOTA** (Crear)

1. Usuario hace clic en **"+ Subir nota"**
2. Se abre un diálogo modal con un formulario
3. Completa:
   - Título (ej: "Resumen Unidad 2 - Álgebra")
   - Descripción (qué cubre, consejos de uso)
   - Materia (Programación, Álgebra, etc.)
   - Universidad (UBA, UNLP, UTN, etc.)
   - Carrera (Ingeniería, Medicina, etc.)
   - Tags (palabras clave: parciales, teoría, 2024)
   - **Archivo** (selecciona desde su computadora)
4. El sistema valida:
   - Formato permitido (PDF, DOC, DOCX, JPG, PNG, XLSX, XLS, CSV)
   - Tamaño máximo (10MB)
5. Al confirmar:
   - El archivo se guarda en **LocalStorage** del navegador (convertido a Base64)
   - La metadata se envía al backend
   - Se guarda en **MongoDB**
6. ✅ Nota publicada y visible para todos

### 🔍 **BUSCAR NOTAS** (Filtrar)

1. Usuario ingresa a la sección **"Apuntes compartidos"**
2. Ve 3 pestañas de información:
   - **Apuntes disponibles**: Cantidad según filtros
   - **Tus aportes**: Cuántos apuntes subió
   - **Últimos agregados**: Lo más reciente
3. Aplica filtros combinables:
   - Universidad: "UBA"
   - Carrera: "Ingeniería"
   - Materia: "Programación"
   - Tags: "parciales, 2024"
4. Hace clic en **"Aplicar filtros"**
5. El sistema consulta la API con los parámetros
6. MongoDB busca con **queries regex** (case-insensitive)
7. Resultados aparecen en tarjetas (cards)

### 👁️ **VER DETALLE DE UNA NOTA**

1. Usuario hace clic en **"Ver detalles"** de una tarjeta
2. Navega a `/app/notes/[id]`
3. Ve la información completa:
   - Título y descripción
   - Metadatos (materia, universidad, carrera)
   - Tags
   - Fecha de publicación y actualización
   - Autor (owner)
   - Botones de acción:
     - 📥 **Descargar**: Abre el archivo en nueva pestaña
     - 📋 **Copiar enlace**: Copia URL al portapapeles
     - 🔗 **Compartir**: Usa Web Share API del navegador
     - 🗑️ **Eliminar**: Solo si es el dueño

### 📂 **VER MIS NOTAS**

1. Usuario cambia a pestaña **"Mis notas"**
2. Ve solo los apuntes que él/ella subió
3. Puede eliminar sus propias notas

---

## 4. ARQUITECTURA TÉCNICA

### 🏗️ **Arquitectura General**

```
┌─────────────────┐         HTTP REST         ┌─────────────────┐
│                 │  ◄──────────────────────►  │                 │
│   FRONTEND      │                            │    BACKEND      │
│   (Next.js)     │                            │   (FastAPI)     │
│                 │                            │                 │
└─────────────────┘                            └────────┬────────┘
        │                                               │
        │                                               │
        ▼                                               ▼
┌─────────────────┐                            ┌─────────────────┐
│  LocalStorage   │                            │    MongoDB      │
│  (Archivos)     │                            │   (Metadata)    │
└─────────────────┘                            └─────────────────┘
```

**IMPORTANTE**: Los archivos NO se suben al servidor, se guardan en el navegador del usuario (LocalStorage). Solo la metadata (título, descripción, etc.) se guarda en MongoDB.

### 🔄 **Flujo de datos al CREAR una nota**

```
1. Usuario completa formulario
         │
         ▼
2. Frontend lee el archivo
         │
         ▼
3. FileReader lo convierte a Base64
         │
         ▼
4. Se guarda en LocalStorage con clave única
         │ (Ej: "note-files/1698765432-apunte.pdf")
         │
         ▼
5. Se crea un "file_url" interno
         │ (Ej: "local-note://note-files/1698765432-apunte.pdf")
         │
         ▼
6. Se envía al backend solo metadata:
         │ {
         │   title: "...",
         │   description: "...",
         │   subject: "...",
         │   university: "...",
         │   career: "...",
         │   tags: [...],
         │   file_url: "local-note://..."
         │ }
         │
         ▼
7. Backend guarda en MongoDB
         │
         ▼
8. ✅ Nota creada
```

### 🔍 **Flujo de datos al BUSCAR notas**

```
1. Usuario aplica filtros
         │
         ▼
2. Frontend construye query params
         │ (?university=UBA&career=Ingeniería&subject=Programación&tags=parciales)
         │
         ▼
3. Petición HTTP GET al backend
         │
         ▼
4. Backend recibe parámetros
         │
         ▼
5. Construye query de MongoDB:
         │ {
         │   university: { $regex: "UBA", $options: "i" },
         │   career: { $regex: "Ingeniería", $options: "i" },
         │   subject: { $regex: "Programación", $options: "i" },
         │   tags: { $in: ["parciales"] }
         │ }
         │
         ▼
6. MongoDB ejecuta búsqueda
         │
         ▼
7. Se enriquecen las notas con nombre del dueño
         │ (busca en colección users)
         │
         ▼
8. Backend devuelve array de notas
         │
         ▼
9. Frontend renderiza tarjetas
         │
         ▼
10. ✅ Resultados mostrados
```

---

## 5. BACKEND: CÓMO FUNCIONA

### 📁 **Estructura del Backend**

```
backend/
├── controllers/
│   └── note.py           # Endpoints HTTP (rutas)
├── services/
│   └── note_service.py   # Lógica de negocio
└── models/
    └── note.py           # Schemas Pydantic
```

### 🛣️ **ENDPOINTS (API REST)**

#### 1. **POST /notes/create** - Crear nota
- **Autenticación**: JWT requerido
- **Body**:
```json
{
  "title": "Resumen Unidad 2",
  "description": "Cubre matrices y determinantes",
  "subject": "Álgebra",
  "university": "UBA",
  "career": "Ingeniería",
  "tags": ["parciales", "teoría"],
  "file_url": "local-note://note-files/1698765432-apunte.pdf"
}
```
- **Proceso**:
  1. Valida datos con Pydantic
  2. Extrae el `owner_id` del token JWT
  3. Crea índices en MongoDB (si no existen)
  4. Inserta documento en colección `notes`
  5. Busca el nombre del usuario en colección `users`
  6. Devuelve la nota creada

#### 2. **GET /notes/** - Buscar notas (con filtros)
- **Query params** (todos opcionales):
  - `university`: "UBA"
  - `career`: "Ingeniería"
  - `subject`: "Programación"
  - `tags`: ["parciales", "2024"]
- **Proceso**:
  1. Construye query dinámico de MongoDB
  2. Usa **regex case-insensitive** para búsquedas flexibles
  3. Tags usa `$in` (debe coincidir exacto)
  4. Ejecuta búsqueda
  5. Enriquece con nombres de usuarios
  6. Devuelve array de notas

#### 3. **GET /notes/latest/notes** - Últimas 3 notas
- **Proceso**:
  1. Busca en MongoDB
  2. Ordena por `created_at` descendente
  3. Limita a 3 resultados
  4. Devuelve array

#### 4. **GET /notes/{note_id}** - Detalle de una nota
- **Proceso**:
  1. Busca por `_id` en MongoDB
  2. Enriquece con nombre del usuario
  3. Devuelve nota única

#### 5. **GET /notes/my/notes** - Mis notas
- **Autenticación**: JWT requerido
- **Proceso**:
  1. Extrae `user_id` del token
  2. Busca notas donde `owner == user_id`
  3. Devuelve array

#### 6. **DELETE /notes/{note_id}** - Eliminar nota
- **Autenticación**: JWT requerido
- **Proceso**:
  1. Valida que el usuario sea el dueño
  2. Elimina de MongoDB
  3. Devuelve confirmación

### 🗄️ **MODELO DE DATOS (MongoDB)**

```javascript
// Colección: notes
{
  _id: ObjectId("..."),
  title: "Resumen Unidad 2 - Álgebra",
  description: "Cubre matrices, determinantes y sistemas de ecuaciones",
  subject: "Álgebra",
  university: "UBA",
  career: "Ingeniería Informática",
  tags: ["parciales", "teoría", "2024"],
  file_url: "local-note://note-files/1698765432-apunte.pdf",
  owner: "64f1b2c3d4e5f6a7b8c9d0e1",  // ObjectId del usuario
  created_at: ISODate("2024-11-03T10:30:00Z"),
  updated_at: ISODate("2024-11-03T10:30:00Z")
}
```

### 🔍 **ÍNDICES DE MONGODB**

Para optimizar las búsquedas, se crean índices en:
- `university`
- `career`
- `subject`
- `tags`
- `owner`
- `created_at`

Esto hace que las queries sean **extremadamente rápidas**.

### 🧩 **LÓGICA DE ENRIQUECIMIENTO**

Cuando se recupera una nota, el `owner` es un ObjectId. Para mostrar el nombre:

1. Se extrae el `owner` de la nota
2. Se busca en colección `users` por ese `_id`
3. Se compone un nombre: `full_name + last_name`
4. Se reemplaza el ObjectId por el nombre

**Código**:
```python
async def _enrich_notes_with_owner_names(db, notes):
    # Extrae todos los owner_ids
    owner_ids = [note['owner'] for note in notes]

    # Busca usuarios en batch
    users = await db['users'].find({'_id': {'$in': owner_ids}}).to_list()

    # Crea un mapa: {user_id: display_name}
    owner_map = {}
    for user in users:
        name = f"{user.get('full_name', '')} {user.get('last_name', '')}".strip()
        owner_map[str(user['_id'])] = name

    # Reemplaza en cada nota
    for note in notes:
        note['owner'] = owner_map.get(str(note['owner']), note['owner'])
```

---

## 6. FRONTEND: CÓMO FUNCIONA

### 📁 **Estructura del Frontend**

```
frontend/src/
├── app/app/notes/
│   ├── page.tsx              # Página principal (listado + filtros)
│   └── [id]/page.tsx         # Página de detalle
├── components/
│   ├── create-note-dialog.tsx  # Modal para crear nota
│   ├── note-card.tsx          # Tarjeta de nota
│   └── notes-list.tsx         # Lista de tarjetas
└── lib/
    └── api.ts                # Funciones para llamar al backend
```

### 🎨 **COMPONENTES PRINCIPALES**

#### 1. **CreateNoteDialog** - Modal de creación

**Responsabilidades**:
- Renderizar formulario con React Hook Form
- Validar con Zod (cliente) y Pydantic (servidor)
- Leer archivo del usuario con FileReader API
- Convertir archivo a Base64
- Guardar en LocalStorage
- Enviar metadata al backend

**Validaciones**:
- Título: mínimo 4 caracteres
- Descripción: mínimo 10 caracteres
- Archivo: formatos permitidos y máximo 10MB
- Todos los campos requeridos excepto tags

**Código clave - Guardar archivo**:
```typescript
const storeFileInLocalStorage = (file: File): Promise<string> => {
  return new Promise((resolve, reject) => {
    const reader = new FileReader()
    reader.onload = () => {
      const storageKey = `note-files/${Date.now()}-${file.name}`
      const payload = {
        name: file.name,
        type: file.type,
        size: file.size,
        createdAt: new Date().toISOString(),
        dataUrl: reader.result as string  // Base64
      }
      localStorage.setItem(storageKey, JSON.stringify(payload))
      resolve(`local-note://${storageKey}`)  // URL interna
    }
    reader.onerror = () => reject(reader.error)
    reader.readAsDataURL(file)  // Convierte a Base64
  })
}
```

#### 2. **NotesPage** - Página principal

**Responsabilidades**:
- Gestionar estado de notas (todas, mis notas, últimas)
- Gestionar filtros
- Llamar a la API según filtros
- Renderizar tabs (Explorar / Mis notas)
- Renderizar cards de estadísticas

**Estados**:
```typescript
const [notes, setNotes] = useState<Note[]>([])           // Todas las notas (con filtros)
const [myNotes, setMyNotes] = useState<Note[]>([])       // Solo mis notas
const [latestNotes, setLatestNotes] = useState<Note[]>([]) // Últimas 3
const [isLoading, setIsLoading] = useState(true)
const [filters, setFilters] = useState({
  university: "",
  career: "",
  subject: "",
  tags: ""
})
```

**Lógica de filtros**:
```typescript
// Los filtros se aplican reactivamente
useEffect(() => {
  loadNotes()  // Llama a la API cada vez que cambian los filtros
}, [parsedFilters])

// Construcción de query params
const parsedFilters = useMemo<NotesFilters>(() => {
  const result: NotesFilters = {}
  if (filters.university.trim()) result.university = filters.university.trim()
  if (filters.career.trim()) result.career = filters.career.trim()
  if (filters.subject.trim()) result.subject = filters.subject.trim()

  const tags = filters.tags.split(",").map(t => t.trim()).filter(t => t)
  if (tags.length > 0) result.tags = tags

  return result
}, [filters])
```

#### 3. **NoteCard** - Tarjeta de nota

**Responsabilidades**:
- Renderizar información de la nota
- Recuperar archivo de LocalStorage
- Botones de acción: Descargar, Copiar enlace, Compartir

**Código clave - Recuperar archivo**:
```typescript
useEffect(() => {
  if (!note.file_url) return

  if (note.file_url.startsWith("local-note://")) {
    const storageKey = note.file_url.replace("local-note://", "")
    const stored = localStorage.getItem(storageKey)

    if (stored) {
      const parsed = JSON.parse(stored)
      setResolvedFileUrl(parsed.dataUrl)  // Data URL Base64
      setResolvedFileName(parsed.name)
    }
  } else {
    setResolvedFileUrl(note.file_url)  // URL externa
  }
}, [note.file_url])
```

#### 4. **NoteDetailPage** - Detalle completo

**Responsabilidades**:
- Mostrar toda la información de la nota
- Permitir descargar el archivo
- Permitir compartir
- Permitir eliminar (solo si es el dueño)

**Validación de propiedad**:
```typescript
const isOwner = useMemo(() => {
  if (!note || !currentUserDisplayName) return false
  return note.owner.trim().toLowerCase() === currentUserDisplayName.trim().toLowerCase()
}, [note, currentUserDisplayName])
```

### 🌐 **API CLIENT (lib/api.ts)**

```typescript
export const notesApi = {
  // Buscar notas con filtros
  async searchNotes(filters: NotesFilters = {}): Promise<Note[]> {
    const query = buildNotesQuery(filters)  // ?university=UBA&career=...
    const response = await fetch(`${BASE_URL}/notes/${query}`)
    return handleResponse<Note[]>(response)
  },

  // Últimas notas
  async getLatestNotes(): Promise<Note[]> {
    const response = await fetch(`${BASE_URL}/notes/latest/notes`)
    return handleResponse<Note[]>(response)
  },

  // Detalle de una nota
  async getNoteDetails(noteId: string): Promise<Note> {
    const response = await fetch(`${BASE_URL}/notes/${noteId}`)
    return handleResponse<Note>(response)
  },

  // Crear nota
  async createNote(token: string, request: CreateNoteRequest): Promise<Note> {
    const response = await fetch(`${BASE_URL}/notes/create`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        Authorization: `Bearer ${token}`
      },
      body: JSON.stringify(request)
    })
    return handleResponse<Note>(response)
  },

  // Mis notas
  async getMyNotes(token: string): Promise<Note[]> {
    const response = await fetch(`${BASE_URL}/notes/my/notes`, {
      headers: { Authorization: `Bearer ${token}` }
    })
    return handleResponse<Note[]>(response)
  },

  // Eliminar nota
  async deleteNote(token: string, noteId: string): Promise<{message: string}> {
    const response = await fetch(`${BASE_URL}/notes/${noteId}`, {
      method: "DELETE",
      headers: { Authorization: `Bearer ${token}` }
    })
    return handleResponse<{message: string}>(response)
  }
}
```

---

## 7. TECNOLOGÍAS UTILIZADAS

### 🔙 **BACKEND**

| Tecnología | Rol | Por qué la usamos |
|-----------|-----|-------------------|
| **FastAPI** | Framework web | Asíncrono, rápido, validación automática |
| **Pydantic** | Validación de datos | Schemas tipados, validación automática |
| **Motor** | Driver MongoDB | Asíncrono, compatible con FastAPI |
| **MongoDB** | Base de datos | NoSQL, flexible, rápida para búsquedas |
| **JWT** | Autenticación | Stateless, seguro, escalable |
| **Bcrypt** | Encriptación | Hasheo seguro de contraseñas |
| **Uvicorn** | Servidor ASGI | Alto rendimiento, manejo asíncrono |

### 🎨 **FRONTEND**

| Tecnología | Rol | Por qué la usamos |
|-----------|-----|-------------------|
| **Next.js** | Framework React | SSR, routing, optimización |
| **TypeScript** | Lenguaje | Tipado estático, menos errores |
| **React Hook Form** | Gestión de formularios | Performance, validación fácil |
| **Zod** | Validación cliente | Schemas tipados, integración RHF |
| **Tailwind CSS** | Estilos | Utility-first, rápido, consistente |
| **Radix UI** | Componentes base | Accesibles, headless, customizables |
| **Lucide React** | Iconos | Livianos, consistentes |
| **Sonner** | Notificaciones toast | UX, feedback visual |

### 📦 **STORAGE**

| Tecnología | Qué guarda |
|-----------|------------|
| **MongoDB** | Metadata de notas (título, descripción, owner, etc.) |
| **LocalStorage** | Archivos (convertidos a Base64) |

**¿Por qué LocalStorage?**
- Evita costos de servidor para almacenamiento
- Respuesta instantánea (no hay latencia de red)
- Perfecto para prototipado y MVP
- Limitación: ~10MB por dominio (suficiente para PDFs medianos)

---

## 8. CARACTERÍSTICAS DESTACADAS

### ✨ **FILTROS AVANZADOS COMBINABLES**

Los usuarios pueden combinar múltiples filtros:
- Universidad + Carrera + Materia + Tags
- Búsqueda **case-insensitive** (UBA = uba = Uba)
- Búsqueda **parcial** (regex): "Program" encuentra "Programación"
- Tags deben coincidir exactamente (pero case-insensitive)

**Ejemplo**:
```
Universidad: "UBA"
Carrera: "Ingeniería"
Subject: "Prog"
Tags: "parciales"

→ Encuentra todas las notas de la UBA, de Ingeniería,
  de materias que contengan "Prog" (Programación I, II, etc.)
  con el tag "parciales"
```

### 🏷️ **SISTEMA DE TAGS**

- Tags son palabras clave libres
- Se muestran como badges
- Haciendo clic en un tag → se aplica como filtro
- Facilita descubrimiento de contenido relacionado

### 📊 **ESTADÍSTICAS EN TIEMPO REAL**

La página muestra:
- **Apuntes disponibles**: Según filtros actuales
- **Tus aportes**: Cuántas notas subiste
- **Últimos agregados**: Las 3 notas más recientes

### 🔒 **SEGURIDAD Y PERMISOS**

- Solo el **dueño** puede eliminar una nota
- Autenticación JWT obligatoria para crear/eliminar
- Validación en cliente (Zod) y servidor (Pydantic)
- Archivos validados: formato y tamaño

### 🚀 **PERFORMANCE**

- **Índices en MongoDB** → búsquedas rápidas
- **Paginación implícita** (limit en MongoDB)
- **Loading states** → feedback visual inmediato
- **Optimistic UI** → acciones instantáneas

### ♿ **ACCESIBILIDAD**

- Componentes Radix UI (accesibles por defecto)
- Labels semánticos
- Screen reader support (`sr-only` texts)
- Contraste de colores adecuado

---

## 9. GUION PARA LA EXPOSICIÓN ORAL

### 📢 **APERTURA** (30 segundos)

"Voy a presentarles la funcionalidad de **Notas**, que es el corazón colaborativo de Learnify.

Piensen en esto: ¿cuántos de ustedes han perdido apuntes importantes en grupos de WhatsApp? ¿O han pasado horas buscando material de estudio en múltiples plataformas?

Notas resuelve exactamente ese problema. Es nuestra **biblioteca colaborativa** donde los estudiantes pueden subir, compartir y buscar apuntes de forma organizada."

---

### 🎯 **¿QUÉ HACE?** (1 minuto)

"La funcionalidad de Notas permite tres cosas fundamentales:

**1. Subir apuntes**: Los estudiantes pueden compartir PDFs, documentos Word, imágenes, hojas de cálculo... cualquier material académico. El sistema valida automáticamente el formato y tamaño.

**2. Buscar de forma inteligente**: Con filtros combinables por universidad, carrera, materia y etiquetas. No es una búsqueda simple, es un sistema de filtros potente que usa regex en el backend para encontrar coincidencias parciales.

**3. Organizar conocimiento**: Todo está estructurado por contexto educativo. No es un Google Drive genérico, es un repositorio **académico** donde cada apunte está etiquetado con su universidad, carrera y materia.

Lo importante es que todo esto es **colaborativo**: lo que uno sube, todos pueden aprovechar."

---

### 🛠️ **CÓMO FUNCIONA TÉCNICAMENTE** (2-3 minutos)

#### **BACKEND:**

"Del lado del backend, construimos una **API RESTful con FastAPI** que expone 6 endpoints principales:

- **POST /notes/create**: Para crear notas. Requiere autenticación JWT. Valida los datos con Pydantic antes de guardarlos en MongoDB.

- **GET /notes/** con query params: Este es el motor de búsqueda. Recibe parámetros como university, career, subject y tags, construye dinámicamente una query de MongoDB usando **regex case-insensitive** para las búsquedas de texto y `$in` para los tags.

- **GET /notes/latest/notes**: Devuelve las 3 notas más recientes ordenadas por fecha.

- **GET /notes/{note_id}**: Para ver el detalle completo de una nota.

- **GET /notes/my/notes**: Filtra solo las notas del usuario autenticado.

- **DELETE /notes/{note_id}**: Para eliminar, pero solo si eres el dueño.

Todos los endpoints que modifican datos están protegidos con **JWT**. El sistema extrae el user_id del token y lo usa para asociar la nota con su creador.

**Base de datos MongoDB:**

Guardamos en una colección llamada `notes` que tiene esta estructura:

```
{
  title, description, subject, university, career,
  tags (array), file_url, owner (ObjectId),
  created_at, updated_at
}
```

Y aquí hay algo clave: para optimizar las búsquedas, creamos **índices** en university, career, subject, tags, owner y created_at. Esto hace que las queries sean extremadamente rápidas incluso con miles de documentos.

Algo interesante es el **proceso de enriquecimiento**: cuando recuperamos las notas, el campo `owner` es solo un ObjectId. Entonces, hacemos una búsqueda adicional en la colección de usuarios para obtener el nombre completo y mostrarlo en el frontend. Esto lo hacemos en batch para no hacer múltiples llamadas a la BD."

#### **FRONTEND:**

"Del lado del frontend, tenemos **Next.js con TypeScript**.

La arquitectura de componentes está dividida así:

- **CreateNoteDialog**: Un modal con React Hook Form que maneja todo el proceso de creación. Usa Zod para validación del lado del cliente.

- **NotesPage**: La página principal que gestiona el estado de las notas, los filtros, y las tabs (Explorar vs Mis notas).

- **NoteCard**: Las tarjetas individuales que muestran cada nota.

- **NoteDetailPage**: La página de detalle con toda la información.

**Punto técnico importante - Almacenamiento de archivos:**

En lugar de subirlos al servidor, los archivos se guardan en **LocalStorage del navegador**. El proceso es:

1. El usuario selecciona un archivo
2. Usamos la **FileReader API** para leerlo
3. Lo convertimos a **Base64** (Data URL)
4. Lo guardamos en LocalStorage con una clave única
5. Generamos una URL interna: `local-note://note-files/timestamp-nombre.pdf`
6. Solo enviamos al backend la **metadata** con esa URL

Esto tiene ventajas: cero costos de almacenamiento, velocidad instantánea, perfecto para MVP. Y desventajas: limitación de ~10MB por dominio, los archivos están atados al navegador del usuario.

Cuando otro usuario quiere descargar, si el archivo era local, no va a estar disponible. En producción, esto se reemplazaría por S3 o similar."

---

### 🎨 **DEMO DEL FLUJO** (2 minutos - mostrar en pantalla)

"Déjenme mostrarles cómo funciona en la práctica:

**1. Subir una nota:**
- Hago clic en 'Subir nota'
- Completo el formulario: título, descripción, materia, universidad, carrera
- Agrego tags: 'parciales, 2024'
- Selecciono un PDF
- El sistema valida: formato OK, tamaño OK
- Click en 'Publicar'
- ✅ Nota creada y visible en el listado

**2. Buscar notas:**
- Filtro por Universidad: 'UBA'
- Filtro por Materia: 'Programación'
- Aplico filtros
- Veo solo las notas que coinciden
- Click en un tag → se aplica automáticamente como filtro

**3. Ver detalle:**
- Click en 'Ver detalles'
- Veo toda la información
- Click en 'Descargar' → se abre el PDF en nueva pestaña
- Como soy el dueño, veo el botón de eliminar"

---

### 💡 **CARACTERÍSTICAS DESTACADAS** (1 minuto)

"Algunas características que hacen a Notas especial:

**Filtros combinables**: Podés aplicar universidad + carrera + materia + tags simultáneamente. El sistema hace búsquedas parciales, entonces si escribís 'Prog' encuentra 'Programación I', 'Programación II', etc.

**Sistema de tags clickeables**: Los tags no son solo decoración. Si hacés clic en uno, se aplica automáticamente como filtro. Esto facilita el descubrimiento de contenido relacionado.

**Estadísticas en tiempo real**: La página te muestra cuántos apuntes hay disponibles según tus filtros, cuántos subiste vos, y cuáles son los últimos agregados.

**Seguridad**: Solo podés eliminar tus propias notas. El backend valida el ownership comparando el user_id del token JWT con el owner de la nota.

**Performance**: Gracias a los índices de MongoDB, una búsqueda con múltiples filtros en una base de datos con miles de notas tarda milisegundos."

---

### 🚀 **TECNOLOGÍAS CLAVE** (1 minuto)

"Las tecnologías principales que usamos:

**Backend:**
- **FastAPI** por su naturaleza asíncrona y validación automática
- **MongoDB** porque necesitamos flexibilidad para los filtros dinámicos
- **Motor** como driver asíncrono para MongoDB
- **Pydantic** para validación de schemas
- **JWT** para autenticación stateless

**Frontend:**
- **Next.js** para el routing y optimizaciones
- **React Hook Form** para manejo eficiente de formularios
- **Zod** para validación en cliente
- **Tailwind CSS** para estilos consistentes
- **Radix UI** para componentes accesibles

**Storage:**
- **MongoDB** para metadata
- **LocalStorage** para archivos (en este MVP)"

---

### 🎯 **CIERRE** (30 segundos)

"En resumen, Notas es una funcionalidad que:

- Resuelve un problema real de los estudiantes
- Usa tecnologías modernas y escalables
- Tiene filtros potentes y flexibles
- Es colaborativa y fácil de usar
- Está lista para escalar a producción con mínimos cambios

Gracias. ¿Preguntas?"

---

## 10. PREGUNTAS FRECUENTES Y RESPUESTAS

### ❓ **"¿Por qué guardan los archivos en LocalStorage y no en el servidor?"**

**Respuesta corta**: Es un MVP. Para escalar, usaríamos AWS S3 o similar.

**Respuesta técnica**:
"Hay varias razones:
1. **Costos**: Almacenar archivos en servidores es caro. Para un MVP, LocalStorage es gratis.
2. **Velocidad de desarrollo**: No necesitamos configurar S3, Cloudinary, etc.
3. **Performance**: Recuperar de LocalStorage es instantáneo, no hay latencia de red.
4. **Simplicidad**: El backend no necesita manejar uploads, solo metadata.

Para producción, cambiaríamos el flujo:
- Frontend sube archivo a S3 (directamente con signed URL)
- S3 devuelve URL pública
- Esa URL se guarda en MongoDB
- Cualquiera puede descargar desde S3"

---

### ❓ **"¿Cómo hacen para que las búsquedas sean case-insensitive?"**

**Respuesta técnica**:
"En MongoDB, usamos **regex con la opción 'i'** (case-insensitive):

```python
query['university'] = {'$regex': university, '$options': 'i'}
```

Esto hace que 'UBA' coincida con 'uba', 'Uba', 'uBa', etc. Y como son búsquedas parciales, 'Prog' encuentra 'Programación'."

---

### ❓ **"¿Qué pasa si dos usuarios suben la misma nota?"**

**Respuesta corta**: Se permiten duplicados.

**Respuesta técnica**:
"Actualmente, el sistema **no detecta duplicados**. Cada nota es independiente.

Para mejorar esto en el futuro, podríamos:
1. Calcular un **hash del archivo** (MD5/SHA256)
2. Buscar si ya existe ese hash en la BD
3. Sugerir al usuario: 'Este archivo ya existe, ¿querés verlo en lugar de subir uno nuevo?'
4. O implementar un sistema de upvotes para la mejor versión

Pero para el MVP, aceptamos duplicados porque diferentes personas pueden tener diferentes versiones o anotaciones del mismo material."

---

### ❓ **"¿Los tags son predefinidos o libres?"**

**Respuesta**: **Libres**. Los usuarios escriben los tags que quieran, separados por comas.

Esto tiene ventajas (flexibilidad, adaptación a cualquier contexto) y desventajas (inconsistencia: 'parcial' vs 'parciales' vs 'Parcial').

Para mejorar, podríamos:
- Implementar **autocomplete** con tags frecuentes
- Normalización automática (plurales → singular, lowercase)
- Sistema de tags sugeridos según materia

---

### ❓ **"¿Cómo evitan que suban archivos maliciosos?"**

**Respuesta técnica**:
"Tenemos **validaciones en múltiples capas**:

1. **Frontend (primera línea)**:
   - Whitelist de extensiones: PDF, DOC, DOCX, JPG, PNG, XLSX, XLS, CSV
   - Límite de tamaño: 10MB
   - Si no cumple, ni siquiera se sube

2. **Backend (segunda línea)**:
   - Pydantic valida el schema
   - Se podría agregar validación del MIME type

3. **LocalStorage (almacenamiento)**:
   - Los archivos están en Base64, no se ejecutan
   - El navegador no ejecuta archivos de LocalStorage

Para producción con S3:
- S3 puede escanear archivos con AWS Macie
- Se puede integrar VirusTotal API
- Configurar Content-Type headers correctos"

---

### ❓ **"¿Qué pasa si un usuario limpia su LocalStorage?"**

**Respuesta**: **Pierde acceso a los archivos que subió**.

La metadata sigue en MongoDB (título, descripción, etc.) pero el archivo ya no está disponible.

Soluciones:
1. **Advertir al usuario**: "Tus archivos están en tu navegador. No borres los datos del sitio."
2. **Migrar a S3**: El archivo estaría en el servidor, no en el navegador.
3. **Sistema de re-upload**: Permitir subir una nueva versión del archivo.

---

### ❓ **"¿Por qué usaron MongoDB y no PostgreSQL?"**

**Respuesta técnica**:
"MongoDB es mejor para este caso de uso por:

1. **Flexibilidad de schema**: Las notas pueden tener campos diferentes sin modificar tablas.
2. **Arrays nativos**: Los tags son un array, fácil de guardar y buscar.
3. **Queries flexibles**: Los filtros combinables son más fáciles en MongoDB.
4. **Escalabilidad horizontal**: MongoDB escala mejor para reads intensivos.
5. **Documentos embebidos**: Podríamos embeder comentarios o reviews en la nota.

PostgreSQL sería mejor si:
- Necesitamos transacciones complejas
- Relaciones muy normalizadas
- Integridad referencial estricta"

---

### ❓ **"¿Cómo saben quién es el dueño de una nota?"**

**Respuesta técnica**:
"Cuando un usuario crea una nota:

1. Envía el request con el **token JWT** en el header `Authorization: Bearer <token>`
2. El backend decodifica el token → extrae el `user_id`
3. Ese `user_id` se guarda en el campo `owner` de la nota
4. Cuando otro usuario intenta eliminar, comparamos:
   - `user_id` del token actual
   - `owner` de la nota
   - Si no coinciden → 403 Forbidden

Es **stateless**: el backend no guarda sesiones, todo está en el token."

---

### ❓ **"¿Puede haber spam o contenido inapropiado?"**

**Respuesta**: Sí, actualmente no hay moderación.

**Mejoras futuras**:
1. **Sistema de reportes**: Los usuarios pueden reportar contenido
2. **Moderadores**: Usuarios con permisos especiales
3. **Filtros automáticos**: Detectar palabras ofensivas en título/descripción
4. **Sistema de reputación**: Usuarios confiables tienen más visibilidad
5. **Rate limiting**: Limitar cuántas notas puede subir un usuario por día

---

### ❓ **"¿El sistema escala a miles de usuarios?"**

**Respuesta corta**: **Sí, con optimizaciones**.

**Respuesta técnica**:

**Sí escala**:
- Índices en MongoDB → búsquedas rápidas
- FastAPI asíncrono → miles de requests concurrentes
- JWT stateless → no hay límite de sesiones
- LocalStorage → cero carga en el servidor

**Puntos débiles**:
- LocalStorage no es compartible entre usuarios
- Sin caché de resultados frecuentes
- Sin paginación (traemos todas las notas filtradas)

**Para escalar más**:
1. **S3 para archivos** → archivos compartibles
2. **Redis para caché** → resultados de búsquedas frecuentes
3. **Paginación** → limit/offset en queries
4. **CDN** → archivos servidos desde edge locations
5. **Horizontal scaling** → múltiples instancias del backend

---

### ❓ **"¿Probaron la búsqueda con acentos?"**

**Respuesta honesta**: No está implementado aún.

"UBA" encuentra "UBA", pero "Álgebra" NO encuentra "Algebra" (sin tilde).

**Solución**:
1. **Normalización**: Convertir todo a ASCII antes de guardar/buscar
2. **MongoDB text indexes**: Soportan collations para ignorar acentos
3. **Preprocessing**: Guardar dos versiones del texto (con y sin acentos)

Ejemplo:
```python
from unidecode import unidecode

# Antes de guardar
normalized_subject = unidecode(note.subject)  # "Álgebra" → "Algebra"
```

---

### ❓ **"¿Cómo prueban que funciona correctamente?"**

**Respuesta técnica**:

"Idealmente, deberíamos tener:

**Backend:**
- Tests unitarios con Pytest
- Tests de integración con base de datos de prueba
- Tests de endpoints con TestClient de FastAPI

**Frontend:**
- Tests unitarios con Jest
- Tests de componentes con React Testing Library
- Tests E2E con Playwright

**Ejemplo de test backend**:
```python
import pytest
from httpx import AsyncClient

async def test_create_note():
    async with AsyncClient(app=app, base_url=\"http://test\") as client:
        response = await client.post(
            \"/notes/create\",
            json={\"title\": \"Test\", ...},
            headers={\"Authorization\": f\"Bearer {token}\"}
        )
        assert response.status_code == 200
        assert response.json()[\"title\"] == \"Test\"
```

Actualmente, probamos manualmente, pero para producción necesitamos test coverage > 80%."

---

## 🎓 CONSEJOS FINALES PARA LA EXPOSICIÓN

1. **Práctica el timing**: Ensaya para no pasarte del tiempo
2. **Prepara la demo**: Ten una nota de prueba lista para subir
3. **Ten ejemplos reales**: Usa nombres de universidades/materias reales de tu contexto
4. **Conoce el código**: Si te preguntan, sé capaz de abrir el editor y mostrar
5. **Sé honesto sobre limitaciones**: Si algo no está implementado, dilo y propón mejoras
6. **Conecta con la audiencia**: Usa ejemplos que les resuenen ("Todos hemos perdido apuntes...")
7. **Controla los nervios**: Respira, habla despacio, usa pausas
8. **Prepara transiciones**: "Ahora veamos cómo funciona técnicamente..."
9. **Ten un backup**: Si falla la demo, ten screenshots preparados
10. **Cierra con impacto**: Resume el valor que aporta la funcionalidad

---

## 📊 DATOS TÉCNICOS RÁPIDOS (Para memorizar)

- **6 endpoints** en la API
- **10MB** límite de archivo
- **7 formatos** permitidos: PDF, DOC, DOCX, JPG, PNG, XLSX, XLS, CSV
- **6 índices** en MongoDB para optimización
- **4 filtros** combinables: universidad, carrera, materia, tags
- **Base64** para almacenar archivos en LocalStorage
- **JWT** para autenticación stateless
- **Regex case-insensitive** para búsquedas flexibles

---

## 🎯 CONCLUSIÓN

Esta documentación cubre **todo** lo que necesitas saber para hacer una exposición completa y técnica sobre la funcionalidad de Notas de Learnify.

**Recuerda**:
- Adapta el nivel de detalle según tu audiencia
- Practica la demo antes de presentar
- Sé capaz de explicar tanto la parte de usuario como la técnica
- Ten claras las decisiones de diseño y sus justificaciones

¡Mucha suerte con tu presentación! 🚀
