# Definición Nomenclatura

## Nombre de repositorios

`hgis-[nombreProyecto]-[responsabilidad]-[tecnologia]`

## AWS

### Politicas

`hgis-[Componente/Proyecto]-[Acción/Rol]-[Permiso]`
### Etiquetas
#### Proyecto
key: Project
value: hgi-claimHistory
#### Ambiente
key: environment
value: [manul,dev, staging, prod]


# Proyectos utilizados
## Proyecto Front
--- 
### Creacion de proyecto

`pnpm create vite@latest hgis-claimHistory-front-react -- --template react`

<img width="1007" height="804" alt="image" src="https://github.com/user-attachments/assets/f2370097-a9ab-4945-856d-677c3bd65d7a" />

<img width="1230" height="708" alt="image" src="https://github.com/user-attachments/assets/a83ddbc5-143b-4e74-bd4a-2d7dfb847af4" />

### Ajustes codigo en App.jsx

```
import React, { useState } from 'react';

function App() {
  // Cambiar esta URL por el Output de tu API Gateway desplegada
  const API_BASE_URL = import.meta.env.VITE_API_URL || "https://TU_API_GATEWAY_ID.execute-api.us-east-1.amazonaws.com/Prod";

  const [claimData, setClaimData] = useState({
    policyNumber: '',
    description: '',
    plateNumber: ''
  });
  const [response, setResponse] = useState(null);
  const [loading, setLoading] = useState(false);

  const handleInputChange = (e) => {
    const { name, value } = e.target;
    setClaimData({ ...claimData, [name]: value });
  };

  const registrarSiniestro = async (e) => {
    e.preventDefault();
    setLoading(true);
    try {
      const res = await fetch(`${API_BASE_URL}/api/v1/claims`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(claimData)
      });
      const data = await res.json();
      setResponse(data);
    } catch (error) {
      setResponse({ error: "No se pudo conectar con el API Gateway", details: error.message });
    } finally {
      setLoading(false);
    }
  };

  const generarPdf = async (claimId) => {
    setLoading(true);
    try {
      const res = await fetch(`${API_BASE_URL}/api/v1/documents/report`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ claimId })
      });
      const data = await res.json();
      setResponse(data);
    } catch (error) {
      setResponse({ error: "Error al solicitar PDF", details: error.message });
    } finally {
      setLoading(false);
    }
  };

  return (
    <div style={{ fontFamily: 'Arial, sans-serif', padding: '20px', maxWidth: '600px', margin: '0 auto' }}>
      <h2>Aseguradora Colombiana - Registro de Siniestros (Módulo Terreno)</h2>
      <p style={{ fontSize: '12px', color: '#666' }}>Entorno Protegido - Cumplimiento SFC (PII Data)</p>
      
      <form onSubmit={registrarSiniestro} style={{ border: '1px solid #ccc', padding: '20px', borderRadius: '5px' }}>
        <h3>Reportar Nuevo Siniestro</h3>
        <div style={{ marginBottom: '10px' }}>
          <label>Número de Póliza: </label>
          <input type="text" name="policyNumber" value={claimData.policyNumber} onChange={handleInputChange} required style={{ width: '100%' }} />
        </div>
        <div style={{ marginBottom: '10px' }}>
          <label>Placa del Vehículo: </label>
          <input type="text" name="plateNumber" value={claimData.plateNumber} onChange={handleInputChange} required style={{ width: '100%' }} />
        </div>
        <div style={{ marginBottom: '10px' }}>
          <label>Descripción del Incidente: </label>
          <textarea name="description" value={claimData.description} onChange={handleInputChange} required style={{ width: '100%', height: '60px' }} />
        </div>
        <button type="submit" disabled={loading} style={{ padding: '10px 15px', backgroundColor: '#0070f3', color: '#fff', border: 'none', borderRadius: '3px', cursor: 'pointer' }}>
          {loading ? 'Procesando...' : 'Registrar Siniestro'}
        </button>
      </form>

      {response && (
        <div style={{ marginTop: '20px', padding: '15px', backgroundColor: '#f5f5f5', borderRadius: '5px', border: '1px solid #ddd' }}>
          <h4>Respuesta de la Infraestructura AWS:</h4>
          <pre style={{ fontSize: '12px', overflowX: 'auto' }}>{JSON.stringify(response, null, 2)}</pre>
          
          {response.claimId && (
            <button onClick={() => generarPdf(response.claimId)} style={{ marginTop: '10px', padding: '5px 10px', backgroundColor: '#22c55e', color: '#fff', border: 'none', borderRadius: '3px', cursor: 'pointer' }}>
              Generar Reporte PDF
            </button>
          )}
        </div>
      )}
    </div>
  );
}

export default App;

```
## Proyecto lambda Claim

