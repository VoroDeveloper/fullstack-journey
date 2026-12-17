# 01. Terminal y Shell

## 1. Introducción

La terminal es una de las herramientas fundamentales para trabajar profesionalmente con Linux.

Permite interactuar con el sistema operativo mediante comandos, administrar archivos y directorios, ejecutar programas, gestionar procesos y automatizar tareas.

Como desarrolladores Full Stack, necesitamos dominar la terminal porque forma parte de nuestro entorno habitual de trabajo:

- Administración de servidores Linux.
- Desarrollo y ejecución de aplicaciones.
- Gestión de dependencias y paquetes.
- Automatización mediante scripts.
- Docker y contenedores.
- Integración y despliegue continuo (CI/CD).
- Administración de entornos cloud.

El objetivo de esta unidad es comprender cómo funciona la terminal, qué papel desempeña la shell y cómo Linux interpreta y ejecuta los comandos.

---

## 2. Terminal, Shell y Bash

Aunque habitualmente utilizamos estos términos indistintamente, representan conceptos diferentes.

### 2.1. Terminal

Es la aplicación que proporciona una interfaz para interactuar con el sistema operativo mediante texto.

Nos permite introducir comandos y visualizar sus resultados.

### 2.2. Shell

Es el intérprete de comandos que recibe las instrucciones introducidas en la terminal, las interpreta y gestiona su ejecución.

Existen diferentes implementaciones de shell:

- Bash.
- Zsh.
- Fish.
- Dash.

### 2.3. Bash

Bash (Bourne Again SHell) es una de las shells más utilizadas en Linux.

Además de interpretar comandos, permite:

- Crear scripts.
- Utilizar variables.
- Definir funciones.
- Trabajar con estructuras condicionales.
- Automatizar tareas.
- Encadenar comandos.

En nuestro entorno de desarrollo tenemos Bash configurada.

Para consultar la shell predeterminada del usuario:

```bash
echo $SHELL
```

Resultado en nuestro entorno:

```text
/bin/bash
```

Para consultar su versión:

```bash
bash --version
```

Versión instalada:

```text
GNU bash, versión 5.3.9(1)-release
```

**Importante:** `$SHELL` indica la shell configurada como predeterminada para el usuario. No necesariamente identifica el intérprete que está ejecutando cada terminal en ese momento.

---

## 3. Directorio de trabajo y usuario

Cada terminal mantiene un directorio de trabajo actual.

Este directorio sirve como referencia para resolver las rutas relativas utilizadas en los comandos.

### 3.1. Consultar el directorio actual

Comando:

```bash
pwd
```

Significado: Print Working Directory.

Muestra la ruta absoluta del directorio actual.

Ejemplo:

```text
/home/vorodeveloper
```

### 3.2. Consultar el usuario actual

Comando:

```bash
whoami
```

Muestra el nombre del usuario que está ejecutando los comandos.

Resultado:

```text
vorodeveloper
```

Linux utiliza usuarios, grupos y permisos para controlar el acceso a los recursos del sistema.

### 3.3. Directorio personal

Cada usuario dispone de un directorio personal (*home directory*).

Podemos consultar su ubicación mediante:

```bash
echo $HOME
```

Resultado:

```text
/home/vorodeveloper
```

Existen dos formas habituales de referenciar este directorio:

```bash
~
```

y:

```bash
$HOME
```

Por ejemplo:

```bash
cd ~
```

```bash
cd $HOME
```

Ambos comandos nos llevan al directorio personal del usuario.

---

## 4. Estructura básica de directorios

Linux utiliza una estructura jerárquica de archivos y directorios.

La raíz del sistema de archivos se representa mediante:

```text
/
```

A partir de ella se organiza todo el sistema.

Algunos directorios importantes:

| Directorio | Finalidad |
|---|---|
| `/` | Raíz del sistema de archivos. |
| `/home` | Directorios personales de los usuarios. |
| `/root` | Directorio personal del administrador root. |
| `/etc` | Archivos de configuración del sistema. |
| `/usr` | Programas, bibliotecas y recursos del sistema. |
| `/var` | Datos variables, registros y cachés. |
| `/tmp` | Archivos temporales. |
| `/bin` | Ejecutables esenciales, habitualmente integrado en `/usr/bin`. |
| `/sbin` | Herramientas administrativas, habitualmente integrado en `/usr/sbin`. |
| `/opt` | Software adicional. |
| `/dev` | Archivos de dispositivos. |
| `/proc` | Información virtual sobre procesos y el kernel. |
| `/sys` | Información virtual sobre dispositivos y el kernel. |

