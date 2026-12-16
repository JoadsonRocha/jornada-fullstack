Data: 15/12/2026

Ambiente: Ubuntu(WSL)+docker
Comandos de exucutados e saidas
joads@JOADSON:/mnt/c/Users/joads/Downloads/jornada-fullstack/jornada-fullstack$ cp -r /mnt/c/Users/joads/Downloads/jornada-fullstack/jornada-fullstack ~/jornada-fullstack
joads@JOADSON:/mnt/c/Users/joads/Downloads/jornada-fullstack/jornada-fullstack$ cd ~/jornada-fullstack
joads@JOADSON:~/jornada-fullstack$ ls -la
total 40
drwxr-xr-x 6 joads joads 4096 Dec 15 20:16 .
drwxr-x--- 9 joads joads 4096 Dec 15 20:16 ..
-rwxr-xr-x 1 joads joads   38 Dec 15 20:16 .gitignore
-rwxr-xr-x 1 joads joads 1279 Dec 15 20:16 README.md
drwxr-xr-x 2 joads joads 4096 Dec 15 20:16 dist
-rwxr-xr-x 1 joads joads  248 Dec 15 20:16 package-lock.json
-rwxr-xr-x 1 joads joads  213 Dec 15 20:16 package.json
drwxr-xr-x 2 joads joads 4096 Dec 15 20:16 scripts
drwxr-xr-x 2 joads joads 4096 Dec 15 20:16 src
drwxr-xr-x 2 joads joads 4096 Dec 15 20:16 test
joads@JOADSON:~/jornada-fullstack$ docker info
Client:
 Version:    29.9.3
 Context:    default
 Debug Mode: false
 Plugins:
  agent: Docker AI Agent Runner (Docker Inc.)
    Version:  v1.157.2
    Path:     /usr/local/lib/docker/cli-plugins/docker-agent
  ai: Docker AI Agent - Ask Gordon (Docker Inc.)
    Version:  v1.33.0
    Path:     /usr/local/lib/docker/cli-plugins/docker-ai
  buildx: Docker Buildx (Docker Inc.)
    Version:  v0.38.1
    Path:     /usr/local/lib/docker/cli-plugins/docker-buildx
  compose: Docker Compose (Docker Inc.)
    Version:  v5.7.1
    Path:     /usr/local/lib/docker/cli-plugins/docker-compose
  debug: Get a shell into any image or container (Docker Inc.)
    Version:  0.49.0
    Path:     /usr/local/lib/docker/cli-plugins/docker-debug
  desktop: Docker Desktop commands (Docker Inc.)
    Version:  4.100.1
    Path:     /usr/local/lib/docker/cli-plugins/docker-desktop
  dhi: CLI for managing Docker Hardened Images (Docker Inc.)
    Version:  v0.0.12
    Path:     /usr/local/lib/docker/cli-plugins/docker-dhi
  extension: Manages Docker extensions (Docker Inc.)
    Version:  v0.2.32
    Path:     /usr/local/lib/docker/cli-plugins/docker-extension
  init: Creates Docker-related starter files for your project (Docker Inc.)
    Version:  v1.4.1
    Path:     /usr/local/lib/docker/cli-plugins/docker-init
  mcp: Docker MCP Plugin (Docker Inc.)
    Version:  v0.44.3
    Path:     /usr/local/lib/docker/cli-plugins/docker-mcp
  model: Docker Model Runner (Docker Inc.)
    Version:  v1.2.9
    Path:     /usr/local/lib/docker/cli-plugins/docker-model
  offload: Docker Offload (Docker Inc.)
    Version:  v0.7.47
    Path:     /usr/local/lib/docker/cli-plugins/docker-offload
  pass: Docker Pass Secrets Manager Plugin (beta) (Docker Inc.)
    Version:  v0.3.2
    Path:     /usr/local/lib/docker/cli-plugins/docker-pass
  sandbox: "docker sandbox" is deprecated, use Docker Sandboxes instead (Docker Inc.)
    Version:  v0.13.0
    Path:     /usr/local/lib/docker/cli-plugins/docker-sandbox
  scout: Docker Scout (Docker Inc.)
    Version:  v1.28.0
    Path:     /usr/local/lib/docker/cli-plugins/docker-scout

