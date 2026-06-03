# Dockerfile — Jenkins con todas las herramientas

```dockerfile
FROM jenkins/jenkins:lts

USER root

# Instalar dependencias base
RUN apt-get update && apt-get install -y \
    curl \
    unzip \
    python3 \
    python3-pip \
    docker.io \
    awscli \
    && rm -rf /var/lib/apt/lists/*

# Instalar cfn-lint y checkov
RUN pip3 install cfn-lint checkov \
    --break-system-packages \
    --ignore-installed

# Instalar AWS SAM CLI
RUN curl -Lo /tmp/sam.zip https://github.com/aws/aws-sam-cli/releases/latest/download/aws-sam-cli-linux-x86_64.zip && \
    unzip /tmp/sam.zip -d /tmp/sam-install && \
    /tmp/sam-install/install && \
    rm -rf /tmp/sam.zip /tmp/sam-install

# Dar permisos a jenkins para usar Docker
RUN usermod -aG docker jenkins

USER jenkins
```

---

## Construir y correr

```bash
# 1. Construir la imagen
docker build -t jenkins-hgis .

# 2. Correr el contenedor
docker run -d \
  -p 8080:8080 \
  -p 50000:50000 \
  --name jenkins \
  -v jenkins_home:/var/jenkins_home \
  -v //var/run/docker.sock:/var/run/docker.sock \
  jenkins-hgis
```

---

## Verificar que todo quedó instalado

```bash
docker exec jenkins bash -c "
  docker --version && \
  aws --version && \
  cfn-lint --version && \
  checkov --version && \
  sam --version
"
```

---

## ⚠️ Importante

El volumen `jenkins_home` conserva toda la configuración de Jenkins (plugins, credenciales, jobs). Si el contenedor se cae solo necesitas correr el `docker run` con la imagen `jenkins-hgis` y todo quedará igual — sin reinstalar nada.