# Introducción: Web Development

Este apunte introductorio presenta, con definiciones claras, las nociones que se retoman a lo largo de toda la materia: qué es la ingeniería de software, qué es el desarrollo de software como actividad concreta dentro de ella, cómo nacieron Internet y la Web (la plataforma sobre la que se construye todo lo demás), qué son los protocolos de Internet y cómo se organizan en capas, cómo se distinguen el frontend y el backend dentro de una aplicación web, y qué roles profesionales existen alrededor de esa división (frontend developer, backend developer, full stack developer, DevOps engineer y software architect).

## Ingeniería de software

La **ingeniería de software** es la disciplina que aplica principios de ingeniería (métodos sistemáticos, medibles y repetibles) al diseño, desarrollo, prueba y mantenimiento de software. La idea central es tratar la construcción de software no como un oficio artesanal e improvisado, sino como un proceso de ingeniería: con etapas definidas, documentación, control de calidad y capacidad de mantenimiento a lo largo del tiempo.

Esta disciplina abarca más que la escritura de código. Incluye actividades como el relevamiento de requisitos (entender qué necesita resolver el software y para quién), el diseño de la arquitectura (cómo se organizan sus componentes y cómo se comunican entre sí), la implementación, las pruebas (verificar que el software funciona como se espera) y el mantenimiento (corregir errores y adaptar el sistema a necesidades que cambian con el tiempo). La ingeniería de software le da a la materia su marco general: los conceptos de arquitectura web que se estudian a lo largo de la materia son, en definitiva, decisiones de ingeniería de software aplicadas al contexto específico de la Web.

## Desarrollo de software

El **desarrollo de software** es el conjunto de actividades concretas mediante las cuales se concibe, especifica, diseña, programa, documenta, prueba y corrige el software. Si la ingeniería de software es el marco disciplinar, el desarrollo de software es la actividad práctica dentro de ese marco: es el proceso que efectivamente produce el sistema, siguiendo (con mayor o menor formalidad, según el contexto y la metodología elegida) las etapas que la ingeniería de software propone.

En la práctica, el desarrollo de software rara vez ocurre en un único paso. Suele organizarse en ciclos o iteraciones, donde se construye una versión inicial, se la evalúa, y se ajusta el resultado antes de continuar. Existen distintas metodologías para organizar este proceso (por ejemplo, enfoques ágiles frente a enfoques más tradicionales o en cascada), pero todas comparten el mismo objetivo: convertir una necesidad o un requisito en un sistema de software que funcione de manera confiable.

Un ejemplo simple de este enfoque iterativo es el **modelo de prototipado evolutivo** (*evolutionary prototyping*): se parte de requisitos iniciales, se construye una versión de prueba, y esa versión se somete a validación con el usuario antes de decidir si el sistema está listo para entregarse o si necesita otra vuelta de ajustes.

```mermaid
flowchart TD
    A["Requisitos iniciales"] --> B["Diseño y desarrollo"]
    B --> C["Validación con el usuario"]
    C --> D{"Aceptación del usuario"}
    D -->|"No"| E["Retroalimentación con nuevos requisitos"]
    E --> B
    D -->|"Sí"| F["Entrega del sistema"]

    style A fill:#c6efce,stroke:#2e7d32,color:#1b1b1b
    style B fill:#e6cff2,stroke:#8e44ad,color:#1b1b1b
    style C fill:#d9d9d9,stroke:#666666,color:#1b1b1b
    style D fill:#fff2ac,stroke:#b8960c,color:#1b1b1b
    style E fill:#fcd9a5,stroke:#d2691e,color:#1b1b1b
    style F fill:#a9d6f5,stroke:#1f6fb2,color:#1b1b1b
```

**Figura 1 — Modelo de prototipado evolutivo.** A partir de los requisitos iniciales se diseña y desarrolla una versión del sistema, que se valida con el usuario; si no es aceptada, la retroalimentación con nuevos requisitos vuelve a alimentar el diseño, y el ciclo se repite hasta lograr la aceptación y entregar el sistema.

## La historia de Internet

El software no se desarrolla en el vacío: siempre se construye sobre una plataforma que condiciona qué es posible y qué no. En esta materia esa plataforma es la Web, y la Web, a su vez, funciona sobre Internet. Conocer cómo se llegó hasta acá no es una curiosidad histórica: explica por qué las decisiones de diseño de esta infraestructura (estándares abiertos, ausencia de una autoridad central, redes que toleran fallas) tienen la forma que tienen.