Server:
 Containers: 4
  Running: 4
  Paused: 0
  Stopped: 0
 Images: 40
 Server Version: 29.9.3
 Storage Driver: overlayfs
  driver-type: io.containerd.snapshotter.v1
 Logging Driver: local
 Cgroup Driver: cgroupfs
 Cgroup Version: 2
 Plugins:
  Volume: local
  Network: bridge host ipvlan macvlan null overlay
  Log: awslogs fluentd gcplogs gelf journald json-file local splunk syslog
 CDI spec directories:
  /etc/cdi
  /var/run/cdi
 Discovered Devices:
  cdi: docker.com/gpu=webgpu
 Swarm: inactive
 Runtimes: io.containerd.runc.v2 nvidia runc
 Default Runtime: runc
 Init Binary: docker-init
 containerd version: b7a25261e029d68978bbf290df0a62fc819b3c51
 runc version: v1.5.3-0-g46365c62
 init version: de40ad0
 Security Options:
  seccomp
   Profile: builtin
  cgroupns
 Kernel Version: 6.18.58.1-microsoft-standard-WSL2
 Operating System: Docker Desktop
 OSType: linux
 Architecture: x86_64
 CPUs: 4
 Total Memory: 3.684GiB
 Name: docker-desktop
 ID: 784e2f36-97e4-478b-b19c-af9a6623c0a4
 Docker Root Dir: /var/lib/docker
 Debug Mode: false
 HTTP Proxy: http.docker.internal:3128
 HTTPS Proxy: http.docker.internal:3128
 No Proxy: hubproxy.docker.internal
 Labels:
  com.docker.desktop.address=unix:///var/run/docker-cli.sock
 Experimental: false
 Insecure Registries:
  hubproxy.docker.internal:5555
  127.0.0.0/8
  ::1/128
 Live Restore Enabled: false
 Firewall Backend: iptables

joads@JOADSON:~/jornada-fullstack$ nano .dockerignore
joads@JOADSON:~/jornada-fullstack$ nano Dockerfile
joads@JOADSON:~/jornada-fullstack$ cat Dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY src/ ./src/
COPY scripts/ ./scripts/
RUN npm run build

