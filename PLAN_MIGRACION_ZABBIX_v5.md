# Plan de migración Zabbix 5.0.42 → 8.0 — v5 (borrador técnico: matriz de decisión de arquitectura y trappers redimensionados)

> **Estado:** planificación. No se ha migrado nada y este documento **no autoriza operar sobre producción**. Producción se mantiene en lectura exclusiva. Documento interno: describe la arquitectura de Azure, nombres de proxies, cuentas de servicio y una URL de Grafana. No incluye credenciales, datos personales ni direcciones IP públicas.
>
> **Etiquetas:** **[CONFIRMADO]** dato facilitado o capturado · **[DIAGRAMA]** leído en el diagrama de arquitectura `gvp-tools-prod-001` facilitado por el usuario (no verificado en Azure) · **[DERIVADO]** cálculo sobre datos confirmados · **[DOC]** documentación oficial de Zabbix, leída por resumen de página · **[WEB]** documentación de Azure o repositorios de terceros, leída por resultado de búsqueda · **[INDICIO]** nombre o muestra · **[HIPÓTESIS]** · **[PROPUESTA]** · **[SUPUESTO]** decisión o criterio asumido a petición, a confirmar · **[PENDIENTE]** dato o decisión que falta.
>
> Todo dato marcado [DOC] o [WEB] debe verificarse contra la página original antes de fijar arquitectura o compras (sección 18).

## 1. Resumen y estado

**Decisión de enfoque [PROPUESTA]:** Zabbix 8.0 nuevo e independiente en Azure, con migración por lotes de hosts y convivencia controlada. Es una preferencia de reducción de riesgo, no una prohibición del in-place. Entorno grande **[DERIVADO]** (7.559 hosts, ~994 mil items, ~1,07 M triggers) y servicios críticos de streaming.

**Lo que más condiciona el plan (por orden de impacto):**

1. **Dos proxies concentran el 81% de los hosts** (`zabbix-proxy-0` + `zabbix-proxy-madrid` = 6.144 de 7.559 [DERIVADO]). Un proxy reporta a un único servidor: las oleadas no pueden ser "por proxy completo" y exigen **proxies gemelos v8** y mover hosts por lotes.
2. **Proxies 5.0 y 6.0 no son compatibles con servidor 8.0** [DOC]. Los 14 proxies deben reconstruirse o sustituirse antes de mover sus hosts.
3. **Trappers y remitentes: dominan `proxy-0` y buena parte de `proxy-madrid`, y los remitentes no están todos localizados.** Los items trapper no cuentan en el NVPS requerido y sus remitentes no aparecen como configuración, así que pueden quedar sin reapuntar. En la muestra CDN: 8 de 66 items en `CDN Template Tracker` y 0 en `GlobalTracker` ni `GLOBAL Template CDN Tracker` (10.1). `gltrk01` tiene 132 de 181 trapper [CONFIRMADO], casi todos de `CDN Template Linux`, una plantilla genérica de condiciones (`linux.mon_fs`, `linux.process`, `linux.port`) que probablemente envía un script local de cada host (10.2). Esa plantilla está vinculada a unos 910 hosts (12% del total [DERIVADO]), 871 de ellos en `proxy-madrid`, y su campo "Allowed hosts" está vacío: los remitentes no se deducen de la configuración. Si cada host se parece a `gltrk01`, serían del orden de 120 mil items trapper, ~12% de los items **[HIPÓTESIS]**. `zabbix-proxy-0` (3.583 hosts) parece una población de hosts `*_timeseries` alimentados por Kapacitor, también casi todo trapper, con emisores probablemente centrales (10.6).
4. **Plano de control dividido:** 10 cuentas API deberán operar sobre dos servidores durante las oleadas.
5. **Red de entrada frágil:** los dos firewalls se conmutan a mano por DNS externo y el NSG tiene reglas abiertas [DIAGRAMA]. Zabbix 8 no debe heredar ninguna de las dos cosas.
6. **Dependencia circular probable:** si Zabbix 5 corre en el mismo AKS que monitoriza **[HIPÓTESIS]**, una caída del clúster tumba también la monitorización.
7. **Faltan datos de capacidad.** Ahora una parte se puede leer en Azure sin tocar Zabbix (sección 3.3).

**Decisiones abiertas:** sección 17 (D1–D14).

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

Las sumas de habilitados + deshabilitados + no soportados cuadran con los totales.

### 2.2 Cifras derivadas [DERIVADO]

| Dato | Valor |
|---|---|
| Items por host (media) | ~131 |
| Triggers por host (media) | ~141 (más triggers que items: varios umbrales por item) |
| Items no soportados | 2,38% del total (línea base para no empeorar tras la migración) |
| Hosts bajo proxy / hosts sin proxy | 7.253 / 306 **[HIPÓTESIS]** los 306 se monitorizan directamente desde el servidor |
| Hosts en `proxy-0` + `proxy-madrid` | 6.144 (81,3%) |
| Hosts en los cinco proxies `ob-*` (pe, cl, ar, co, br) | 617 |
| Hosts en `bob` + `bob-azure` | 372 |

### 2.3 Proxies [CONFIRMADO en capturas]

Los 14 son **activos** (el proxy inicia la conexión hacia el servidor). 12 usan PSK y 2 usan `NONE` (`zabbix-proxy-0`, `zabbix-proxy-gcloud`). Totales: 7.253 hosts, 932.343 items, NVPS requerido 2.261,64.

| Proxy | Hosts | Observación |
|---|---:|---|
| zabbix-proxy-0 | 3.583 (47,4% [DERIVADO]) | Sin cifrado. 335.725 items con solo 30,42 NVPS: intervalo medio equivalente ≈ 3 h si todos fueran periódicos [DERIVADO]. Coherente con casi todo trapper: en la muestra son hosts `*_timeseries` alimentados por Kapacitor (10.6) |
| zabbix-proxy-madrid | 2.561 | ~1.240 NVPS requeridos, el mayor |
| zabbix-proxy-bob / bob-azure | 250 / 122 | `bob` coincide con el sitio BOB del diagrama **[INDICIO]**; `bob-azure` probablemente corre en Azure por el nombre **[INDICIO]** |
| zabbix-proxy-ob-br / ob-co / ob-ar / ob-cl / ob-pe | 223 / 116 / 97 / 96 / 85 | |
| zabbix-proxy-azure | 83 | Probablemente en Azure por el nombre **[INDICIO]** |
| zabbix-proxy-gcloud | 34 | Sin cifrado; última comunicación ~23 días |
| cfg-cdn / cfg-gvp / mediaroom | 1 / 1 / 1 | Última comunicación ~3,5 años / ~3,4 años / ~1,8 años |

La lista de Hosts filtrada por `zabbix-proxy-0` y `zabbix-proxy-madrid` devuelve 6.312 hosts (02/12/2026), 168 más que los 6.144 de esta tabla [CONFIRMADO]. Causa sin determinar: altas posteriores o recuento distinto.

**[PENDIENTE]** Confirmar con el propietario si `cfg-cdn`, `cfg-gvp`, `mediaroom` y `gcloud` están retirados, caídos o mantenidos a propósito. "Sin datos recientes" no equivale a "retirado". Tampoco se sabe dónde corre cada proxy hoy (VM, Kubernetes, sitio remoto) ni por qué ruta llega a Zabbix 5.

### 2.4 Arquitectura actual según el diagrama `gvp-tools-prod-001` [DIAGRAMA]

