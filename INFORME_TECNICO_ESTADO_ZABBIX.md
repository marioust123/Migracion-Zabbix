# Informe técnico: estado actual de Zabbix 5.0.42 e hipótesis de trabajo

Fecha: 03/12/2026. Detalle completo en `PLAN_MIGRACION_ZABBIX_v5.md`.

**Alcance:** descripción del estado actual y de las hipótesis abiertas. Solo se ha leído información (capturas de la interfaz, dossier facilitado y diagrama de arquitectura). No se ha modificado nada en Zabbix ni en Azure.

**Niveles de evidencia:** **Confirmado** (visto en capturas o dato facilitado) · **Derivado** (cálculo sobre datos confirmados) · **Diagrama** (leído en `gvp-tools-prod-001`, sin verificar en Azure) · **Documentación** (oficial de Zabbix, leída por resumen, por verificar) · **Indicio** (nombres o muestras pequeñas) · **Hipótesis**.

## 1. Resumen

1. Entorno grande: 7.559 hosts, 1.119 plantillas, unos 994 mil items y 1,07 millones de triggers, con 14 proxies. [Confirmado]
2. Dos proxies, `zabbix-proxy-0` y `zabbix-proxy-madrid`, concentran el 81% de los hosts. [Derivado]
3. Una parte muy grande de los datos entra por **trapper** (el valor lo envía otro sistema, Zabbix solo espera). Se han identificado dos poblaciones: los hosts `*_timeseries` de `proxy-0`, que parecen alimentados por Kapacitor, y 871 hosts de `proxy-madrid` con la plantilla `CDN Template Linux`. El volumen total no está medido. [Confirmado en muestras, Hipótesis en el total]
4. La configuración no identifica a los emisores: el campo "Allowed hosts" está vacío en las dos plantillas comprobadas. [Confirmado]
5. Zabbix convive con las plataformas que vigila (clústeres AKS, Kafka) y la red de entrada tiene puntos frágiles. [Diagrama]
6. Faltan datos de capacidad y de ubicación: dónde corre Zabbix 5, versión y tamaño de su base de datos, valores por segundo reales. [Pendiente]

## 2. Estado actual

### 2.1 Dimensión [Confirmado, captura del 26/11/2026]

| Métrica | Valor |
|---|---|
| Hosts | 7.559 (7.311 habilitados y 248 deshabilitados en la captura inicial) |
| Plantillas | 1.119 |
| Items | 994.139 (captura inicial: 907.051 habilitados, 63.472 deshabilitados, 23.665 no soportados) |
| Triggers | 1.065.690 |
| Usuarios / grupos | 750 / 45 |
| Proxies / actions / media types | 14 / 57 / 11 |
| Cuentas de API | 10 |
| NVPS requerido (estimado por Zabbix, no medido) | 2.264 |

Derivado: ~131 items y ~141 triggers por host de media. El 2,38% de los items está no soportado.

### 2.2 Proxies [Confirmado]

Los 14 son activos (el proxy inicia la conexión al servidor). 12 usan PSK y 2 no cifran (`zabbix-proxy-0` y `zabbix-proxy-gcloud`).

| Proxy | Hosts | Observación |
|---|---:|---|
| `zabbix-proxy-0` | 3.583 | 335.725 items con 30,42 NVPS requerido. Sin cifrado |
| `zabbix-proxy-madrid` | 2.561 | ~1.240 NVPS requerido, el mayor |
| `bob` / `bob-azure` | 250 / 122 | |
| `ob-br`, `ob-co`, `ob-ar`, `ob-cl`, `ob-pe` | 223 / 116 / 97 / 96 / 85 | |
| `azure` | 83 | |
| `gcloud` | 34 | Sin cifrado. Última comunicación hace ~23 días |
| `cfg-cdn`, `cfg-gvp`, `mediaroom` | 1 cada uno | Sin comunicación desde hace ~3,5 años, ~3,4 años y ~1,8 años |

- 7.253 hosts cuelgan de proxy. Los 306 restantes se monitorizarían directamente desde el servidor. [Hipótesis]
- La lista de Hosts filtrada por `proxy-0` y `proxy-madrid` devuelve 6.312 hosts el 02/12/2026, frente a los 6.144 de las capturas anteriores. Causa sin determinar. [Confirmado]

