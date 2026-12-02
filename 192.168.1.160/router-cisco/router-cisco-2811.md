# Router Cisco 2811

> **Identificación:** el Cisco 2811 pertenece a la familia Cisco 2800 de routers de servicios integrados (ISR). La página anterior titulada «Router Cisco 2810 Series» documenta realmente un **Cisco 2811** (PID CISCO2811). Esta página reúne esa información y la amplía con el análisis físico, técnico, funcional y de integración solicitado para ASIX2. Las características generales proceden de la documentación de la familia; los datos de serie y del módulo AIM corresponden a la unidad descrita en la página anterior y deben contrastarse con el equipo que se tenga delante.

## 1. Inspección física e identificación

### 1.1 Identificación de la unidad documentada

| Dato                                          | Información                                                                                                           |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Fabricante                                    | Cisco Systems                                                                                                         |
| Modelo                                        | Cisco 2811 Integrated Services Router                                                                                 |
| Familia                                       | Cisco 2800 Series                                                                                                     |
| PID observado en la unidad                    | CISCO2811                                                                                                             |
| Número de serie anotado en la página anterior | FHK1042U04W                                                                                                           |
| Fecha aproximada de fabricación               | La interpretación anterior del número de serie apunta a la semana 42 de 2010; no es una fecha confirmada oficialmente |
| Sistema operativo                             | Cisco IOS                                                                                                             |
| Versión de IOS instalada                      | Pendiente de consultar con `show version`                                                                             |
| Tipo de equipo                                | Router modular de servicios integrados                                                                                |
| Uso principal                                 | Enrutamiento entre redes y prestación de servicios de red, seguridad, voz y conectividad WAN mediante módulos         |

Cisco presentó la familia 2800 en 2004. Esto indica la antigüedad de la familia, no la fecha exacta de fabricación de cada unidad.

### 1.2 Dimensiones y formato

| Característica                | Especificación del Cisco 2811                                      |
| ----------------------------- | ------------------------------------------------------------------ |
| Altura                        | 1,75 pulgadas (44,5 mm)                                            |
| Anchura                       | 17,25 pulgadas (438,2 mm)                                          |
| Profundidad                   | 16,4 pulgadas (416,6 mm)                                           |
| Formato                       | 1U, montaje en rack de 19 pulgadas                                 |
| Peso                          | Aproximadamente 6,36 kg (14 lb) cuando está completamente equipado |
| Temperatura de funcionamiento | 0 a 40 °C                                                          |
| Humedad de funcionamiento     | 5–95 %, sin condensación                                           |
| Refrigeración                 | Ventilación forzada mediante ventiladores internos                 |

El peso puede variar según la fuente de alimentación y los módulos instalados. Las dimensiones son las especificadas por Cisco para el chasis.

### 1.3 Estado físico y antigüedad

La página anterior identifica una unidad con número de serie FHK1042U04W y estima que podría haberse fabricado en 2010. Para completar la inspección presencial se debe anotar:

* Estado de la carcasa, tornillos, rejillas y conectores.
* Presencia de polvo, corrosión, golpes o deformaciones.
* Estado de los ventiladores y posibles ruidos anómalos.
* Etiqueta de modelo, PID, número de serie y datos eléctricos.
* Estado de las tarjetas y módulos instalados.

No se puede determinar el estado físico actual ni la antigüedad exacta sin inspeccionar la unidad y verificar sus etiquetas.

### 1.4 Indicadores luminosos (LED)

Los indicadores principales se encuentran en el frontal y los indicadores de Ethernet y módulos, en la parte posterior.