| Zona | Elementos | Relevancia para Zabbix |
|---|---|---|
| Suscripción / grupo | `gvp-tools-prod-001` | Candidata a alojar Zabbix 8, o no (D11) |
| Red | VNet `logstreaming-pro-vnet0`; subredes: Firewalls, `subnet0 /21` (VMs KDAF + UDO y clústeres AKS), Kafka, kafkaflink; NSG común con 57 reglas, varias abiertas a `*` | Espacio de direcciones y reglas heredadas |
| Entrada | Dos firewalls (`logstreamingfw` F2s y `logstreamingfw-bk` F4s) con conmutación manual por DNS externo (hosting privado fuera de Azure); Admin IT por SSH solo a través de "Hopper" (VM de salto, ACL de VPN); usuarios por HTTPS (Web, APIs, Grafana, Kibana, Superset); sitios (BOB, SC…) con Log Agents por TCP hacia el firewall de respaldo; IP pública del API de AKS | Ruta de proxies, usuarios y API hacia Zabbix 8 |
| AKS `logstreaming-aks-pro` | 22 pools, 59 nodos; Elasticsearch ATLAS y QOE/Calicux, InfluxDB (punteado), Vector, Kapacitor, Telegraf, Telemetry/APM; 73 discos, 143 TB | Posible sede actual de Zabbix 5 **[HIPÓTESIS]**; plataforma monitorizada |
| AKS `logstreaming-aks-pro-002` | ~40-51 pools, ~109 nodos; Flink con KEDA/HPA, DolphinScheduler, Airflow, StarRocks | Plataforma monitorizada |
| AKS `logstreaming-aks-pro-003` | Detenido; 2 pools, reservado para Kafka | No disponible para Zabbix |
| Kafka | LOGSTREAMING 19×D8s_v5 + 3×D4s_v4; QOE/Calicux 4×D8s_v5; KafkaFlink 4×D8s_v5 (30 VMs [DERIVADO]) | Plataforma monitorizada |
| Observability Platform TOOLS | Grafana Zeus, **Zabbix**, Kibana ATLAS y Calicux, Superset, Bolt, Bolt Revolution, UDO-TT, KDAF | Zabbix convive con otras herramientas |
| VMs KDAF + UDO | "Herramienta de sondas y gestión de incidentes", RHEL7/RHEL8, operativa + contingencia (`kdaf-pro-group`) | Agentes RHEL7; UDo (`zabbix.api.udo`) |
| UDO-TT | `udo-tt.com`, hosting independiente; resuelve DNS y entra por el firewall de respaldo, no por el principal | La API de Zabbix 8 debe ser alcanzable por esa ruta |
| Servicios | Storage Accounts, ACR (Basic), Entra ID global GVP, Azure Automation (runbooks, NFS compartido, Zabbix MySQL DB), **Azure MySQL** (Zabbix MySQL DB) | BD actual, imágenes, identidad, mantenimiento |

Cifras derivadas: ~168 nodos AKS (59 + ~109) más 30 VMs Kafka. **[PENDIENTE]** cuántos de ellos son hosts de Zabbix.

### 2.5 Hipótesis de la v2 revisadas

| Tema | v2 | v3 |
|---|---|---|
| Motor de BD | Pendiente | Azure MySQL [DIAGRAMA]. Versión, nivel, HA, tamaño y retención de backups [PENDIENTE] |
| `zabbix-server-service-lb` | Balanceador o VIP (hipótesis) | Probable Service LoadBalancer de Kubernetes, servidor 5.0.42 en AKS **[HIPÓTESIS]**; comprobar en el clúster en solo lectura. No acredita HA |
| HA | Sin evidencia | Sin evidencia. Zabbix 5.0 no tiene HA nativa; un pod que se reinicia no es HA del servidor |
| Destino | VMs en entorno cerrado | La ubicación real en Azure está por decidir (D11) |
| Scripts de media types | Sin ubicación | Posible NFS compartido de Azure Automation **[HIPÓTESIS]**; los scripts `history_allTags`, `history_piv_allTags` y `StackStorm` no viajan con el export |
| Grafana | No confirmado que use este Zabbix | Grafana Zeus aparece junto a Zabbix en Observability Platform TOOLS [DIAGRAMA]: refuerza el indicio, sin confirmarlo |
| InfluxDB | Cuenta `zabbixApiMetricsInfluxDB` | InfluxDB aparece punteado en AKS [DIAGRAMA]: puede estar en transición; ¿el exportador sigue activo? **[HIPÓTESIS]** |

### 2.6 Muestra: familia CDN (44 hosts) [CONFIRMADO en capturas]

Es una muestra pequeña (0,6% de los 7.559 hosts [DERIVADO]); sirve para ver patrones, no para extrapolar.

- **Hosts:** los 44 vinculados a `CDN Template Backup Local`. Todos en `zabbix-proxy-madrid`, habilitados, agente pasivo (10050), sin cifrado de agente, direcciones privadas 10.26.x.x. Unos 10.400 items (~235 por host) [DERIVADO].

| Función (etiqueta `FUNCION`) | Hosts | Items por host |
|---|---:|---|
| Tracker (incluye `gltrk01`, `gltrk02` y `gltrk-bk01`, con plantilla `GlobalTracker`) | 27 | 264–281 (24 hosts); 180–181 (los 3 `gltrk*`) |
| Topology | 4 | 180 |
| TLD | 4 | 182–190 |
| CDN Manager | 3 | 185–194 |
| PDNSMGR | 3 | 197–206 |
| Portal BE | 3 | 186–195 |

- **Alcance mayor que 44:** `CDN Template Tracker` y `GLOBAL Template CDN Tracker` están vinculadas a 52 hosts cada una, más que los Tracker vistos en los 44. Hay hosts Tracker fuera de ese grupo **[DERIVADO]**; cuántos y en qué proxy es [PENDIENTE]. Más aún: `CDN Template Linux` está vinculada a 908 hosts (10.2).
- **Plantillas `GLOBAL Template FS ...`:** hay 6 [CONFIRMADO]. Por los nombres, 5 son de `/var/lib` (una por función: Trackers, CDN Manager, PDNSMGR, Topology, TLD) y 1 de `/opt/p2pcdn/db` (Global Trackers) [INDICIO]. La duplicación por función existe, pero explica 6 de 1.119 plantillas.
- **Plantillas gemelas de macros:** cada plantilla funcional parece tener otra `... Macros` en el grupo `Templates CDN Macros` (ejemplo capturado: `CDN Template GlobalTracker Macros`, versión 1.0 del 05/06/2017). Parte de las 1.119 plantillas son de macros: contar las del grupo [PENDIENTE]. Son de 2017: revisar si arrastran elementos obsoletos.
- **Etiquetas:** los `gltrk*` llevan `FUNCION: Tracker`, aunque su plantilla es `GlobalTracker`.
- **Red del gemelo de `proxy-madrid`:** estos hosts exigen alcance a varias subredes 10.26.x.x; los 44 agentes tendrían que añadir el gemelo en `Server=` (sin PSK que trasladar, pero también sin cifrado).

## 3. Arquitectura destino en Azure

Todo lo que sigue es **[PROPUESTA]**, condicionada a D11, D12 y a los datos de capacidad.

### 3.1 Principios

- **Independencia del plano de monitorización:** Zabbix 8 no depende de los clústeres, Kafka ni Elasticsearch que vigila.
- **No heredar:** ni las reglas abiertas del NSG ni la conmutación manual de firewalls.
- **Mínimo impacto sobre producción:** cambios de red por petición explícita y reversibles.
- **Resiliencia por diseño, no solo por HA:** búfer de los proxies, reinicio automático, BD con redundancia de zona y vigilancia externa (3.7).

### 3.2 Dónde corre el servidor

| Opción | Descripción | A favor | En contra |
|---|---|---|---|
| A. VMs dedicadas + Azure MySQL nuevo | Servidor y frontend en VMs, subred propia | Independiente de AKS; operación simple; encaja con MySQL | Gestión de sistema operativo y parches |
| ~~B. VMs + HA nativo + MySQL con alta disponibilidad de zona~~ **[SUPUESTO]** fuera del conjunto activo; reserva si D5 exige RTO muy bajo | 2-3 nodos de servidor, frontends tras balanceador | Tolera la caída de un nodo; la HA nativa existe desde 6.0 **[HIPÓTESIS, verificar]** | Más complejo; proxies y agentes deben conocer los nodos |
| C. AKS dedicado (clúster o pool aislado) + Azure MySQL | Mismo modelo de despliegue que hoy, si Zabbix 5 corre en AKS **[HIPÓTESIS]** | Continuidad operativa. Zabbix publica imágenes oficiales para MySQL (`zabbix-server-mysql`, `zabbix-web-nginx-mysql`) [DOC] | Los charts de Helm encontrados no encajan: el oficial parece orientado a proxy y agente, y el comunitario con HA solo soporta PostgreSQL/TimescaleDB [WEB]. Habría que escribir los manifiestos con las imágenes. Coste de un clúster adicional |
| D. Reutilizar `aks-pro` o `aks-pro-002`, aislado | Pool de nodos propio con taints y cuotas, namespace aparte | Lo más barato y rápido | Dependencia circular: si cae el clúster, cae la monitorización de lo que falla. Solo viable con condiciones: vigilancia externa (D14) y recursos reservados. `aks-pro-003` está detenido y reservado para Kafka |

**Recomendación provisional [PROPUESTA]:** si el dato 3 confirma que Zabbix 5 corre en AKS y el equipo opera AKS, **C** (o **D** con condiciones si el presupuesto bloquea C). Si no, **A**. B queda como reserva si D5 exige un RTO muy bajo. Criterios y reglas de decisión en 3.9. Decisión D3.

### 3.3 Base de datos

