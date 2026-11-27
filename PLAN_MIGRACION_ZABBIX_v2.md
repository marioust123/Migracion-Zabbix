# Plan de migración Zabbix 5.0.42 → 8.0 — v2 (borrador técnico condicionado)

> **Estado:** planificación. No se ha migrado nada y este documento **no autoriza operar sobre producción**. Producción se mantiene en lectura exclusiva. Documento interno: contiene nombres de proxies, cuentas de servicio y una URL de Grafana procedentes del dossier; no se incluyen credenciales ni datos personales.
>
> **Etiquetas:** **[CONFIRMADO]** dato facilitado o capturado · **[DERIVADO]** cálculo sobre datos confirmados · **[INDICIO]** nombre o muestra · **[HIPÓTESIS]** · **[PROPUESTA]** · **[PENDIENTE]** dato o decisión que falta.
>
> **Fuentes oficiales:** los datos de Zabbix 7.x/8.0 se contrastaron con la documentación oficial leyendo resúmenes de cada página (no el texto literal completo). Todo dato técnico de esas fuentes va marcado **[DOC]** y debe verificarse contra la página antes de fijar arquitectura o compras. Enlaces en la sección 18.

## 1. Resumen y estado

**Decisión de enfoque [PROPUESTA]:** Zabbix 8.0 nuevo e independiente en Azure, con migración por lotes de hosts y convivencia controlada. Es una preferencia de reducción de riesgo, no una prohibición del in-place. Entorno grande (7.559 hosts, ~994 mil items, ~1,07 M triggers) y servicios críticos de streaming.

**Lo que más condiciona el plan (por orden de impacto):**

1. **Dos proxies concentran el 81% de los hosts** (`zabbix-proxy-0` + `zabbix-proxy-madrid` = 6.144 de 7.559 [DERIVADO]). Un proxy reporta a un único servidor, así que las oleadas no pueden ser "por proxy completo": exigen **proxies gemelos v8** y mover hosts por lotes.
2. **Proxies 5.0 y 6.0 no son compatibles con servidor 8.0** [DOC]. Los 14 proxies deben reconstruirse o sustituirse antes de mover sus hosts.
3. **Trapper y remitentes invisibles:** 132 de 181 items de `gltrk01` son trapper [CONFIRMADO]. No cuentan en el NVPS requerido y sus remitentes no aparecen como configuración.
4. **Plano de control dividido:** 10 cuentas API (Grafana, StackStorm, UDo, discover, mantenimientos, etc.) deberán operar sobre dos servidores durante las oleadas.
5. **Faltan datos de capacidad:** motor y tamaño de la BD, NVPS real, colas y caches. Sin ellos no se puede dimensionar Azure.

**Decisiones abiertas:** ver sección 17 (D1–D10).

## 2. Inventario base

### 2.1 Cifras globales [CONFIRMADO]

| Métrica | Captura inicial | Captura 26/11/2026 |
|---|---:|---:|
| Hosts | 7.559 (7.311 habilitados, 248 deshabilitados) | 7.559 |
| Templates | 1.118 | 1.119 |
| Items | 994.188 (907.051 habilitados, 63.472 deshabilitados, 23.665 no soportados) | 994.139 |
| Triggers | 1.065.734 (976.480 habilitados, 89.254 deshabilitados) | 1.065.690 |
| Usuarios / grupos | 750 / 45 | 750 |
| NVPS requerido (estimado, no medido) | 2.265,22 | 2.264,01 |
| Proxies / Actions / Media types | 14 / 57 / 11 | no recontados |

Las sumas de habilitados + deshabilitados + no soportados cuadran con los totales. Servidor visible como `zabbix-server-service-lb:10051`; `-lb` **[HIPÓTESIS]** sugiere balanceador, no demuestra HA.

### 2.2 Cifras derivadas [DERIVADO]

| Dato | Valor |
|---|---|
| Items por host (media) | ~131 |
| Triggers por host (media) | ~141 (más triggers que items: hay varios umbrales por item) |
| Items no soportados | 2,38% del total (línea base para no empeorar tras la migración) |
| Hosts bajo proxy / hosts sin proxy | 7.253 / 306 **[HIPÓTESIS]** los 306 se monitorizan directamente desde el servidor |
| Hosts en `proxy-0` + `proxy-madrid` | 6.144 (81,3%) |
| Hosts en los cinco proxies `ob-*` (pe, cl, ar, co, br) | 617 |
| Hosts en `bob` + `bob-azure` | 372 |

### 2.3 Proxies [CONFIRMADO en capturas]

Los 14 son **activos** (el proxy inicia la conexión hacia el servidor). 12 usan PSK y 2 usan `NONE` (`zabbix-proxy-0`, `zabbix-proxy-gcloud`). Totales: 7.253 hosts, 932.343 items, NVPS requerido 2.261,64 (la suma cuadra con la tabla del dossier).

