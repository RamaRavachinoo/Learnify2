# 📚 Learnify

**Plataforma colaborativa para estudiantes universitarios**

Una solución integral que centraliza material de estudio, foros académicos y grupos de estudio con chat en tiempo real.

---

## 📄 Descripción del Proyecto

Learnify es una plataforma educativa colaborativa diseñada por y para estudiantes universitarios. Resuelve el problema de la fragmentación de información académica, proporcionando un espacio centralizado donde los estudiantes pueden:

- **Compartir y buscar apuntes** organizados por universidad, carrera y materia
- **Participar en foros académicos** para resolver dudas y ayudar a otros
- **Crear grupos de estudio** con chat en tiempo real
- **Colaborar** en un ecosistema académico integrado

---

## 🎯 Objetivo

Crear un campus digital centralizado que:

- Elimine la dispersión de apuntes en múltiples grupos de WhatsApp
- Organice el material académico de forma estructurada
- Facilite la colaboración entre estudiantes
- Promueva el aprendizaje entre pares

---

## ✨ Funcionalidades Principales

### 🔐 Sistema de Autenticación y Perfiles
- Registro e inicio de sesión seguro con JWT
- Gestión de perfiles de usuario (nombre, universidad, carrera, fecha de nacimiento)
- Autenticación stateless con tokens de acceso

### 📝 Notas - Centro de Apuntes
- Subida de material de estudio (PDF, DOC, DOCX, JPG, PNG, XLSX, XLS, CSV)
- **Búsqueda avanzada** con filtros combinables:
  - Universidad (búsqueda case-insensitive y parcial)
  - Carrera (búsqueda case-insensitive y parcial)
  - Materia (búsqueda case-insensitive y parcial)
  - Tags/Etiquetas (búsqueda exacta)
- Visualización de detalles completos de cada apunte
- Descarga de archivos
- Eliminación de apuntes propios
- Sistema de tags clickeables para descubrimiento de contenido

### 💬 Posts - Foro de Discusión
- Creación de posts/preguntas académicas
- Sistema de respuestas anidadas
- Organización por materia
- Visualización de posts recientes
- Gestión de posts propios

### 👥 Grupos de Estudio - Colaboración en Tiempo Real
- Creación de grupos públicos o privados
- Sistema de solicitudes de unión (para grupos privados)
- **Chat en tiempo real** con WebSockets
- Mensajería persistente (historial guardado en MongoDB)
- Compartir archivos dentro del grupo
- Fecha de examen asociada al grupo
- Gestión de miembros

---

## 🏗️ Arquitectura Técnica

### Arquitectura General

```
┌─────────────────────┐                          ┌─────────────────────┐
│                     │    REST API (HTTP)       │                     │
│   FRONTEND          │ ◄──────────────────────► │    BACKEND          │
│   (Next.js)         │                          │    (FastAPI)        │
│   TypeScript        │    WebSocket             │    Python           │
│                     │ ◄──────────────────────► │                     │
└─────────────────────┘                          └──────────┬──────────┘
         │                                                  │
         │                                                  │
         ▼                                                  ▼
┌─────────────────────┐                          ┌─────────────────────┐
│   LocalStorage      │                          │     MongoDB         │
│   (Archivos MVP)    │                          │   (Metadata + Chat) │
└─────────────────────┘                          └─────────────────────┘
```

### Comunicación Dual

**REST API**: Para operaciones estándar (CRUD)
- Registro, login, crear posts, subir notas, filtrar apuntes

**WebSockets**: Para comunicación en tiempo real
- Chat de grupos de estudio
- Mensajería bidireccional persistente

---

## 🛠️ Stack Tecnológico

### Backend

| Tecnología | Versión | Propósito |
|-----------|---------|-----------|
| **FastAPI** | ^0.104.1 | Framework web asíncrono principal |
| **Uvicorn** | ^0.24.0 | Servidor ASGI de alto rendimiento |
| **Python** | ^3.9 | Lenguaje base |
| **Motor** | ^3.3.2 | Driver asíncrono para MongoDB |
| **PyMongo** | ^4.6.0 | Driver MongoDB |
| **Pydantic** | ^2.5.0 | Validación de datos y schemas |
| **Pydantic Settings** | ^2.1.0 | Gestión de configuración |
| **Python-JOSE** | ^3.3.0 | Manejo de JWT (JSON Web Tokens) |
| **Passlib** | ^1.7.4 | Hashing de contraseñas |
| **Bcrypt** | ^4.0.1 | Algoritmo de encriptación |
| **Email-Validator** | ^2.1.0 | Validación de emails |

**Herramientas de desarrollo**:
- Pytest, Black, Flake8, Isort

### Frontend