- **Azure MySQL flexible** admite MySQL 5.7, 8.0 y 8.4 (8.4 en disponibilidad general). El upgrade 8.0 → 8.4 es in-place, 5.7 → 8.4 directo no existe y no hay downgrade [WEB, verificar].
- **Zabbix 8.0 exige MySQL 8.4.0 a 9.7.x** [DOC]. Zabbix 5.0 admite como máximo MySQL 8.0 [DOC, notas 5.4], así que la BD actual es de 8.0 o inferior **[DERIVADO]**. Un upgrade in-place de Zabbix obligaría a subir antes la BD de versión mayor, sin vuelta atrás. Eso refuerza el side-by-side.
- **BD destino:** servidor Azure MySQL nuevo, 8.4 o superior, con `utf8mb4` y `utf8mb4_bin` desde el inicio (recomendación de las notas de 8.0 [DOC]). Si el binlog está activo, puede hacer falta el parámetro `log_bin_trust_function_creators` durante la instalación [DOC, notas 6.x y 7.4].
- **Histórico:** con MySQL no hay TimescaleDB. Definir partición o ajuste del housekeeper **[PENDIENTE]**. ClickHouse como almacén de histórico de 8.0 existe [DOC]; se trata como **[HIPÓTESIS]** a evaluar.
- **Cambiar de motor (D12):** es posible a PostgreSQL con TimescaleDB, porque el histórico no se migra. Se pierde la continuidad con el servicio MySQL conocido. Verificar la edición de TimescaleDB que ofrezca el servicio gestionado.
- **Lectura en solo lectura en Azure:** versión, nivel, almacenamiento, backups y HA de la BD actual en el portal, y CPU, IOPS, conexiones y almacenamiento en Azure Monitor. Cubre parte de P2 sin tocar Zabbix. Requiere acceso de lectura a ese recurso.
- **Clon para L3:** un restore a un servidor nuevo desde backup de Azure MySQL produce el "clon saneado" del ensayo de upgrade sin tocar producción. Requiere autorización, red aislada y sanear PSK, tokens y destinos de media antes de usarlo.

### 3.4 Requisitos de Zabbix 8.0 relevantes [DOC, resumen de página]

| Componente | Requisito indicado |
|---|---|
| PHP (frontend) | 8.2.0 a 8.5.x; recomienda 8.3 o superior por CVEs críticos en versiones menores |
| Servidor web | Apache 2.4+ o Nginx 1.20+ |
| MySQL / Percona | 8.4.0 a 9.7.x (InnoDB) |
| MariaDB | 10.11 a 13.0.x (InnoDB; 13.0.x añadido en 8.0.1) |
| PostgreSQL | 15.0 a 18.x |
| TimescaleDB | 2.20.x a 2.32.x (solo con PostgreSQL) |
| Histórico alternativo (solo servidor) | Elasticsearch ≥ 8.0.0; ClickHouse 26.3 a 26.9 |
| SQLite (solo proxy) | 3.3.5 a 3.53.x |
| Aviso | Con MySQL en utf8mb3, convertir a utf8mb4 antes de actualizar se recomienda fuertemente |

**[PENDIENTE]** Estos rangos salen de un resumen; verificar los números literales. Las páginas consultadas **no afirman** que 8.0 sea LTS: el dossier lo da por hecho. Confirmar en la política de ciclo de vida de Zabbix antes de comprometer fechas de soporte.

### 3.5 Red y seguridad

- **Subred:** `subnet0 /21` aloja VMs y clústeres AKS. Con el modelo de red de Azure CNI los pods consumen direcciones de la subred **[HIPÓTESIS]**. Comprobar direcciones libres. Recomendación: subred propia para Zabbix 8, o una VNet aparte con peering.
- **Entrada de proxies:** no se sabe si hoy llegan a Zabbix 5 por los firewalls (Internet, TCP) o por VPN **[PENDIENTE]**. En cualquier caso, 10051 hacia Zabbix 8 pasa por reglas explícitas, con origen limitado a los proxies.
- **Conmutación manual de firewalls por DNS externo:** cualquier flujo que cruce los firewalls queda ligado a ella. El tráfico proxy → servidor no debería depender de una conmutación manual. Alternativa: ruta privada o endpoint propio con DNS de TTL bajo. Probarlo (L10).
- **NSG:** no replicar las reglas abiertas a `*`. Reglas mínimas: proxies → 10051; frontend por 443 desde rangos definidos; administración solo por Hopper.
- **UDo:** entra por el firewall de respaldo. El endpoint de la API de Zabbix 8 que consuma UDo y las notificaciones salientes hacia UDo deben contemplar esa ruta.
- **Identidad:** Entra ID global de GVP. Zabbix tiene guía oficial de SAML con Entra ID, soporta aprovisionamiento JIT y exige enviar los grupos por nombre, no por ID [WEB]. SCIM es opcional. Ver D8.
- **Salida a Internet:** los webhooks de PagerDuty salen a Internet y 8.0 verifica TLS por defecto [DOC]. Reglas de salida y cadena de certificados a probar (L11).
- **Imágenes:** si se usan contenedores, espejar las imágenes oficiales en el ACR [PROPUESTA].
- **Secretos:** vault (no aparece uno en el diagrama). TLS PSK en todos los proxies nuevos, lo que corrige los 2 sin cifrado.
- **Origen:** Zabbix 5.0 está fuera de soporte; segmentar y limitar el acceso mientras exista.

### 3.6 Dimensionado

No se fijan tamaños de VM, disco ni BD: faltan datos. Entradas necesarias:

| Entrada | Estado |
|---|---|
| Valores/s reales y picos (`zabbix[wcache,values]`) | [PENDIENTE]. Imprescindible: los trappers (del orden de 450 mil items entre `proxy-0` y los hosts CDN Linux de madrid **[HIPÓTESIS]**) no cuentan en el NVPS requerido de 2.264 |
| Items habilitados (907.051) y triggers (976.480) | [CONFIRMADO] |
| Retención de history y trends efectiva por item | [PENDIENTE] (solo muestra: history 1 a 3 meses, trends 7 días a 1 año) |
| Tamaño y crecimiento de la BD, índices, particionado | [PENDIENTE]; leíble en el portal de Azure (3.3) |
| Colas, uso de caches, procesos busy, housekeeper | [PENDIENTE] |
| Recursos que hoy ocupa el servidor 5.0.42 (requests y límites del pod, si está en AKS) | [PENDIENTE]; referencia, no dimensionado |
| Items trapper y su volumen real | [PENDIENTE]; muestra CDN en 10.1; recuento global en 10.4 |

**Método [PROPUESTA]:** dimensionar con valores/s medidos más margen de crecimiento, no con el NVPS requerido (2.264) ni con el número de items. Ejecutar una prueba de carga sintética en el laboratorio antes de cerrar tamaños (L5).


## 4. Matriz de compatibilidad

### 4.1 Componentes [DOC]

| Componente | Estado frente a servidor 8.0 | Consecuencia |
|---|---|---|
| Proxy 5.0 / 6.0 | **No soportado** (sin datos ni configuración ni tareas) | Reconstruir/sustituir |
| Proxy 7.0 a 7.4 | **Desactualizado:** envía datos, no recibe configuración; admite comandos remotos y "Execute now" | No usar como destino |
| Proxy 8.0 | Compatible completo | Destino |
| Zabbix agent | Mínimo 1.6, máximo 8.0 | El agente 3.0.28 observado entra en el rango compatible, pero está sin soporte; probar en L2/L6 |
| Zabbix agent 2 | Mínimo 4.4, máximo 8.0 | Compatible |
| Agentes pre-1.6 | No soportados en 8.0 | Inventariar |
| Hosts RHEL7 (VMs KDAF + UDO [DIAGRAMA]) | Los agentes instalados siguen siendo compatibles por rango de versión | **[PENDIENTE]** si existen paquetes de agente 8.0 para RHEL7; no es requisito conservar la versión actual |
| Protocolos trapper legados (texto plano, XML) | **Eliminados en 8.0** | Auditar remitentes propios |
| Importación de XML | Se admiten ficheros no anteriores a la versión 1.8 | Un export 5.0 es importable |
| Plantillas Kubernetes antiguas | Deprecadas en 8.0 | Revisar si se usan para monitorizar AKS **[HIPÓTESIS]** |
| Base de datos | MySQL ≥ 8.4.0 (8.0) | Ver 3.3 |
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
| 6.4 | MySQL por debajo de 8.0.30 deja de soportarse | In-place / Plataforma | Confirmar la versión actual de la BD |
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
| 8.0 | PHP mínimo sube a 8.2.0; MySQL mínimo 8.4.0 | Plataforma | Ver 3.3 y 3.4 |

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
| Proxies | API (objeto `proxy`) | Crear en 8.0 con PSK; red en 3.5 |
| Media types (11) | Export/import | Revisar tokens y claves en parámetros; sanear antes de salir de producción |
| Scripts de media types (`history_allTags`, `history_piv_allTags`, `StackStorm`) | Copia de ficheros a la ruta de scripts del servidor nuevo | No viajan con el export. Posible ubicación en NFS compartido **[HIPÓTESIS]**. Verificar ruta, permisos y dependencias |
| Actions (57) | API (`action.get` → transformación → `action.create`) | Las condiciones referencian IDs de grupos, templates y tags: remapear con la tabla de IDs. Crear **inactivas** |
| Usuarios (750), grupos (45), roles | API | Las contraseñas no se pueden leer: SAML con Entra ID, LDAP o reseteo (D8) |
| Media de usuario (p. ej. el usuario `Admin` de PagerDuty) | API | Contiene destinos o claves de integración |
| Scripts globales | API | Revisar ejecución remota y permisos |
| Mantenimientos | API | Referencian hosts y grupos; los gestiona `zabbix.api.gestion_mantenimientos_hosts` |
| Dashboards y mapas | Export/import | Screens 5.0 no se importan (sección 4.2) |
| Servicios / SLA | Diseño nuevo si existen | [PENDIENTE] inventario |
| Autoregistro y discovery de red | API | [PENDIENTE] inventario; riesgo de hosts duplicados |
| Mantenimiento de la BD (runbooks de Azure Automation) | Recrear para el servidor nuevo | **[PENDIENTE]** qué hacen hoy los runbooks (¿backup, particiones, limpieza?) |
| Exportador a InfluxDB (`zabbixApiMetricsInfluxDB`) | Reapuntar o retirar | **[PENDIENTE]** ¿sigue activo? InfluxDB aparece punteado |
| Histórico | No migra por export | Ver sección 15 |