| Proxy | Hosts | Observación |
|---|---:|---|
| zabbix-proxy-0 | 3.583 | Sin cifrado. 335.725 items con solo 30,42 NVPS: investigar (trapper, intervalos largos, deshabilitados) |
| zabbix-proxy-madrid | 2.561 | ~1.240 NVPS requeridos, el mayor |
| zabbix-proxy-bob / bob-azure | 250 / 122 | |
| zabbix-proxy-ob-br / ob-co / ob-ar / ob-cl / ob-pe | 223 / 116 / 97 / 96 / 85 | |
| zabbix-proxy-azure | 83 | Ya está en Azure **[INDICIO]** (por el nombre) |
| zabbix-proxy-gcloud | 34 | Sin cifrado; última comunicación ~23 días |
| cfg-cdn / cfg-gvp / mediaroom | 1 / 1 / 1 | Última comunicación ~3,5 años / ~3,4 años / ~1,8 años |

**[PENDIENTE]** Confirmar con el propietario si `cfg-cdn`, `cfg-gvp`, `mediaroom` y `gcloud` están retirados, caídos o mantenidos a propósito. "Sin datos recientes" no equivale a "retirado".

## 3. Arquitectura destino en Azure

Todo lo que sigue es **[PROPUESTA]** condicionada a P2 (motor y tamaño de BD) y al NVPS real.

### 3.1 Alternativas

| Opción | Descripción | A favor | En contra |
|---|---|---|---|
| A. Servidor único + BD gestionada | Un servidor, uno o más frontends, base de datos como servicio PaaS | Menos operación | Sin HA de servidor; depende de funciones de la BD gestionada (ver extensiones) |
| B. HA nativo de Zabbix + BD con HA de zona | 2-3 nodos de servidor, frontends detrás de balanceador | Tolera caída de nodo; HA nativa existe desde Zabbix 6.0 **[HIPÓTESIS, verificar]** | Más complejo; el agente y los proxies deben conocer los nodos |
| C. VMs con BD autogestionada | Control total de motor, extensiones y particionado | Permite TimescaleDB Community u otras opciones de particionado; control de versión | Más carga operativa (backups, parches, HA) |

**[PENDIENTE]** Verificar si el servicio de BD gestionado elegido soporta la edición de TimescaleDB que se necesite (la página de requisitos indica Community Edition para compresión **[DOC]**). La elección entre A, B y C depende de P2, de la HA exigida (D5) y de las capacidades del equipo DBA.

### 3.2 Requisitos de Zabbix 8.0 relevantes [DOC, resumen de página]

| Componente | Requisito indicado |
|---|---|
| PHP (frontend) | 8.2.0 a 8.5.x; recomienda 8.3 o superior por CVEs críticos en versiones menores |
| Servidor web | Apache 2.4+ o Nginx 1.20+ |
| MySQL / Percona | 8.4.0 a 9.7.x (InnoDB) |
| MariaDB | 10.11 a 13.0.x (InnoDB; 13.0.x añadido en 8.0.1) |
| PostgreSQL | 15.0 a 18.x |
| TimescaleDB | 2.20.x a 2.32.x |
| Histórico alternativo (solo servidor) | Elasticsearch ≥ 8.0.0; ClickHouse 26.3 a 26.9 |
| SQLite (solo proxy) | 3.3.5 a 3.53.x |
| Aviso | Con MySQL en utf8mb3, convertir a utf8mb4 antes de actualizar se recomienda fuertemente |

**[PENDIENTE]** Estos rangos salen de un resumen; verificar los números literales. Las páginas consultadas **no afirman** que 8.0 sea LTS: el dossier lo da por hecho. Confirmar en la política de ciclo de vida de Zabbix antes de comprometer fechas de soporte.

### 3.3 Red y seguridad [PROPUESTA]

- **Proxies activos:** cada proxy necesita salida hacia el puerto 10051 del servidor en Azure. Con el entorno cerrado, esto es una regla de firewall o VPN por región. Los proxies gemelos se configuran con el nuevo servidor desde el inicio, sin cambios de DNS en el origen.
- **Conectividad:** VNet y subredes, VPN/ExpressRoute, DNS y certificados **[PENDIENTE]** (P12). Distinguir "cerrado" de "sin conectividad".
- **TLS PSK en todos los proxies nuevos** (corrige los 2 sin cifrado). Secretos en un vault; Zabbix 8.0 lista integración con vault como novedad **[DOC, no confirmada en las páginas leídas]**.
- **Origen:** Zabbix 5.0 está fuera de soporte; segmentar y limitar el acceso mientras exista.

### 3.4 Dimensionado

No se fijan tamaños de VM, disco ni BD: faltan datos. Entradas necesarias:

| Entrada | Estado |
|---|---|
| Valores/s reales y picos (`zabbix[wcache,values]`) | [PENDIENTE] |
| Items habilitados (907.051) y triggers (976.480) | [CONFIRMADO] |
| Retención de history y trends efectiva por item | [PENDIENTE] (solo muestra: history 1 a 3 meses, trends 7 días a 1 año) |
| Tamaño y crecimiento de la BD, índices, particionado | [PENDIENTE] |
| Colas, uso de caches, procesos busy, housekeeper | [PENDIENTE] |
| Items trapper y su volumen real | [PENDIENTE] |

**Método [PROPUESTA]:** dimensionar con valores/s medidos más margen de crecimiento, no con el NVPS requerido (2.264) ni con el número de items. Ejecutar una prueba de carga sintética en el laboratorio antes de cerrar tamaños.

## 4. Matriz de compatibilidad

### 4.1 Componentes [DOC]