| LED                         | Significado                                                                  |
| --------------------------- | ---------------------------------------------------------------------------- |
| SYS PWR verde fijo          | El sistema funciona correctamente                                            |
| SYS PWR verde parpadeante   | Arranque del equipo o modo ROMMON                                            |
| SYS PWR ámbar               | Se ha detectado un error del sistema                                         |
| SYS PWR apagado             | Equipo sin alimentación o posible fallo de la placa                          |
| AUX/PWR verde               | Alimentación auxiliar para teléfonos IP o RPS funcionando, si está instalada |
| AUX/PWR ámbar               | Fallo de la alimentación auxiliar o del RPS                                  |
| AUX/PWR apagado             | No hay alimentación auxiliar/RPS instalado                                   |
| SYS ACT verde o parpadeante | Hay actividad de paquetes o actividad interna del sistema                    |
| SYS ACT apagado             | No se detecta actividad de paquetes                                          |
| CF verde                    | La memoria CompactFlash está siendo utilizada; no extraerla                  |
| CF apagado                  | No hay actividad de acceso a CompactFlash                                    |
| A / ACT en Ethernet         | Actividad de paquetes en el puerto                                           |
| F / FDX                     | Verde: funcionamiento full-duplex; apagado: half-duplex                      |
| S / SPEED                   | Indica la velocidad según el patrón de parpadeo documentado por Cisco        |
| L / LINK                    | Verde: enlace Ethernet establecido; apagado: sin enlace                      |
| AIM 0 / AIM 1               | Estado de los módulos AIM instalados                                         |
| PVDM 0 / PVDM 1             | Estado de los módulos DSP de voz instalados                                  |

En los indicadores de velocidad, Cisco documenta patrones de parpadeo para distinguir 10 y 100 Mbps. El Cisco 2811 no dispone de puertos Gigabit Ethernet integrados.

### 1.5 Botones, interruptores y controles

* **Interruptor de encendido:** permite encender o apagar el equipo; en la variante de alimentación DC puede ser un interruptor de espera (stand-by).
* **Ranura CompactFlash:** aloja la tarjeta de almacenamiento con IOS y archivos. No debe extraerse mientras el LED CF esté encendido.
* **Conectores de alimentación:** dependen de la fuente instalada (AC o DC).
* **Conector RPS:** permite conectar el sistema de alimentación redundante Cisco RPS-675 compatible.

## 2. Análisis de interfaces y conexiones

Esta sección diferencia los conectores integrados en el chasis de las interfaces que pueden añadirse mediante tarjetas. La configuración concreta depende de los módulos instalados.

### 2.1 Puertos integrados

| Puerto/interfaz  | Cantidad | Tipo físico               | Velocidad/estándar                        | Función                                                  |
| ---------------- | -------: | ------------------------- | ----------------------------------------- | -------------------------------------------------------- |
| FastEthernet 0/0 |        1 | RJ-45                     | 10/100 Mbps, Ethernet                     | Conexión LAN o WAN                                       |
| FastEthernet 0/1 |        1 | RJ-45                     | 10/100 Mbps, Ethernet                     | Conexión LAN o WAN                                       |
| Console          |        1 | RJ-45                     | Serie de consola                          | Administración local mediante CLI                        |
| AUX              |        1 | RJ-45                     | Serie auxiliar                            | Administración remota mediante módem u otro equipo serie |
| USB              |        2 | USB tipo A                | Según compatibilidad de IOS y dispositivo | Almacenamiento y funciones USB compatibles               |
| CompactFlash     |        1 | Ranura CompactFlash       | No es una interfaz de red                 | Almacenamiento de IOS y archivos                         |
| RPS              |        1 | Conector específico Cisco | Alimentación                              | Conexión a sistema de alimentación redundante compatible |

**Importante sobre la ubicación:** en el Cisco 2811, los puertos Console, AUX, USB, CompactFlash, alimentación y RPS están en el panel frontal. Los dos puertos Fast Ethernet integrados y las ranuras de expansión están en el panel posterior. No se deben confundir los puertos de consola con los Ethernet.

### 2.2 Ranuras y ampliaciones

El chasis permite ampliar sus funciones mediante módulos compatibles:

