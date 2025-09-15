# Plan de Implementación - ERP Viewer
## Documento de Análisis Técnico y Estrategia de Desarrollo

**Fecha:** 14 de Septiembre 2025
**Versión:** 1.0
**Equipo:** [Completar nombres del equipo]

---

## 📋 Resumen Ejecutivo

### Objetivo del Proyecto
Desarrollar una aplicación web que permita a los clientes de empresas que utilizan sistemas ERP consultar sus comprobantes (Facturas, Notas de Crédito, Notas de Débito y Recibos) y el estado de su cuenta corriente, incluyendo funcionalidades de pago y notificaciones.

### Problemática a Resolver
- Los ERPs actuales no brindan acceso directo a clientes para consultar su estado de cuenta
- Necesidad de integración con múltiples sistemas ERP con diferentes APIs y formatos
- Requerimiento de notificaciones automáticas por vencimientos
- Gestión de pagos y actualización automática en el ERP

---

## 🏗️ Arquitectura Técnica Propuesta

### Stack Tecnológico Recomendado

#### Backend
- **Framework:** Node.js + Express.js
- **Base de Datos Principal:** PostgreSQL
- **Cache/Sessions:** Redis
- **ORM:** Sequelize
- **Autenticación:** JWT (JSON Web Tokens)
- **Documentación API:** Swagger/OpenAPI

#### Frontend
- **Framework:** React.js + TypeScript
- **UI Library:** Tailwind CSS + shadcn/ui
- **Estado Global:** Zustand o Context API
- **Routing:** React Router
- **HTTP Client:** Axios

#### Infraestructura
- **Contenización:** Docker + Docker Compose
- **Proxy Reverso:** Nginx
- **Almacenamiento de Archivos:** Sistema de archivos local + backup en cloud
- **Monitoreo:** Winston (logs) + PM2 (proceso)

### Estructura del Proyecto
```
erpviewer/
├── backend/
│   ├── src/
│   │   ├── config/              # Configuraciones (DB, APIs, env)
│   │   ├── models/              # Modelos de datos Sequelize
│   │   ├── controllers/         # Lógica de negocio
│   │   ├── services/            # Servicios de aplicación
│   │   │   ├── connectors/      # Conectores ERP específicos
│   │   │   │   ├── versatile/   # Conector Grupo ESI/Versatile
│   │   │   │   ├── generic/     # Conector genérico FTP/CSV
│   │   │   │   └── base/        # Clase base para conectores
│   │   │   ├── auth/            # Servicio de autenticación
│   │   │   ├── notifications/   # Email y WhatsApp
│   │   │   └── payments/        # Gestión de pagos
│   │   ├── routes/              # Rutas API REST
│   │   ├── middleware/          # Middlewares (auth, validation, etc)
│   │   ├── utils/               # Utilidades generales
│   │   ├── jobs/                # Tareas programadas (cron jobs)
│   │   └── tests/               # Tests unitarios e integración
│   ├── uploads/                 # Almacenamiento temporal de archivos
│   ├── pdfs/                    # Almacenamiento de PDFs de comprobantes
│   └── docker/                  # Configuraciones Docker
├── frontend/
│   ├── src/
│   │   ├── components/          # Componentes reutilizables
│   │   │   ├── ui/              # Componentes base de UI
│   │   │   ├── forms/           # Formularios específicos
│   │   │   └── layout/          # Componentes de layout
│   │   ├── pages/               # Páginas principales
│   │   │   ├── auth/            # Login, registro
│   │   │   ├── dashboard/       # Dashboard principal
│   │   │   ├── comprobantes/    # Gestión de comprobantes
│   │   │   └── payments/        # Módulo de pagos
│   │   ├── services/            # Servicios de API
│   │   ├── hooks/               # Custom React hooks
│   │   ├── utils/               # Utilidades del frontend
│   │   └── types/               # Definiciones TypeScript
│   └── public/                  # Archivos estáticos
├── database/
│   ├── migrations/              # Migraciones de base de datos
│   ├── seeders/                 # Datos de prueba
│   └── backups/                 # Scripts de backup
├── docs/                        # Documentación del proyecto
├── docker-compose.yml           # Configuración multi-container
└── README.md                    # Documentación principal
```

---

## 🗄️ Diseño de Base de Datos

### Tablas Principales

