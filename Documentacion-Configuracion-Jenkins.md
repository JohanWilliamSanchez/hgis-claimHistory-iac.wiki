# Configuracion docker

<img width="1881" height="1043" alt="image" src="https://github.com/user-attachments/assets/2a73d3c2-479e-4279-8107-fa80f0540886" />

```
docker run -d -p 8080:8080 -p 50000:50000 --name jenkins -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts

```

<img width="1810" height="998" alt="image" src="https://github.com/user-attachments/assets/12343046-06dc-40d1-bbbd-d8480c5aadc4" />

Al iniico se solicita esta clave

# Crear Proyecto
<img width="1631" height="1001" alt="image" src="https://github.com/user-attachments/assets/bda5590c-ac2f-4a6d-8d87-cf74f6636c52" />
## Nomenclatura 
[empresa]-[nompreProyecto]


<img width="1550" height="1044" alt="image" src="https://github.com/user-attachments/assets/4399c355-681e-4ec8-bbf2-613caede5374" />

#Configurar un token acces

<img width="1879" height="916" alt="image" src="https://github.com/user-attachments/assets/f5654047-fe88-4b1e-95c3-1effdc8f2ceb" />

<img width="1257" height="526" alt="image" src="https://github.com/user-attachments/assets/b5106422-8a0e-4290-a32d-2337675d0471" />

<img width="1053" height="482" alt="image" src="https://github.com/user-attachments/assets/ea36e3a0-c1a7-4db0-a5fe-2807a37b9937" />

<img width="1020" height="1123" alt="image" src="https://github.com/user-attachments/assets/ff573a6e-312f-46e2-88f7-8e4a23dda243" />

<img width="1053" height="918" alt="image" src="https://github.com/user-attachments/assets/e921d257-b88f-43fc-b138-10419f63dcea" />

<img width="1029" height="843" alt="image" src="https://github.com/user-attachments/assets/da8f676e-e878-43cc-a72b-92dd3d102b0b" />

# Configuracion liberia compartida
## Crear repositorio 
<img width="1869" height="1022" alt="image" src="https://github.com/user-attachments/assets/3a879c7c-30e9-4e76-a2a5-053af44f2639" />
## Configurar repositorio libreria compartida
<img width="1060" height="1754" alt="image" src="https://github.com/user-attachments/assets/99dbd34f-769a-406e-8f59-9f1aad4f5c5b" />

# Configurar plugin para webhook

instlar multibranch scan wbhook tigger

<img width="1018" height="1860" alt="image" src="https://github.com/user-attachments/assets/cea2a900-4756-4402-a6c5-1065c1c01b7f" />


<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Resumen — Jenkins Multibranch Pipeline con Webhook</h1>
<h2>1. Librería Compartida (<code>vars/pipelineLambdaNode.groovy</code>)</h2>
<pre><code class="language-groovy">def call(Map config = [:]) {
    pipeline {
        agent any
        environment {
            APP_NAME   = "${config.appName ?: 'AppSinNombre'}"
            DEPLOY_ENV = "${env.BRANCH_NAME == 'main' ? 'production' 
                          : env.BRANCH_NAME == 'staging' ? 'staging' 
                          : 'dev'}"
        }
        stages {
            stage('Checkout') {
                steps {
                    echo "📥 ${env.APP_NAME} | Ambiente: ${env.DEPLOY_ENV}"
                    checkout scm
                }
            }
            stage('Build') {
                when { expression { return config.runBuild != false } }
                steps { echo "🏗️ Compilando..." }
            }
            stage('Test') {
                when { expression { return config.runTest != false } }
                steps { echo "🧪 Ejecutando pruebas..." }
            }
            stage('Security Scan') {
                when { expression { return config.runSecurity != false } }
                steps { echo "🛡️ Escaneando vulnerabilidades..." }
            }
            stage('Aprobación Manual') {
                when {
                    allOf {
                        expression { return config.requireApproval == true }
                        anyOf {
                            branch 'main'
                            branch 'staging'
                        }
                    }
                }
                steps {
                    script {
                        timeout(time: 2, unit: 'HOURS') {
                            input message: "🚀 ¿Autorizar despliegue de ${env.APP_NAME} en ${env.DEPLOY_ENV}?",
                                  ok: "¡Sí, desplegar!",
                                  submitter: "admin"
                        }
                    }
                }
            }
            stage('Deploy') {
                when {
                    allOf {
                        expression { return config.runDeploy != false }
                        expression { return !env.CHANGE_ID }  // no despliega en PRs
                    }
                }
                steps { echo "🚀 Desplegando en ${env.DEPLOY_ENV}..." }
            }
        }
    }
}
</code></pre>
<hr>
<h2>2. Jenkinsfile del proyecto</h2>
<pre><code class="language-groovy">@Library('hgis-lambdaNode') _

pipelineLambdaNode(
    appName: 'hgis-apiClaims-backend-lambdaNode',
    requireApproval: true
)
</code></pre>
<hr>
<h2>3. Configuración Multibranch Pipeline en Jenkins</h2>
<p><strong>Branch Sources → Behaviours → agregar:</strong></p>
<pre><code>Filter by name (with regular expression)
Include: ^(main|staging|dev|PR-.*)$
</code></pre>
<p><strong>Scan Repository Triggers:</strong></p>
<pre><code>☑️ Scan by webhook
   Trigger token: hgis-apiClaims
</code></pre>
<hr>
<h2>4. Exponer Jenkins con VS Code DevTunnels</h2>
<pre><code>VS Code → PORTS → Puerto 8080
→ Click derecho → Port Visibility → Public
→ URL generada: https://XXXX-8080.use2.devtunnels.ms
</code></pre>
<hr>
<h2>5. Webhook en GitHub</h2>
<pre><code>Repo → Settings → Webhooks → Add webhook

Payload URL:  https://XXXX-8080.use2.devtunnels.ms/multibranch-webhook-trigger/invoke?token=hgis-apiClaims
Content type: application/json
Secret:       (vacío)
SSL:          Disable (solo para desarrollo local)
Events:       ☑️ Pushes
              ☑️ Pull requests
</code></pre>
<hr>
<h2>6. Comportamiento final</h2>

Rama | PR | Aprobación | Deploy
-- | -- | -- | --
main | No | ✅ Sí | ✅ Sí
staging | No | ✅ Sí | ✅ Sí
dev | No | ❌ No | ✅ Sí
PR-* | Sí | ❌ No | ❌ No
feature/xyz | - | — | —


<hr>
<h2>⚠️ Consideraciones para producción</h2>
<ul>
<li>Cambiar <strong>Port Visibility a Private</strong> y usar un servidor real con IP pública</li>
<li>Activar <strong>SSL verification</strong> en el webhook de GitHub</li>
<li>Agregar un <strong>Secret</strong> en el webhook para validar que el payload viene de GitHub</li>
<li>Cambiar <code>submitter: "admin"</code> por los usuarios o grupos reales que aprueban despliegues</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