| Ranura o módulo               |                                  Cantidad máxima en la plataforma | Utilidad                                            |
| ----------------------------- | ----------------------------------------------------------------: | --------------------------------------------------- |
| NME (Enhanced Network Module) |                                                                 1 | Añadir módulos de red                               |
| HWIC                          | 4 ranuras simples, o combinaciones compatibles de tarjetas dobles | Añadir interfaces WAN, serie, voz o switching       |
| AIM                           |                                                                 2 | Aceleración o funciones integradas, por ejemplo VPN |
| PVDM                          |                                                                 2 | Procesamiento digital de voz (DSP)                  |

Las ranuras no son puertos Ethernet por sí mismas. Las interfaces disponibles dependen del módulo que se instale. El inventario real se consulta con `show inventory` y `show diag`.

### 2.3 Puertos serie y ASYNC

Los puertos serie o asíncronos no forman parte de los dos Fast Ethernet integrados. Pueden aparecer al instalar tarjetas compatibles. En la unidad descrita en la página anterior se mencionaban líneas ASYNC 0–7 y 8–15 asociadas a un módulo de interfaz asíncrona.

* **Console:** sirve para administrar el propio router y acceder a IOS.
* **AUX:** proporciona un acceso auxiliar de administración.
* **ASYNC:** permite conectar terminales, módems u otros dispositivos serie mediante el módulo y el cableado apropiados.

La disponibilidad de ASYNC debe verificarse en el inventario; no debe darse por instalada si no se observa el módulo.

### 2.4 Alimentación eléctrica

El Cisco 2811 puede llevar distintas fuentes, por lo que hay que comprobar la etiqueta de la unidad:

| Variante                              | Alimentación indicada por Cisco          | Observaciones                                           |
| ------------------------------------- | ---------------------------------------- | ------------------------------------------------------- |
| AC sin alimentación para teléfonos IP | 100–240 V AC, 2 A, 50/60 Hz              | Fuente AC estándar                                      |
| AC con alimentación para teléfonos IP | 100–240 V AC, hasta 4 A                  | Puede proporcionar salida de -48 V DC para teléfonos IP |
| DC                                    | 24–60 V DC, 8 A (según rango de entrada) | Requiere la fuente DC correspondiente                   |
| RPS                                   | Cisco RPS-675 compatible                 | Alimentación de respaldo externa                        |

El equipo puede proporcionar hasta **160 W de alimentación para teléfonos IP** cuando incorpora la fuente AC adecuada. Esto no significa que los dos puertos Fast Ethernet integrados sean puertos PoE estándar IEEE 802.3af/at. Para distribuir alimentación por Ethernet se necesita el hardware de switching/voz compatible y comprobar la compatibilidad del módulo y de los teléfonos. No se debe atribuir PoE a un puerto sin verificarlo.

El conector RPS ofrece una opción de respaldo con el sistema Cisco compatible. No equivale a disponer de dos fuentes internas intercambiables.

### 2.5 Tipos de conexión que no incorpora de serie

* No incorpora puertos SFP ni SFP+ integrados.
* No incorpora puertos Gigabit Ethernet integrados: los dos puertos LAN del chasis son Fast Ethernet 10/100.
* No incorpora un puerto USB-C.
* No incorpora un puerto Ethernet dedicado de administración fuera de banda; la administración se realiza por Console, AUX o por una interfaz IP configurada.
* No es un switch Ethernet de acceso con una gran cantidad de puertos LAN.

Algunos módulos pueden añadir interfaces diferentes, por lo que siempre hay que comprobar el hardware instalado.

### 2.6 Posibilidades de conexión

El router puede conectarse a:

* Un switch de acceso mediante FastEthernet 0/0 o FastEthernet 0/1.
* Un router o equipo del proveedor mediante Ethernet o un módulo WAN compatible.
* Equipos de voz y telefonía IP mediante módulos y alimentación compatibles.
* Redes serie, enlaces WAN o equipos industriales mediante módulos específicos.
* Una consola de administración mediante cable de consola RJ-45.
* Un sistema de alimentación redundante Cisco RPS-675 compatible.