#### Clientes
```sql
CREATE TABLE clientes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    id_erp VARCHAR(50) NOT NULL,
    erp_source VARCHAR(50) NOT NULL,
    cuit VARCHAR(20) UNIQUE NOT NULL,
    razon_social VARCHAR(255) NOT NULL,
    email VARCHAR(255),
    telefono VARCHAR(50),
    estado VARCHAR(20) DEFAULT 'activo',
    password_hash VARCHAR(255),
    ultimo_acceso TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(id_erp, erp_source)
);
```

#### Comprobantes
```sql
CREATE TABLE comprobantes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    id_erp VARCHAR(50) NOT NULL,
    erp_source VARCHAR(50) NOT NULL,
    cliente_id UUID REFERENCES clientes(id),
    tipo VARCHAR(50) NOT NULL, -- 'factura', 'nota_credito', 'nota_debito', 'recibo'
    letra CHAR(1),
    punto_venta VARCHAR(10),
    numero VARCHAR(20),
    id_completo VARCHAR(50), -- A0001-00000123
    fecha_emision DATE NOT NULL,
    fecha_vencimiento DATE,
    monto DECIMAL(15,2) NOT NULL,
    moneda VARCHAR(10) DEFAULT 'ARS',
    estado VARCHAR(20) DEFAULT 'pendiente', -- 'pendiente', 'pagado', 'vencido'
    pdf_path VARCHAR(500),
    observaciones TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(id_erp, erp_source)
);
```

#### Configuración de ERPs
```sql
CREATE TABLE erp_configs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(100) NOT NULL,
    tipo_conexion VARCHAR(50) NOT NULL, -- 'api', 'ftp', 'sftp'
    activo BOOLEAN DEFAULT true,
    config_conexion JSONB NOT NULL,
    ultima_sincronizacion TIMESTAMP,
    frecuencia_sync_minutos INTEGER DEFAULT 60,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### Logs de Sincronización
```sql
CREATE TABLE sync_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    erp_config_id UUID REFERENCES erp_configs(id),
    tipo VARCHAR(50) NOT NULL, -- 'clientes', 'comprobantes', 'pdfs'
    status VARCHAR(20) NOT NULL, -- 'success', 'error', 'partial'
    registros_procesados INTEGER DEFAULT 0,
    registros_exitosos INTEGER DEFAULT 0,
    registros_con_error INTEGER DEFAULT 0,
    mensaje_error TEXT,
    tiempo_ejecucion_ms INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 🔌 Conectores ERP

### 1. Conector Versatile (Grupo ESI)

#### Configuración
```json
{
  "tipo": "api",
  "base_url": "https://urbania.grupoesi.com.ar",
  "auth": {
    "tipo": "bearer",
    "usuario": "Rollpix",
    "password": "+1!E7T73Jr",
    "token_endpoint": "/api/auth/login"
  },
  "endpoints": {
    "comprobantes": "/api/comprobantes",
    "clientes": "/api/clientes",
    "pdf": "/api/comprobantes/{id}/pdf"
  }
}
```

#### Implementación
```javascript
class VersatileConnector extends BaseConnector {
  async authenticate() {
    // Implementar autenticación Bearer
  }

  async syncComprobantes(fechaDesde) {
    // Sincronizar comprobantes desde fecha específica
  }

  async syncClientes(fechaDesde) {
    // Sincronizar clientes desde fecha específica
  }

  async downloadPDF(comprobanteId) {
    // Descargar PDF de comprobante específico
  }
}
```

### 2. Conector Genérico (FTP/Archivos)

#### Configuración
```json
{
  "tipo": "ftp",
  "host": "ftp.ejemplo.com",
  "puerto": 21,
  "usuario": "usuario_ftp",
  "password": "password_ftp",
  "directorio_comprobantes": "/comprobantes",
  "directorio_clientes": "/clientes",
  "directorio_pdfs": "/pdfs",
  "formatos_soportados": ["csv", "txt", "json"]
}
```

---

## 🌐 API REST - Endpoints Principales

### Autenticación
```
POST /api/auth/login          # Login de cliente
POST /api/auth/logout         # Logout
POST /api/auth/refresh        # Refresh token
POST /api/auth/forgot-password # Recuperar contraseña
```

### Clientes
```
GET  /api/clientes/me         # Perfil del cliente autenticado
PUT  /api/clientes/me         # Actualizar perfil
GET  /api/clientes/me/resumen # Resumen de cuenta corriente
```

### Comprobantes
```
GET  /api/comprobantes                    # Lista de comprobantes del cliente
GET  /api/comprobantes/:id                # Detalle de comprobante específico
GET  /api/comprobantes/:id/pdf           # Descargar PDF
GET  /api/comprobantes/pendientes        # Comprobantes pendientes de pago
POST /api/comprobantes/pagar             # Registrar pago de comprobantes
```

