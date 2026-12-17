# 01. Fundamentos de Git y GitHub

## 1. Introducción

Git es un sistema de control de versiones distribuido que permite registrar los cambios realizados en los archivos de un proyecto a lo largo del tiempo.

Es una herramienta fundamental en el desarrollo de software porque permite:

- Mantener un historial de cambios.
- Recuperar versiones anteriores.
- Trabajar con diferentes líneas de desarrollo mediante ramas.
- Colaborar con otros desarrolladores.
- Revisar los cambios antes de incorporarlos al proyecto.
- Mantener sincronizados los repositorios locales y remotos.

En nuestro entorno de desarrollo utilizamos Git junto con GitHub.

Aunque están relacionados, no son lo mismo:

- **Git:** sistema de control de versiones que trabaja principalmente en nuestro equipo.
- **GitHub:** plataforma que aloja repositorios Git y proporciona funcionalidades de colaboración.
- **GitHub CLI (`gh`):** herramienta de línea de comandos que permite interactuar con GitHub desde la terminal.

## 2. Conceptos fundamentales

### 2.1. Repositorio

Un repositorio es el espacio donde Git mantiene el historial de versiones de un proyecto.

Puede existir localmente en nuestro equipo o remotamente en una plataforma como GitHub.

En nuestro caso trabajamos con:

- Repositorio local: `fullstack-journey`, ubicado en Ubuntu.
- Repositorio remoto: `VoroDeveloper/fullstack-journey`, alojado en GitHub.

### 2.2. Repositorio local y remoto

El repositorio local contiene los archivos y el historial de Git en nuestro equipo.

El repositorio remoto permite almacenar y compartir el historial con GitHub.

Ambos repositorios están relacionados, pero no son exactamente el mismo repositorio ni se sincronizan automáticamente.

### 2.3. Commit

Un commit representa un conjunto de cambios registrado en el historial del repositorio.

Cada commit tiene un identificador único y un mensaje que describe los cambios realizados.

Es recomendable que los mensajes sean claros, concretos y descriptivos.

En VoroDeveloper utilizamos mensajes de commit en inglés.

Ejemplo de nuestro repositorio:

```text
20261217 - docs(linux): add terminal and shell fundamentals
```

### 2.4. Rama (branch)

Una rama representa una línea independiente de desarrollo.

Permite trabajar en nuevas funcionalidades o modificaciones sin alterar directamente otra línea de desarrollo.

En nuestro repositorio utilizamos `main` como rama principal.

### 2.5. Repositorio remoto y origin

Un repositorio local puede tener asociados uno o varios repositorios remotos.

`origin` es el nombre convencional que Git asigna al repositorio remoto principal cuando se configura de esa manera.

En nuestro proyecto, el remoto principal es el repositorio de GitHub:

```text
VoroDeveloper/fullstack-journey
```

## 3. Configuración inicial de Git

Antes de empezar a trabajar con Git es necesario configurar la identidad del desarrollador.

Esta información se utiliza para identificar al autor de los commits.

### 3.1. Configurar el nombre

```bash
git config --global user.name "VoroDeveloper"
```

Establece el nombre que Git utilizará para identificar al autor de los commits.

### 3.2. Configurar el correo electrónico

```bash
git config --global user.email "vorodeveloper@gmail.com"
```

Establece el correo electrónico asociado a los commits.

### 3.3. Configurar la rama inicial

```bash
git config --global init.defaultBranch main
```

Establece `main` como nombre predeterminado de la rama inicial de los nuevos repositorios creados mediante `git init`.

La opción `--global` indica que la configuración se aplica al usuario actual del sistema, no solamente al repositorio en el que nos encontremos.

**Importante:** la configuración global no obliga a que todos los repositorios utilicen necesariamente esos valores. Una configuración específica del repositorio puede prevalecer sobre la global.

## 4. Inicialización de un repositorio

### 4.1. git init

```bash
git init
```

Inicializa un repositorio Git en el directorio actual.

Git crea la estructura interna necesaria para comenzar a controlar las versiones del proyecto.

Este comando no publica el repositorio en GitHub ni sube automáticamente los archivos.

## 5. Gestión de cambios

Git permite controlar los cambios realizados en los archivos mediante diferentes etapas.

De forma simplificada, podemos distinguir:

1. Directorio de trabajo (*working tree*): contiene los archivos sobre los que trabajamos.
2. Área de preparación (*staging area*): contiene los cambios seleccionados para el próximo commit.
3. Repositorio local: contiene los commits registrados en el historial.

### 5.1. git status

```bash
git status
```

Muestra el estado actual del repositorio.

Permite identificar, entre otras cosas:

- Archivos modificados.
- Archivos nuevos que todavía no están siendo controlados.
- Cambios preparados para el próximo commit.
- Cambios que todavía no se han preparado.
- Estado de sincronización de la rama con el repositorio remoto.

Es uno de los comandos que más utilizaremos durante nuestro trabajo diario.

### 5.2. git add

```bash
git add archivo.md
```

Añade los cambios de un archivo al área de preparación (*staging area*).

También podemos preparar todos los cambios del directorio actual:

```bash
git add .
```

Esto permite seleccionar los cambios que queremos incluir en el próximo commit.