### 2.7 Evidencia fotográfica obligatoria

Añadir fotografías reales de la unidad que se está examinando. Las imágenes deben permitir leer las etiquetas y distinguir cada conector.

* **Foto 1 — Frontal completo:** identificar Console, AUX, USB, CompactFlash, LEDs, interruptor, alimentación y conector RPS.
* **Foto 2 — Parte posterior completa:** identificar FastEthernet 0/0, FastEthernet 0/1, indicadores Ethernet, ranuras HWIC y ranura NME.
* **Foto 3 — Etiqueta del equipo:** fabricante, PID/modelo, número de serie y características eléctricas.
* **Foto 4 — Interior (si se autoriza):** placa, memoria, fuente, ventiladores y módulos instalados.

> **Pendiente:** no se han adjuntado fotografías nuevas en esta página. Las imágenes deben obtenerse del equipo real y etiquetarse; no se deben sustituir por fotografías de otro modelo o de una configuración distinta.

## 3. Análisis del hardware interno

La arquitectura del Cisco 2811 es modular. En la unidad descrita anteriormente se identificó visualmente un módulo AIM-VPN/EPII-PLUS. La función de otros chips no debe deducirse únicamente por su forma: hay que leer sus referencias o consultar el inventario.

| Elemento                                            | Función                                                            |
| --------------------------------------------------- | ------------------------------------------------------------------ |
| Placa base (PCB)                                    | Interconecta el procesador, memoria, buses y módulos               |
| CPU/procesador de red                               | Ejecuta Cisco IOS y procesa las funciones de routing y servicios   |
| RAM/DRAM                                            | Mantiene IOS en ejecución, tablas y datos temporales               |
| CompactFlash                                        | Almacena IOS, archivos y configuración según el sistema            |
| AIM-VPN/EPII-PLUS (observado en la unidad anterior) | Módulo de aceleración criptográfica para funciones VPN compatibles |
| Ranuras HWIC/NME                                    | Permiten añadir conectividad WAN, voz o switching                  |
| Ranuras PVDM                                        | Admiten DSP para funciones de voz                                  |
| Fuente de alimentación                              | Convierte la entrada AC o DC a las tensiones internas necesarias   |
| Ventiladores y disipadores                          | Extraen el calor generado por el procesador y otros componentes    |
| Condensadores, bobinas y reguladores                | Filtrado y regulación de la alimentación                           |

### 3.1 Memoria

La documentación de plataforma indica para el Cisco 2811:

| Memoria      | Configuración de referencia | Máximo de plataforma indicado |
| ------------ | --------------------------: | ----------------------------: |
| DRAM         |                      256 MB |                        768 MB |
| CompactFlash |                       64 MB |                        256 MB |

Son capacidades de referencia de la plataforma, no una confirmación de la memoria instalada en la unidad concreta. La página anterior no había confirmado RAM ni Flash. Consultar `show version`, `show flash:` o `dir flash:`.

### 3.2 Procesador y refrigeración

Un documento de seguridad criptográfica de Cisco para el 2811 describe una velocidad de procesador de 350 MHz en la configuración evaluada en ese documento. La referencia no debe generalizarse a todas las revisiones o configuraciones sin verificar el hardware.

El router utiliza ventilación forzada. Las rejillas no deben obstruirse y debe dejarse espacio suficiente para la circulación del aire. Una temperatura elevada o ventiladores defectuosos pueden provocar inestabilidad o apagados.

### 3.3 Seguridad durante la inspección

> **Advertencia:** no desmontar el equipo conectado a la corriente. No abrir ni manipular fuentes de alimentación internas. Si no se dispone de autorización o conocimientos, limitar la inspección al exterior y a los comandos de diagnóstico. Abrir el chasis puede afectar a la garantía o a la seguridad eléctrica.