| Componente | Estado frente a servidor 8.0 | Consecuencia |
|---|---|---|
| Proxy 5.0 / 6.0 | **No soportado** (sin datos ni configuración ni tareas) | Reconstruir/sustituir |
| Proxy 7.0 a 7.4 | **Desactualizado:** envía datos, no recibe configuración; admite comandos remotos y "Execute now" | No usar como destino |
| Proxy 8.0 | Compatible completo | Destino |
| Zabbix agent | Mínimo 1.6, máximo 8.0 | El agente 3.0.28 observado entra en el rango compatible por versión, pero está sin soporte; probar en L2/L6 |
| Zabbix agent 2 | Mínimo 4.4, máximo 8.0 | Compatible |
| Agentes pre-1.6 | No soportados en 8.0 | Inventariar |
| Protocolos trapper legados (texto plano, XML) | **Eliminados en 8.0** | Auditar remitentes propios |
| Importación de XML | Se admiten ficheros no anteriores a la versión 1.8 | Un export 5.0 es importable |
| Upgrade in-place | Las notas de 8.0 solo cubren 7.4 → 8.0; **no se afirma** si 5.0 → 8.0 directo está soportado | [PENDIENTE] verificar en el procedimiento de upgrade |

### 4.2 Cambios entre 5.0 y 8.0 relevantes para esta migración [DOC, resumen]

La columna "Aplica a" indica si afecta a la importación de configuración al servidor nuevo (**Config**), a integraciones y operación (**Integr.**) o solo a un upgrade de la BD (**In-place**). Cada fila requiere prueba en laboratorio.

| Versión | Cambio | Aplica a | Acción |
|---|---|---|---|
| 5.2 | Screens → dashboards en el upgrade de BD; elementos que no caben pueden descartarse | In-place / Config | 5.4: la importación de screens de versiones anteriores ya no es posible. Inventariar screens y recrear como dashboards |
| 5.4 | Sintaxis unificada de expresiones en triggers e items calculados | Config | Probar importación de templates 5.0 y revisar triggers resultantes |
| 5.4 | Applications → tags `Application:<nombre>`; aplicaciones sin items se descartan | Config | Probar con `CDN Template Backup Local` (tiene la application `tid-cdn-backup`) |
| 5.4 | Cambia el protocolo servidor-proxy | Config | Otra razón por la que proxies 5.0 no sirven |
| 5.4 | Scripts de acción pasan a scripts globales; value maps copiados a cada template/host; disponibilidad de host pasa a interfaces | Config | Verificar actions con scripts y value maps |
| 5.4 | PSK identity/value pasan a solo escritura | Integr. | Los PSK no se podrán leer: regenerar o custodiar fuera de Zabbix |
| 6.0 | Servicios: dependencias por trigger sustituidas por tags (`ServiceLink`, `SLA`) | Config | [PENDIENTE] ¿hay servicios/SLA configurados? |
| 6.0 | Log de auditoría reemplazado; no se conservan registros antiguos | Operación | Decidir si se archiva el audit de Zabbix 5 |
| 6.0 | PCRE2: algunas regex requieren cambios | Config | Probar regexps globales y de LLD |
| 6.0 | Macros posicionales `$1-$9` en nombres de item eliminadas | Config | Buscar en nombres de item |
| 6.2 | Template groups separados de host groups | Config | Los grupos solo de templates pasan a template groups; verificar importación |
| 6.2 | Se abandona MD5 para contraseñas | In-place | Irrelevante si los usuarios se recrean |
| 6.4 | `ConfigFrequency` deprecado; `ProxyConfigFrequency` nuevo; heartbeat sender eliminado | Proxies | Reescribir `zabbix_proxy.conf` |
| 6.4 | `RefreshActiveChecks` baja de 120 s a 5 s | Capacidad | Efecto sobre carga de proxies y servidor |
| 7.0 | Proxies pasan a objeto `proxy` en la API | Proxies | Automatizar con el nuevo objeto |
| 7.0 | Los passive checks usan protocolo JSON con fallback a texto plano para agentes viejos | Agentes | Probar con agentes antiguos |
| 7.0 | Escape de barras invertidas en parámetros de funciones de trigger; parámetros largos pueden superar 255 caracteres | In-place / Config | Revisar triggers con parámetros string largos |
| 7.2 | **El parámetro `auth` de la API se elimina** (deprecado desde 6.4) | Integr. | Los 10 clientes API deben usar API token o cabecera Bearer |
| 7.2 | Items sin pollers configurados pasan a no soportados | Config | Revisar `StartPollers` y similares |
| 7.4 | Migra `config` a `settings`; permisos de media propios | In-place / Integr. | Revisar permisos de media de usuarios |
| 8.0 | Plantillas y media types HTTPS verifican TLS por defecto (`{$HTTP.TLS.VERIFY}`) | Integr. | Probar webhooks de PagerDuty con la cadena de certificados de Azure |
| 8.0 | Macros eliminadas: `{ACK.*}`, `{HOSTNAME<1-9>}`, `{IPADDRESS<1-9>}`, `{PROFILE.*}`, `{TRIGGER.COMMENT}`, `{TRIGGER.KEY}`, `{STATUS}`, `{USER.ALIAS}` | Integr. | Buscar en plantillas de mensaje de actions y media types |
| 8.0 | JavaScript de preprocesamiento: prototipos integrados de solo lectura | Config / Integr. | Revisar webhooks y preprocesamiento |
| 8.0 | Acceso a la API desactivado por defecto para instalaciones y roles nuevos; allow-list vacía deniega todo | Integr. | Crear roles con API explícita |
| 8.0 | Métodos removidos: `host.massupdate`, `hostgroup.massupdate`, `template.massupdate`, `templategroup.massupdate`, métodos de `hostinterface` | Integr. | Revisar scripts de Grafana, StackStorm, discover, mantenimientos |
| 8.0 | `zabbix[proxy,*]` y `zabbix[proxy group,*]` no soportados en hosts monitorizados por proxy | Config | Buscar en templates |
| 8.0 | PHP mínimo sube a 8.2.0 | Plataforma | Ver 3.2 |