```
// src/lambdas/claims/index.js
exports.handler = async (event) => {
    const httpMethod = event.httpMethod;
    const path = event.path;
    const resource = event.resource;
    
    console.log(`Processing ${httpMethod} request for path: ${path}`);
    
    // Simulación de respuestas para cumplir con la prueba técnica
    let responseBody = {};
    let statusCode = 200;

    try {
        if (resource === "/api/v1/claims" && httpMethod === "POST") {
            const body = JSON.parse(event.body || "{}");
            responseBody = {
                message: "Siniestro registrado exitosamente",
                claimId: `clm-${Math.random().toString(36).substr(2, 9)}`,
                data: body,
                timestamp: new Date().toISOString()
            };
            statusCode = 201;
        } 
        else if (resource === "/api/v1/claims/{id}" && httpMethod === "GET") {
            const id = event.pathParameters.id;
            responseBody = {
                id: id,
                policyNumber: "POL-123456",
                insuredName: "Juan Pérez (Datos protegidos SFC/PII)",
                status: "En proceso de revisión",
                description: "Choque simple en la Calle 22 con Carrera 15, Bogotá",
                createdAt: new Date().toISOString()
            };
        } 
        else if (resource === "/api/v1/claims/{id}" && httpMethod === "PATCH") {
            const id = event.pathParameters.id;
            const body = JSON.parse(event.body || "{}");
            responseBody = {
                message: `Siniestro ${id} actualizado correctamente`,
                updatedFields: body,
                updatedAt: new Date().toISOString()
            };
        } 
        else {
            statusCode = 404;
            responseBody = { message: "Ruta no encontrada en el módulo de reclamaciones" };
        }
    } catch (error) {
        statusCode = 500;
        responseBody = { error: "Error interno del servidor", details: error.message };
    }

    return {
        statusCode,
        headers: {
            "Content-Type": "application/json",
            "Access-Control-Allow-Origin": "*" // Requerido para evitar problemas de CORS con el Frontend en React
        },
        body: JSON.stringify(responseBody)
    };
};
```
## Proyecto Lambda Documents

```
// src/lambdas/documents/index.js
exports.handler = async (event) => {
    const httpMethod = event.httpMethod;
    console.log(`Processing document service request: ${httpMethod}`);

    let responseBody = {};
    let statusCode = 200;

    try {
        if (httpMethod === "POST") {
            const body = JSON.parse(event.body || "{}");
            responseBody = {
                message: "Reporte de siniestro generado exitosamente (Cumplimiento SFC)",
                pdfUrl: `https://ins-reports-bucket-mock.s3.amazonaws.com/reports/PDF-${Math.random().toString(36).substr(2, 9)}.pdf`,
                claimId: body.claimId || "Desconocido",
                generatedAt: new Date().toISOString()
            };
            statusCode = 200;
        } else {
            statusCode = 405;
            responseBody = { message: "Método no permitido" };
        }
    } catch (error) {
        statusCode = 500;
        responseBody = { error: "Error al generar el documento PDF", details: error.message };
    }

    return {
        statusCode,
        headers: {
            "Content-Type": "application/json",
            "Access-Control-Allow-Origin": "*"
        },
        body: JSON.stringify(responseBody)
    };
};
```

## Proyecto IaC

### Configuracion creacion de usuario en aws

Crear usuario con politica de permisos personalizada 
<img width="1037" height="1182" alt="image" src="https://github.com/user-attachments/assets/318fff1b-39ff-4176-b4ec-6cb24a32ee81" />


### Configuraicon despliegue manual

#### Creacion de perfil aws entorno local
<img width="995" height="386" alt="image" src="https://github.com/user-attachments/assets/6d33b4ac-7236-4019-9652-2d5f02c8146b" />

`
aws configure --profile claimHistory 
aws sts get-caller-identity --profile claimHistory
`

#### Instalación de SAM cli

[Documentacion oficial](https://docs.aws.amazon.com/es_es/serverless-application-model/latest/developerguide/install-sam-cli.html#install-sam-cli-instructions)

<img width="505" height="399" alt="image" src="https://github.com/user-attachments/assets/c52b84b7-3537-43b1-a875-cbe1157a248c" />

<img width="1467" height="980" alt="image" src="https://github.com/user-attachments/assets/0164d69b-8a75-4bbc-9c17-2cece6a6c908" />
#### Construir sam

`sam build`
##### Error1
<img width="1185" height="667" alt="image" src="https://github.com/user-attachments/assets/4b073e71-e635-4299-ac40-c5393193083b" />

Quedo mal el nombre del template.yml y no estaba en la carpeta manual
<img width="1139" height="671" alt="image" src="https://github.com/user-attachments/assets/f20612e5-5a44-41e1-9454-c87a92d5302e" />

#### Desplegar infra manual

`sam deploy --guided --profile claimHistory`

##### Error 2
<img width="1124" height="637" alt="image" src="https://github.com/user-attachments/assets/d2732653-31ca-4eaa-965d-1fd8450e7b61" />

El mensaje Error: Security Constraints Not Satisfied! ocurre porque la CLI de SAM nota que tus endpoints del API Gateway (/api/v1/claims y /api/v1/documents/report) están configurados abiertos al público (sin un mecanismo de autenticación explícito como un Authorizer de Cognito o una Key de API en el template).

Al responder que No (o dar Enter por defecto, que toma la N mayúscula) a la pregunta ClaimsFunction has no authentication. Is this okay? [y/N]:, SAM bloquea el despliegue de inmediato por protección.

<img width="1819" height="1029" alt="image" src="https://github.com/user-attachments/assets/14a30bfb-901b-42ac-8154-d0d8056dba2d" />

<img width="1034" height="214" alt="image" src="https://github.com/user-attachments/assets/cc62b5e2-af80-415e-b1b1-680a47bf0ff8" />

#### Desplioegue lambda apiClaim manual
Crear index.zip con el index.js y ejecutar

```
# 3. Actualiza el código de la Lambda en AWS
aws lambda update-function-code \
  --function-name ins-claims-function-manual \
  --zip-file fileb://index.zip \
  --profile claimHistory \
  --region us-east-1

