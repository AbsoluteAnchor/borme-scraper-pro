[Borme Scraper Pro](https://apify.com/startquicklabs/borme-scraper-pro?fpr=data)

# Descarga fácil de datos estructurados del Registro Mercantil (BORME) - Datos de Empresas España

**Extracción automatizada y verificada de datos del Boletín Oficial del Registro Mercantil (BORME).**

Este Actor de Apify es la solución profesional para obtener datos estructurados de empresas españolas. Descarga, procesa y digitaliza diariamente los PDFs oficiales del BORME, permitiéndote acceder a información crítica de negocio sin barreras técnicas.

## 🚀 ¿Qué datos puedes obtener?

Extraemos información detallada que normalmente está oculta en textos no estructurados:

- **Identificación**: Nombre de la Empresa (Razón Social), **Tipo de Sociedad** (S.A., S.L...) y Provincia.
- **Actividad**: Objeto Social completo y Códigos CNAE.
- **Financiero**: Capital Social Suscrito y Desembolsado (Valores numéricos listos para análisis).
- **Legal**: Detalle de Actos Inscritos (Constitución, Ampliación de Capital, Disolución...).
- **Contacto**: Domicilio Social completo.
- **Órganos Sociales**: Lista estructurada de Administradores, Apoderados y Consejeros (`Nombramientos`).

## 💼 Casos de Uso

### 1. Generación de Leads B2B

Detecta **nuevas empresas constituidas** en tu provincia cada mañana. Filtra por actividad (CNAE) para contactar solo a tus clientes potenciales ideales (software, construcción, hostelería...).

### 2. Análisis de Riesgos y Compliance

Monitorea **cambios en la administración** o **reducciones de capital** en tu cartera de clientes o proveedores para anticipar riesgos financieros.

### 3. Inteligencia de Mercado

Analiza tendencias de creación de empresas por sectores y zonas geográficas en tiempo real.

## 💡 Ventajas Competitivas

- **Cobertura Total**: Todas las provincias de España (Madrid, Barcelona, Valencia, Sevilla, Bilbao...).
- **Datos Estructurados**: Olvídate de parsear PDFs. Recibe JSON/Excel/CSV listos para usar.
- **Anti-Bloqueo**: Infraestructura robusta con Proxies y esperas inteligentes para garantizar la descarga.
- **Económico**: Paga solo por los datos que obtienes (PPR). Sin tarifas fijas ocultas.

## 📥 Parámetros de Entrada

Configuración sencilla y potente:

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| `fechaInicio` | Texto | **Opcional**. Fecha de inicio (Selector de Fecha). Si se omite, se calculará `Hoy - Días a Procesar`. |
| `diasProcesar` | Número | Días consecutivos a descargar. Por defecto **1** (Solo hoy o solo la fecha de inicio). |
| `provincia` | Selección | Filtra por provincia (Ej: `MADRID`, `BARCELONA`). Déjalo vacío para descargar **toda España**. |
| `configuracionProxy` | Proxy | **Recomendado**: Usa "Automatic Proxy" para máxima fiabilidad. |
| `maxSegundosEspera` | Número | Tiempo máximo de espera entre descargas. (El sistema respeta un mínimo de 6s automáticamente). |

## 📤 Ejemplo de Datos (JSON)

Cada registro devuelto sigue este formato estandarizado:

```
{
  "id_anuncio": "123456",
  "empresa": "EMPRESA EJEMPLO INNOVADORA S.L.",
  "tipo_sociedad": "Sociedad Limitada",
  "tipo": "Constitución",
  "texto_completo": "Constitución. Comienzo de operaciones: 2026. Objeto social: Desarrollo de software...",
  "datos_registrales": "Tomo 123, Folio 45...",
  "objeto_social": "Desarrollo de soluciones tecnológicas y consultoría...",
  "domicilio": "CALLE GRAN VÍA 1 (MADRID)",
  "capital": 3000.0,
  "capital_act": 3000.0,
  "cnae": "6201",
  "nombramientos": "GARCIA PEREZ JUAN|LOPEZ MARTINEZ ANA",
  "provincia_anuncio": "MADRID",
  "fecha_publicacion": "2026-02-02"
}
```

### Ejemplo Visual (CSV / Excel)

| empresa | tipo_sociedad | tipo | capital | cnae | nombramientos | provincia_anuncio |
| --- | --- | --- | --- | --- | --- | --- |
| TECH SOLUTIONS S.L. | Sociedad Limitada | Constitución | 3000.0 | 6201 | GARCIA PEREZ JUAN... | MADRID |
| CONSTRUCCIONES ALFA | Sociedad Anónima | Nombramiento | ... | 4120 | LOPEZ RUIZ ANA... | BARCELONA |
| HOSTELERIA BETIS | Sociedad Limitada | Ampliación | 15000.0 | 5610 | MARTINEZ SOLER... | SEVILLA |
| ... | ... | ... | ... | ... | ... | ... |

## ❓ Preguntas Frecuentes (FAQ)

**¿Con qué frecuencia se actualizan los datos?**
El actor extrae los datos directamente de la fuente oficial (BOE).

**¿Puedo filtrar por CNAE antes de descargar?**
Actualmente extraemos todo y tú puedes filtrar el dataset resultante (JSON/Excel) por el campo `cnae` o `objeto_social`.

**¿Qué pasa si el servidor oficial está caído?**
El actor intentará reintentar la conexión, pero depende de la disponibilidad del portal del BOE.

---

**Desarrollado para profesionales que necesitan datos fiables del Registro Mercantil.**