**[PENDIENTE]** No se leyeron las notas de la 5.0 base ni las páginas "API changes" de cada versión intermedia. Verificar si hay cambios de `user.login` o de tokens que afecten a las cuentas API.

## 5. Catálogo de mecanismos de migración por objeto

Según la documentación de export/import [DOC]: se exportan templates, hosts, mapas, media types, imágenes, dashboards y expresiones regulares; host groups y template groups **solo por API**. **No se exportan** las entidades heredadas de templates vinculados ni las creadas por LLD. No consta que se exporten usuarios, actions, scripts, mantenimientos ni proxies.

| Objeto | Mecanismo [PROPUESTA] | Riesgo / comprobación |
|---|---|---|
| Host groups y template groups | API (`hostgroup`, `templategroup`) | Crear antes que templates y hosts |
| Macros globales | API | Los secretos no se leen: reponer desde el vault |
| Templates (1.119) | Export XML 5.0 → import en laboratorio, por lotes | Triage por tipo (oficial, modificado, propio). No importar los 1.119 a la vez |
| Templates oficiales | Preferir equivalente 8.0 y reaplicar solo personalizaciones necesarias | Comparar con la versión oficial |
| Items, triggers, LLD, value maps | Incluidos en el export de template o host | Dependencias de trigger se guardan por nombre; triggers de igual nombre con dependencias cruzadas no se importan |
| Entidades creadas por LLD | No se exportan; se vuelven a descubrir | Verificar que el LLD reproduce las mismas entidades |
| Hosts | Export/import por lotes | [PENDIENTE] ¿el export incluye la asignación de proxy? Si no, asignar por API |
| Proxies | API (objeto `proxy`) | Crear en 8.0 con PSK; dominio de red en 3.3 |
| Media types (11) | Export/import | Revisar tokens y claves en parámetros; sanear antes de salir de producción |
| Actions (57) | API (`action.get` → transformación → `action.create`) | Las condiciones referencian IDs de grupos, templates y tags: remapear con la tabla de IDs. Crear **inactivas** |
| Usuarios (750), grupos (45), roles | API | Las contraseñas no se pueden leer: LDAP/SAML (D8) o reseteo |
| Media de usuario (p. ej. el usuario `Admin` de PagerDuty) | API | Contiene destinos o claves de integración |
| Scripts globales | API | Revisar ejecución remota y permisos |
| Mantenimientos | API | Referencian hosts y grupos; los gestiona `zabbix.api.gestion_mantenimientos_hosts` |
| Dashboards y mapas | Export/import | Screens 5.0 no se importan (sección 4.2) |
| Servicios / SLA | Diseño nuevo si existen | [PENDIENTE] inventario |
| Autoregistro y discovery de red | API | [PENDIENTE] inventario; riesgo de hosts duplicados |
| Histórico | No migra por export | Ver sección 15 |

**Tabla de correspondencia de IDs [PROPUESTA]:** mantener `nombre técnico`, UUID (cuando exista), `hostid`, `itemid`, `triggerid` e ID de grupo, origen y destino. Es la base para remapear actions, Grafana, CMDB y mantenimientos.

## 6. Proxies: patrón de proxy gemelo

**[PROPUESTA]** Para cada proxy origen se despliega un **gemelo 8.0** con acceso de red equivalente a sus hosts.

1. Crear el gemelo (PSK, salida a 10051, capacidad) y asociarlo en Zabbix 8.0.
2. Importar un lote de hosts a 8.0 asignándolos al gemelo, con actions desactivadas.
3. Reapuntar ese lote en los agentes y dispositivos (ver sección 7.2). El proxy origen sigue sirviendo a Zabbix 5.
4. Validar y aplicar go/no-go (sección 14).
5. Desactivar el lote en Zabbix 5 (no borrar) durante el periodo de reversión.

Proxies sin tráfico (cfg-cdn, cfg-gvp, mediaroom, gcloud): decidir tras confirmar con propietarios; pueden evitar gemelo.

**Propuesta de oleadas [PROPUESTA, condicionada a criticidad (D4) y a la conectividad]:**

| Oleada | Alcance orientativo | Hosts aprox. |
|---|---|---:|
| 0 (piloto) | Lote de baja criticidad, candidato `zabbix-proxy-azure` por cercanía al destino **[HIPÓTESIS]** | 83 (o un subconjunto) |
| 1 | Proxies regionales `ob-*` | 617 |
| 2 | `bob` y `bob-azure` | 372 |
| 3 | Hosts sin proxy (monitorizados desde el servidor) | 306 **[HIPÓTESIS]** |
| 4 | `zabbix-proxy-madrid`, por lotes | 2.561 |
| 5 | `zabbix-proxy-0`, por lotes | 3.583 |
| 6 | Lotes críticos de streaming (CDN, GVP, Kafka, Redis, etc.), con propietarios | Transversal |