**Importante:** `git add` no crea un commit ni publica los cambios en GitHub. Solamente prepara los cambios localmente.

### 5.3. git diff --cached

```bash
git diff --cached
```

Muestra las diferencias que tenemos preparadas en el área de staging.

Es especialmente útil para revisar qué vamos a incluir en el próximo commit.

Nos permite comprobar el contenido de los cambios antes de registrarlos definitivamente en el historial.

### 5.4. git commit

```bash
git commit -m "docs(linux): add terminal and shell fundamentals"
```

Crea un nuevo commit con los cambios que previamente hemos preparado mediante `git add`.

La opción `-m` permite indicar el mensaje del commit directamente desde la terminal.

El commit queda registrado en el repositorio local.

No se publica automáticamente en GitHub.

## 6. Sincronización con GitHub

### 6.1. git push

```bash
git push
```

Envía al repositorio remoto los commits locales que todavía no se han publicado allí.

En nuestro caso, permite sincronizar los cambios de la rama `main` con el repositorio de GitHub.

Antes de realizar un push es recomendable comprobar el estado del repositorio y revisar los commits que vamos a publicar.

**Importante:** `git push` no equivale a `git add` ni a `git commit`. Son operaciones diferentes y cada una tiene una responsabilidad concreta.

## 7. GitHub CLI

GitHub CLI es una herramienta independiente de Git que permite interactuar con GitHub desde la terminal.

Su ejecutable es `gh`.

### 7.1. Consultar la versión

```bash
gh --version
```

Muestra la versión instalada de GitHub CLI.

En nuestro entorno comprobamos la versión:

```text
gh version 2.46.0
```

### 7.2. Autenticación

```bash
gh auth login
```

Inicia el proceso de autenticación con GitHub.

Permite configurar la cuenta y el protocolo de comunicación.

En nuestro entorno utilizamos HTTPS y almacenamos las credenciales mediante Keyring.

### 7.3. Consultar el estado de autenticación

```bash
gh auth status
```

Muestra el estado de autenticación de GitHub CLI.

Permite comprobar con qué cuenta estamos autenticados y qué configuración de conexión se está utilizando.

### 7.4. Configurar Git para utilizar GitHub CLI como gestor de credenciales

```bash
gh auth setup-git
```

Configura Git para utilizar GitHub CLI como mecanismo de autenticación cuando trabaja con repositorios de GitHub.

En nuestro entorno, esta operación añadió el mecanismo:

```text
gh auth git-credential
```

Esto permite utilizar Git mediante HTTPS sin tener que introducir manualmente las credenciales en cada operación.

### 7.5. Consultar un repositorio

```bash
gh repo view VoroDeveloper/fullstack-journey
```

Muestra información del repositorio indicado.

En nuestro proyecto utilizamos también:

```bash
gh repo view VoroDeveloper/fullstack-journey \
  --json nameWithOwner,visibility,url
```

La opción `--json` permite solicitar campos concretos en formato JSON.

## 8. Flujo de trabajo que hemos utilizado

Hasta ahora, nuestro flujo habitual para documentar los conocimientos adquiridos ha sido:

**1. Comprobar el estado del repositorio**

```bash
git status
```

**2. Preparar los cambios**

```bash
git add .
```

**3. Revisar lo que vamos a incluir**

```bash
git diff --cached
```

**4. Crear el commit**

```bash
git commit -m "docs(linux): add terminal and shell fundamentals"
```

**5. Publicar los cambios en GitHub**

```bash
git push
```

**6. Comprobar el estado final**

```bash
git status
```

Al finalizar, esperamos que Git indique que la rama local está sincronizada con su rama remota y que no quedan cambios pendientes.

## 9. Buenas prácticas

- Comprobar el estado del repositorio antes de empezar y antes de finalizar una tarea.
- Revisar los cambios antes de crear un commit.
- Utilizar mensajes de commit descriptivos.
- Evitar incluir archivos que no formen parte del trabajo realizado.
- Crear commits que representen unidades de trabajo coherentes.
- Publicar los cambios en GitHub después de comprobarlos.
- No utilizar comandos destructivos sin comprender sus consecuencias.
- Mantener una estructura organizada en los repositorios.

## 10. Nuestro entorno de trabajo

Configuración utilizada durante esta etapa de aprendizaje:

| Elemento | Configuración |
|---|---|
| Sistema operativo | Ubuntu 26.04 |
| Usuario | `vorodeveloper` |
| Git | 2.43.0 |
| GitHub CLI | 2.46.0 |
| Identidad Git | VoroDeveloper |
| Protocolo GitHub | HTTPS |
| Almacenamiento de credenciales | Keyring |
| Repositorio | `VoroDeveloper/fullstack-journey` |
| Rama principal | `main` |
| Remoto principal | `origin` |

## 11. Evolución del documento

Este documento es una referencia formativa acumulativa.

A medida que avancemos en el aprendizaje de Git y GitHub incorporaremos nuevos conceptos, comandos y ejemplos prácticos.

No se trata únicamente de memorizar comandos, sino de comprender cómo funciona el control de versiones y cómo integrarlo en un flujo de trabajo profesional.

**Filosofía:** aprender comprendiendo, practicando y documentando.