## 4. Análisis técnico y prestaciones

El Cisco 2811 es un router de servicios integrados, no un switch de acceso. Por tanto, algunas métricas propias de switches Ethernet no son aplicables a sus dos interfaces Fast Ethernet enrutadas.

| Parámetro                      | Información del Cisco 2811                                                                                                                                                                                        |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Capacidad de switching         | No aplicable como capacidad de conmutación de un switch Ethernet integrado. Es un router con interfaces Fast Ethernet enrutadas                                                                                   |
| Capacidad total de conmutación | No hay una cifra de switching fabric de switch LAN integrado que deba atribuirse al chasis                                                                                                                        |
| Throughput                     | Una tabla histórica de rendimiento Cisco indica hasta 61,44 Mbps en Fast/CEF switching para paquetes IP de 64 bytes, en condiciones de prueba y sin servicios adicionales. No es una garantía de rendimiento real |
| Forwarding rate                | Hasta 120.000 paquetes por segundo en Fast/CEF switching, según la tabla histórica citada                                                                                                                         |
| Tabla MAC                      | No aplicable como tabla MAC de switch integrada. El router utiliza tablas de routing y ARP; un módulo EtherSwitch instalado puede tener su propia tabla MAC                                                       |
| VLAN                           | Admite VLAN 802.1Q mediante subinterfaces y módulos compatibles; el número práctico depende de IOS, configuración y módulos                                                                                       |
| Número máximo de VLAN          | No se debe asignar el límite de un switch Catalyst al router. Depende de la función y del módulo utilizado                                                                                                        |
| Routing                        | Rutas estáticas y protocolos dinámicos según IOS/feature set                                                                                                                                                      |
| Protocolos de routing          | RIP/RIPv2, OSPF, EIGRP y BGP pueden estar disponibles según la imagen IOS, licencia/feature set y configuración                                                                                                   |
| PoE / alimentación IP          | Hasta 160 W para teléfonos IP en una configuración AC compatible; requiere hardware compatible. No equivale a PoE estándar en los puertos FE integrados                                                           |
| Gestión                        | CLI por consola, AUX y SSH; SNMP y herramientas de gestión según IOS. La interfaz web depende de la imagen y herramientas instaladas                                                                              |
| Seguridad                      | ACL, NAT, VPN IPsec, SSH, AAA y funciones de firewall según IOS y módulos                                                                                                                                         |
| 802.1X / port security         | No son funciones de switching de los puertos enrutados integrados. Pueden depender de módulos EtherSwitch y su software                                                                                           |
| Redundancia                    | Conector para Cisco RPS-675 compatible; no implica fuentes internas duales ni redundancia automática de enlaces                                                                                                   |

### 4.1 Cómo interpretar el rendimiento

Los valores de 120.000 pps y 61,44 Mbps proceden de una tabla de rendimiento Fast/CEF para paquetes IP de 64 bytes. Son cifras de referencia de pruebas antiguas y representan un escenario de reenvío básico. ACL, NAT, cifrado, QoS, compresión, registros y otros servicios pueden reducir el rendimiento. No deben presentarse como una velocidad garantizada para cualquier configuración.

### 4.2 Protocolos y servicios

Según la versión de IOS y el conjunto de funciones disponible, la plataforma puede ofrecer:

* Routing estático, RIP/RIPv2, OSPF, EIGRP y BGP.
* NAT/PAT y DHCP.
* VLAN 802.1Q y subinterfaces.
* ACL para filtrar tráfico.
* VPN IPsec; la unidad descrita anteriormente tenía un módulo AIM-VPN/EPII-PLUS.
* QoS para clasificar y priorizar tráfico.
* SSH, SNMP y AAA para administración y control de acceso.
* Funciones de voz mediante módulos compatibles.

No se debe afirmar que un protocolo o servicio está activo solo porque la plataforma lo soporte. Hay que comprobarlo en la configuración real.

## 5. Análisis funcional