Los lotes críticos se reservan para el final dentro de cada proxy.

## 7. Convivencia, alertas y plano de control

### 7.1 Alertas y automatizaciones

- **Actions de producción inactivas en Zabbix 8** hasta el corte del lote. Pruebas solo a un canal aislado (PagerDuty de pruebas, correo de prueba).
- **StackStorm:** inventariar la operación de cada action. Hay indicio de acciones que reinician servicios (Kafka, Redis, ZooKeeper, Elasticsearch, Jenkins) **[HIPÓTESIS]**: nunca activar en 8.0 sin revisión y en el momento del corte.
- Para cada lote, el apagado de las actions de Zabbix 5 y el encendido de las de Zabbix 8 se hace como un único paso del runbook, con un responsable.
- Comparar problemas abiertos entre ambos servidores para el lote (paridad), no solo alertas.

### 7.2 Reapuntado de agentes, traps y senders

- **Agentes pasivos:** añadir la IP del gemelo en `Server=`. **Agentes activos:** añadir el gemelo en `ServerActive=` **[PENDIENTE]** confirmar en la documentación del agente la sintaxis para varios servidores independientes.
- Evitar el doble polling prolongado: **mover, no duplicar**. La ventana de doble monitorización es corta y acotada. Controlar checks con efectos secundarios (`system.run`, external checks, scripts).
- **Trapper:** los items trapper tienen el campo "Allowed hosts" con las IPs de los remitentes; el export de templates y hosts puede darlas sin capturar tráfico **[PROPUESTA, verificar]**. Complementar con registros de firewall o de red en 10051 (requiere autorización).
- **SNMP traps y syslog:** el mecanismo habitual (receptor de traps que escribe a fichero que lee un item) no está confirmado en este entorno **[HIPÓTESIS]**. Definir si el receptor reenvía a ambos servidores durante la convivencia.
- **Autoregistro y discovery:** inventariar. Un agente activo reapuntado puede crear un host duplicado en Zabbix 8 si el nombre no coincide.

### 7.3 Plano de control dividido

Mientras existan hosts en ambos servidores, cada cliente de la API (Grafana, StackStorm, UDo, `discover`, `gestion_mantenimientos_hosts`, Dataminer, InfluxDB) debe saber qué servidor posee cada host.

**[PROPUESTA]** Mantener un registro `host → servidor propietario` (fuente de verdad única, actualizado en cada lote) y hacer que esos clientes lo consulten o consulten ambos servidores. Hasta definirlo, las herramientas que **modifican** configuración (`discover`, mantenimientos) no se apuntan a Zabbix 8.

## 8. Integraciones y API

| Integración | Evidencia | Qué comprobar |
|---|---|---|
| PagerDuty (7 media types webhook) | [CONFIRMADO] habilitados | Verificación TLS por defecto en 8.0, macros eliminadas, JS de preprocesamiento, claves en el vault |
| `Email`, `history_allTags`, `history_piv_allTags`, `StackStorm` | [CONFIRMADO] habilitados | Scripts: ruta, permisos, dependencias |
| Grafana (`zeus.service-insights.com`) | [INDICIO] | [PENDIENTE] Data Sources; no se confirmó que sea este Zabbix. No afirmar uso de `hostid`/`itemid` |
| Cuentas API (10) | [CONFIRMADO] existen; [INDICIO] su uso | Migrar a API token o Bearer; mínimo privilegio; varias son Super Admin (incluida la de Grafana) |
| UDo, Dataminer, InfluxDB, CMDB/ITSM, SNMP traps, syslog, Teams/Slack | [INDICIO] | Responsables y endpoints [PENDIENTE] |

**Cambios de API a probar [DOC]:** `auth` eliminado en 7.2; acceso a la API desactivado por defecto en roles nuevos de 8.0; métodos removidos (sección 4.2). Mantener clientes en una matriz de prueba (cliente, versión de librería, métodos usados, resultado).

## 9. Usuarios y autenticación

- 750 usuarios y 45 grupos. LDAP configurado (puerto 389, `sAMAccountName`) pero **desmarcado**; SAML sin configurar [CONFIRMADO]. Los usuarios parecen locales.
- Las contraseñas no pueden extraerse por API. **Decisión D8:** a) LDAP/SAML en Zabbix 8 (recomendado como propuesta; evita gestionar contraseñas) o b) reseteo masivo. No verificar LDAP en producción.
- Mapear grupos y permisos de host/template a roles y grupos de 8.0. Los conteos por grupo no son usuarios únicos.
- Las cuentas de servicio pasan a **API tokens** con rol de mínimo privilegio y fecha de caducidad.

## 10. Trapper, traps y syslog

Sección separada por ser el riesgo oculto mayor: cualquier remitente que no se reapunte envía a un servidor que ya no recibe, y no hay alerta en Zabbix.