Una aclaración previa: **Internet** y **la Web** no son sinónimos. Internet es la red global de redes de computadoras interconectadas; la Web es un servicio que funciona sobre esa red, igual que el correo electrónico o la videoconferencia. Tienen historias distintas, y la de Internet es bastante anterior.

### De los antecedentes a la conmutación de paquetes

Las primeras redes de comunicación eléctrica fueron punto a punto: el telégrafo y, más tarde, el télex conectaban dos extremos a la vez. Con las computadoras digitales y, a fines de los años cincuenta, el **tiempo compartido** (*time-sharing*: varios usuarios, desde terminales remotas conectadas por línea telefónica, usando una misma computadora) surgió una idea nueva: si las personas ya podían acceder a una máquina distante, ¿por qué no conectar las máquinas entre sí?

Quien la formuló con más claridad fue J. C. R. Licklider. En 1960 publicó *Man–Computer Symbiosis* y, en octubre de 1962, pasó a dirigir la Information Processing Techniques Office (IPTO) de ARPA, la agencia de investigación avanzada del Departamento de Defensa de Estados Unidos. En sus memorandos de 1963 llamó a su comunidad de investigadores la *Intergalactic Computer Network*: una red que permitiera compartir recursos entre centros de cómputo dispersos.

Faltaba resolver una cuestión técnica: cómo transportar los datos. La telefonía usa **conmutación de circuitos**: antes de hablar se reserva un camino dedicado entre ambos extremos, y ese camino queda ocupado durante toda la llamada, se hable o no. Para el tráfico de las computadoras, que se envía en ráfagas, resulta ineficiente. La alternativa es la **conmutación de paquetes**: el mensaje se divide en bloques pequeños; cada bloque (el **paquete**) lleva la información de destino y viaja de forma independiente por una infraestructura compartida; el receptor los reensambla. Paul Baran (RAND Corporation) trabajó a comienzos de los años sesenta en diseños de este tipo para redes militares capaces de sobrevivir a la pérdida de nodos, y Donald Davies (National Physical Laboratory, Reino Unido) desarrolló la idea desde 1965 y la bautizó *packet switching*. Leonard Kleinrock aportó la teoría matemática para analizar el rendimiento de estas redes.

### ARPANET y las redes que compitieron con ella

En octubre de 1967, Larry Roberts presentó la propuesta de la «red ARPA»: computadoras especializadas llamadas **IMP** (*Interface Message Processor*) se encargarían de las tareas de red en cada sitio, de modo que las computadoras anfitrionas (*hosts*) solo tuvieran que comunicarse con su IMP. La construcción se contrató a la empresa Bolt Beranek and Newman (BBN). El 29 de octubre de 1969, a las 22:30, se transmitió el primer mensaje entre dos computadoras de la red: de la Universidad de California en Los Ángeles (UCLA) al Stanford Research Institute (SRI). Se intentaba escribir *login*; el sistema alcanzó a transmitir «lo» y se cayó. Hacia fines de 1969 los nodos conectados eran cuatro: UCLA, SRI, la Universidad de California en Santa Bárbara y la Universidad de Utah.

Un detalle cultural con consecuencias duraderas: en abril de 1969, Steve Crocker publicó el **RFC 1** (*Request for Comments*, «solicitud de comentarios»), un documento deliberadamente informal que invitaba a opinar. De esa práctica nació la serie de RFC, que desde entonces documenta los protocolos de Internet y que se retoma en la sección siguiente. En 1970 se completó el primer protocolo entre *hosts* de ARPANET, el *Network Control Program* (NCP), y en 1973 la red cruzó fronteras con enlaces a Noruega (NORSAR) y al University College London.

ARPANET no estuvo sola. En el Reino Unido, el equipo del NPL fue el primero en usar la palabra *protocolo* con su sentido moderno de comunicación de datos (1967). En Francia, Louis Pouzin dirigió desde 1972 la red CYCLADES, que sostuvo que los *hosts* (y no la red) debían ser los responsables de la entrega confiable, sobre un servicio de paquetes sin garantías. En 1976 se aprobó X.25, el estándar de las redes públicas de datos (Telenet, Datapac, Transpac), basado en circuitos virtuales. Entre 1979 y 1980 aparecieron UUCP y Usenet, que intercambiaban mensajes entre computadoras usando líneas telefónicas comunes.

El resultado era un archipiélago: cada red tenía sus propios formatos de mensaje, sus propias direcciones y sus propias garantías, y no podían comunicarse entre sí. El paso siguiente fue interconectarlas.

### TCP/IP: la red de redes