### Notificaciones
```
GET  /api/notificaciones                 # Historial de notificaciones
POST /api/notificaciones/test-email      # Probar envío de email
POST /api/notificaciones/test-whatsapp   # Probar envío de WhatsApp
```

### Administración
```
GET  /api/admin/erps                     # Gestión de configuraciones ERP
POST /api/admin/erps                     # Crear nueva configuración ERP
PUT  /api/admin/erps/:id                 # Actualizar configuración ERP
POST /api/admin/sync/:erp_id             # Forzar sincronización manual
GET  /api/admin/logs                     # Ver logs de sincronización
```

---

## 📱 Frontend - Módulos Principales

### 1. Autenticación
- **Login:** Formulario con CUIT/email y contraseña
- **Recuperar contraseña:** Envío de email con link de reset
- **Cambio de contraseña:** Formulario seguro de cambio

### 2. Dashboard Principal
- **Resumen de cuenta:** Saldo total, comprobantes pendientes, próximos vencimientos
- **Gráficos:** Evolución temporal de deuda, distribución por tipo de comprobante
- **Accesos rápidos:** Comprobantes recientes, pagos pendientes

### 3. Gestión de Comprobantes
- **Listado:** Tabla con filtros por fecha, tipo, estado
- **Búsqueda:** Por número, rango de fechas, monto
- **Visor de PDF:** Modal integrado para visualizar comprobantes
- **Descarga masiva:** Selección múltiple para descarga en ZIP

### 4. Módulo de Pagos
- **Comprobantes adeudados:** Lista priorizada por vencimiento
- **Selección de pagos:** Checkbox múltiple con totalizador
- **Confirmación:** Resumen antes de procesar pago
- **Comprobante de pago:** Generación automática de recibo

### 5. Notificaciones
- **Centro de notificaciones:** Historial de emails y WhatsApp enviados
- **Configuración:** Preferencias de frecuencia y canales
- **Vista previa:** Cómo se verán las notificaciones

---

## 🔄 Sistema de Sincronización

### Estrategia de Sincronización
1. **Incremental por defecto:** Usando parámetro `fechaDesde`
2. **Sincronización completa:** Opción para casos especiales
3. **Frecuencia configurable:** Por ERP, mínimo cada 15 minutos
4. **Manejo de errores:** Reintentos automáticos con backoff exponencial

### Jobs Programados
```javascript
// Sincronización automática cada hora
cron.schedule('0 * * * *', async () => {
  await syncManager.syncAllERPs();
});

// Notificaciones de vencimientos diarias a las 9 AM
cron.schedule('0 9 * * *', async () => {
  await notificationService.sendVencimientosReminders();
});

// Limpieza de logs antiguos semanalmente
cron.schedule('0 2 * * 0', async () => {
  await logManager.cleanOldLogs();
});
```

---

## 🔐 Seguridad

### Autenticación y Autorización
- **JWT Tokens:** Access token (15 min) + Refresh token (7 días)
- **Rate Limiting:** Límites por IP y por usuario
- **Encriptación:** Bcrypt para contraseñas, AES para datos sensibles
- **HTTPS obligatorio:** En producción con certificados SSL

### Protección de Datos
- **Validación de entrada:** Joi o Yup para validar requests
- **Sanitización:** XSS protection y SQL injection prevention
- **Logs de auditoría:** Registro de accesos y cambios críticos
- **Backup automático:** Diario de base de datos y archivos

---

## 🧪 Estrategia de Testing

### Backend
- **Unit Tests:** Jest para lógica de negocio
- **Integration Tests:** Supertest para endpoints API
- **E2E Tests:** Para flujos críticos de sincronización

### Frontend
- **Component Tests:** React Testing Library
- **E2E Tests:** Playwright o Cypress
- **Visual Regression:** Para validar UI consistency

### Cobertura Objetivo
- **Backend:** >80% coverage
- **Frontend:** >70% coverage
- **Critical Paths:** 100% coverage (auth, payments, sync)

---

## 📈 Plan de Implementación Faseado

### 🚀 Fase 1: Fundación (4-6 semanas)
**Objetivo:** Base sólida del sistema

#### Semana 1-2: Setup del Proyecto
- [ ] Estructura de directorios y configuración inicial
- [ ] Setup de Docker y docker-compose
- [ ] Configuración de base de datos PostgreSQL + Redis
- [ ] CI/CD básico con GitHub Actions
- [ ] Documentación inicial del proyecto