FROM nginx:1.27-alpine
COPY --from=build /app/dist/ /usr/share/nginx/html/
EXPOSE 80
joads@JOADSON:~/jornada-fullstack$ docker build -t jornada-fullstack:v1 .
[+] Building 34.8s (15/15) FINISHED                                                                      docker:default
 => [internal] load build definition from Dockerfile                                                               0.2s
 => => transferring dockerfile: 277B                                                                               0.0s
 => [internal] load metadata for docker.io/library/nginx:1.27-alpine                                               6.1s
 => [internal] load metadata for docker.io/library/node:22-alpine                                                  4.7s
 => [internal] load .dockerignore                                                                                  0.1s
 => => transferring context: 94B                                                                                   0.0s
 => [build 1/7] FROM docker.io/library/node:22-alpine@sha256:2dcba0c1231f6aeb65339ab6c76a46f4c1e5f697de5a48243ab  19.1s
 => => resolve docker.io/library/node:22-alpine@sha256:2dcba0c1231f6aeb65339ab6c76a46f4c1e5f697de5a48243abdcbf50e  0.1s
 => => sha256:46f952fc30ff6bc3f1db843ac6a6cea82038a07c772e22a5681deda2d8813e16 442B / 442B                         0.3s
 => => sha256:7f77bbae202f8018b8c9ecdc8024c27f1723b1f58be51a116fbff2de6939a364 1.26MB / 1.26MB                     1.7s
 => => sha256:0de6aaa42d028fc0f1a3d9804fa4cd5dc822f6a3865c16d47e2553619d1f0a90 56.41MB / 56.41MB                  13.7s
 => => sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b 3.87MB / 3.87MB                     2.2s
 => => extracting sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b                          1.4s
 => => extracting sha256:0de6aaa42d028fc0f1a3d9804fa4cd5dc822f6a3865c16d47e2553619d1f0a90                          4.4s
 => => extracting sha256:7f77bbae202f8018b8c9ecdc8024c27f1723b1f58be51a116fbff2de6939a364                          0.2s
 => => extracting sha256:46f952fc30ff6bc3f1db843ac6a6cea82038a07c772e22a5681deda2d8813e16                          0.1s
 => [internal] load build context                                                                                  0.3s
 => => transferring context: 10.35kB                                                                               0.0s
 => [stage-1 1/2] FROM docker.io/library/nginx:1.27-alpine@sha256:65645c7bb6a0661892a8b03b89d0743208a18dd2f3f17a  11.0s
 => => resolve docker.io/library/nginx:1.27-alpine@sha256:65645c7bb6a0661892a8b03b89d0743208a18dd2f3f17a54ef4b76f  0.1s
 => => sha256:39c2ddfd6010082a4a646e7ca44e95aca9bf3eaebc00f17f7ccc2954004f2a7d 15.52MB / 15.52MB                   7.0s
 => => sha256:34a64644b756511a2e217f0508e11d1a572085d66cd6dc9a555a082ad49a3102 1.40kB / 1.40kB                     1.5s
 => => sha256:197eb75867ef4fcecd4724f17b0972ab0489436860a594a9445f8eaff8155053 1.21kB / 1.21kB                     0.9s
 => => sha256:81bd8ed7ec6789b0cb7f1b47ee731c522f6dba83201ec73cd6bca1350f582948 402B / 402B                         0.4s
 => => sha256:d7e5070240863957ebb0b5a44a5729963c3462666baa2947d00628cb5f2d5773 955B / 955B                         0.5s
 => => sha256:b464cfdf2a6319875aeb27359ec549790ce14d8214fcb16ef915e4530e5ed235 629B / 629B                         0.7s
 => => sha256:f18232174bc91741fdf3da96d85011092101a032a93a388b79e99e69c2d5c870 3.64MB / 3.64MB                     2.3s
 => => sha256:61ca4f733c802afd9e05a32f0de0361b6d713b8b53292dc15fb093229f648674 1.79MB / 1.79MB                     1.5s
 => => extracting sha256:f18232174bc91741fdf3da96d85011092101a032a93a388b79e99e69c2d5c870                          0.9s
 => => extracting sha256:61ca4f733c802afd9e05a32f0de0361b6d713b8b53292dc15fb093229f648674                          0.7s
 => => extracting sha256:b464cfdf2a6319875aeb27359ec549790ce14d8214fcb16ef915e4530e5ed235                          0.1s
 => => extracting sha256:d7e5070240863957ebb0b5a44a5729963c3462666baa2947d00628cb5f2d5773                          0.1s
 => => extracting sha256:81bd8ed7ec6789b0cb7f1b47ee731c522f6dba83201ec73cd6bca1350f582948                          0.1s
 => => extracting sha256:197eb75867ef4fcecd4724f17b0972ab0489436860a594a9445f8eaff8155053                          0.1s
 => => extracting sha256:34a64644b756511a2e217f0508e11d1a572085d66cd6dc9a555a082ad49a3102                          0.1s
 => => extracting sha256:39c2ddfd6010082a4a646e7ca44e95aca9bf3eaebc00f17f7ccc2954004f2a7d                          1.8s
 => [build 2/7] WORKDIR /app                                                                                       1.6s
 => [build 3/7] COPY package.json package-lock.json ./                                                             0.1s
 => [build 4/7] RUN npm ci                                                                                         2.8s
 => [build 5/7] COPY src/ ./src/                                                                                   0.2s
 => [build 6/7] COPY scripts/ ./scripts/                                                                           0.2s
 => [build 7/7] RUN npm run build                                                                                  1.0s
 => [stage-1 2/2] COPY --from=build /app/dist/ /usr/share/nginx/html/                                              0.2s
 => exporting to image                                                                                             2.5s
 => => exporting layers                                                                                            0.4s
 => => exporting manifest sha256:f48149c60f2822e39d734ef37316ce48b0a8776bf74f78d88d295650603c07d7                  0.1s
 => => exporting config sha256:da7bf9b0cbe0665fd776e8c15418b99d027152988e945d3f2408a2973a23e5ef                    0.1s
 => => exporting attestation manifest sha256:86bfd849d5645b8798bdb52d38f4fc3abb67d0762709e4bb0565010a9f64715d      0.1s
 => => exporting manifest list sha256:dfc8a6b95f4a5e3953419d2fa1b7bcccbbe7fdf4418d8aa6923da2553d3a2a40             0.0s
 => => naming to docker.io/library/jornada-fullstack:v1                                                            0.0s
 => => unpacking to docker.io/library/jornada-fullstack:v1                                                         1.7s
joads@JOADSON:~/jornada-fullstack$ docker images
                                                                                                    i Info →   U  In Use
IMAGE                                                                   ID             DISK USAGE   CONTENT SIZE   EXTRA
book-to-skill-ui-book-to-skill-ui:latest                                58ce8684ebe5       2.51GB          835MB    U
debian:bookworm-slim                                                    e67eeead736f        116MB         30.6MB
jornada-fullstack:v1                                                    dfc8a6b95f4a       73.6MB           21MB
kindest/node@sha256:3966ac761ae0136263ffdb6cfd4db23ef8a83cba8a463690e98317add2c9ba72
                                                                        3966ac761ae0       1.38GB          428MB    U
