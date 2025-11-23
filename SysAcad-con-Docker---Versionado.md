✅ levantar SysAcad dentro de Docker  
✅ versionar imágenes (1.0.0, 1.1.0…)  
✅ usar docker-compose  
✅ conectar la API con Postgres dentro del contenedor  
✅ exponer la API correctamente  
✅ poder hacer rollback/forward entre versiones

---

# 1️⃣ Crear la imagen Docker de SysAcad

### **a) Ubicarse en la carpeta donde está el Dockerfile**

```bash
cd ~/Desarrollo\ de\ software/SysAcad2.0
```

### **b) Construir la imagen inicial**

```bash
docker build -t sysacad-api:1.0.0 -t sysacad-api:latest .
```

Esto generó la **imagen versión 1.0.0** y también la etiquetó como **latest**.

---

# 2️⃣ Crear el archivo `docker-compose.yml`

Creamos una carpeta:

```
SysAcad2.0/docker/
```

Dentro pusimos el compose:

### **docker-compose.yml**

```yaml
services:
  db:
    image: postgres:14.17-bookworm
    container_name: sysacad-db
    restart: unless-stopped
    environment:
      POSTGRES_DB: SYSACAD
      POSTGRES_USER: carlos
      POSTGRES_PASSWORD: 45140450
    volumes:
      - sysacad_db_data:/var/lib/postgresql/data
    networks:
      - internal

  api:
    image: sysacad-api:1.1.0
    container_name: sysacad-api
    restart: unless-stopped
    ports:
      - "5000:5000"
    depends_on:
      - db
    environment:
      FLASK_CONTEXT: production
      PROD_DATABASE_URI: postgresql+psycopg2://carlos:45140450@db:5432/SYSACAD
    networks:
      - internal

networks:
  internal:

volumes:
  sysacad_db_data:
```

Puntos importantes:

✔ El host de Postgres dentro de Docker NO es `localhost`, es `db`  
✔ Exponemos `5000:5000`  
✔ El volumen mantiene la DB aunque reinicies todo

---

# 3️⃣ Levantar todo con docker-compose

Ubicarse en la carpeta del compose:

```bash
cd ~/Desarrollo\ de\ software/SysAcad2.0/docker
docker compose up -d
```

Esto levantó:

- **sysacad-db**
    
- **sysacad-api**
    

---

# 4️⃣ Error inicial: la tabla no existía

Al probar:  
`http://localhost:5000/api/v1/departamento`  
obtuviste:

```
psycopg2.errors.UndefinedTable: relation "departamentos" does not exist
```

Porque el Postgres del contenedor estaba vacío.

---

# 5️⃣ Crear las tablas en la DB del contenedor

Entramos al contenedor de la API:

```bash
docker exec -it sysacad-api bash
```

Corrimos migraciones:

```bash
flask --app app db upgrade
```

(Dependiendo tu proyecto → se ajusta el comando)

Con eso la base quedó lista.

---

# 6️⃣ Probar endpoint

Entraste a:

```
http://localhost:5000/api/v1/departamento
```

Y devolvió correctamente:

```json
[
  {
    "descripcion": "Este departamento es muy sas",
    "hashid": "6RVN8J20",
    "nombre": "Departamento de sas"
  }
]
```

Éxito total 🚀

---

# 7️⃣ Crear una nueva versión (1.1.0 → 1.2.0)

Cada vez que cambies el código:

### **1) build nueva imagen**

```bash
cd ~/Desarrollo\ de\ software/SysAcad2.0
docker build -t sysacad-api:1.2.0 .
```

### **2) cambiar el tag en el compose**

```yaml
image: sysacad-api:1.2.0
```

### **3) aplicar**

```bash
cd docker
docker compose up -d
```

---

# 8️⃣ Rollback (volver a una versión anterior)

Si construiste bien cada versión por separado, entonces:

Cambias el compose:

```yaml
image: sysacad-api:1.1.0
```

y ejecutás:

```bash
docker compose up -d
```

Listo. Rollback real.

---

# 9️⃣ Error común que te pasó: **sobrescribir la versión vieja**

En un momento volviste a correr:

```bash
docker build -t sysacad-api:1.0.0 .
```

_después de haber cambiado el código_,  
entonces el tag `1.0.0` quedó apuntando a la imagen nueva, no la vieja.

→ por eso al hacer rollback “no cambiaba nada”.  
→ la solución fue simplemente retomar la versión estable como 1.1.0.

---

# 🔟 Confirmar qué versión está corriendo

En la carpeta del compose:

```bash
docker compose images
```

Ejemplo de salida:

```
sysacad-api   1.1.0
sysacad-db    14.17-bookworm
```

Y listo.

---

# ✔️ FINAL: ¿Qué logramos?

### Ahora tenés:

### ✅ SysAcad completamente dockerizado

### ✅ Postgres aislado con su volumen

### ✅ API versionable con `docker build`

### ✅ Entorno reproducible

### ✅ Rutas funcionando y accesibles desde localhost

### ✅ Sistema real de rollback/forward por TAGS

En otras palabras:

**Tenés un entorno profesional de microservicios, como pide la facultad y como usan las empresas.**

---

Si querés, Carlos, puedo armarte:

📄 un README profi listo para GitHub  
📦 un “SysAcad-DevKit” con scripts de build/publish  
🧪 un entorno para testing/QA  
🚀 una versión con Traefik y certificados HTTPS

Lo que necesites.