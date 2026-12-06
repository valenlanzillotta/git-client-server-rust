# Git cliente/servidor en Rust

Reimplementación de Git en Rust, con un cliente con interfaz gráfica y un servidor que habla el protocolo de transferencia de Git. Es el trabajo práctico grupal de **Taller de Programación** (FIUBA, 2.º cuatrimestre de 2023). Lo hicimos en un grupo de 3 integrantes.

## Qué hace

**Cliente**

- Interfaz gráfica en GTK 3.
- Comandos implementados: `init`, `add`, `rm`, `commit`, `status`, `log`, `branch`, `checkout`, `merge`, `rebase`, `tag`, `cat-file`, `hash-object`, `ls-files`, `ls-tree`, `show-ref`, `check-ignore`, `config`, `remote`, `clone`, `fetch`, `pull` y `push`.
- Manejo propio de los objetos de Git (blobs, trees, commits, tags), del index y de los packfiles, comprimidos con zlib.

**Servidor**

- Servidor compatible con `git-daemon` (puerto 9418 por defecto): negociación de referencias, `git-upload-pack` y `git-receive-pack` sobre pkt-line, envío y recepción de packfiles.
- Servidor HTTP (puerto 8080 por defecto) con una API REST de pull requests inspirada en la de GitHub: crear, listar, ver, ver commits, modificar y mergear (`/repos/{repo}/pulls/...`). Acepta cuerpos en JSON, YAML o XML.
- Cada conexión se atiende en su propio thread y hay un logger compartido.

## Cómo correrlo

Requisitos:

- Rust y Cargo
- Las librerías de desarrollo de GTK 3 (en Debian/Ubuntu: `sudo apt install libgtk-3-dev`)

Todos los comandos se corren desde la carpeta `git/`:

```bash
cd git

# servidor (daemon + HTTP)
cargo run --bin server -- ./gitconfigserver

# cliente con interfaz gráfica, en otra terminal
cargo run --bin client -- ./gitconfigclient

# tests
cargo test
```

### Archivos de configuración

El cliente y el servidor leen un archivo `clave=valor`. Los dos de ejemplo están en `git/`.

```
name=Servercito
email=servercito@tu.servercito.com
path_log=./history.log
ip=127.0.0.1
port_daemon=9418
port_http=8080
src=./server_root
```

| Campo | Descripción |
|---|---|
| `name`, `email` | Identidad que se usa como autor de los commits |
| `path_log` | Archivo de log |
| `ip` | IP donde escucha el servidor (o a la que se conecta el cliente) |
| `port_daemon` | Puerto del protocolo git-daemon |
| `port_http` | Puerto de la API HTTP |
| `src` | Directorio raíz donde se guardan los repositorios |

## Tecnologías

- Rust (`std::net`, threads, canales)
- [gtk-rs](https://gtk-rs.org/) (GTK 3) y Glade para la interfaz
- `sha1` y `flate2` para el hashing y la compresión de objetos
- `serde`, `serde_json`, `serde_yaml` y `serde-xml-rs` para la API HTTP
- `chrono`

## Créditos

Trabajo grupal de 3 integrantes para Taller de Programación, FIUBA. El enunciado lo dio la cátedra; el código es del grupo.