**Tabla de correspondencia de IDs [PROPUESTA]:** mantener `nombre técnico`, UUID (cuando exista), `hostid`, `itemid`, `triggerid` e ID de grupo, origen y destino. Es la base para remapear actions, Grafana, CMDB y mantenimientos.

## 6. Proxies: patrón de proxy gemelo

**[PROPUESTA]** Para cada proxy origen se despliega un **gemelo 8.0** con acceso de red equivalente a sus hosts.

1. Crear el gemelo (PSK, salida a 10051, capacidad) y asociarlo en Zabbix 8.0.
2. Importar un lote de hosts a 8.0 asignándolos al gemelo, con actions desactivadas.
3. Reapuntar ese lote en los agentes y dispositivos (ver sección 7.2). El proxy origen sigue sirviendo a Zabbix 5.
4. Validar y aplicar go/no-go (sección 14).
5. Desactivar el lote en Zabbix 5 (no borrar) durante el periodo de reversión.

**Dónde corre cada gemelo:** donde corre hoy el proxy que sustituye, para conservar el alcance de red a sus hosts. Los de Azure pueden tener ruta privada hacia Zabbix 8 si comparten red o peering. Los de sitios remotos entran por las rutas de la sección 3.5. **[PENDIENTE]** dónde corre cada uno hoy.

Proxies sin tráfico (`cfg-cdn`, `cfg-gvp`, `mediaroom`, `gcloud`): decidir tras confirmar con propietarios; pueden evitar gemelo.

**Propuesta de oleadas [PROPUESTA, condicionada a criticidad (D4) y a la conectividad]:**

| Oleada | Alcance orientativo | Hosts aprox. |
|---|---|---:|
| 0 (piloto) | Lote de baja criticidad, candidato `zabbix-proxy-azure` por cercanía de red al destino **[HIPÓTESIS]** | 83 (o un subconjunto) |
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
- **StackStorm:** inventariar la operación de cada action. Hay indicio de acciones que reinician servicios (Kafka, Redis, ZooKeeper, Elasticsearch, Jenkins) **[HIPÓTESIS]**: nunca activar en 8.0 sin revisión y en el momento del corte. No aparece en el diagrama: ubicación **[PENDIENTE]**.
- Para cada lote, el apagado de las actions de Zabbix 5 y el encendido de las de Zabbix 8 se hace como un único paso del runbook, con un responsable.
- Comparar problemas abiertos entre ambos servidores para el lote (paridad), no solo alertas.

### 7.2 Reapuntado de agentes, traps y senders

- **Agentes pasivos:** añadir la IP del gemelo en `Server=`. **Agentes activos:** añadir el gemelo en `ServerActive=` **[PENDIENTE]** confirmar en la documentación del agente la sintaxis para varios servidores independientes.
- Evitar el doble polling prolongado: **mover, no duplicar**. La ventana de doble monitorización es corta y acotada. Controlar checks con efectos secundarios (`system.run`, external checks, scripts).
- **Trapper:** "Allowed hosts" puede dar las IPs de los remitentes, pero está vacío en `CDN Template Linux` (908 hosts) y en un item de `CDN Template KapacitorSD` [CONFIRMADO]. Obtener los remitentes de los registros de red en 10051 (requiere autorización) y de la configuración de los scripts locales. El reapuntado se hace junto con el movimiento de cada host (10.5).
- **SNMP traps y syslog:** el mecanismo habitual (receptor de traps que escribe a fichero que lee un item) no está confirmado en este entorno **[HIPÓTESIS]**. Definir si el receptor reenvía a ambos servidores durante la convivencia.
- **Autoregistro y discovery:** inventariar. Un agente activo reapuntado puede crear un host duplicado en Zabbix 8 si el nombre no coincide.


## 8. Integraciones y API

| Integración | Evidencia | Qué comprobar |
|---|---|---|
| PagerDuty (7 media types webhook) | [CONFIRMADO] habilitados | Verificación TLS por defecto en 8.0, macros eliminadas, JS de preprocesamiento, claves en el vault, salida a Internet desde Azure |
| `Email`, `history_allTags`, `history_piv_allTags`, `StackStorm` | [CONFIRMADO] habilitados | Scripts: ruta (posible NFS), permisos, dependencias |
| Grafana Zeus (`zeus.service-insights.com`) | [DIAGRAMA] aparece junto a Zabbix en TOOLS; [INDICIO] de uso | [PENDIENTE] Data Sources. No afirmar uso de `hostid`/`itemid` |
| UDo / KDAF (`zabbix.api.udo`) | [DIAGRAMA] VMs RHEL7/RHEL8 y `udo-tt.com` por el firewall de respaldo | Ruta de red, método de autenticación, qué escribe en Zabbix |
| Cuentas API (10) | [CONFIRMADO] existen; [INDICIO] su uso | Migrar a API token o Bearer; mínimo privilegio; varias son Super Admin (incluida la de Grafana) |
| Exportador a InfluxDB | [INDICIO] cuenta `zabbixApiMetricsInfluxDB`; InfluxDB punteado [DIAGRAMA] | ¿Sigue activo? ¿Quién consume los datos? |
| Dataminer, CMDB/ITSM, SNMP traps, syslog, Teams/Slack | [INDICIO] | Responsables y endpoints [PENDIENTE] |

**Cambios de API a probar [DOC]:** `auth` eliminado en 7.2; acceso a la API desactivado por defecto en roles nuevos de 8.0; métodos removidos (sección 4.2). Mantener clientes en una matriz de prueba (cliente, versión de librería, métodos usados, resultado).

## 9. Usuarios y autenticación

- 750 usuarios y 45 grupos. LDAP configurado (puerto 389, `sAMAccountName`) pero **desmarcado**; SAML sin configurar [CONFIRMADO]. Los usuarios parecen locales.
- Las contraseñas no pueden extraerse por API. **Decisión D8:**
  - **a) SAML con Entra ID (propuesta preferente):** Entra ID global de GVP existe [DIAGRAMA]; Zabbix documenta la integración y el aprovisionamiento JIT [WEB]. Los usuarios se crean al primer acceso y no hace falta migrar contraseñas. Los grupos deben enviarse por nombre.
  - **b) LDAP,** si el directorio es el origen de identidad.
  - **c) Reseteo masivo** de contraseñas locales.
- Mapear grupos y permisos de host/template a roles y grupos de 8.0. Los conteos por grupo no son usuarios únicos.
- Las cuentas de servicio pasan a **API tokens** con rol de mínimo privilegio y fecha de caducidad.
- No verificar LDAP ni Entra ID contra producción.

## 10. Trapper, traps y syslog

**Riesgo por dimensionar [PROPUESTA de tratamiento].** Un remitente trapper que no se reapunta envía a un servidor que ya no recibe, y Zabbix no avisa. Lo que no se sabe todavía es cuántos hay. La v4 lo extrapolaba a todo el entorno a partir de un solo host; los datos de la muestra no lo respaldan. La unidad de análisis es la **plantilla**, no el host: los hosts de una misma función comparten plantillas.

### 10.1 Muestra de la familia CDN [CONFIRMADO en capturas]