1. Obtener remitentes por "Allowed hosts" de items trapper y por registros de red.
2. Clasificar: `zabbix_sender` oficial, scripts propios (protocolo legado, eliminado en 8.0), dispositivos.
3. Decidir por remitente: reapuntar, enviar a ambos o retirar.
4. Verificar en el lote que cada item trapper recibe datos en 8.0 (criterio de go/no-go).

`proxy-0`: 335.725 items con 30,42 NVPS requerido sugiere trapper o intervalos largos **[HIPÓTESIS]**; analizar por tipo de item antes de planificar su oleada.

## 11. Plan de pruebas

| Nivel | Prueba | Criterio |
|---|---|---|
| L0 | Verificar literalmente las fuentes de la sección 18 | Sin discrepancias con este documento |
| L1 | Laboratorio aislado 8.0 con datos de prueba | Instalación, backup y restore funcionan |
| L2 | Importar el template ya exportado `CDN Template Backup Local` y un conjunto pequeño de hosts | Application → tag, trigger y macro correctos; `system.run` bloqueado por defecto hasta permitirlo |
| L3 | Ensayo de upgrade sobre un **clon saneado** de la BD de Zabbix 5 (no sustituye a L2) | Lista de incompatibilidades y tiempos |
| L4 | Notificaciones a canal aislado: Email, PagerDuty (por cada media type), StackStorm en laboratorio | Entrega y recovery verificados, sin efectos en producción |
| L5 | Carga sintética hasta el NVPS real más margen | Colas y caches dentro de umbral |
| L6 | Proxy gemelo con un lote pequeño | Datos, TLS PSK y reconexión correctos |
| L7 | Clientes API (10) contra 8.0 | Todos autentican y operan |
| L8 | Restore de BD y recuperación del servidor | RTO medido (D5) |
| L9 | Reversión de un lote | Ruta original restaurada y cobertura verificada |

Casos específicos: macros eliminadas en plantillas de mensaje, webhooks con TLS, preprocesamiento JS, triggers con dependencias por nombre, LLD, `system.run`, item sin pollers.

## 12. RACI por rol

R = ejecuta, A = responsable final, C = consultado, I = informado.

| Actividad | Sponsor / PMO | Arquitecto Zabbix | Admin Zabbix | DBA | Red y seguridad | Cloud Azure | Propietarios de servicio | Equipos de integración | NOC / Operación |
|---|---|---|---|---|---|---|---|---|---|
| Gobernanza, alcance, cambio | A | R | C | C | C | C | C | C | I |
| Inventario y capacidad | I | A | R | R | C | I | C | C | I |
| Arquitectura Azure y red | I | A | C | C | R | R | I | I | I |
| Laboratorio y compatibilidad | I | A | R | C | C | R | I | C | I |
| Migración de configuración | I | A | R | C | I | I | C | C | I |
| Proxies gemelos | I | A | R | I | R | R | C | I | C |
| Integraciones y API | I | A | C | I | C | I | C | R | C |
| Usuarios y autenticación | I | A | R | I | C | I | I | C | I |
| Piloto y oleadas | C | A | R | C | C | C | R | C | R |
| Go/no-go y rollback | A | R | R | C | C | C | R | C | R |
| Histórico y retirada | A | R | R | R | C | C | C | I | I |

Roles, no personas. Quién ocupa cada rol y quién aprueba go/no-go, firewall y retirada es **[PENDIENTE]** (D1).

## 13. Estimaciones y cronograma orientativo 2027

### 13.1 Esfuerzo

**[PROPUESTA — juicio de orden de magnitud, sin datos de productividad del equipo. No usar para presupuesto.]** Recalcular al cerrar P2, P6, P7 y D4. Unidad: persona-semana.

| Bloque | Rango | Factor que más lo mueve |
|---|---:|---|
| Gobernanza y alcance | 3–6 | Nº de aprobadores |
| Inventario y capacidad | 6–12 | Acceso a datos (API, DBA) |
| Arquitectura Azure, red y seguridad | 6–12 | Opción A/B/C y firewalls |
| Laboratorio y compatibilidad | 8–16 | Hallazgos de L2/L3 |
| Migración de configuración | 16–40 | Proporción de templates propios (de 1.119) |
| Proxies gemelos | 6–14 | Nº real de proxies vivos |
| Integraciones y API | 10–24 | 10 cuentas API, 11 media types, 57 actions |
| Piloto | 4–8 | Conectividad disponible |
| Oleadas | 20–50 | Criticidad y ventanas |
| Estabilización, runbooks, formación | 6–12 | Rotación del equipo |
| Histórico y retirada | 4–12 | Decisión D6 |
| **Total [DERIVADO]** | **89–206** | |

### 13.2 Cronograma

**[PROPUESTA]** Sin fechas comprometidas; 2027 es horizonte orientativo y puede deslizar si el equipo, la conectividad o el inventario no están disponibles.

| Periodo | Hitos |
|---|---|
| T1 | Gobernanza, inventario y capacidad, arquitectura, inicio del laboratorio |
| T2 | Laboratorio validado, proxies gemelos y conectividad, piloto |
| T3 | Oleadas 1 a 3 y comienzo de la 4 |
| T4 | Oleadas 4 a 6, estabilización, decisión de histórico y retirada |

### 13.3 Gates y camino crítico