En 1972 se formó el International Network Working Group, con participantes de Estados Unidos, el Reino Unido y Francia, para atacar ese problema. Dos de sus integrantes, Vint Cerf y Bob Kahn, publicaron en mayo de 1974 el diseño de un protocolo común de interconexión: en lugar de intentar uniformar todas las redes, se agregaba por encima de ellas una capa común, y la confiabilidad se delegaba en los *hosts* (una idea heredada de CYCLADES). En diciembre de 1974, el RFC 675 (*Transmission Control Program*) incluyó el primer uso documentado de la palabra *internet*, como abreviatura de *internetwork*: una «red de redes».

El protocolo inicial era uno solo. En 1978 se lo dividió en dos: **IP** (*Internet Protocol*), encargado de llevar paquetes entre redes, y **TCP** (*Transmission Control Protocol*), encargado de la entrega confiable. El 22 de noviembre de 1977 se había demostrado el esquema con tres redes distintas interconectadas (ARPANET, PRNET y SATNET). Las especificaciones de IP y TCP (RFC 791 y RFC 793) se publicaron en septiembre de 1981, y el 1 de enero de 1983 ARPANET migró de NCP a TCP/IP en lo que se conoce como *flag day*: un cambio en el que todos los *hosts* debían convertirse al mismo tiempo. Esa fecha suele considerarse el nacimiento de Internet tal como hoy se la entiende.

El crecimiento volvió inviable otra práctica: hasta entonces, la correspondencia entre nombres de máquinas y direcciones se resolvía con un único archivo (`HOSTS.TXT`) distribuido desde SRI. En 1983, Paul Mockapetris (USC/ISI) propuso el **Sistema de Nombres de Dominio** (*Domain Name System*, DNS), especificado primero en los RFC 882 y 883 (noviembre de 1983) y reemplazado por los RFC 1034 y 1035 en 1987.

### De la red académica a la red global

Durante los años ochenta, ARPANET dejó de ser la única red TCP/IP. La National Science Foundation (NSF) financió CSNET (desde 1981) y luego NSFNET (1986), una red troncal (*backbone*) de 56 kbit/s para conectar centros de supercómputo. Se saturó enseguida: en 1988 se la mejoró a 1,5 Mbit/s y en 1991 a 45 Mbit/s. Estas redes eran de uso no comercial. En 1990 se dio de baja ARPANET, porque NSFNET y los puntos de intercambio la volvían innecesaria; en 1992 una ley permitió que NSFNET se conectara con redes comerciales, y en abril de 1995 la NSF dejó de financiar la troncal. El tráfico pasó a manos de proveedores comerciales (**ISP**, *Internet Service Provider*), y las restricciones al uso comercial desaparecieron.

En paralelo, TCP/IP debió competir con la propuesta de los organismos de estandarización internacionales: el modelo OSI. Esa disputa, que se extendió entre fines de los ochenta y principios de los noventa, se conoce como las «guerras de protocolos». TCP/IP llegó a ella con ventajas prácticas: el Departamento de Defensa lo había declarado estándar para sus redes en marzo de 1982, existían implementaciones funcionando, y fabricantes como IBM, AT&T y DEC lo adoptaron pese a sus propios protocolos propietarios.

El peso de Internet creció con rapidez. La proporción de la información de telecomunicaciones bidireccionales que circulaba por Internet fue del 1 % en 1993, del 51 % en 2000 y de más del 97 % en 2007.

```mermaid
timeline
    title Internet, de las ideas a la red comercial
    section Ideas y primeras redes
        1962 : Licklider dirige el IPTO de ARPA
        1965 : Davies propone la conmutación de paquetes
        1969 : Primer mensaje entre UCLA y SRI : Cuatro nodos en ARPANET
    section Interconexión
        1974 : Cerf y Kahn publican el diseño de TCP
        1981 : RFC 791 y RFC 793 especifican IP y TCP
        1983 : Flag day de TCP/IP en ARPANET : Nace el DNS
    section Expansión
        1986 : NSFNET a 56 kbit/s
        1990 : Se da de baja ARPANET
        1995 : La NSF deja de financiar la troncal y pasa a los ISP
        2011 : Se agota el stock de direcciones IPv4 de IANA
```

**Figura 2 — Línea de tiempo de Internet.** Hitos desde las ideas de Licklider hasta la privatización de la red troncal, y el agotamiento de las direcciones IPv4, que se explica en la sección de protocolos.

### La Web nace sobre Internet

Casi al mismo tiempo, en un laboratorio de física de Suiza, alguien resolvía un problema mucho más modesto: cómo compartir documentos. Esa solución terminaría siendo el servicio más usado de la red.