| Plantilla | Hosts | Items | Trapper | Observación |
|---|---:|---:|---|---|
| `CDN Template Tracker` | 52 | 66 | 8 (12%); 4 habilitados y 4 deshabilitados | Claves `Tracker.mon_check_pr_or_status[...]` (5: habilitadas liveproxies, origins, proxies y vodproxies; deshabilitada vsppproxies) y `Tracker.mon_check_ep_wc_status[...]` (3, todas deshabilitadas: api, endpoints, webcaches). History 7 d. "Allowed hosts" [PENDIENTE] |
| `GLOBAL Template CDN Tracker` | 52 | 16 | 0 | |
| `CDN Template GlobalTracker` | 3 (`gltrk*`) | no recogido | 0 | Las macros viven en una plantilla aparte |

- Si los 52 hosts heredan la plantilla, `CDN Template Tracker` aporta 416 definiciones trapper, 208 habilitadas [DERIVADO]. Es un volumen pequeño frente a ~907 mil items habilitados.
- Los nombres de las claves (`mon_check_*`) y de los items (`condition_mon_check_*`) sugieren un script de comprobación que envía el resultado. Quién envía y desde dónde se sabrá con "Allowed hosts" [PENDIENTE].
- Cuatro de los ocho trappers están deshabilitados: antes de reapuntar nada, confirmar si se retiran.

### 10.2 `gltrk01`: 132 trappers, origen localizado en `CDN Template Linux`

- **Confirmado en la UI (01/12/2026):** el filtro Tipo = Zabbix trapper en los Items de `gltrk01` devuelve 132 de 181 [CONFIRMADO], como indicaba el dossier (41 pasivos, 3 activos).
- **Origen [CONFIRMADO en la primera página, 50 de 132]:** 49 de los 50 items vistos vienen de `CDN Template Linux`. El otro, `condition_/var/lib`, no lleva prefijo de plantilla: está definido en el propio host. Quedan 82 items por ver (páginas 2 y 3).
- **Qué son:** items `condition_*` con claves `linux.mon_fs[<sistema de ficheros>]` (aplicación `mon_fs`), `linux.process[<ruta del proceso>]` (`mon_proc`) y `linux.port[<puerto>:<tcp|udp>]` (`mon_port`). History 5 d y sin intervalo. Todos habilitados salvo `linux.port[443:tcp]`. Cubren procesos de roles muy distintos (`mysqld`, `redis`, `elasticsearch`, `influxdb`, `slapd`, `postfix`, `celery`, binarios de `p2pcdn`): parece una plantilla "todo en uno" aplicada a cualquier host CDN, no solo a los `gltrk*`.
- **Quién envía [HIPÓTESIS]:** los items `condition_*` evalúan una condición y la registran. Lo más probable es que un script local de cada host (hay items de existencia de `/opt/zabbix_scripts/scripts/...`) calcule el estado y lo envíe con `zabbix_sender` o con un cliente propio. Entonces **el remitente es cada host**, y reapuntar significa cambiar la configuración de ese script en cada host, no un único emisor central.
- **Estado de los datos:** "Latest data" de `gltrk01` muestra 169 de 181 items con valores del 01/12/2026, así que esos trappers están vivos **[CONFIRMADO, captura parcial]**.
- **Alcance medido [CONFIRMADO en captura de Templates]:** `CDN Template Linux` está vinculada a **908 hosts** (150 items, 110 triggers, 14 aplicaciones, 1 regla de descubrimiento). `CDN Template Linux Agent` está en 905, `CDN Template Linux HTTP` en 168 y `CDN Template Linux HTTPS` en 628. Son el 12% de los 7.559 hosts [DERIVADO] y unas 20 veces más que los 44 de la muestra CDN. Si cada host se parece a `gltrk01` (132 trapper), serían del orden de 120 mil items trapper, ~12% de los 994 mil **[HIPÓTESIS, cota de referencia]**.
- **"Allowed hosts" vacío [CONFIRMADO]:** en `linux.mon_fs[/]` el campo está en blanco, así que cualquier origen puede enviar. La configuración no revela los remitentes: hay que obtenerlos de los flujos de red hacia 10051 o de la configuración del script en los hosts. El tipo de información es Text.
- **Todos con proxy [CONFIRMADO, 02/12/2026]:** la lista de Hosts con plantilla `CDN Template Linux` y Monitored by = Proxy (sin elegir proxy) devuelve 910 hosts, frente a los 908 de la columna Hosts de Templates. Casi todos cuelgan de algún proxy, ninguno parece directo al servidor. La diferencia de 2 puede deberse a hosts que heredan la plantilla a través de otra, o a altas posteriores **[HIPÓTESIS]**.
- **Reparto por proxy [CONFIRMADO, 02/12/2026]:** 871 hosts en `zabbix-proxy-madrid` y 0 en `zabbix-proxy-0`. Los otros 39 (910 − 871 [DERIVADO]) están en otros proxies, sin identificar. Los 871 son ~34% de los 2.561 hosts de `proxy-madrid` [DERIVADO] y, con ~130 trapper cada uno, serían del orden de 115 mil items trapper concentrados en un solo proxy **[HIPÓTESIS]**.
- **Pendiente:** a quién envían los scripts (servidor o proxy); cómo se despliegan los scripts en los hosts; qué protocolo usan.
- **Riesgo técnico [DOC, verificar]:** si los scripts usan el protocolo legado de texto plano o XML, dejan de funcionar con el servidor 8.0, y habría que revisar y redistribuir los scripts. Comprobar en un host qué usa el envío, con autorización **[PENDIENTE]**.

### 10.3 Dónde puede pesar de verdad

| Población | Dato | Estado |
|---|---|---|
| Hosts con `CDN Template Linux` | 910 hosts (12%): 871 en `proxy-madrid`, 0 en `proxy-0`, 39 en otros; ~130 trapper por host si se parecen a `gltrk01` | Alcance y reparto medidos (10.2). Remitentes y despliegue [PENDIENTE] |
| Familia CDN (44 hosts; 52 con plantilla Tracker) | `CDN Template Tracker`: 8 de 66 trapper | Muestra (10.1) |
| `zabbix-proxy-0` | 3.583 hosts (47,4%), 335.725 items, 30,42 NVPS: intervalo medio equivalente ≈ 3 h [DERIVADO] | Muestreado (10.6): hosts `*_timeseries` alimentados por Kapacitor; trapper en el 100% del host inspeccionado. No tiene hosts con `CDN Template Linux` (0) |
| 306 hosts sin proxy | **[HIPÓTESIS]** monitorizados desde el servidor | Sin muestrear |
| Resto de proxies | | Sin muestrear |

### 10.4 Método [PROPUESTA]

1. **Recuento por plantilla:** la pantalla de Items corta los resultados en 10.000 (con Tipo = Zabbix trapper y sin más filtros salen 200 páginas de 50, el 02/12/2026), así que no sirve como recuento global: es un mínimo de 10.000, no el total. Para cada plantilla con trappers, multiplicar los items trapper de la plantilla (cabe bajo el tope) por los hosts que la vinculan. Alternativas: filtrar por grupo de hosts para quedar por debajo del tope, o subir el límite de resultados (cambio de configuración, requiere autorización). Da el peso real sobre ~994 mil items.
2. **Por plantilla:** listar las plantillas con items trapper y cuántos hosts las vinculan. Alternativa: contar `TRAP` en el export XML de plantillas **[PROPUESTA, verificar el valor exacto]**, lo que exige autorización de lectura.
3. **Remitentes:** "Allowed hosts" está vacío en `CDN Template Linux`, así que no sirve para esa plantilla. Usar los flujos de red hacia 10051 (requiere autorización) y la configuración del script en una muestra de hosts.
4. **Vivos o muertos:** "Last check" en Latest data; un trapper sin datos desde hace meses se retira, no se reapunta.
5. **Clasificar:** `zabbix_sender` oficial, scripts propios (protocolo legado, eliminado en 8.0 [DOC]), dispositivos.
6. **Decidir** por remitente: reapuntar, enviar a ambos o retirar.
7. **Verificar** en cada lote que cada item trapper recibe datos en 8.0 (criterio de go/no-go).

**Separar flujos:** los Log Agents y métricas de los sitios (TCP hacia el firewall de respaldo) alimentan Kafka [DIAGRAMA] y no son tráfico de Zabbix. Confirmarlo para no incluirlos por error en el inventario de remitentes.

### 10.5 Impacto en el plan [PROPUESTA]