### 5.1 Función en una red

El Cisco 2811 conecta redes IP diferentes. Puede actuar como router de borde entre una LAN y una WAN, interconectar sedes, aplicar políticas de seguridad, realizar NAT y establecer túneles VPN. Mediante módulos puede ampliar sus capacidades de voz y conectividad.

### 5.2 Capa del modelo OSI

Su función principal corresponde a la **capa 3 (Red)** del modelo OSI, porque toma decisiones de reenvío usando direcciones IP y su tabla de enrutamiento. También utiliza funciones de las capas inferiores: Ethernet en las interfaces Fast Ethernet y los protocolos físicos/serie de los módulos instalados.

### 5.3 Información utilizada para decidir

Al recibir un paquete IP, el router consulta, entre otros elementos:

* Dirección IP de destino.
* Tabla de routing y máscara/prefijo de red.
* Métrica y distancia administrativa de las rutas.
* Interfaces y siguiente salto disponibles.
* ACL, políticas NAT, QoS o firewall que estén configuradas.

Para entregar el paquete en una red Ethernet, utiliza ARP para resolver la dirección MAC del siguiente salto cuando sea necesario.

### 5.4 Proceso de recepción y reenvío

1. Recibe una trama por una interfaz.
2. Comprueba la trama Ethernet y extrae el paquete IP.
3. Examina la dirección IP de destino.
4. Consulta la tabla de routing para elegir la ruta más específica disponible.
5. Aplica las políticas configuradas, como ACL, NAT o QoS.
6. Reduce el TTL del paquete y actualiza los campos correspondientes.
7. Resuelve la dirección de capa 2 del siguiente salto si hace falta.
8. Encapsula el paquete en una nueva trama y lo transmite por la interfaz de salida.

Si no existe una ruta válida, el router descarta el paquete o utiliza una ruta por defecto si está configurada.

### 5.5 Qué ocurre ante un fallo

* Si cae una interfaz, las rutas asociadas pueden dejar de estar disponibles.
* Si falla el enlace WAN, se pierde la conectividad con las redes alcanzables por ese enlace, salvo que exista una ruta alternativa.
* Si falla la alimentación, el router deja de prestar servicio; el RPS compatible puede proporcionar respaldo si está instalado y correctamente conectado.
* Si falla el hardware o IOS, puede arrancar en ROMMON o quedar fuera de servicio.
* Si se llena o falla la CompactFlash, puede haber problemas de arranque o almacenamiento de archivos.

## 6. Análisis de configuración y administración

Solo realizar estas comprobaciones con autorización. No publicar contraseñas, claves VPN, secretos compartidos ni direcciones sensibles.

### 6.1 Acceso

* **Consola:** conectar un cable de consola al puerto Console y abrir un emulador de terminal con los parámetros indicados por la documentación del equipo.
* **SSH:** utilizarlo si está habilitado y se dispone de credenciales autorizadas.
* **AUX:** puede utilizarse para administración auxiliar, por ejemplo mediante módem.
* **Interfaz web:** solo si la imagen IOS instalada incorpora y tiene habilitada esa función. No debe darse por disponible.

### 6.2 Comandos de diagnóstico

| Comando                   | Información que permite consultar                             |
| ------------------------- | ------------------------------------------------------------- |
| `show version`            | Modelo, IOS, tiempo encendido, procesador y memoria detectada |
| `show inventory`          | Identificación de módulos y componentes                       |
| `show diag`               | Información de ranuras y hardware compatible                  |
| `show ip interface brief` | Interfaces, direcciones IP y estado                           |
| `show interfaces`         | Velocidad, duplex, errores y estadísticas                     |
| `show running-config`     | Configuración activa                                          |
| `show startup-config`     | Configuración guardada para el próximo arranque               |
| `show ip route`           | Tabla de enrutamiento                                         |
| `show arp`                | Tabla ARP                                                     |
| `show access-lists`       | ACL configuradas                                              |
| `show ip nat statistics`  | Estadísticas de NAT                                           |
| `dir flash:`              | Archivos de la memoria Flash                                  |
| `show users`              | Sesiones de administración activas                            |