Sus ideas previas son anteriores a las computadoras en red. En 1945, Vannevar Bush describió en el ensayo *As We May Think* el *memex*, un dispositivo para enlazar documentos; Ted Nelson (Project Xanadu) y Douglas Engelbart (NLS) se inspiraron en esa visión y desarrollaron en los años sesenta sistemas de **hipertexto** (texto con enlaces a otros textos). En 1980, Tim Berners-Lee, entonces consultor en el CERN (laboratorio europeo de física de partículas), construyó ENQUIRE, una base de datos personal basada en enlaces entre páginas.

El CERN era además un entorno propicio: usaba TCP/IP en sus computadoras Unix desde mediados de los años ochenta y, en 1989, abrió sus primeras conexiones externas a Internet. Con miles de investigadores, computadoras heterogéneas y documentación dispersa, el problema de encontrar y compartir información era real. En marzo de 1989, Berners-Lee presentó la propuesta *Information Management: A Proposal*, que describía un sistema de información enlazado a partir de una base de hipertexto, y su supervisor lo alentó a implementarlo en una estación NeXT. El proyecto se apoyó en tres tecnologías, que siguen siendo el núcleo de la Web: un identificador universal de documentos (hoy **URL**), un lenguaje de marcado (**HTML**) y un protocolo de transferencia (**HTTP**), con una arquitectura cliente-servidor.

Entre octubre y diciembre de 1990 se construyó el primer navegador, que también era editor, bautizado *WorldWideWeb*; el primer servidor (`nxoc01.cern.ch`, luego `info.cern.ch`) y la primera página, y hacia Navidad de ese año había demostraciones funcionando. Nicola Pellow desarrolló después un navegador de modo línea que funcionaba en cualquier terminal. En agosto de 1991 Berners-Lee publicó en el grupo de noticias `alt.hypertext` la disponibilidad del software y, en septiembre, el primer servidor fuera de Europa se puso en marcha en el SLAC, en California.

Una decisión de diseño de esa etapa merece atención: los enlaces son **unidireccionales**, de modo que cualquiera puede enlazar a una página sin pedir permiso a su dueño. Eso hizo posible el crecimiento descentralizado de la Web, pero tiene un costo conocido: si la página destino cambia de lugar o desaparece, el enlace queda roto (*link rot*).

El salto a la masividad llegó en 1993. El 30 de abril, los directores del CERN declararon que la tecnología de la Web podía usarse libremente, sin cargos. Ese mismo año el NCSA (Universidad de Illinois) lanzó Mosaic, el navegador de Marc Andreessen: la versión alfa para X Window apareció en febrero y, en septiembre, hubo versiones para X, Windows y Macintosh. En marzo de 1994, Andreessen y sus colegas dejaron el NCSA para fundar Mosaic Communications Corporation, que luego se llamaría Netscape. El 1 de octubre de 1994, Berners-Lee fundó el **World Wide Web Consortium (W3C)** en el MIT, con apoyo de DARPA y de la Comisión Europea, para mantener los estándares de la Web abiertos.

Los años noventa fueron los de la «guerra de los navegadores» entre Netscape Navigator e Internet Explorer: cada uno incorporaba funciones propias, lo que volvió urgente la estandarización. En 1995 llegó JavaScript, que sumó comportamiento programable a las páginas; CSS se incorporó para separar la presentación del contenido. A fines de esa década se produjo la burbuja de las «puntocom». El término *Web 2.0* apareció en 1999 y se popularizó en 2004, con la combinación de contenido generado por los usuarios, interactividad y aplicaciones que actualizan la página sin recargarla (AJAX); no designa un cambio técnico en los protocolos, sino un cambio de uso.

```mermaid
timeline
    title La Web, de la propuesta a los estándares
    section Antecedentes
        1945 : Bush describe el memex
        1980 : Berners-Lee construye ENQUIRE en el CERN
    section Nacimiento
        1989 : Propuesta Information Management
        1990 : Navegador WorldWideWeb, primer servidor y primera página
        1991 : Anuncio público en alt.hypertext
    section Masificación
        1993 : El CERN libera la tecnología sin cargos : Mosaic en todas las plataformas
        1994 : Se funda Mosaic Communications, luego Netscape : Nace el W3C
        1995 : JavaScript debuta en Netscape Navigator
        2004 : Se populariza el término Web 2.0
```

**Figura 3 — Línea de tiempo de la Web.** Desde el memex de Bush hasta la popularización del término Web 2.0; entre 1989 y 1994 se construyen sus tecnologías básicas y se las libera.