- **Reapuntado por lote:** cuando un host pasa a su proxy gemelo v8, su script de envío debe pasar al destino nuevo en la misma ventana. Si no, los ~130 items trapper del host dejan de recibir datos y Zabbix no avisa. Se añade al runbook de cada lote (sección 14) y se mantiene el criterio go/no-go "cada item trapper recibe valores en 8.0".
- **Concentración en madrid:** 871 de esos hosts están en `proxy-madrid`, así que el reapuntado de senders coincide con las oleadas del gemelo de madrid. Los 39 restantes están en otros proxies **[PENDIENTE]** identificarlos.
- **Despliegue:** hace falta un mecanismo para cambiar la configuración de los scripts en unos 908 hosts. Con gestión de configuración es un cambio controlado; sin ella, es trabajo manual de gran volumen **[PENDIENTE]**. Si los scripts envían a un nombre DNS reapuntable, el cambio sería central; si llevan la IP fija en cada host, no.
- **Estimación:** el paquete "remitentes y senders" pasa a ser de volumen alto. Revisar la sección 13 cuando se conozcan el mecanismo de despliegue y el destino de los envíos.

### 10.6 `zabbix-proxy-0`: hosts `*_timeseries` alimentados por Kapacitor

**Muestra:** dos páginas de la lista de hosts filtrada por `zabbix-proxy-0` (la 1 y la 35, unos 20 hosts visibles en cada captura) y los Items de un host (`hls-TE`) [CONFIRMADO en capturas]. Es una muestra pequeña de 3.583 hosts, aunque el patrón se repite en las dos páginas.

- **Hosts:** casi todos se llaman `<servidor>_timeseries`; algunos llevan nombre de servicio (`hls-TE`, `TELEANTIOQUIA-TCOLOMBIA`, `mailer-agent-production-*`, `top.partners.manager.*`). Ningún host de la muestra tiene disponibilidad de agente (ZBX) en verde salvo dos con `127.0.0.1` y otro con ZBX en rojo: no se consultan por agente. Las interfaces son `127.0.0.1` o IPs privadas, con puertos 10050, 10550 o 10051.
- **Plantillas:** familia Kapacitor: `CDN Template Kapacitor`, `CDN Template KapacitorSD`, `CDN Template Endpoint - Flux`, `CDN Template Endpoint StatutsService`, `GVP Template Kapacitor`, `GVP Template Kapacitor Windows`, `GVP Template BGP Kapacitor`, `TOP Template Kapacitor Global`, `TOP Template Kapacitor Openshift`, `Template Bolt Code Exceptions`. Items por host: ~179–189 (CDN), 180 (Endpoint), 53 (Windows), 250 (TOP/API), de 1 a 42 (el resto). Unos 346–347 triggers en los de ~180 items.
- **Trapper:** en `hls-TE` (`CDN Template KapacitorSD`), 82 de 82 items son trapper [CONFIRMADO en un host]. Claves `KapacitorSD.condition_KapacitorSD[<métrica>]` (bitrate, ClientsHTTP404, JoinTime, HappinessScore, NoIngestion, OutlierISP…), history de 90 d, todos habilitados. Parecen condiciones de calidad de streaming evaluadas fuera de Zabbix **[INDICIO]**.
- **"Allowed hosts" vacío [CONFIRMADO en un item]:** en `condition_KapacitorSD_bitrate` el campo está en blanco, igual que en `CDN Template Linux`. En las dos plantillas comprobadas la configuración no identifica a los emisores; probablemente ocurre igual en el resto **[INDICIO]**. Los emisores hay que obtenerlos de los flujos de red o de la configuración de Kapacitor.
- **Lectura [HIPÓTESIS]:** Kapacitor, que el diagrama sitúa en `aks-pro` junto a InfluxDB y Telegraf [DIAGRAMA], evalúa las condiciones sobre las series temporales y envía el resultado a Zabbix como trapper. Encaja con 335.725 items y solo 30,42 NVPS requeridos: casi todo es push y no cuenta en el NVPS requerido. Los hosts `_timeseries` parecen un gemelo lógico de cada servidor monitorizado.
- **Diferencia clave con madrid [HIPÓTESIS]:** aquí los emisores serían pocos y centrales (instancias de Kapacitor y sus handlers), no un script por host. Reapuntar sería un cambio central, pero ata la migración a otro equipo y a otra plataforma, que vive en el AKS que Zabbix monitoriza (dependencia circular, 3.1).
- **Convivencia por lotes [PROPUESTA]:** un host solo existe en un servidor a la vez y Zabbix rechaza datos de hosts que no conoce. Opciones: (a) el emisor envía cada valor a los dos destinos (v5 y gemelo v8) y cada uno acepta solo los hosts que posee, si Kapacitor admite dos destinos y tolera los rechazos; (b) cortar por familia completa de plantilla Kapacitor y no por lotes arbitrarios. Verificar con el propietario de Kapacitor.
- **Hosts como código [HIPÓTESIS]:** si una automatización crea estos hosts (por ejemplo `discover`), regenerarlos en 8.0 puede ser más fiable que exportar e importar unos 3.600. Quién los crea es [PENDIENTE].
- **Dimensionado:** los trappers no entran en el NVPS requerido. El volumen real de valores por segundo es desconocido y puede dominar el dimensionado (sección 3.6).

## 11. Plan de pruebas

| Nivel | Prueba | Criterio |
|---|---|---|
| L0 | Verificar literalmente las fuentes de la sección 18 | Sin discrepancias con este documento |
| L1 | Laboratorio aislado 8.0 con datos de prueba | Instalación, backup y restore funcionan |
| L2 | Importar el template ya exportado `CDN Template Backup Local` y un conjunto pequeño de hosts | Application → tag, trigger y macro correctos; `system.run` bloqueado por defecto hasta permitirlo |
| L3 | Ensayo de upgrade sobre un **clon saneado** de la BD de Zabbix 5, creado por restore del servicio (3.3); no sustituye a L2. Si se valora la opción E (3.8): medir el tiempo del upgrade y probar una cadena de versiones intermedias si el salto directo no está soportado | Lista de incompatibilidades y tiempos |
| L4 | Notificaciones a canal aislado: Email, PagerDuty (por cada media type), StackStorm en laboratorio | Entrega y recovery verificados, sin efectos en producción |
| L5 | Carga sintética hasta el NVPS real más margen | Colas y caches dentro de umbral |
| L6 | Proxy gemelo con un lote pequeño | Datos, TLS PSK y reconexión correctos |
| L7 | Clientes API (10) contra 8.0 | Todos autentican y operan |
| L8 | Restore de BD y recuperación del servidor | RTO medido (D5) |
| L9 | Reversión de un lote | Ruta original restaurada y cobertura verificada |
| L10 | Conmutación de firewall y DNS con proxies gemelos conectados | Reconexión sin pérdida de datos fuera del umbral definido |
| L11 | Salida a PagerDuty y a UDo desde Zabbix 8 | Webhooks entregados con TLS verificado |
| L12 | Caída del servidor (reinicio de VM o reprogramación de pod) con proxies conectados | RTO medido; los proxies reenvían lo acumulado sin pérdida dentro de `ProxyOfflineBuffer`; el latido externo avisa |

Casos específicos: macros eliminadas en plantillas de mensaje, webhooks con TLS, preprocesamiento JS, triggers con dependencias por nombre, LLD, `system.run`, item sin pollers, inicio de sesión SAML con grupo por nombre.

## 12. RACI por rol

R = ejecuta, A = responsable final, C = consultado, I = informado.

| Actividad | Sponsor / PMO | Arquitecto Zabbix | Admin Zabbix | DBA | Red y seguridad | Cloud Azure | Propietarios de servicio | Equipos de integración | NOC / Operación |
|---|---|---|---|---|---|---|---|---|---|
| Gobernanza, alcance, cambio | A | R | C | C | C | C | C | C | I |
| Inventario y capacidad | I | A | R | R | C | C | C | C | I |
| Arquitectura Azure y red | I | A | C | C | R | R | I | I | I |
| Laboratorio y compatibilidad | I | A | R | C | C | R | I | C | I |
| Migración de configuración | I | A | R | C | I | I | C | C | I |
| Proxies gemelos | I | A | R | I | R | R | C | I | C |
| Integraciones y API | I | A | C | I | C | I | C | R | C |
| Usuarios y autenticación | I | A | R | I | C | C | I | C | I |
| Piloto y oleadas | C | A | R | C | C | C | R | C | R |
| Go/no-go y rollback | A | R | R | C | C | C | R | C | R |
| Histórico y retirada | A | R | R | R | C | C | C | I | I |

Roles, no personas. Los propietarios de los hosts de plataforma (Kafka, AKS, Elasticsearch, StarRocks) entran como "Propietarios de servicio". Quién ocupa cada rol y quién aprueba go/no-go, firewall y retirada es **[PENDIENTE]** (D1).

## 13. Estimaciones y cronograma orientativo 2027