### 4.1. Referencias especiales de directorios

Linux utiliza tres referencias especialmente importantes:

| Referencia | Significado |
|---|---|
| `/` | Raíz del sistema. |
| `.` | Directorio actual. |
| `..` | Directorio padre. |
| `~` | Directorio personal del usuario. |

Ejemplo:

Si estamos en:

```text
/home/vorodeveloper
```

Ejecutar:

```bash
ls ..
```

Equivale a:

```bash
ls /home
```

Las rutas pueden ser absolutas o relativas.

Una ruta absoluta comienza desde `/`.

Una ruta relativa utiliza como referencia el directorio de trabajo actual.

---

## 5. Listado de archivos y directorios

El comando `ls` permite consultar el contenido de un directorio.

### 5.1. Listado básico

```bash
ls
```

Muestra los archivos y directorios visibles del directorio actual.

### 5.2. Listado detallado

```bash
ls -l
```

Muestra información adicional:

- Permisos.
- Número de enlaces.
- Propietario.
- Grupo.
- Tamaño.
- Fecha de modificación.
- Nombre.

### 5.3. Mostrar archivos ocultos

En Linux, los nombres que comienzan por un punto se consideran ocultos en los listados habituales.

Para mostrarlos:

```bash
ls -a
```

Para combinar el listado detallado y los archivos ocultos:

```bash
ls -la
```

Ejemplos de archivos y directorios ocultos de nuestro entorno:

| Elemento | Función |
|---|---|
| `.bash_history` | Historial de comandos de Bash. |
| `.bash_logout` | Instrucciones ejecutadas al finalizar determinadas sesiones de Bash. |
| `.bashrc` | Configuración de Bash para shells interactivas. |
| `.profile` | Configuración del entorno al iniciar sesión. |
| `.ssh` | Configuración y claves SSH. |
| `.gitconfig` | Configuración personal de Git. |
| `.cache` | Datos de caché. |
| `.config` | Configuración de aplicaciones. |
| `.local` | Datos y aplicaciones específicos del usuario. |
| `.vscode` | Datos de configuración de Visual Studio Code. |

**Importante:** que un archivo comience por un punto no significa necesariamente que sea un archivo de configuración. Es simplemente una convención para identificar elementos ocultos.

---

## 6. Interpretación de permisos e información de archivos

Cuando ejecutamos:

```bash
ls -la
```

Obtenemos información detallada.

Ejemplo:

```text
drwxr-x--- 19 vorodeveloper vorodeveloper 4096 Dec 17 06:58 .
```

La información se organiza en diferentes columnas:

| Campo | Valor | Significado |
|---|---|---|
| Permisos | `drwxr-x---` | Permisos de acceso. |
| Enlaces | `19` | Número de enlaces asociados al directorio. |
| Propietario | `vorodeveloper` | Usuario propietario. |
| Grupo | `vorodeveloper` | Grupo propietario. |
| Tamaño | `4096` | Tamaño en bytes. |
| Fecha | `Dec 17 06:58` | Última modificación. |
| Nombre | `.` | Directorio actual. |

### 6.1. Significado de los permisos

Los caracteres principales son:

| Carácter | Significado |
|---|---|
| `r` | Read: lectura. |
| `w` | Write: escritura. |
| `x` | Execute: ejecución. |
| `-` | Permiso no concedido. |
| `d` | Directorio. |
| `l` | Enlace simbólico. |

Los permisos se distribuyen en tres grupos:

1. Propietario.
2. Grupo.
3. Otros usuarios.

Ejemplo:

```text
drwxr-x---
```

Representa un directorio cuyo propietario tiene lectura, escritura y acceso; el grupo tiene lectura y acceso, y los demás usuarios no tienen permisos.

Estudiaremos los permisos en profundidad en una unidad específica.

---

## 7. Comandos internos, alias y ejecutables

Cuando escribimos un comando, Bash necesita determinar qué debe ejecutar.

Existen diferentes tipos de elementos que pueden responder a un nombre de comando.

### 7.1. Comandos internos (builtins)

Son comandos implementados directamente dentro de Bash.

Ejemplo:

```bash
type cd
```

Resultado:

```text
cd es una orden interna del intérprete de ordenes
```

`cd` significa Change Directory.

Es un comando interno porque necesita modificar el directorio de trabajo de la propia shell.

Un programa externo independiente no podría modificar directamente el directorio de trabajo de su proceso padre.