Con esta historia a la vista, la relación entre ambos conceptos queda clara: la Web es una aplicación más, entre muchas, que usa Internet como medio de transporte. Internet provee la conectividad entre máquinas; la Web agrega, por encima, identificadores (URL), un formato de documentos (HTML) y un protocolo de intercambio (HTTP).

```mermaid
flowchart TB
    subgraph S["Servicios y aplicaciones"]
        W["La Web<br/>URL, HTML, HTTP"]
        M["Correo electrónico<br/>SMTP"]
        F["Transferencia de archivos<br/>FTP"]
        V["Videoconferencia"]
    end
    I["Internet<br/>red global de redes interconectadas mediante TCP/IP"]
    S --> I

    style W fill:#a9d6f5,stroke:#1f6fb2,color:#1b1b1b
    style M fill:#d9d9d9,stroke:#666666,color:#1b1b1b
    style F fill:#d9d9d9,stroke:#666666,color:#1b1b1b
    style V fill:#d9d9d9,stroke:#666666,color:#1b1b1b
    style I fill:#c6efce,stroke:#2e7d32,color:#1b1b1b
```

**Figura 4 — Internet y la Web.** Internet es la infraestructura común; la Web es uno de los servicios que funcionan sobre ella, junto con el correo electrónico, la transferencia de archivos o la videoconferencia.

## Protocolos de Internet

La historia anterior deja una pregunta práctica: ¿cómo lograron comunicarse máquinas de fabricantes distintos, conectadas a redes de tecnologías distintas? La respuesta son los **protocolos**.

### Qué es un protocolo

Un **protocolo** es un conjunto de reglas acordadas que definen cómo se comunican dos o más partes: qué formato tienen los mensajes, en qué orden se intercambian y qué hacer cuando algo sale mal. Funciona como una conversación telefónica: ambos saben que primero se saluda, que se espera la respuesta y que, si la línea se corta, se vuelve a llamar. La diferencia es que aquí los interlocutores son programas, y no pueden improvisar: si dos implementaciones interpretan un mismo mensaje de manera distinta, la comunicación falla.

Por eso los protocolos de Internet son **estándares abiertos**: sus especificaciones son públicas y cualquiera puede implementarlas sin pedir permiso. Se publican como **RFC** y se mantienen en la **IETF** (*Internet Engineering Task Force*), una comunidad abierta de ingenieros e investigadores. Jonathan Postel, desde el USC/ISI, fue durante años el editor de la serie de RFC. Un principio que él formuló aparece en las especificaciones de IP y TCP: **ser conservador al enviar y liberal al recibir**. Es decir, cada implementación debe enviar mensajes bien formados, pero tolerar los mensajes que pueda interpretar aunque tengan pequeñas irregularidades. Ese principio favoreció la interoperabilidad entre implementaciones muy diversas.

### La pila TCP/IP

El conjunto de protocolos que se desarrolló a partir de TCP e IP se conoce como **pila TCP/IP** (*Internet protocol suite*), y en sus inicios también se lo llamó modelo DoD, porque lo financió el Departamento de Defensa. Su idea central es la **división en capas**: cada capa resuelve un problema acotado y ofrece un servicio a la capa superior, sin que esta tenga que conocer cómo está resuelto. Así, quien escribe una aplicación no necesita saber si el dispositivo está conectado por cable o por Wi-Fi.

La especificación de los requisitos para los *hosts* (RFC 1122, octubre de 1989) organiza la pila en cuatro capas, que van de lo más cercano al medio físico a lo más cercano al usuario:

| Capa | Responsabilidad | Unidad de datos | Ejemplos |
|------|-----------------|-----------------|----------|
| **Aplicación** | Intercambio de datos entre procesos (programas) de aplicación | Mensaje | HTTP, DNS, SMTP, FTP, SSH, TLS |
| **Transporte** | Comunicación entre *hosts*, identificando el proceso destino mediante un puerto | Segmento (TCP) o datagrama (UDP) | TCP, UDP, QUIC |
| **Internet** | Direccionamiento y enrutamiento de paquetes entre redes independientes | Paquete (datagrama IP) | IP (v4 y v6), ICMP |
| **Enlace** | Transmisión dentro de una única red local (un salto) | Trama | Ethernet, Wi-Fi, ARP |

```mermaid
flowchart TB
    A["Aplicación<br/>HTTP · DNS · SMTP · SSH · TLS"]
    T["Transporte<br/>TCP · UDP · QUIC"]
    N["Internet<br/>IP (v4 y v6) · ICMP"]
    L["Enlace<br/>Ethernet · Wi-Fi · ARP"]
    A --> T --> N --> L

    style A fill:#a9d6f5,stroke:#1f6fb2,color:#1b1b1b
    style T fill:#e6cff2,stroke:#8e44ad,color:#1b1b1b
    style N fill:#c6efce,stroke:#2e7d32,color:#1b1b1b
    style L fill:#fcd9a5,stroke:#d2691e,color:#1b1b1b
```