#### Semana 3-4: Backend Core
- [ ] Modelos de datos y migraciones
- [ ] Sistema de autenticación JWT
- [ ] API REST básica (CRUD clientes y comprobantes)
- [ ] Middleware de validación y manejo de errores
- [ ] Setup de testing con Jest

#### Semana 5-6: Frontend Base
- [ ] Setup de React + TypeScript + Tailwind
- [ ] Componentes base de UI (forms, tables, modals)
- [ ] Sistema de routing y autenticación
- [ ] Páginas principales (login, dashboard)
- [ ] Integración con API backend

### 🔌 Fase 2: Conector Versatile (3-4 semanas)
**Objetivo:** Integración con el ERP de Grupo ESI

#### Semana 1-2: Conector Base
- [ ] Clase base para conectores ERP
- [ ] Implementación específica para Versatile API
- [ ] Autenticación Bearer token con refresh automático
- [ ] Sincronización de clientes y comprobantes
- [ ] Manejo de errores y reintentos

#### Semana 3-4: Sincronización Automática
- [ ] Sistema de jobs programados con node-cron
- [ ] Logs detallados de sincronización
- [ ] Panel administrativo para monitorear sync
- [ ] Descarga y almacenamiento de PDFs
- [ ] Tests de integración con API real

### 📊 Fase 3: Portal Cliente (3-4 semanas)
**Objetivo:** Funcionalidades principales para clientes

#### Semana 1-2: Dashboard y Listados
- [ ] Dashboard con resumen de cuenta corriente
- [ ] Listado de comprobantes con filtros avanzados
- [ ] Búsqueda por múltiples criterios
- [ ] Paginación y ordenamiento
- [ ] Responsive design para móviles

#### Semana 3-4: Visualización y Descarga
- [ ] Visor de PDF integrado en modal
- [ ] Descarga individual y masiva de comprobantes
- [ ] Exportación a Excel/CSV
- [ ] Historial de descargas
- [ ] Optimización de rendimiento

### 🔔 Fase 4: Notificaciones y Pagos (4-5 semanas)
**Objetivo:** Funcionalidades avanzadas

#### Semana 1-2: Sistema de Notificaciones
- [ ] Integración con servicio de email (SendGrid/Mailgun)
- [ ] Integración con WhatsApp Business API
- [ ] Templates de notificaciones configurables
- [ ] Programación automática de recordatorios
- [ ] Panel de configuración de notificaciones

#### Semana 3-4: Módulo de Pagos
- [ ] Identificación de comprobantes vencidos
- [ ] Selección múltiple para pago
- [ ] Integración con pasarela de pagos
- [ ] Generación de comprobantes de pago
- [ ] Notificación al ERP de pagos procesados

#### Semana 5: Testing y Refinamiento
- [ ] Tests E2E para flujos completos
- [ ] Optimización de performance
- [ ] Documentación de usuario
- [ ] Bug fixes y mejoras de UX

### 🔧 Fase 5: Conectores Adicionales (3-4 semanas)
**Objetivo:** Soporte para otros ERPs

#### Semana 1-2: Conector FTP/CSV
- [ ] Conector genérico para archivos FTP
- [ ] Parsers para CSV, TXT, JSON
- [ ] Validación y normalización de datos
- [ ] Mapeo configurable de campos
- [ ] Monitoreo automático de carpetas

#### Semana 3-4: Framework de Conectores
- [ ] Sistema plug-and-play para nuevos conectores
- [ ] Configuración dinámica de conectores
- [ ] Wizard de setup para nuevos ERPs
- [ ] Documentación para desarrollar conectores
- [ ] Tests automatizados para conectores

### 🛡️ Fase 6: Producción y Operaciones (2-3 semanas)
**Objetivo:** Preparación para go-live

#### Semana 1-2: Seguridad y Performance
- [ ] Audit de seguridad completo
- [ ] Implementación de rate limiting
- [ ] Optimización de queries de base de datos
- [ ] Setup de monitoring y alertas
- [ ] Backup automático y disaster recovery

#### Semana 2-3: Deploy y Monitoreo
- [ ] Deploy en ambiente de producción
- [ ] Configuración de SSL y dominio
- [ ] Monitoring con logs centralizados
- [ ] Documentación de operaciones
- [ ] Training para equipo de soporte

---

## 💰 Estimación de Recursos

