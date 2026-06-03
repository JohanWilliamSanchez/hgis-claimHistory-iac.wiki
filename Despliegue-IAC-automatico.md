SE crea el pipeline

#Intalacion de herramientas
# Resumen — Instalación de herramientas DevSecOps en Jenkins (Docker)

## Prerequisitos — Recrear contenedor con Docker socket

```bash
# Eliminar contenedor anterior (el volumen se conserva)
docker stop jenkins && docker rm jenkins

# Recrear con Docker socket montado
docker run -d \
  -p 8080:8080 \
  -p 50000:50000 \
  --name jenkins \
  -v jenkins_home:/var/jenkins_home \
  -v //var/run/docker.sock:/var/run/docker.sock \
  jenkins/jenkins:lts
```

---

## 1. Instalar Docker CLI dentro del contenedor

```bash
docker exec -u root jenkins bash -c "
  apt-get update && apt-get install -y docker.io
"

# Dar permisos al usuario jenkins
docker exec -u root jenkins bash -c "usermod -aG docker jenkins"
docker restart jenkins

# Si persisten errores de permisos
docker exec -u root jenkins bash -c "chmod 666 /var/run/docker.sock"
```

---

## 2. Instalar Python, cfn-lint y Checkov

```bash
docker exec -u root jenkins bash -c "
  apt-get update && apt-get install -y python3 python3-pip
"

docker exec -u root jenkins bash -c "
  pip3 install cfn-lint checkov --break-system-packages --ignore-installed
"
```

---

## 3. Instalar AWS SAM CLI

```bash
docker exec -u root jenkins bash -c "
  apt-get install -y curl unzip && \
  curl -Lo /tmp/sam.zip https://github.com/aws/aws-sam-cli/releases/latest/download/aws-sam-cli-linux-x86_64.zip && \
  unzip /tmp/sam.zip -d /tmp/sam-install && \
  /tmp/sam-install/install
"
```

---

## 4. Verificar todo

```bash
docker exec jenkins bash -c "
  docker --version && \
  cfn-lint --version && \
  checkov --version && \
  sam --version
"
```

**Resultado esperado:**
```
Docker version 26.x.x
cfn-lint 1.51.3
3.2.532
SAM CLI, version 1.161.1
```

---

## ⚠️ Importante

Estas instalaciones **viven dentro del contenedor**. Si eliminas el contenedor y lo vuelves a crear, debes repetir los pasos 1, 2 y 3. Para evitarlo en el futuro, lo ideal es crear un `Dockerfile` personalizado con todo preinstalado.

# Instalara pipele aws steps

<img width="1037" height="1312" alt="image" src="https://github.com/user-attachments/assets/a8bc41c0-10f9-48ea-b352-6b1856c4b080" />


`--no-config-file` no existe en esta versión de SAM. Usa `--config-file` apuntando a un archivo vacío o simplemente la **Opción A** — borra la línea del profile en `samconfig.toml`:

```toml
version = 0.1

[default.deploy.parameters]
stack_name = "manual"
resolve_s3 = true
s3_prefix = "manual"
confirm_changeset = true        
capabilities = "CAPABILITY_IAM"
parameter_overrides = "Environment=\"manual\""
image_repositories = []

[default.global.parameters]
region = "us-east-1"
```

Borra la línea 7: `profile = "claimHistory"`, haz commit y push. Es la solución más limpia y directa.