**Figura 5 — Las cuatro capas de la pila TCP/IP.** De arriba hacia abajo: la aplicación genera los datos, el transporte los entrega al proceso correcto, la capa de Internet los lleva entre redes y el enlace los transmite por el medio local.

Conviene detenerse en las dos capas centrales, que son las que le dieron nombre a la pila:

- **IP (capa de Internet)** ofrece un servicio de entrega **sin garantías**: cada paquete se enruta de forma independiente y puede perderse, duplicarse o llegar desordenado. A cambio, es simple y funciona sobre cualquier red. Las direcciones IPv4 tienen 32 bits y las IPv6, 128 bits.
- **TCP (capa de transporte)** construye, sobre ese servicio poco confiable, una comunicación **orientada a conexión** con entrega ordenada, retransmisión de lo perdido y control de congestión. **UDP**, en cambio, es un protocolo sin conexión ni garantías de entrega, con una verificación de integridad mínima, útil cuando importa más la baja latencia que la confiabilidad. **QUIC** es un protocolo de transporte más reciente, que se apoya sobre UDP; su relación con HTTP se aborda en otro apunte.

### Encapsulamiento

Cuando una aplicación envía datos, cada capa los envuelve agregando su propia **cabecera** con la información que necesita su contraparte en el otro extremo. Este proceso se llama **encapsulamiento**. El receptor hace el camino inverso: cada capa lee su cabecera, la retira y entrega el contenido a la capa superior.

```mermaid
flowchart TB
    A["Aplicación<br/>Mensaje HTTP: GET /index.html"]
    T["Transporte<br/>Segmento TCP = cabecera TCP + mensaje HTTP<br/>puertos de origen y de destino"]
    N["Internet<br/>Paquete IP = cabecera IP + segmento TCP<br/>direcciones IP de origen y de destino"]
    L["Enlace<br/>Trama = cabecera + paquete IP + cola<br/>direcciones MAC de origen y de destino"]
    A -->|"se encapsula en"| T -->|"se encapsula en"| N -->|"se encapsula en"| L

    style A fill:#a9d6f5,stroke:#1f6fb2,color:#1b1b1b
    style T fill:#e6cff2,stroke:#8e44ad,color:#1b1b1b
    style N fill:#c6efce,stroke:#2e7d32,color:#1b1b1b
    style L fill:#fcd9a5,stroke:#d2691e,color:#1b1b1b
```

**Figura 6 — Encapsulamiento de un mensaje HTTP.** El mensaje de la aplicación se envuelve sucesivamente en un segmento TCP, un paquete IP y una trama de enlace.

Un detalle sutil: los *routers* intermedios solo inspeccionan hasta la capa de Internet para decidir hacia dónde reenviar el paquete. La trama de enlace se descarta y se reconstruye en cada salto (porque cada red local tiene sus propias direcciones), mientras que las direcciones IP de origen y de destino y el segmento TCP se mantienen de un extremo al otro. Es una simplificación útil, no una regla absoluta: en cada salto el *router* actualiza algunos campos de la cabecera IP (por ejemplo, decrementa el TTL y recalcula su verificación de integridad), y un dispositivo NAT puede reescribir direcciones y puertos. Los puertos de destino (por ejemplo, 80 para HTTP y 443 para HTTPS) permiten que el sistema operativo del servidor entregue los datos al programa correcto.

### El principio extremo a extremo

El diseño de TCP/IP sigue el **principio extremo a extremo** (*end-to-end principle*): la red se limita a transportar paquetes de forma eficiente, y la «inteligencia» (confiabilidad, cifrado, lógica de aplicación) se ubica en los extremos. Es una idea que se remonta al trabajo de Davies en el NPL y a CYCLADES, y que Jerome Saltzer, David Reed y David Clark formalizaron en 1984. Su consecuencia práctica es enorme: como la red no sabe nada de las aplicaciones, cualquiera puede crear una nueva (la Web fue una de ellas) sin pedir cambios a la infraestructura. Es el fundamento técnico de que Internet sea una plataforma abierta a la innovación. El principio tiene excepciones en la práctica: los *firewalls*, la traducción de direcciones (NAT) y las cachés web interponen lógica en el medio de la red.

### Comparación con el modelo OSI