localpdfio-localpdf:latest                                              1fdf82b97330       1.13GB          296MB    U
mariadb:11.8                                                            e1d5495f4456        458MB          108MB
projeto-biblioteca-api:latest                                           5dbe65a474c6        125MB         31.2MB
projeto-biblioteca-equipe1-api:latest                                   c577a0f9feda        125MB         31.7MB
joads@JOADSON:~/jornada-fullstack$ docker run -d --name jornada-web -p 127.0.0.1:18081:80 jornada-fullstack:v1
b23d236027532da877b536821f02ec0b8a782cfb0c701b390b4ea0d04502422c
joads@JOADSON:~/jornada-fullstack$ docker ps
CONTAINER ID   IMAGE                               COMMAND                  CREATED         STATUS                   PORTS                                         NAMES
b23d23602753   jornada-fullstack:v1                "/docker-entrypoint.…"   9 seconds ago   Up 7 seconds             127.0.0.1:18081->80/tcp                       jornada-web
faccbe75d533   book-to-skill-ui-book-to-skill-ui   "sh -c 'mkdir -p /ro…"   23 hours ago    Up 4 minutes (healthy)   0.0.0.0:8090->8080/tcp, [::]:8090->8080/tcp   book-to-skill-studio
3aa95c238d89   localpdfio-localpdf                 "sh -c 'gunicorn --w…"   24 hours ago    Up 4 minutes (healthy)   0.0.0.0:5000->5000/tcp, [::]:5000->5000/tcp   localpdf
3d29896772a7   kindest/node:v1.27.3                "/usr/local/bin/entr…"   35 hours ago    Up 4 minutes             127.0.0.1:39271->6443/tcp                     iteam-k8s-lab-control-plane
782056e405aa   kindest/node:v1.27.3                "/usr/local/bin/entr…"   35 hours ago    Up 4 minutes             127.0.0.1:41817->6443/tcp                     girus-control-plane
joads@JOADSON:~/jornada-fullstack$ docker logs jornada-web
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
/docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
10-listen-on-ipv6-by-default.sh: info: Getting the checksum of /etc/nginx/conf.d/default.conf
10-listen-on-ipv6-by-default.sh: info: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
/docker-entrypoint.sh: Sourcing /docker-entrypoint.d/15-local-resolvers.envsh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
/docker-entrypoint.sh: Configuration complete; ready for start up
2026/12/16 00:21:14 [notice] 1#1: using the "epoll" event method
2026/12/16 00:21:14 [notice] 1#1: nginx/1.27.5
2026/12/16 00:21:14 [notice] 1#1: built by gcc 14.2.0 (Alpine 14.2.0)
2026/12/16 00:21:14 [notice] 1#1: OS: Linux 6.18.58.1-microsoft-standard-WSL2
2026/12/16 00:21:14 [notice] 1#1: getrlimit(RLIMIT_NOFILE): 1048576:1048576
2026/12/16 00:21:14 [notice] 1#1: start worker processes
2026/12/16 00:21:14 [notice] 1#1: start worker process 29
2026/12/16 00:21:14 [notice] 1#1: start worker process 30
2026/12/16 00:21:14 [notice] 1#1: start worker process 31
2026/12/16 00:21:14 [notice] 1#1: start worker process 32
joads@JOADSON:~/jornada-fullstack$ joads@JOADSON:~/jornada-fullstack$
-bash: joads@JOADSON:~/jornada-fullstack$: No such file or directory
joads@JOADSON:~/jornada-fullstack$ curl -I http://localhost:18081
HTTP/1.1 200 OK
Server: nginx/1.27.5
Date: Wed, 16 Dec 2026 00:21:53 GMT
Content-Type: text/html
Content-Length: 2572
Last-Modified: Wed, 16 Dec 2026 00:20:57 GMT
Connection: keep-alive
ETag: "6b21d969-a0c"
Accept-Ranges: bytes

validação no navegador
http://localhost:18081/: exibindo 11
Módulos
372h
Horas de capacitação
2026.1
Turma

Docker vs Node
usamos node no primeiro estagio para gerar builds em dist/ e o outro para servir o site estático com uma imagem final mais leve e sem levar o node para produção