Otros ejemplos de comandos internos son:

- `echo`
- `pwd`
- `export`
- `alias`
- `history`

### 7.2. Alias

Un alias permite asociar un nombre a otro comando o conjunto de opciones.

Ejecutando:

```bash
type ls
```

Obtenemos:

```text
ls es un alias de `ls --color=auto'
```

Esto significa que nuestro Ubuntu tiene configurado un alias para `ls`.

Cuando escribimos:

```bash
ls
```

Bash utiliza la definición:

```bash
ls --color=auto
```

Esto permite mostrar los resultados utilizando colores.

Los alias suelen definirse en archivos de configuración como `.bashrc`.

### 7.3. Ejecutables externos

Son programas independientes que el sistema ejecuta como procesos.

Para identificar un ejecutable podemos utilizar:

```bash
type -P ls
```

Resultado:

```text
/usr/bin/ls
```

Para conocer todas las coincidencias que Bash encuentra:

```bash
type -a ls
```

En nuestro Ubuntu hemos obtenido:

```text
ls es un alias de `ls --color=auto'
ls is /usr/bin/ls
ls is /bin/ls
```

Esto demuestra que pueden coexistir un alias y uno o varios ejecutables con el mismo nombre.

**Nota:** la resolución de comandos de Bash también contempla funciones y otras reglas. No debemos asumir que todos los comandos son necesariamente ejecutables externos.

---

## 8. Enlaces simbólicos

Un enlace simbólico (*symbolic link* o symlink) es un tipo de archivo que contiene una referencia a otra ruta.

Funciona de manera similar a un acceso directo, aunque está integrado en el sistema de archivos.

### 8.1. Identificar un enlace simbólico

Podemos utilizar:

```bash
ls -l /ruta/al/elemento
```

Los enlaces simbólicos aparecen identificados mediante una `l` al principio de los permisos.

Ejemplo de nuestro Ubuntu:

```text
lrwxrwxrwx 1 root root 7 Apr 20 2026 /bin -> usr/bin
```

Esto significa que `/bin` es un enlace simbólico que apunta a `/usr/bin`.

### 8.2. Comprobar el destino de un enlace

Para consultar el destino:

```bash
readlink /bin
```

Para resolver la ruta completa:

```bash
readlink -f /bin
```

### 8.3. Enlaces simbólicos en los ejecutables

En nuestro entorno hemos descubierto otra particularidad:

```text
/usr/bin/ls -> ../lib/cargo/bin/coreutils/ls
```

Podemos comprobarlo mediante:

```bash
ls -l /usr/bin/ls
```

Y consultar su destino real:

```bash
readlink -f /usr/bin/ls
```

Resultado:

```text
/usr/lib/cargo/bin/coreutils/ls
```

También podemos consultar el tipo de archivo:

```bash
file /usr/bin/ls
```

Resultado:

```text
/usr/bin/ls: symbolic link to ../lib/cargo/bin/coreutils/ls
```

En nuestra instalación, el ejecutable real se encuentra en:

```text
/usr/lib/cargo/bin/coreutils/ls
```

Esta es una particularidad de nuestro entorno que conviene conocer, aunque no debemos asumir que otras distribuciones Linux utilizan la misma ubicación.

---

## 9. Variables de entorno

Las variables de entorno contienen información que los procesos pueden consultar durante su ejecución.

Se utilizan para configurar aplicaciones y proporcionar información sobre el entorno de trabajo.

Para consultar una variable utilizamos:

```bash
echo $NOMBRE_VARIABLE
```

Algunas variables importantes:

| Variable | Función |
|---|---|
| `HOME` | Directorio personal del usuario. |
| `USER` | Nombre del usuario. |
| `SHELL` | Shell configurada como predeterminada. |
| `PATH` | Directorios donde se buscan ejecutables. |
| `PWD` | Directorio de trabajo actual. |

Ejemplos:

```bash
echo $HOME
```

```bash
echo $USER
```

```bash
echo $SHELL
```

```bash
echo $PATH
```

---

## 10. La variable PATH

`PATH` es una de las variables de entorno más importantes para trabajar con Linux.

Contiene una lista de directorios en los que Bash busca ejecutables cuando introducimos un comando sin indicar su ruta completa.

Podemos consultarla mediante:

```bash
echo $PATH
```

En nuestro entorno hemos obtenido:

```text
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:/snap/bin
```

Los directorios están separados mediante dos puntos (`:`).

Por ejemplo:

```text
/usr/local/bin:/usr/bin:/bin
```