El modelo **OSI** (*Open Systems Interconnection*) propone siete capas, y TCP/IP, que es anterior, no está pensado para ajustarse a él. Las funciones de las capas de aplicación, presentación y sesión de OSI quedan agrupadas en la única capa de aplicación de TCP/IP, y TCP/IP no define una capa física, que queda fuera de su alcance. Aun así, OSI sigue usándose como vocabulario de referencia: cuando se habla de «capa 4» o «capa 7» se hace referencia a su numeración (transporte y aplicación, respectivamente). Existen, además, otras variantes de la pila con tres a siete capas; las fuentes primarias de la IETF describen cuatro.

### IPv4 e IPv6

IPv4 usa direcciones de 32 bits, lo que da 4 294 967 296 direcciones posibles, una cifra que se quedó corta ante el crecimiento de Internet. El 3 de febrero de 2011 se agotó el stock de direcciones IPv4 que IANA, la entidad que coordina el espacio de direcciones global, asignaba a los registros regionales. La solución de fondo es **IPv6**, con direcciones de 128 bits, especificado en 1998 (RFC 2460) y actualizado en 2017 (RFC 8200). Ambas versiones conviven, y mientras tanto el NAT permite que muchos dispositivos compartan una dirección pública.

### Dónde está HTTP

HTTP, el protocolo con el que trabaja la Web, es un protocolo de la **capa de aplicación**. Se apoya en el transporte, que le entrega los datos completos y en orden, y deja a las capas inferiores el trabajo de llevarlos a destino. Su especificación detallada se desarrolla en otro apunte; lo que importa por ahora es su ubicación en la pila y su carácter de conversación entre dos extremos: quien pide y quien responde.

## Frontend y backend

Los protocolos describen cómo se conversa; falta ver quiénes conversan. En una aplicación web, los dos extremos de esa conversación se construyen con disciplinas, herramientas y equipos distintos. Esa es la división entre frontend y backend.

Toda aplicación web moderna suele dividirse, a los fines de su desarrollo, en dos grandes capas: el frontend y el backend. Distinguir con claridad qué responsabilidad tiene cada una es una de las primeras intuiciones necesarias para entender la arquitectura de cualquier sistema web.

- **Frontend.** Es la parte de la aplicación con la que el usuario interactúa directamente: lo que se muestra y se ejecuta en el navegador. Comprende la interfaz visual, la maquetación de las páginas y el comportamiento interactivo del lado del cliente, típicamente construido con HTML (estructura del contenido), CSS (presentación visual) y JavaScript (comportamiento e interactividad). El frontend es responsable de la experiencia de usuario: cómo se ve la aplicación y cómo responde a las acciones de quien la usa.
- **Backend.** Es la parte de la aplicación que corre en el servidor, fuera del alcance directo del usuario. Se encarga de la lógica de negocio, el acceso y almacenamiento de datos (por ejemplo, en una base de datos), la autenticación de usuarios y la exposición de servicios que el frontend consume, generalmente a través de una API. El backend es responsable de que los datos se procesen correctamente, de manera segura y consistente, independientemente de qué cliente (un navegador, una aplicación móvil, otro servidor) esté solicitando la información.

Ambas capas se comunican entre sí, casi siempre mediante el protocolo HTTP, el protocolo de la capa de aplicación presentado en la sección anterior: el frontend envía solicitudes (*requests*) al backend, y el backend responde con los datos o el resultado de la operación solicitada. Esta división de responsabilidades (presentación e interacción de un lado, lógica y datos del otro) es la base sobre la que se apoya la arquitectura de la inmensa mayoría de las aplicaciones web actuales, y es el punto de partida conceptual para todo lo que sigue en la materia.

## Roles dentro del desarrollo web

Esta división entre frontend y backend se refleja también en los roles profesionales del sector. Conocer sus nombres y responsabilidades básicas ayuda a ubicar, más adelante, en qué parte del stack se sitúa cada tema de la materia.