### 13.1 Esfuerzo

**[PROPUESTA — juicio de orden de magnitud, sin datos de productividad del equipo. No usar para presupuesto.]** Recalcular al cerrar D3, D11, D12 y D4. Unidad: persona-semana.

| Bloque | Rango | Factor que más lo mueve |
|---|---:|---|
| Gobernanza y alcance | 3–6 | Nº de aprobadores |
| Inventario y capacidad | 6–12 | Acceso a datos (API, portal de Azure, DBA) |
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

**Ajustes de dirección por la arquitectura [HIPÓTESIS]:** el restore de BD para L3 y las lecturas en Azure bajan el esfuerzo de inventario y laboratorio. La red (firewalls con conmutación manual, NSG, subred compartida) y la ruta de UDo lo suben. Los totales no se modifican hasta tener datos. La opción E, si el ensayo L3 sale bien, podría reducir la migración de configuración y la decisión de histórico, a cambio del tiempo del upgrade de la BD. La opción C añade el trabajo de manifiestos propios frente a A.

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
| G1 | Datos de BD y capacidad cerrados (versión, tamaño, NVPS real) |
| G2 | Arquitectura, ubicación en Azure y red aprobadas (D3, D11, D12) |
| G3 | Laboratorio validado (L1 a L3) |
| G4 | Proxies gemelos listos y conectividad abierta para el piloto |
| G5 | Piloto aceptado |
| G6… | Un gate go/no-go por oleada |
| G-final | Retirada autorizada |

**Camino crítico:** datos de BD y capacidad → arquitectura y red → laboratorio y compatibilidad → proxies gemelos y conectividad → piloto → oleadas → retirada. Las integraciones y templates de cada oleada se terminan antes de ella.

### 13.4 Escenarios con un equipo de 3-4 personas [PROPUESTA]

Con 89–206 persona-semanas y la dedicación indicada:

| Equipo | Dedicación | Rango | Central |
|---|---|---|---|
| 4 personas | 100% | 22–52 semanas (5–12 meses) | ~37 semanas (~8,5 meses) |
| 4 personas | 70% | 32–74 semanas (7–17 meses) | ~53 semanas (~12 meses) |
| 3 personas | 100% | 30–69 semanas (7–16 meses) | ~49 semanas (~11 meses) |
| 3 personas | 70% | 42–98 semanas (10–23 meses) | ~70 semanas (~16 meses) |

El 70% descuenta reuniones, incidencias y operación diaria. Las esperas de calendario (ventanas de validación, ventanas de cambio, aprobaciones, reglas de firewall) no se acortan con más personas. **Suelo realista del alcance completo:** ~24-30 semanas (5,5-7 meses) con 4 personas al 100% y sin bloqueos.

| Tramo del suelo | Semanas |
|---|---:|
| Gobernanza, accesos, peticiones de red y Azure, inventario con métricas | ~3 |
| Arquitectura y laboratorio | ~6 |
| Proxies gemelos, conectividad y piloto | ~4 |
| Oleadas 1 a 5, encadenadas | ~8-10 |
| Oleada de críticos | ~3-4 |
| Estabilización y plan de retirada | ~3 |

**Alcance de 3-4 meses [PROPUESTA]:** solo con alcance reducido: plataforma validada, piloto y las primeras oleadas no críticas (~20-25% de los hosts), dejando `proxy-madrid`, `proxy-0` y los críticos para una segunda fase. Las estimaciones bajarían si la mayoría de las 1.119 templates son oficiales, si la importación por lotes está automatizada o si negocio acepta ventanas de validación más cortas.

## 14. Runbooks de cutover y rollback por lote

**Ningún paso se ejecuta sin runbook aprobado, ventana y autorización.** Plantilla **[PROPUESTA]**.

### 14.1 Precondiciones

- Lote y dependencias definidos; propietario de servicio y responsable de la decisión asignados.
- Gemelo operativo, conectividad y TLS PSK probados; configuración importada y revisada; actions de 8.0 inactivas.
- Reglas de firewall y NSG del lote aprobadas y aplicadas; **firewall activo identificado** y sin conmutación manual prevista durante la ventana.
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
| Integraciones | Clientes API del lote verificados, incluida UDo |
| Red | Proxy gemelo reconectado tras la prueba de conmutación (L10) |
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
| a | Migrar el histórico a 8.0 | Todo en un sitio | Complejo y costoso; el export no lo cubre |
| b | Conservar Zabbix 5 aislado y de solo lectura durante un plazo | Simple; desacopla la migración | Sistema sin soporte vivo: requiere controles compensatorios y fecha de retirada |
| c | Exportar o archivar a un repositorio consultable | Permite retirar Zabbix 5 | Hay que definir qué consultas se mantienen |

**[PROPUESTA]** b con plazo y aislamiento, más c para lo que exija auditoría, y desacoplar la configuración del histórico.

**Forma práctica de b con Azure MySQL [PROPUESTA]:** parar el servidor 5.0.42 y conservar la BD (o un restore) para arrancarlo bajo demanda, en red aislada. La retención de los backups automáticos del servicio es limitada **[WEB, verificar]**; para plazos largos hace falta un export o una copia propia.

Decidir tras conocer la retención real (P2) y los requisitos de auditoría (D6). ClickHouse como almacén de histórico de 8.0 existe [DOC] y se trata como **[HIPÓTESIS]** a evaluar.

## 16. Riesgos

| Riesgo | Evidencia | Control |
|---|---|---|
| Proxies concentrados | `proxy-0` y `proxy-madrid`: 81% de hosts | Gemelos y oleadas por lotes |
| Proxies 5.0 incompatibles | [DOC] | Gemelos antes de mover hosts |
| **Trappers y remitentes locales sin reapuntar** | `CDN Template Linux` en 910 hosts (871 en madrid); `gltrk01`: 132 de 181 trapper; "Allowed hosts" vacío; remitente probable: script local de cada host **[HIPÓTESIS]**; `proxy-0`: hosts `*_timeseries` alimentados por Kapacitor, casi todo trapper (10.6) | Sección 10: inventario de remitentes, reapuntado junto con cada lote y prueba por lote |
| **Convivencia de trappers por lotes** | Un host existe en un solo servidor y Zabbix rechaza datos de hosts que no conoce; emisores de `proxy-0` probablemente centrales **[HIPÓTESIS]** | Envío a ambos destinos o corte por familia de plantilla (10.6) |
| Protocolos trapper legados | [DOC] eliminados en 8.0 | Auditar remitentes propios |
| Plano de control dividido | 10 cuentas API | Registro de propietario (7.3) |
| Alertas y tickets duplicados | PagerDuty, 57 actions | Actions inactivas hasta el corte |
| Automatizaciones peligrosas | StackStorm [HIPÓTESIS] | Revisar y desactivar en laboratorio |
| Cambios de API y macros | `auth` eliminado, macros removidas | Matriz de clientes (L7) |
| TLS de webhooks | Verificación por defecto en 8.0 | Prueba L4 y L11 |
| Usuarios locales | 750 internos, LDAP desmarcado | D8 (SAML con Entra ID) |
| Agentes muy antiguos | 3.0.28 en un host; VMs RHEL7 [DIAGRAMA] | Censo de `agent.version` |
| Rendimiento | ~994 mil items, ~1,07 M triggers | Medir NVPS real; prueba L5 |
| Pérdida de histórico | Retención desconocida | Sección 15 |
| Falso rollback | Convivencia | Runbook probado (L9) |
| Origen sin soporte | Zabbix 5.0 | Aislamiento y plan de retirada |
| Streaming crítico | Sin matriz de criticidad | Oleadas por impacto y ventanas |
| Fecha de 8.0 / LTS no confirmada | Páginas leídas no lo indican | Verificar el ciclo de vida |
| **Dependencia circular de la monitorización** | Zabbix junto a AKS [DIAGRAMA]; servidor en AKS **[HIPÓTESIS]** | Servidor 8.0 fuera de los clústeres que vigila (3.1) |
| **Conmutación manual de firewalls** | DNS externo, manual [DIAGRAMA] | Ruta de proxies independiente; prueba L10 |
| **NSG con reglas abiertas** | 57 reglas, varias a `*` [DIAGRAMA] | No heredar; reglas mínimas |
| **Agotamiento de direcciones en la subred** | `/21` compartida con AKS [DIAGRAMA] | Subred propia o peering |
| **Subida de versión de BD irreversible** | Azure no admite downgrade [WEB] | Side-by-side con BD nueva |
| **Scripts y runbooks fuera del export** | NFS y Azure Automation [DIAGRAMA] | Inventariar y copiar (sección 5) |
| **UDo por ruta distinta** | Entra por el firewall de respaldo [DIAGRAMA] | Publicar la API por esa ruta; L11 |
| **Zabbix 8 sin vigilante externo** | Servidor único sin HA nativa (opciones A, C y D) | Latido externo y aviso fuera de Zabbix (D14, 3.7) |
| **Búfer de proxy insuficiente en una caída larga** | `ProxyOfflineBuffer` vale 1 h por defecto [DOC] | Ajustar al RTO máximo tolerable; prueba L12 |
| **Clon actualizado con actions activas (opción E)** | El clon conserva las 57 actions | Apagarlas antes de conectar el clon a cualquier red de producción |

