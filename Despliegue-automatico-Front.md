Necesitas instalar `pnpm` en el contenedor Jenkins:

```bash
docker exec -u root jenkins bash -c "
  apt-get update && apt-get install -y nodejs npm && \
  npm install -g pnpm
"
```

Verificar:
```bash
docker exec jenkins bash -c "node --version && pnpm --version"
```

---

## Pipeline actualizado con pnpm

```groovy
stage('3. Build Frontend') {
    steps {
        echo "Instalando dependencias y compilando..."
        sh 'pnpm install --frozen-lockfile'
        sh 'pnpm run build'
    }
}
```

---

## ⚠️ Versión de Node

Si tu proyecto requiere una versión específica de Node, instálala con `nvm`:

```bash
docker exec -u root jenkins bash -c "
  curl -fsSL https://deb.nodesource.com/setup_22.x | bash - && \
  apt-get install -y nodejs && \
  npm install -g pnpm
"
```

```
docker exec -u root jenkins bash -c "
  pnpm -v            
"
docker exec -u root jenkins bash -c "
  node -v                                                   
"

```

Esto instala Node 20 + pnpm. ¿Qué versión de Node usa tu proyecto?