### 2.3 Muestras de plantillas [Confirmado en capturas]

**Familia CDN (44 hosts, 0,6% del total).** Son los hosts con `CDN Template Backup Local`: todos en `proxy-madrid`, agente pasivo sin cifrado, direcciones privadas 10.26.x.x, unos 10.400 items. Por función: 27 Tracker (incluidos `gltrk01`, `gltrk02` y `gltrk-bk01`), 4 Topology, 4 TLD, 3 CDN Manager, 3 PDNSMGR y 3 Portal BE.

- Las plantillas `CDN Template Tracker` y `GLOBAL Template CDN Tracker` están en 52 hosts cada una, más de los 27 Tracker vistos: hay hosts Tracker fuera de los 44.
- Hay 6 plantillas `GLOBAL Template FS ...` casi iguales (una por sistema de ficheros y función). Explican 6 de las 1.119 plantillas. [Indicio]
- Existen plantillas gemelas de macros (`... Macros`, grupo `Templates CDN Macros`, versión 1.0 de 2017). Parte de las 1.119 plantillas son de macros.

**Plantillas Linux genéricas.**

| Plantilla | Hosts | Items |
|---|---:|---:|
| `CDN Template Linux` | 908 | 150 (110 triggers) |
| `CDN Template Linux Agent` | 905 | 15 |
| `CDN Template Linux HTTP` | 168 | 1 |
| `CDN Template Linux HTTPS` | 628 | 2 |

Con `CDN Template Linux` y Monitored by = Proxy hay 910 hosts: 871 en `proxy-madrid`, 0 en `proxy-0` y 39 en otros proxies sin identificar. Son el 12% de los hosts.

**Hosts de `proxy-0`** (muestra de dos páginas de la lista y un host inspeccionado): nombres `<servidor>_timeseries` y algunos de servicio. Ninguno tiene el agente disponible salvo excepciones (127.0.0.1). Plantillas de la familia Kapacitor (`CDN Template Kapacitor`, `KapacitorSD`, `Endpoint - Flux`, `GVP Template Kapacitor Windows`, `TOP Template Kapacitor Global`, entre otras), con entre 53 y 189 items por host en los casos habituales.

### 2.4 Trappers [Confirmado en muestras]

| Población | Dato |
|---|---|
| `gltrk01` (CDN) | 132 de 181 items son trapper, casi todos de `CDN Template Linux` (claves `linux.mon_fs`, `linux.process`, `linux.port`). 169 de 181 con valores del día |
| `CDN Template Tracker` | 8 de 66 items trapper, 4 habilitados. `GLOBAL Template CDN Tracker` y `CDN Template GlobalTracker`: 0 |
| `hls-TE` (`proxy-0`, plantilla `CDN Template KapacitorSD`) | 82 de 82 items trapper. Claves `KapacitorSD.condition_KapacitorSD[...]` (métricas de calidad de streaming) |
| Todo el sistema | La pantalla de Items corta en 10.000 resultados con el filtro Tipo = Zabbix trapper. El total real es mayor y no se conoce |

- "Allowed hosts" vacío en `linux.mon_fs[/]` y en `condition_KapacitorSD_bitrate`.
- El NVPS requerido (2.264) no cuenta los trappers, así que no representa la carga real de entrada.

### 2.5 Usuarios, integraciones y API [Confirmado]

- 750 usuarios locales. LDAP configurado pero desmarcado. SAML sin configurar.
- Media types habilitados: 7 webhooks de PagerDuty, `Email`, `history_allTags`, `history_piv_allTags` y `StackStorm`.
- 10 cuentas de API, varias con rol Super Admin (incluida la de Grafana). Entre ellas: `zabbix.api.udo`, `zabbixApiMetricsInfluxDB`, `discover` y `gestion_mantenimientos_hosts`. [Indicio sobre su uso]
- Un host con agente 3.0.28 y máquinas RHEL7. [Confirmado / Diagrama]

### 2.7 Restricciones de Zabbix 8.0 conocidas [Documentación, por verificar]