La disponibilidad exacta de algunos comandos puede variar según IOS y los módulos instalados.

### 6.3 Configuración IP de administración

La administración remota se puede realizar por una interfaz IP, siempre que se configure una dirección, conectividad y un método seguro de acceso. En equipos antiguos se recomienda SSH y evitar Telnet porque transmite la sesión sin cifrar.

Ejemplo orientativo, que debe adaptarse al direccionamiento real y no pegarse sin autorización:

```
enable
configure terminal
hostname R-2811
interface FastEthernet0/0
 description LAN de administracion
 ip address 192.168.10.1 255.255.255.0
 no shutdown
end
```

### 6.4 Actualización de IOS

Antes de actualizar:

1. Identificar el modelo exacto y la versión instalada con `show version`.
2. Comprobar memoria RAM, CompactFlash y espacio disponible.
3. Consultar la matriz de compatibilidad y las instrucciones oficiales de Cisco para esa versión y módulos.
4. Obtener una imagen legítima y compatible.
5. Realizar una copia de seguridad de la configuración y del IOS existente.
6. Planificar una ventana de mantenimiento y disponer de acceso por consola.

No instalar una imagen destinada a otro modelo ni interrumpir la alimentación durante una actualización.

### 6.5 Restablecimiento de configuración

> **Advertencia:** borrar la configuración puede interrumpir la red y eliminar todos los parámetros existentes. Solo hacerlo con autorización y después de guardar una copia.

Si se dispone de acceso privilegiado y se ha confirmado que se puede borrar la configuración:

```
enable
erase startup-config
reload
```

Si pregunta si se desea guardar la configuración antes de reiniciar, responder `no` únicamente si se pretende descartar los cambios. El borrado de startup-config no elimina IOS de CompactFlash. No ejecutar `format flash:` para un restablecimiento normal.

## 7. Integración en una infraestructura real

### 7.1 Propuesta de uso empresarial

Una posible instalación sería utilizar el Cisco 2811 como router de borde de una pequeña empresa o como router de laboratorio:

* FastEthernet 0/0 conectada al switch principal de la LAN.
* FastEthernet 0/1 conectada al router/ONT del proveedor o a una red WAN de laboratorio.
* Módulos HWIC/NME para enlaces WAN, voz o conectividad adicional, si están disponibles.
* Consola conectada a un equipo de administración para las tareas de mantenimiento.

### 7.2 Topología orientativa

```mermaid
flowchart LR
    INTERNET((Internet / WAN))
    R[Router Cisco 2811]
    SW[Switch de acceso]
    PC[Ordenadores y servidores]
    VOIP[Teléfonos IP]
    ADMIN[Equipo de administración]
    INTERNET --- R
    R --- SW
    SW --- PC
    SW --- VOIP
    ADMIN -. Consola / SSH .- R
```

La topología es una propuesta didáctica; no representa la configuración real de la unidad.

### 7.3 Configuración necesaria

* Asignar direccionamiento IP a las interfaces.
* Configurar rutas estáticas o un protocolo dinámico según el tamaño de la red.
* Configurar NAT/PAT si la LAN utiliza direcciones privadas y sale a Internet.
* Aplicar ACL para limitar el tráfico entre redes.
* Configurar DHCP si el router va a prestar ese servicio.
* Configurar subinterfaces 802.1Q si debe enrutar entre VLAN y el diseño de switching lo permite.
* Configurar VPN IPsec para unir sedes, si la versión IOS y el módulo lo soportan.
* Habilitar SSH, usuarios con privilegios adecuados y registro/monitorización.

### 7.4 Problemas que puede resolver