- **Frontend developer.** Se dedica a construir la interfaz de usuario de un sitio o aplicación, asegurando que se vea bien y sea fácil de usar. Trabaja principalmente con HTML (estructura), CSS (presentación) y JavaScript (interactividad), a menudo con la ayuda de frameworks como React o Vue, y colabora con diseñadores y con el equipo de backend para integrar la interfaz con los datos reales.
- **Backend developer.** Se dedica a crear y mantener los componentes del lado servidor: desarrollo de APIs, operaciones sobre bases de datos, gestión de autenticación, integración con servicios externos y optimización del rendimiento. Suele trabajar con lenguajes como Python, Java, PHP, JavaScript (sobre Node.js) o .NET, junto con bases de datos relacionales o no relacionales.
- **Full stack developer.** Combina habilidades de frontend y de backend: puede construir tanto la interfaz de usuario como la lógica de negocio, las bases de datos y las APIs que la sustentan, y a menudo también participa en llevar el producto a producción. No implica necesariamente ser experto absoluto en cada tecnología, sino poder cubrir cualquier parte del proceso de desarrollo web cuando es necesario.
- **DevOps engineer.** Actúa como puente entre los equipos de desarrollo y de operaciones, con el objetivo de acelerar la entrega de software sin sacrificar calidad. Sus responsabilidades incluyen automatizar pipelines de integración y despliegue continuo (CI/CD), gestionar infraestructura (frecuentemente en la nube, con contenedores como Docker o Kubernetes), y configurar monitoreo y alertas para mantener sistemas escalables y resilientes.
- **Software architect.** Es responsable de las decisiones técnicas de alto nivel sobre cómo se organiza un sistema: qué componentes lo integran, cómo se comunican entre sí, qué tecnologías se adoptan y qué compromisos (*trade-offs*) se asumen entre atributos como rendimiento, escalabilidad, seguridad y mantenibilidad. A diferencia de un rol centrado en la implementación día a día, el software architect piensa la estructura general del sistema y guía al equipo de desarrollo para que esas decisiones se respeten de forma consistente.

## Bibliografía

- Wikipedia (en). *Software engineering*. https://en.wikipedia.org/wiki/Software_engineering
- Wikipedia (en). *Software development*. https://en.wikipedia.org/wiki/Software_development
- Wikipedia (en). *Software development* — Figura del modelo de prototipado evolutivo (Evolutionary prototyping model). https://en.wikipedia.org/wiki/Software_development#/media/File:Evolutionary_prototyping_model.jpg
- Wikipedia (en). *History of the Internet*. https://en.wikipedia.org/wiki/History_of_the_internet
- Wikipedia (en). *History of the World Wide Web*. https://en.wikipedia.org/wiki/History_of_the_World_Wide_Web
- Wikipedia (en). *Internet protocol suite*. https://en.wikipedia.org/wiki/Internet_protocol_suite
- Internet Society. *Brief History of the Internet*. https://www.internetsociety.org/internet/history-internet/brief-history-internet/
- W3C. *A Little History of the World Wide Web*. https://www.w3.org/History.html
- Berners-Lee, T. (1989). *Information Management: A Proposal*. CERN. https://www.w3.org/History/1989/proposal.html
- Kleinrock, L. *The first message on the Internet* (UCLA). https://www.lk.cs.ucla.edu/internet_first_words.html
- Number Resource Organization. *Free Pool of IPv4 Address Space Depleted* (3 de febrero de 2011). https://www.nro.net/ipv4-free-pool-depleted/
- Crocker, S. (1969). *RFC 1 — Host Software*. https://www.rfc-editor.org/rfc/rfc1
- Postel, J. (1981). *RFC 791 — Internet Protocol*. https://www.rfc-editor.org/rfc/rfc791
- Postel, J. (1981). *RFC 793 — Transmission Control Protocol*. https://www.rfc-editor.org/rfc/rfc793
- Braden, R. (ed.) (1989). *RFC 1122 — Requirements for Internet Hosts — Communication Layers*. https://www.rfc-editor.org/rfc/rfc1122
- Mockapetris, P. (1983). *RFC 882 — Domain Names: Concepts and Facilities*. https://www.rfc-editor.org/rfc/rfc882
- Mockapetris, P. (1987). *RFC 1034 — Domain Names: Concepts and Facilities*. https://www.rfc-editor.org/rfc/rfc1034
- Deering, S. y Hinden, R. (1998). *RFC 2460 — Internet Protocol, Version 6 (IPv6) Specification*. https://www.rfc-editor.org/rfc/rfc2460
- Deering, S. y Hinden, R. (2017). *RFC 8200 — Internet Protocol, Version 6 (IPv6) Specification*. https://www.rfc-editor.org/rfc/rfc8200
- AWS (es). *The difference between frontend and backend*. https://aws.amazon.com/es/compare/the-difference-between-frontend-and-backend/
- roadmap.sh. *Frontend Developer Roadmap*. https://roadmap.sh/frontend?fl=1
- roadmap.sh. *Backend Developer Roadmap*. https://roadmap.sh/backend
- roadmap.sh. *Full Stack Developer Roadmap*. https://roadmap.sh/full-stack
- roadmap.sh. *DevOps Roadmap*. https://roadmap.sh/devops
- roadmap.sh. *Software Architect Roadmap*. https://roadmap.sh/software-architect