| Gate | Condición |
|---|---|
| G0 | Gobernanza y RACI aprobados |
| G1 | Datos de BD y capacidad cerrados (P2, NVPS real) |
| G2 | Arquitectura y red aprobadas |
| G3 | Laboratorio validado (L1 a L3) |
| G4 | Proxies gemelos listos y conectividad abierta para el piloto |
| G5 | Piloto aceptado |
| G6… | Un gate go/no-go por oleada |
| G-final | Retirada autorizada |

**Camino crítico:** inventario de BD y capacidad → arquitectura y red → laboratorio y compatibilidad → proxies gemelos y conectividad → piloto → oleadas → retirada. Las integraciones y templates de cada oleada se terminan antes de ella.

## 14. Runbooks de cutover y rollback por lote

**Ningún paso se ejecuta sin runbook aprobado, ventana y autorización.** Plantilla **[PROPUESTA]**.

### 14.1 Precondiciones

- Lote y dependencias definidos; propietario de servicio y responsable de la decisión asignados.
- Gemelo operativo, conectividad y TLS PSK probados; configuración importada y revisada; actions de 8.0 inactivas.
- Backups verificados; canal de comunicación abierto con el NOC.

### 14.2 Cutover

1. Importar o activar el lote en 8.0 (actions inactivas).
2. Reapuntar agentes, remitentes trapper y dispositivos del lote.
3. Observar la ventana de validación (orientativa, v1: no críticos 48-72 h, medios 3-5 días, críticos 7 días o más; ajustar al ciclo de cada monitorización).
4. Aplicar los criterios GO. Si procede, cambiar actions: apagar las de 5, encender las de 8 (un solo paso, un responsable).
5. Registrar el lote en el registro `host → servidor propietario` y en la tabla de IDs.

### 14.3 Criterios go/no-go medibles [PROPUESTA]

Los umbrales numéricos marcados X se fijan tras la línea base del lote.

| Criterio GO | Medida |
|---|---|
| Datos recibidos | Items soportados del lote ≥ línea base en Zabbix 5 (baseline global de no soportados: 2,38%) |
| Latencia | Retraso de datos ≤ X s; colas del proxy gemelo dentro de umbral |
| Paridad de triggers | Problemas abiertos en 8.0 equivalentes a los de 5.0 para el lote (diferencias explicadas) |
| Notificaciones | Prueba a canal aislado correcta, con recovery |
| Trapper | Cada item trapper del lote recibe valores en 8.0 |
| Integraciones | Clientes API del lote verificados |
| Recursos | Margen de BD y servidor ≥ X% |
| Responsable | Propietario del servicio conforme |

**NO-GO:** pérdida o retraso de datos, triggers críticos sin evaluar, duplicación de incidencias o de automatizaciones, reversión no probada, ausencia de responsable.

### 14.4 Rollback por lote

1. Restaurar la ruta original de agentes, remitentes y dispositivos.
2. Reactivar las actions del origen y apagar las de 8.0.
3. Verificar cobertura y problemas; cerrar el cambio.

**Ventana de reversión:** Zabbix 5 conserva el lote deshabilitado hasta el fin del periodo de validación. **[PENDIENTE]** definir su duración y el RTO de reversión (D5).

## 15. Estrategia de histórico

| Opción | Descripción | A favor | En contra |
|---|---|---|---|
| a | Migrar el histórico a 8.0 | Todo en un sitio | Complejo y costoso; la herramienta no la cubre el export |
| b | Conservar Zabbix 5 aislado y de solo lectura durante un plazo | Simple; desacopla la migración | Sistema sin soporte vivo: requiere controles compensatorios y fecha de retirada |
| c | Exportar o archivar a un repositorio consultable | Permite retirar Zabbix 5 | Hay que definir qué consultas se mantienen |

**[PROPUESTA]** b con plazo y aislamiento, más c para lo que exija auditoría, y desacoplar la configuración del histórico. Decidir tras conocer la retención real (P2) y los requisitos de auditoría (D6). ClickHouse como almacén de histórico de 8.0 existe **[DOC]**, pero se trata como **[HIPÓTESIS]** a evaluar: no se asume.

## 16. Riesgos

| Riesgo | Evidencia | Control |
|---|---|---|
| Proxies concentrados | `proxy-0` y `proxy-madrid`: 81% de hosts | Gemelos y oleadas por lotes |
| Proxies 5.0 incompatibles | [DOC] | Gemelos antes de mover hosts |
| Trapper no detectado | 132 de 181 items en `gltrk01` | Sección 10 |
| Protocolos trapper legados | [DOC] eliminados en 8.0 | Auditar remitentes propios |
| Plano de control dividido | 10 cuentas API | Registro de propietario (7.3) |
| Alertas y tickets duplicados | PagerDuty, 57 actions | Actions inactivas hasta el corte |
| Automatizaciones peligrosas | StackStorm [HIPÓTESIS] | Revisar y desactivar en laboratorio |
| Cambios de API y macros | `auth` eliminado, macros removidas | Matriz de clientes (L7) |
| TLS de webhooks | Verificación por defecto en 8.0 | Prueba L4 |
| Usuarios locales | 750 internos, LDAP desmarcado | D8 |
| Agentes muy antiguos | 3.0.28 en un host | Censo de `agent.version` |
| Rendimiento | ~994 mil items, ~1,07 M triggers | Medir NVPS real; prueba L5 |
| Pérdida de histórico | BD y retención desconocidas | Sección 15 |
| Falso rollback | Convivencia | Runbook probado (L9) |
| Origen sin soporte | Zabbix 5.0 | Aislamiento y plan de retirada |
| Streaming crítico | Sin matriz de criticidad | Oleadas por impacto y ventanas |
| Fecha de 8.0 / LTS no confirmada | Páginas leídas no lo indican | Verificar el ciclo de vida |