* Interconexión de dos redes IP.
* Enrutamiento entre una LAN y una WAN.
* NAT para acceso a Internet.
* Segmentación y filtrado mediante ACL.
* Conexión VPN entre sedes.
* Integración de voz y módulos WAN especializados.

### 7.5 Limitaciones

* Es una plataforma antigua y con soporte/actualizaciones limitados frente a equipos actuales.
* Sus puertos Ethernet integrados son Fast Ethernet 10/100, no Gigabit.
* El rendimiento real cae al activar servicios de seguridad, cifrado y QoS.
* La ampliación depende de módulos antiguos y de su disponibilidad.
* No sustituye a un switch moderno de acceso con múltiples puertos Gigabit, PoE+ y funciones avanzadas de switching.
* La seguridad de IOS antiguo debe evaluarse cuidadosamente antes de conectarlo a Internet o a una red de producción.

### 7.6 Sustitución por un dispositivo actual

En una red empresarial actual se sustituiría por un router/firewall de nueva generación o por una plataforma Cisco ISR 1100/4000 adecuada al caudal, licencias y servicios necesarios. La elección debe basarse en:

* Velocidad WAN y LAN requerida.
* Throughput con firewall, VPN y QoS activados.
* Número de usuarios y sedes.
* Necesidad de interfaces Gigabit o superiores.
* Compatibilidad con soporte y actualizaciones de seguridad.
* Coste total, licencias y ciclo de vida.

No existe una sustitución única sin conocer los requisitos de la empresa.

## 8. Resumen del equipo

El **Cisco 2811 Integrated Services Router** es un router modular de la familia Cisco 2800, con dos interfaces Fast Ethernet 10/100 integradas, consola, AUX, dos puertos USB, CompactFlash y ranuras de expansión HWIC/NME/AIM/PVDM. Su función principal es enrutar tráfico IP y proporcionar servicios como NAT, ACL, VPN, QoS y conectividad WAN, según la versión de IOS y los módulos.

La unidad descrita en la página anterior tiene el PID CISCO2811, número de serie FHK1042U04W y un módulo AIM-VPN/EPII-PLUS identificado visualmente. La RAM, Flash, versión de IOS, módulos adicionales, estado físico y configuración activa deben comprobarse en el equipo.

## 9. Fuentes y documentación técnica

1. [Cisco 2800 Series Hardware Installation Guide — Overview, chassis views, LEDs y especificaciones](https://www.cisco.com/c/en/us/td/docs/routers/access/2800/hardware/installation/guide/2800/hwinst.html) — documentación de instalación de la familia.
2. [Cisco 2800 Series — guía de hardware y especificaciones (documento OL-5783)](https://community.cisco.com/kxiwq67737/attachments/kxiwq67737/5991-discussions-wan-routing-switching/274031/1/28hwinst.pdf) — vistas del chasis, indicadores, alimentación y dimensiones.
3. [Cisco 2800 Series — tabla de memoria y módulos](https://www.cisco.com/c/dam/global/it_it/solutions/small-business/pdf/net_found/guida_access_router_eng.pdf) — capacidades de DRAM/Flash y ranuras por modelo.
4. [Cisco Router Performance Guide](https://community.cisco.com/kxiwq67737/attachments/kxiwq67737/5991-discussions-wan-routing-switching/55299/1/17624-routerperformance.pdf) — cifras históricas de Fast/CEF y paquetes por segundo; deben interpretarse como resultados de referencia, no como rendimiento garantizado.
5. [Cisco 2811/2821 FIPS Security Policy (NIST)](https://csrc.nist.gov/csrc/media/projects/cryptographic-module-validation-program/documents/security-policies/140sp612.pdf) — descripción física, interfaces y procesador de la configuración evaluada.

> **Nota de rigor:** cuando un parámetro no corresponde a la arquitectura del router (por ejemplo, tabla MAC o capacidad de switching de un switch integrado), se marca como no aplicable. Las funciones condicionadas por IOS o módulos se describen como capacidades posibles, no como funciones confirmadas en ejecución.
