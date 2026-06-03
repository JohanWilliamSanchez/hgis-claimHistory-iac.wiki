Se necesita instalar:

Estás en **Windows**. El path `/var/run/docker.sock` es de Linux. En Windows el socket de Docker es diferente.

## Fix para Windows

```bash
docker stop jenkins && docker rm jenkins

docker run -d \
  -p 8080:8080 \
  -p 50000:50000 \
  --name jenkins \
  -v jenkins_home:/var/jenkins_home \
  -v //var/run/docker.sock:/var/run/docker.sock \
  jenkins/jenkins:lts
```

El doble `//` le indica a Git Bash que no convierta el path.

---

Si eso tampoco funciona, usa **PowerShell** en lugar de Git Bash:

```powershell
docker stop jenkins; docker rm jenkins

docker run -d `
  -p 8080:8080 `
  -p 50000:50000 `
  --name jenkins `
  -v jenkins_home:/var/jenkins_home `
  -v /var/run/docker.sock:/var/run/docker.sock `
  jenkins/jenkins:lts
```

Luego instala Docker CLI dentro del contenedor:

```bash
docker exec -u root jenkins bash -c "apt-get update && apt-get install -y docker.io"
```

# Error de permisos

El usuario `jenkins` no tiene permisos para usar Docker. Solución rápida:

```bash
# Agregar jenkins al grupo docker
docker exec -u root jenkins bash -c "usermod -aG docker jenkins"

# Reiniciar el contenedor para aplicar el cambio
docker restart jenkins
```

Luego haz un nuevo push y prueba el pipeline. Si sigue fallando, verifica que el socket tenga los permisos correctos:

```bash
docker exec -u root jenkins bash -c "chmod 666 /var/run/docker.sock"
```