## 17. Información faltante y decisiones abiertas

### 17.1 Información priorizada

| # | Dato | Responsable (rol) | Desbloquea |
|---|---|---|---|
| 1 | Versión, nivel, HA, almacenamiento y backups de la BD actual (lectura en el portal de Azure) | Cloud Azure, DBA | Arquitectura y dimensionado |
| 2 | NVPS real, colas, caches, procesos busy, housekeeper; en el host "Zabbix server" si tiene su template de autovigilancia | Admin Zabbix | Dimensionado |
| 3 | Dónde corre hoy el servidor 5.0.42 (¿AKS? Service tipo LoadBalancer, recursos del pod) | Cloud Azure, Admin Zabbix | D3, D12 |
| 4 | Ruta por la que cada proxy llega hoy a Zabbix 5 (firewalls, VPN, Azure) y dónde corre cada uno | Red, Admin Zabbix | Gemelos, oleadas, reglas |
| 5 | Destino, despliegue y protocolo de los scripts de `CDN Template Linux` (871 hosts en `proxy-madrid`); instancias de Kapacitor que envían a `proxy-0`, su propietario y su destino configurado; quién crea los hosts `*_timeseries`; recuento de trappers por plantilla (la pantalla de Items se corta en 10.000); traps y syslog | Admin Zabbix, Red, equipo CDN, equipo de Kapacitor | Sección 10 |
| 6 | Retención real de history y trends | DBA, Admin Zabbix | Dimensionado e histórico |
| 7 | Censo de templates (propios, oficiales modificados), LLD, screens, mapas, dashboards, servicios, mantenimientos, macros secretas, scripts globales, autoregistro y discovery | Admin Zabbix | Migración de configuración |
| 8 | Censo de `agent.version` y SO (incluidos hosts RHEL7) | Admin Zabbix | Compatibilidad de agentes |
| 9 | Contenido del NFS compartido y función de los runbooks de Azure Automation | Cloud Azure | Sección 5 |
| 10 | Inventario de integraciones y propietarios (PagerDuty, StackStorm, UDo, Grafana Zeus, Dataminer, InfluxDB) | Equipos de integración | Sección 8 |
| 11 | Matriz de criticidad, SLA y ventanas | Propietarios de servicio | Orden de oleadas |
| 12 | Direcciones libres de la subred, espacio de direcciones de la VNet, reglas del NSG que afectarían a Zabbix | Red | G2 |
| 13 | Topología, presupuesto y laboratorio disponibles | Cloud Azure, Sponsor | G2, G4 |

Para 2 y 7 puede bastar la lectura del frontend sin usar la API. Para 1, 3 y 9 basta acceso de lectura a Azure.

### 17.2 Decisiones abiertas

| ID | Decisión | Depende de |
|---|---|---|
| D1 | Equipo, roles y aprobador de go/no-go, cambios de firewall y retirada | Gobernanza |
| D2 | Método: export/import a instalación limpia, clon actualizado (E) o in-place (F), tras L3 | Resultados del laboratorio |
| D3 | Dónde corre el servidor: A, C o D (3.2); B como reserva; criterios y reglas en 3.9 | Dato 3, D5, D14 y presupuesto |
| D4 | Criticidad y orden de oleadas | Matriz de criticidad |
| D5 | RTO, RPO y HA exigidos | Negocio |
| D6 | Política y plazo de histórico | Auditoría |
| D7 | Destino de proxies sin tráfico | Propietarios |
| D8 | SAML con Entra ID, LDAP o reseteo masivo de usuarios | Seguridad |
| D9 | Modelo del registro `host → servidor propietario` | Equipos de integración |
| D10 | Uso de proxy groups o HA de proxies en 8.0 | Arquitectura |
| D11 | Ubicación en Azure: misma suscripción y VNet o nueva (subred propia, peering) | Datos 12 y 13 |
| D12 | Motor de BD: Azure MySQL 8.4+ o PostgreSQL con TimescaleDB | Datos 1 y 6, equipo DBA |
| D13 | Ruta de red de los proxies hacia Zabbix 8: firewalls, ruta privada o endpoint propio | Dato 4 |
| D14 | Vigilancia externa de Zabbix 8 (latido) y canal de aviso independiente | D3, equipos de plataforma |

## 18. Fuentes

**Zabbix [DOC]:**
- [Compatibilidad de versiones 8.0](https://www.zabbix.com/documentation/8.0/en/manual/appendix/compatibility)
- [Requisitos de instalación 8.0](https://www.zabbix.com/documentation/8.0/en/manual/installation/requirements)
- [Notas de actualización de 8.0](https://www.zabbix.com/documentation/8.0/en/manual/installation/upgrade_notes)
- [Cambios de API 7.4 → 8.0](https://www.zabbix.com/documentation/8.0/en/manual/api/changes)
- [Exportación e importación 8.0](https://www.zabbix.com/documentation/8.0/en/manual/xml_export_import)
- [API 8.0](https://www.zabbix.com/documentation/8.0/en/manual/api)
- Notas intermedias: [5.2](https://www.zabbix.com/documentation/5.2/en/manual/installation/upgrade_notes_520), [5.4](https://www.zabbix.com/documentation/5.4/en/manual/installation/upgrade_notes_540), [6.0](https://www.zabbix.com/documentation/6.0/en/manual/installation/upgrade_notes_600), [6.2](https://www.zabbix.com/documentation/6.2/en/manual/installation/upgrade_notes_620), [6.4](https://www.zabbix.com/documentation/6.4/en/manual/installation/upgrade_notes_640), [7.0](https://www.zabbix.com/documentation/7.0/en/manual/installation/upgrade_notes_700), [7.2](https://www.zabbix.com/documentation/7.2/en/manual/installation/upgrade_notes_720), [7.4](https://www.zabbix.com/documentation/7.4/en/manual/installation/upgrade_notes_740)
- [Zabbix 5.0: información del sistema](https://www.zabbix.com/documentation/5.0/en/manual/web_interface/frontend_sections/reports/status_of_zabbix)
- [SAML con Microsoft Entra ID](https://www.zabbix.com/documentation/current/en/manual/appendix/install/azure_ad)
- [Autenticación SAML 8.0](https://www.zabbix.com/documentation/8.0/en/manual/web_interface/frontend_sections/users/authentication/saml)
- [Parámetros del proxy 8.0 (`ProxyOfflineBuffer`)](https://www.zabbix.com/documentation/8.0/en/manual/concepts/proxy/proxy_params)
- [Instalación desde contenedores](https://www.zabbix.com/documentation/current/en/manual/installation/containers)
- [Zabbix Cloud: diferencias principales](https://www.zabbix.com/documentation/7.4/en/cloud/key_differences)

**Azure y despliegue en Kubernetes [WEB]:**
- [Política de versiones de Azure Database for MySQL](https://learn.microsoft.com/azure/mysql/concepts-version-policy)
- [Guía de upgrade de Azure MySQL 8.0 a 8.4](https://techcommunity.microsoft.com/blog/adformysql/guide-to-upgrade-azure-database-for-mysql-from-8-0-to-8-4/4493669)
- [Repositorio Helm de Zabbix](https://git.zabbix.com/projects/ZT/repos/kubernetes-helm)
- [Chart comunitario helm-zabbix](https://github.com/zabbix-community/helm-zabbix)

**No verificado en esta versión del documento:** designación LTS de 8.0 y fechas de soporte; si el upgrade directo 5.0 → 8.0 está soportado; páginas "API changes" de las versiones intermedias; sintaxis exacta de `Server`/`ServerActive` con varios servidores; si el export de hosts incluye la asignación de proxy; si los secretos de macros se exportan; edición de TimescaleDB del servicio gestionado de PostgreSQL; paquetes de agente 8.0 para RHEL7; retención máxima de backups del servicio de BD; dónde corre realmente Zabbix 5 (AKS es una hipótesis a partir del diagrama y del nombre del servicio); existencia de manifiestos o charts compatibles con MySQL para el servidor; tiempos de recuperación de una VM o de un pod en este entorno; si el salto directo de BD 5.0 → 8.0 está soportado; disponibilidad actual de Zabbix Cloud y de su herramienta de migración.