Cuando ejecutamos un programa mediante su nombre, Bash utiliza sus mecanismos de resolución de comandos y consulta los directorios de `PATH` para localizar los ejecutables externos.

Por eso podemos ejecutar:

```bash
ls
```

En lugar de escribir:

```bash
/usr/bin/ls
```

### 10.1. Una observación sobre nuestro PATH

En nuestra instalación aparecen algunas entradas redundantes:

```text
/usr/bin
/bin
```

Sabemos que `/bin` apunta a `/usr/bin`.

También aparece dos veces:

```text
/snap/bin
```

Estas duplicidades no impiden el funcionamiento normal, aunque pueden ser interesantes de revisar cuando estudiemos la configuración del entorno.

No debemos modificar `PATH` sin comprender previamente cómo se configura.

---

## 11. Resumen de comandos aprendidos

| Comando | Descripción |
|---|---|
| `pwd` | Muestra el directorio actual. |
| `whoami` | Muestra el usuario actual. |
| `echo $HOME` | Muestra el directorio personal. |
| `echo $SHELL` | Muestra la shell predeterminada. |
| `echo $PATH` | Muestra las rutas de búsqueda de ejecutables. |
| `ls` | Lista el contenido de un directorio. |
| `ls -l` | Muestra un listado detallado. |
| `ls -a` | Incluye archivos ocultos. |
| `ls -la` | Combina listado detallado y archivos ocultos. |
| `ls ..` | Lista el contenido del directorio padre. |
| `ls -ld` | Muestra información de los directorios indicados sin listar su contenido. |
| `bash --version` | Muestra la versión de Bash. |
| `type comando` | Identifica cómo interpreta Bash un comando. |
| `type -a comando` | Muestra todas las coincidencias de un comando. |
| `type -P comando` | Busca el ejecutable externo. |
| `readlink ruta` | Muestra el destino de un enlace simbólico. |
| `readlink -f ruta` | Resuelve una ruta hasta su destino físico. |
| `file ruta` | Identifica el tipo de archivo. |

---

## 12. Buenas prácticas

Al comenzar a trabajar con Linux conviene adoptar algunos hábitos:

1. Comprobar el directorio actual antes de ejecutar operaciones importantes.
2. Comprender la diferencia entre rutas absolutas y relativas.
3. Identificar el usuario con el que estamos trabajando.
4. Entender los permisos antes de modificar archivos.
5. No ejecutar comandos administrativos con `sudo` sin necesidad.
6. No modificar archivos de configuración del sistema sin conocer su función.
7. Utilizar las páginas de manual para consultar comandos.

Para consultar la documentación de un comando podemos utilizar:

```bash
man ls
```

Para salir del manual:

```text
q
```

También podemos utilizar:

```bash
ls --help
```

---

## 13. Entorno de referencia

Esta unidad se ha desarrollado utilizando nuestro entorno personal de VoroDeveloper.

| Elemento | Configuración |
|---|---|
| Sistema operativo | Ubuntu 26.04 |
| Usuario | vorodeveloper |
| Directorio personal | `/home/vorodeveloper` |
| Shell | Bash |
| Versión de Bash | 5.3.9 |
| Arquitectura | x86_64 |
| Terminal | Terminal de Ubuntu |

Nuestra estructura de desarrollo se encuentra separada de los directorios personales de Ubuntu:

```text
/home/vorodeveloper/
└── vorodev/
    └── development/
        ├── experiments/
        ├── learning/
        │   └── fullstack-journey/
        └── projects/
```

---

## 14. Conclusiones

En esta primera unidad hemos aprendido los fundamentos de la terminal y de Bash.

Hemos identificado nuestro usuario, directorio personal y shell. También hemos descubierto cómo Linux organiza los archivos, cómo se muestran los elementos ocultos y cómo Bash identifica los comandos que ejecutamos.

Además, hemos investigado elementos reales de nuestra instalación, como los enlaces simbólicos de `/bin` y `/usr/bin`, la ubicación del ejecutable `ls` y la configuración de `PATH`.

El objetivo no es memorizar comandos, sino comprender cómo funciona el entorno en el que desarrollaremos nuestras aplicaciones.

**Esta base será fundamental para las siguientes etapas de nuestro aprendizaje: administración de Linux, Bash, Docker, desarrollo backend, despliegues y automatización.**

---

**Proyecto:** VoroDeveloper – Full Stack Journey  
**Bloque:** Linux y terminal  
**Unidad:** 01 – Terminal y Shell