# 4. (Opcional) Limpia el archivo local creado
rm index.zip
```

<img width="1036" height="419" alt="image" src="https://github.com/user-attachments/assets/185f04c5-215e-46ef-8031-612c0aaa45c1" />
<img width="1270" height="844" alt="image" src="https://github.com/user-attachments/assets/ba41eb80-7e17-43a7-b35d-58fa11d8454c" />


#### Desplioegue lambda Documents manual
<img width="1554" height="1030" alt="image" src="https://github.com/user-attachments/assets/e4d0ffa4-7769-4a3f-9e39-9a228e35c911" />

#### Despliegue react front manual
```
# 1. Muévete a la carpeta del frontend
cd "../hgis-claimHistory-front-react"

# 2. Instala las dependencias del proyecto (si no lo has hecho)
pnpm install

# 3. Compila el proyecto para producción
pnpm run build

# 4. Sincroniza la carpeta de salida (usualmente 'dist' o 'build') con tu bucket de S3 en AWS
aws s3 sync dist/ s3://ins-frontend-bucket-manual/ \
  --delete \
  --profile claimHistory
```


<img width="1031" height="607" alt="image" src="https://github.com/user-attachments/assets/4bdaa6a7-c136-4a31-b492-57aa695b18a9" />


#### Vista final de front

<img width="1904" height="1048" alt="image" src="https://github.com/user-attachments/assets/6dafd04c-53a5-4e5a-be29-e5b8fa91c1d9" />


##### Error 3

Se necesito ajustar el tema de cors

El Lambda funciona perfectamente — **200 OK** desde Postman. El problema es 100% CORS: el API Gateway rechaza el preflight `OPTIONS` que hace el browser antes de la request real.

Agrega el bloque `Api` en `Globals` del `template.yaml`:

```yaml
Globals:
  Function:
    Timeout: 15
    MemorySize: 256
    Architectures:
      - arm64
    Environment:
      Variables:
        ENVIRONMENT: !Ref Environment
        DYNAMODB_TABLE: !Ref ClaimsTable
        SECRETS_ARN: "arn:aws:secretsmanager:region:account:secret:mock-sfc-credentials"
  Api:
    Cors:
      AllowMethods: "'GET,POST,PATCH,OPTIONS'"
      AllowHeaders: "'Content-Type'"
      AllowOrigin: "'*'"
```

Luego redespliega:

```bash
# En la carpeta del IaC (donde está el template.yaml)
sam build --profile claimHistory && sam deploy --profile claimHistory
```

SAM se encarga de crear automáticamente los métodos `OPTIONS` en cada endpoint del API Gateway con los headers correctos. Una vez termine el deploy (~2 min), el browser ya no bloqueará la request y verás la respuesta del Lambda en el frontend.