- Proxies 5.0 y 6.0 no son compatibles con un servidor 8.0. Los 7.0 a 7.4 solo envían datos.
- MySQL 8.4 o superior. Zabbix 5.0 admite como máximo MySQL 8.0, así que la base actual es de 8.0 o inferior. [Derivado]
- Azure MySQL permite subir de 8.0 a 8.4 sin vuelta atrás. [Web]
- Se eliminan los protocolos antiguos de texto plano y XML para trappers.
- El parámetro `auth` de la API se elimina en 7.2 y el acceso a la API viene desactivado en los roles nuevos de 8.0.
- Los webhooks verifican TLS por defecto. Se retiran algunas macros y los screens ya no existen.

## 3. Hipótesis

| # | Hipótesis | Base | Qué la confirmaría | Confianza |
|---|---|---|---|---|
| H1 | Zabbix 5 corre en AKS | Nombre `zabbix-server-service-lb` y diagrama | Ver el despliegue en el clúster (solo lectura) | Media |
| H2 | Kapacitor envía los datos trapper de `proxy-0` | Plantillas y claves `Kapacitor*`; Kapacitor en `aks-pro` | Configuración de Kapacitor o flujos de red | Media |
| H3 | Un script local de cada host CDN envía los trappers de `CDN Template Linux` | Items `condition_*` y comprobaciones de `/opt/zabbix_scripts` | Script en un host y flujos hacia el puerto 10051 | Media |
| H4 | Los trappers son una parte muy grande de los items (del orden de 450 mil) | Dos poblaciones medidas en muestras y NVPS bajo de `proxy-0` | Recuento por plantilla (items trapper × hosts) | Baja |
| H5 | Los hosts `*_timeseries` los crea una automatización | Nombres uniformes, 3.583 hosts | Propietario de `discover` u otra herramienta | Baja |
| H6 | Los 306 hosts sin proxy se monitorizan directo desde el servidor | Resta de totales | Filtro Monitored by = Server | Media |
| H7 | `cfg-cdn`, `cfg-gvp`, `mediaroom` y `gcloud` están retirados o caídos | Última comunicación | Confirmación del propietario | Media |
| H8 | Las 1.119 plantillas incluyen muchas duplicadas o de macros | 6 plantillas FS y plantillas gemelas de macros | Recuento por grupo de plantillas | Baja |
| H9 | Los scripts de los media types viven en el NFS de Azure Automation | Diagrama y media types de script | Contenido del NFS | Baja |
| H10 | Grafana Zeus e InfluxDB usan hoy la API de este Zabbix | Cuentas de API y diagrama | Data sources de Grafana y uso real | Baja |
| H11 | El servidor actual no tiene alta disponibilidad | Zabbix 5.0 no la tiene de forma nativa | Despliegue actual | Alta |

## 4. Lo que no se conoce

- Dónde corre hoy el servidor 5.0.42, con qué recursos, y versión, nivel, tamaño y retención de la base de datos Azure MySQL.
- Valores por segundo reales, colas, caches y carga del housekeeper.
- Número total de items trapper, y quién envía a cada familia.
- Cómo se despliegan los scripts de los hosts CDN y qué protocolo de envío usan.
- Por qué ruta llega cada proxy a Zabbix 5 y dónde corre cada uno.
- Criticidad de los servicios, RTO y RPO, y presupuesto.
- Si 8.0 es una versión de soporte prolongado: las páginas consultadas no lo indican.

## 5. Líneas de trabajo posibles, a grandes rasgos

Son hipótesis de trabajo, no decisiones. El detalle está en el plan v5.

- **Servidor 8.0 nuevo y separado de Zabbix 5**, con convivencia y migración por lotes de hosts. Motivos: salto de base de datos sin vuelta atrás y proxies 5.0 incompatibles.
- **Proxies gemelos v8**: un proxy solo informa a un servidor, así que cada proxy actual tendría un gemelo hacia el servidor nuevo y los hosts se pasarían por lotes.
- **Ubicación del servidor nuevo**, a decidir con los datos pendientes: máquinas virtuales con Azure MySQL, AKS dedicado o AKS compartido y aislado (con condiciones).
- **Trappers:** inventariar emisores por población y reapuntarlos junto con cada lote. En `proxy-0` serían pocos emisores centrales y en `proxy-madrid` uno por host.
- **Histórico:** no migrarlo; conservar Zabbix 5 aislado y de solo lectura un plazo, y archivar lo que exija auditoría.
- **Dimensionado** con valores por segundo medidos, no con el NVPS requerido.
- **Esfuerzo orientativo:** 89 a 206 persona-semanas, sin datos de productividad del equipo.