## 17. Información faltante y decisiones abiertas

### 17.1 Información priorizada

| # | Dato | Responsable (rol) | Desbloquea |
|---|---|---|---|
| 1 | Motor y versión de BD, tamaño, crecimiento, particionado, backup y restore (P2) | DBA | Arquitectura y dimensionado |
| 2 | NVPS real, colas, caches, procesos busy, housekeeper; en el host "Zabbix server" si tiene su template de autovigilancia | Admin Zabbix | Dimensionado |
| 3 | Proxies vivos, versión, SO y red por región | Admin Zabbix, Red | Gemelos y oleadas |
| 4 | Remitentes trapper, traps y syslog | Admin Zabbix, Red | Sección 10 |
| 5 | Retención real de history y trends | DBA, Admin Zabbix | Dimensionado e histórico |
| 6 | Censo de templates (propios, oficiales modificados), LLD, screens, mapas, dashboards, servicios, mantenimientos, macros secretas, scripts globales, autoregistro y discovery | Admin Zabbix | Migración de configuración |
| 7 | Censo de `agent.version` y SO | Admin Zabbix | Compatibilidad de agentes |
| 8 | Inventario de integraciones y propietarios (PagerDuty, StackStorm, UDo, Grafana, Dataminer, InfluxDB) | Equipos de integración | Sección 8 |
| 9 | Matriz de criticidad, SLA y ventanas | Propietarios de servicio | Orden de oleadas |
| 10 | Topología Azure, red, conectividad, presupuesto, laboratorio | Cloud Azure, Red | G2, G4 |

Para 2 y 6 puede bastar la lectura del frontend sin usar la API.

### 17.2 Decisiones abiertas

| ID | Decisión | Depende de |
|---|---|---|
| D1 | Equipo, roles y aprobador de go/no-go, cambios de firewall y retirada | Gobernanza |
| D2 | Confirmar side-by-side frente a in-place tras L3 | Resultados del laboratorio |
| D3 | Opción de arquitectura A, B o C | P2, D5 |
| D4 | Criticidad y orden de oleadas | Matriz de criticidad |
| D5 | RTO, RPO y HA exigidos | Negocio |
| D6 | Política y plazo de histórico | Auditoría |
| D7 | Destino de proxies sin tráfico | Propietarios |
| D8 | LDAP/SAML frente a reseteo masivo de usuarios | Seguridad |
| D9 | Modelo del registro `host → servidor propietario` | Equipos de integración |
| D10 | Uso de proxy groups o HA de proxies en 8.0 | Arquitectura |

## 18. Fuentes oficiales a contrastar

- [Compatibilidad de versiones 8.0](https://www.zabbix.com/documentation/8.0/en/manual/appendix/compatibility)
- [Requisitos de instalación 8.0](https://www.zabbix.com/documentation/8.0/en/manual/installation/requirements)
- [Notas de actualización de 8.0](https://www.zabbix.com/documentation/8.0/en/manual/installation/upgrade_notes)
- [Cambios de API 7.4 → 8.0](https://www.zabbix.com/documentation/8.0/en/manual/api/changes)
- [Exportación e importación 8.0](https://www.zabbix.com/documentation/8.0/en/manual/xml_export_import)
- [API 8.0](https://www.zabbix.com/documentation/8.0/en/manual/api)
- Notas intermedias: [5.2](https://www.zabbix.com/documentation/5.2/en/manual/installation/upgrade_notes_520), [5.4](https://www.zabbix.com/documentation/5.4/en/manual/installation/upgrade_notes_540), [6.0](https://www.zabbix.com/documentation/6.0/en/manual/installation/upgrade_notes_600), [6.2](https://www.zabbix.com/documentation/6.2/en/manual/installation/upgrade_notes_620), [6.4](https://www.zabbix.com/documentation/6.4/en/manual/installation/upgrade_notes_640), [7.0](https://www.zabbix.com/documentation/7.0/en/manual/installation/upgrade_notes_700), [7.2](https://www.zabbix.com/documentation/7.2/en/manual/installation/upgrade_notes_720), [7.4](https://www.zabbix.com/documentation/7.4/en/manual/installation/upgrade_notes_740)
- [Zabbix 5.0: información del sistema](https://www.zabbix.com/documentation/5.0/en/manual/web_interface/frontend_sections/reports/status_of_zabbix)

**No verificado en esta versión del documento:** designación LTS de 8.0 y fechas de soporte; si el upgrade directo 5.0 → 8.0 está soportado; páginas "API changes" de las versiones intermedias; sintaxis exacta de `Server`/`ServerActive` con varios servidores; si el export de hosts incluye la asignación de proxy; si los secretos de macros se exportan; soporte de TimescaleDB Community en el servicio de BD gestionado elegido.