| Tecnología | Versión | Propósito |
|-----------|---------|-----------|
| **Next.js** | 16.0.0 | Framework React con SSR |
| **React** | 19.2.0 | Biblioteca UI |
| **TypeScript** | ^5 | Lenguaje tipado |
| **Tailwind CSS** | ^4 | Framework de estilos utility-first |
| **Radix UI** | - | Componentes accesibles (Avatar, Dialog, Dropdown, Label, etc.) |
| **React Hook Form** | ^7.65.0 | Gestión de formularios |
| **Zod** | ^4.1.12 | Validación de schemas en cliente |
| **Lucide React** | ^0.548.0 | Biblioteca de iconos |
| **Sonner** | ^2.0.7 | Notificaciones toast |
| **Next Themes** | ^0.4.6 | Tema claro/oscuro |

**Herramientas de desarrollo**:
- Biome (linting y formatting)

### Base de Datos

**MongoDB 7.0** (NoSQL)
- Almacenamiento flexible de documentos
- Índices optimizados para búsquedas rápidas
- Colecciones: users, notes, posts, study_groups

### Infraestructura

**Docker Compose**
- Orquestación de servicios
- Backend, Frontend, MongoDB en contenedores
- Red privada entre servicios
- Volúmenes persistentes para MongoDB

---

## 📊 Modelo de Datos

### Colección: `users`
```javascript
{
  _id: ObjectId,
  email: String,
  hashed_password: String,
  full_name: String,
  last_name: String,
  career: String,
  university: String,
  birth_date: Date,
  is_active: Boolean,
  created_at: DateTime
}
```

### Colección: `notes`
```javascript
{
  _id: ObjectId,
  title: String,
  description: String,
  subject: String,
  university: String,
  career: String,
  tags: [String],
  file_url: String,  // local-note:// o URL externa
  owner: ObjectId,   // Referencia a user
  created_at: DateTime,
  updated_at: DateTime
}
```

### Colección: `posts`
```javascript
{
  _id: ObjectId,
  title: String,
  description: String,
  subject: String,
  owner: ObjectId,
  creation_date: DateTime,
  responses: [{
    owner: String,
    content: String,
    creation_date: DateTime
  }]
}
```

### Colección: `study_groups`
```javascript
{
  _id: ObjectId,
  name: String,
  description: String,
  owner: ObjectId,
  members: [ObjectId],
  pending_requests: [ObjectId],
  is_public: Boolean,
  exam_date: Date,
  created_at: DateTime,
  files: [{
    file_id: String,
    uploaded_by: ObjectId,
    file_url: String,
    uploaded_at: DateTime
  }],
  chat: [{
    sender: ObjectId,
    content: String,
    timestamp: DateTime
  }]
}
```

---

## 🔌 API Endpoints

### Autenticación (`/auth`)
- `POST /auth/register` - Registrar nuevo usuario
- `POST /auth/login` - Iniciar sesión (devuelve JWT)
- `GET /auth/me` - Obtener usuario actual (requiere JWT)

### Perfiles (`/profile`)
- `GET /profile/me` - Obtener perfil del usuario
- `PUT /profile/update` - Actualizar perfil (requiere JWT)

### Notas (`/notes`)
- `POST /notes/create` - Crear nota (requiere JWT)
- `GET /notes/` - Buscar notas (filtros opcionales: university, career, subject, tags)
- `GET /notes/latest/notes` - Últimas 3 notas
- `GET /notes/{note_id}` - Detalle de nota
- `GET /notes/my/notes` - Mis notas (requiere JWT)
- `DELETE /notes/{note_id}` - Eliminar nota (requiere JWT)

### Posts (`/posts`)
- `POST /posts/create` - Crear post (requiere JWT)
- `GET /posts/latest` - Posts recientes
- `GET /posts/{post_id}` - Detalle de post
- `POST /posts/{post_id}/response` - Agregar respuesta (requiere JWT)
- `GET /posts/my/posts` - Mis posts (requiere JWT)
- `DELETE /posts/{post_id}` - Eliminar post (requiere JWT)

### Grupos de Estudio (`/study-groups`)
- `POST /study-groups/create` - Crear grupo (requiere JWT)
- `GET /study-groups/public` - Grupos públicos
- `GET /study-groups/{group_id}` - Detalle de grupo
- `GET /study-groups/my/groups` - Mis grupos (requiere JWT)
- `POST /study-groups/{group_id}/join` - Unirse a grupo (requiere JWT)
- `POST /study-groups/{group_id}/accept-request/{user_id}` - Aceptar solicitud (requiere JWT)
- `POST /study-groups/{group_id}/leave` - Salir de grupo (requiere JWT)
- `POST /study-groups/{group_id}/share-file` - Compartir archivo (requiere JWT)
- `GET /study-groups/{group_id}/messages` - Obtener mensajes
- `WebSocket /study-groups/ws/{group_id}` - Chat en tiempo real

