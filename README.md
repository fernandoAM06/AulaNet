
# AulaNet

## Fase 1: Constitución del equipo, lluvia de ideas y definición del proyecto



### 1.1. Revision de proyectos anteriores e inspiracion

Antes de empezar con nuestro proyecto, revisamos los ejemplos de trabajos del curso anterior que estan disponibles en la plataforma. Aunque ya teniamos una idea clara de hacer una liga fantasy pero eso era tener un nivel de programacion muy alto. Al final terminamos eligiendo el protyecto generico.


### 1.2. Formacion del grupo de trabajo

Para realizar el proyecto se podia hacer solo o en pareja, nosotros decidimos trabajar en equipo de dos personas.

#### Modalidad: Proyecto en grupo
#### Integrantes:   Fernando Arias Moya y Selvin Anotonio Perdomo Rivera.

Elegimos trabajar juntos porque nos entendemos muy bien, aunque la no las mayoria de horas del proyecto las hace Fernando por que selvin tiene que hacer montaje no nos impide organizarnos cada semana. Ambos nos vamos a implicar en todas las partes del proyecto para aprender por igual.



## Fase 2: Propuesta del proyecto 

### 2.1. Clasificacion del proyecto 

En primer lugar, clasificamos nuestro proyecto dentro de la plataforma educativa en la categoria de Proyecto de desarrollo > Sistemas. Esta categoria encaja con la que vamos a montar, ya que el trabajo principal consiste en diseñar la red de una empresa o centro, configurar servidores, preparar servicios basicos(como DHCP, DNS, web y correo) y aplicar medidas de seguridad y copias de seguridad.


### 2.2. Definicion de la idea y problema a resolver

Tras validar nuestra propuesta con el profesor, definimos el proyecto bajo el nombre de AulaNet, una empresa virtual dedicada a diseñar y montar redes seguras para institutos y centros educativos perqueños o medianos.

#### Problema detectado: 
En muchos institutos todos los equipos comparten la misma red (secretaria, profesores, WI-FI del alumnado), lo que en riesgo la privacidad de los datos y la seguridad del centro. Ademas, muchos centros no cuentan con un tecnico informatico propio y contratar empresas externas resulta muy caro.

#### Nuestra solucion:
Diseñar y simular  en GNS3 una red ordenada. segura y facil de repetir en otros centros. Dividiremos la red en tres zonas separadas: una para administración y profesores, otra para alumnos y visitas, y una tercera para los servicios abiertos a internet (web y correo).


### 2.3. Alcance inicial y relacion con los modulos del ciclo

Para esta primera version del proyecto nos hemos marcado dejar funcionando el esquema completo de la red simulada en GNS3 con los servidores principales, la gestion de usuarios y carpetas compartidas, el correo, la pagina web coorporativa, la medidas de seguridad y toda la documentacion necesaria.

Este proyecto nos permite juntar lo que hemos aprendido en los distintos modulos de 2do de SMX.

#### Redes locales:
Disñeo, instalacion y separacion de  las diferentes zonas de red.

#### Seguridad informatica:
Proteccion de los equipos, control de accesos y copias de seguridad.

#### Aplicaciones Web:
Creación y puesta en marcha de la pagina web de la empresa.

#### Ofimatica y Digitalización:
Gestion de datos de usuarios, presupuestos, documentacion y explicación de como se trabaja la empresa.


## Fase 3: Definición del proyecto (Documento funcional)

### 3.1. Elaboracion y validación del documento funcional

Antes de empezar a montar y aconfigurar las maquinas virtuales, redactamos el Documento funcional del proyecto AulaNet, el cual cuando lo presentamos tuvimos algunos fallos y tuvimos que corregirlos varias veces pero al final lo valido el tutor. Este documento nos sirvio de guia para tener claro lo que teniamos que teniamos que hacer en nuestra red, comó se va a organizar y que pruebas tendriamos que hacer para que todo funcionara bien.


### 3.2. Requisitos principales y roles de usuario:

Para organizar el funcionamiento del instituto, definimos lo que el sistema debe hacer (requisitos funcionales) y como debe compaortarse (requisitos no funcionales):

#### VLAN 10 (Administracion y profesores - 10.10.10.0/24):
Zona privada con acceso a carpetas compartidas y gestion del centro.

#### VLAN 20 (Alumnos y visitantes - 10.20.20.0/24):
Red WI-FI aislada donde solo pueden salir a internet sin ver los equipos de secretaria o profesores.

#### VLAN 30 (Servidores del centro/DMZ - 10.30.30.0/24):
Zona centralizada donde estaran los servidores de web, correro, DNS y DHCP.

#### Servicios basicos y seguridad:
Los equipos recibiran su IP automaticamente (DHCP), podran entrar a la paginas por su nombre(DNS), cada trabajador entra su usuario con sus carpetas y correo, y se haran copias de seguridad mediante scripts en Bash.

#### Roles definidos:
diferenciamos tres tipos de usuarios: Administradores (nosotros, los tecnicos de AulaNet con control total), Usuarios (profesores y secretaria con acceso a sus carpetas y correo), Visitantes (alumnos conectados al WI-FI con permiso unicamente para navegar por internet).


### 3.3. Herramientas, gestión de riesgos y criterios de exito

Todo el entorno se montara de forma simulada utilizando GNS3 junto con VirtualBox, utiizando imagenes de routers/switches Cisco y Ubuntu Server.

Ademas dejamos previstos los posibles problemas que pueden surgir durante el montaje (como que el ordenador vaya lento con todas las maquinas encendidas, errores de red o que corronpa el archivo de GNS3) y como evitarlos: necesrias en cada momento, probando paso a paso y guardando copias semanales del proyecto. Por ultimo, fijamos una lista de pruebas finales (recibir Ip por DHCP, entrar por DNS, probar el correo y restaurar un archovo borrado) para dar el proyecto por terminado.