### Equipo Recomendado
- **1 Tech Lead/Arquitecto:** Definición técnica y supervisión
- **2 Desarrolladores Backend:** Node.js + PostgreSQL + APIs
- **1 Desarrollador Frontend:** React + TypeScript + UI/UX
- **1 DevOps/SysAdmin:** Infraestructura y deploy
- **1 QA Tester:** Testing manual y automatizado

### Horas Estimadas por Fase
| Fase | Desarrolladores | Semanas | Horas Totales |
|------|----------------|---------|---------------|
| Fase 1: Fundación | 3 | 6 | 720h |
| Fase 2: Conector Versatile | 2 | 4 | 320h |
| Fase 3: Portal Cliente | 2 | 4 | 320h |
| Fase 4: Notificaciones/Pagos | 3 | 5 | 600h |
| Fase 5: Conectores Adicionales | 2 | 4 | 320h |
| Fase 6: Producción | 2 | 3 | 240h |
| **TOTAL** | | **26 semanas** | **2,520h** |

---

## 🔍 Riesgos y Mitigaciones

### Riesgos Técnicos
| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|--------------|---------|------------|
| Cambios en API de Versatile | Media | Alto | Versionado de API, tests automáticos |
| Performance con gran volumen | Media | Alto | Optimización de queries, caching |
| Seguridad de datos sensibles | Baja | Crítico | Audit de seguridad, encriptación |
| Integración compleja con ERPs | Alta | Medio | Conectores modulares, tests exhaustivos |

### Riesgos de Proyecto
| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|--------------|---------|------------|
| Cambios de requerimientos | Alta | Medio | Metodología ágil, sprints cortos |
| Falta de recursos | Media | Alto | Plan de contingencia, priorización |
| Dependencias externas | Media | Medio | Identificación temprana, alternativas |

---

## 📊 Métricas de Éxito

### Técnicas
- **Uptime:** >99.5%
- **Response Time API:** <200ms promedio
- **Sincronización:** <5 minutos de delay
- **Test Coverage:** >80% backend, >70% frontend

### Negocio
- **Adopción:** >80% de clientes activos por mes
- **Satisfacción:** NPS >50
- **Reducción de consultas:** -60% llamadas a soporte
- **Eficiencia:** 90% de pagos procesados automáticamente

---

## 🚀 Próximos Pasos

### Decisiones Pendientes del Equipo

#### 🔧 Tecnológicas
- [ ] **¿Aprobamos el stack tecnológico propuesto?**
  - Node.js + Express vs. alternativas (NestJS, Fastify)
  - PostgreSQL vs. MongoDB para algunos datos
  - React vs. Vue.js/Angular para frontend

- [ ] **¿Necesitamos ajustar la arquitectura?**
  - Microservicios vs. monolito modular
  - Separación de sincronización en servicio independiente
  - Uso de message queues (Redis Pub/Sub, RabbitMQ)

#### 📋 Funcionales
- [ ] **¿Priorizamos diferente las fases?**
  - ¿Empezamos con portal básico antes que conectores?
  - ¿Notificaciones son críticas para MVP?
  - ¿Pagos en línea son obligatorios en v1?

- [ ] **¿Qué ERPs adicionales necesitamos soportar?**
  - Lista de ERPs prioritarios después de Versatile
  - Complejidad estimada de cada integración
  - Cronograma de implementación por ERP

#### 🏢 Operacionales
- [ ] **¿Cómo será el deploy en producción?**
  - Cloud (AWS, GCP, Azure) vs. on-premise
  - Estrategia de backup y disaster recovery
  - Monitoreo y alertas requeridos

- [ ] **¿Qué recursos tenemos disponibles?**
  - Confirmación del equipo de desarrollo
  - Timeline real vs. estimado
  - Presupuesto para herramientas y servicios

### Acciones Inmediatas
1. **Revisión técnica:** Validar arquitectura con equipo senior
2. **Validación con stakeholders:** Confirmar requerimientos funcionales
3. **Setup de repositorio:** Preparar estructura de código
4. **Kick-off meeting:** Alinear equipo y comenzar Fase 1

---

## 📝 Control de Versiones del Documento

| Versión | Fecha | Cambios | Autor |
|---------|-------|---------|-------|
| 1.0 | 2025-09-14 | Análisis inicial y propuesta de arquitectura | Claude Code |
| | | | |

---

**Nota:** Este documento es un living document que debe actualizarse conforme el proyecto evolucione. Se recomienda revisión quincenal con el equipo para ajustes y refinamientos.