---

## 🚀 Instalación y Ejecución

### Requisitos Previos
- Docker y Docker Compose instalados
- Node.js 20+ (para desarrollo local del frontend)
- Python 3.9+ (para desarrollo local del backend)

### Con Docker Compose (Recomendado)

```bash
# Clonar el repositorio
git clone https://github.com/TuUsuario/Learnify2.git
cd Learnify2

# Levantar todos los servicios
docker-compose up --build

# La aplicación estará disponible en:
# - Frontend: http://localhost:3000
# - Backend: http://localhost:8000
# - MongoDB: localhost:27017
```

### Desarrollo Local

#### Backend
```bash
cd backend

# Crear entorno virtual
python -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate

# Instalar dependencias con Poetry
poetry install

# Configurar variables de entorno
cp .env.example .env
# Editar .env con tus configuraciones

# Ejecutar servidor
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

#### Frontend
```bash
cd frontend

# Instalar dependencias
npm install

# Ejecutar en modo desarrollo
npm run dev

# La app estará en http://localhost:3000
```

---

## 🔒 Seguridad

### Autenticación
- **JWT (JSON Web Tokens)** para autenticación stateless
- Tokens con expiración automática
- Contraseñas hasheadas con **Bcrypt**
- No se almacenan contraseñas en texto plano

### Validación
- **Doble capa de validación**:
  - Cliente: Zod (Frontend)
  - Servidor: Pydantic (Backend)
- Validación de formatos de archivo permitidos
- Límite de tamaño de archivos (10MB)
- Sanitización de inputs

### CORS
- Middleware CORS configurado
- Control de orígenes permitidos
- Headers y métodos autorizados

---

## 📈 Características Técnicas Destacadas

### ⚡ Performance
- **Servidor asíncrono** (Uvicorn + FastAPI)
- **Índices en MongoDB** para búsquedas optimizadas
- **WebSockets nativos** para chat en tiempo real
- **Lazy loading** de componentes en frontend

### 🔍 Búsqueda Avanzada
- Filtros combinables (universidad + carrera + materia + tags)
- Búsqueda **case-insensitive** con regex
- Búsqueda **parcial** ("Prog" encuentra "Programación")
- Tags clickeables para descubrimiento de contenido

### 💬 Chat en Tiempo Real
- **WebSockets** para comunicación bidireccional
- **ConnectionManager** personalizado para gestionar múltiples salas
- Mensajes persistentes en MongoDB
- Broadcast a miembros del grupo

### 📦 Storage
- **LocalStorage** para archivos (MVP)
  - Conversión a Base64 (Data URLs)
  - Sin costos de almacenamiento en servidor
  - Perfecto para prototipado
- Migración futura: AWS S3 o similar para producción

---

## 🎨 UI/UX

- Diseño **responsive** (desktop-first)
- Componentes **accesibles** (Radix UI)
- **Tema claro/oscuro** (next-themes)
- Notificaciones **toast** para feedback inmediato
- Estados de carga (skeletons)
- Validación en tiempo real en formularios

---

## 📝 Próximas Mejoras

### Funcionalidades
- [ ] Recuperación de contraseña por email
- [ ] Sistema de valoraciones y comentarios en apuntes
- [ ] Notificaciones en tiempo real
- [ ] Sistema de moderación (roles: moderador, admin)
- [ ] Estadísticas de uso
- [ ] Búsqueda con acentos (normalización)
- [ ] Detección de duplicados en apuntes

### Técnicas
- [ ] Migración de archivos a AWS S3
- [ ] Caché con Redis
- [ ] Paginación en listados
- [ ] Tests unitarios y E2E
- [ ] CI/CD con GitHub Actions
- [ ] Despliegue en producción (Vercel + Railway/Render)
- [ ] Monitoreo con Sentry

---

## 👥 Roles del Sistema (Planificados)

### Estudiante (Actual)
- Subir, buscar, descargar apuntes
- Participar en foros y grupos de estudio
- Gestionar perfil

### Moderador (Futuro)
- Eliminar contenido inapropiado
- Suspender usuarios
- Moderar foros

### Administrador (Futuro)
- Gestionar usuarios y roles
- Ver estadísticas
- Mantenimiento del sistema

---

## 📄 Licencia

[Especificar licencia - MIT, GPL, etc.]

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

---

## 📧 Contacto

[Tu información de contacto o del equipo]

---

## 🙏 Agradecimientos

A todos los estudiantes que inspiraron este proyecto con sus necesidades reales de organización académica.

---

**Hecho con ❤️ para la comunidad estudiantil**
