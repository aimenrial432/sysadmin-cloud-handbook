# Taller Práctico: Simulación EC2 Real en Local (LocalStack + Docker AL2 + User Data + SSH / PuTTY)

## Objetivo
Simular el flujo completo de AWS EC2 sin gastar créditos reales:
1. Registrar la infraestructura de API (Key Pair, Security Group e Instancia) en LocalStack.
2. Levantar una máquina Amazon Linux 2 real con Docker ejecutando el script `user-data.sh` (servidor web Apache `httpd`).
3. Conectarse por SSH tanto desde PowerShell (`.pem`) como desde PuTTY (`.ppk`) y validar el servidor web.

## Prerrequisitos
- Docker Desktop arrancado en Windows.
- LocalStack arrancado (`docker compose up -d` o `localstack start -d`) y CLI `awslocal` operativo.
- PuTTY y PuTTYgen instalados en Windows.

---

## Paso 1: Preparar la carpeta de trabajo y generar las claves en LocalStack

Abre PowerShell, crea una carpeta limpia para el laboratorio y genera el par de claves `.pem` desde LocalStack:

```powershell
# 1. Crear carpeta de laboratorio y entrar en ella
mkdir C:\aws-labs\ec2-lab -Force
cd C:\aws-labs\ec2-lab

# 2. Crear el Key Pair en LocalStack y guardar la clave privada (.pem)
awslocal ec2 create-key-pair --key-name EC2Tutorial --query 'KeyMaterial' --output text | Out-File -Encoding ascii -FilePath EC2Tutorial.pem
```

### Troubleshooting Paso 1: Permisos del `.pem` y codificación UTF-8 del `.pub`
Al ejecutar `ssh-keygen -y -f EC2Tutorial.pem`, OpenSSH rechaza leer la clave privada porque en Windows hereda permisos de lectura de `BUILTIN\Usuarios`:

```text
Bad permissions. Try removing permissions for user: BUILTIN\Usuarios (S-1-5-32-545) on file C:/aws-labs/ec2-lab/EC2Tutorial.pem.
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
Permissions for 'EC2Tutorial.pem' are too open.
Load key "EC2Tutorial.pem": bad permissions
```

**Solución:** Restringe el acceso del `.pem` exclusivamente a tu usuario (equivalente a `chmod 400`) y exporta la clave pública en ASCII/UTF-8 limpio (evitando el formato UTF-16 por defecto de `>` en PowerShell 5.1, que provoca que `sshd` ignore `authorized_keys` y pida contraseña):

```powershell
# 1. Restringir permisos de la clave privada a tu usuario actual
icacls EC2Tutorial.pem /inheritance:r /grant:r "$($env:USERNAME):(R)"

# 2. Extraer la clave pública (.pub) en codificación limpia sin BOM
(ssh-keygen -y -f EC2Tutorial.pem) | Set-Content -Encoding Ascii -Path EC2Tutorial.pub
```

* **Verificación:** Ejecuta `ls EC2Tutorial.*` y `Get-Content .\EC2Tutorial.pub` para confirmar que ambos archivos existen (> 0 KB) y que el `.pub` comienza directamente por `ssh-rsa AAAAB3...`.

---

## Paso 2: Crear el Security Group y registrar la instancia en LocalStack

Simulamos la creación del firewall (puertos `22` SSH y `80` HTTP) y el registro de la instancia en la API de AWS. *(Nota: En PowerShell 5.1, ejecuta estos comandos de uno en uno para evitar que el pegado multilínea desordene las líneas).*

```powershell
# 1. Crear Security Group
$sgId = awslocal ec2 create-security-group --group-name launch-wizard-1 --description "Allow SSH and HTTP" --query 'GroupId' --output text

# 2. Abrir puerto 22 (SSH)
awslocal ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 22 --cidr 0.0.0.0/0

# 3. Abrir puerto 80 (HTTP)
awslocal ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 80 --cidr 0.0.0.0/0
```

**Salida esperada al autorizar las reglas:**
```json
{
    "Return": true,
    "SecurityGroupRules": [
        {
            "SecurityGroupRuleId": "sgr-a4dbbecbc8a142772",
            "GroupId": "sg-efeee42156dc4d446",
            "IsEgress": false,
            "IpProtocol": "tcp",
            "FromPort": 22,
            "ToPort": 22,
            "CidrIpv4": "0.0.0.0/0"
        }
    ]
}
```

Ahora creamos el script `user-data.sh` en formato Unix (**LF**) incluyendo el paquete `hostname` (no viene preinstalado en la imagen mínima `amazonlinux:2`) y registramos la instancia en LocalStack:

```powershell
# 4. Crear user-data.sh adaptado para Docker (sin systemd y con saltos de línea LF)
[System.IO.File]::WriteAllText("$PWD\user-data.sh", "#!/bin/bash`nyum update -y`nyum install -y httpd hostname`necho `"<h1>Hello World from `$(hostname -f)</h1>`" > /var/www/html/index.html`n/usr/sbin/httpd`n")

# 5. Registrar la instancia EC2 en LocalStack
$instanceId = awslocal ec2 run-instances --image-id ami-0c55b159cbfafe1f0 --instance-type t2.micro --key-name EC2Tutorial --security-group-ids $sgId --user-data file://user-data.sh --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=MyFirstInstance}]' --query 'Instances[0].InstanceId' --output text

# 6. Comprobar estado y metadatos en LocalStack
awslocal ec2 describe-instances --instance-ids $instanceId --query 'Reservations[0].Instances[0].{ID:InstanceId,State:State.Name,PublicIP:PublicIpAddress,PrivateIP:PrivateIpAddress}' --output table
```

**Salida de `describe-instances`:**
```text
----------------------------------------------------------------------
|                          DescribeInstances                         |
+---------------------+-----------------+-----------------+----------+
|         ID          |    PrivateIP    |    PublicIP     |  State   |
+---------------------+-----------------+-----------------+----------+
|  i-e6832f56312ebbf3e|  10.187.76.154  |  54.214.114.96  |  running |
+---------------------+-----------------+-----------------+----------+
```

* **Verificación:** La tabla muestra el `ID` (`i-...`), el estado `running` y sus IPs simuladas.

---

## Paso 3: Levantar la instancia real Amazon Linux 2 en Docker

Arrancamos un contenedor oficial `amazonlinux:2` mapeando los puertos `2222 -> 22` (SSH) y `8080 -> 80` (HTTP), creando el usuario `ec2-user` con permisos `sudo`, inyectando la clave pública y ejecutando `user-data.sh` al arranque:

```powershell
docker run -d --name sim-ec2-al2 -p 2222:22 -p 8080:80 `
  -v "${PWD}/EC2Tutorial.pub:/tmp/key.pub:ro" `
  -v "${PWD}/user-data.sh:/tmp/user-data.sh:ro" `
  amazonlinux:2 bash -c "
    yum install -y openssh-server sudo &&
    ssh-keygen -A &&
    useradd -m ec2-user &&
    echo 'ec2-user ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers &&
    mkdir -p /home/ec2-user/.ssh &&
    cat /tmp/key.pub > /home/ec2-user/.ssh/authorized_keys &&
    chown -R ec2-user:ec2-user /home/ec2-user/.ssh &&
    chmod 700 /home/ec2-user/.ssh &&
    chmod 600 /home/ec2-user/.ssh/authorized_keys &&
    bash /tmp/user-data.sh &&
    /usr/sbin/sshd -D
  "
```

* **Verificación:**
  1. Espera ~20 segundos a que terminen `yum update` y `yum install` (puedes seguirlo con `docker logs -f sim-ec2-al2` hasta ver `Server listening on 0.0.0.0 port 22`).
  2. Comprueba el servidor web con `curl.exe http://localhost:8080`: debe responder `<h1>Hello World from <ID_CONTENEDOR></h1>` (por ejemplo, `<h1>Hello World from 4b51adbab87f</h1>`).

---

## Paso 4: Conectarse por SSH (Método A: PowerShell con `.pem`)

Conecta usando el cliente OpenSSH integrado en Windows apuntando a IPv4 (`127.0.0.1` o flag `-4`) para evitar bloqueos con la resolución IPv6 (`::1`) de `localhost`:

```powershell
ssh -4 -i EC2Tutorial.pem -p 2222 ec2-user@127.0.0.1
```

**Salida de validación dentro de la instancia:**
```text
[ec2-user@4b51adbab87f ~]$ whoami
ec2-user
[ec2-user@4b51adbab87f ~]$ sudo yum list installed | grep httpd
generic-logos-httpd.noarch             18.0.0-4.amzn2                @amzn2-core
httpd.x86_64                           2.4.71-1.amzn2.0.1            @amzn2-core
httpd-filesystem.noarch                2.4.71-1.amzn2.0.1            @amzn2-core
httpd-tools.x86_64                     2.4.71-1.amzn2.0.1            @amzn2-core
[ec2-user@4b51adbab87f ~]$ exit
logout
Connection to localhost closed.
```

### Troubleshooting Paso 4: `REMOTE HOST IDENTIFICATION HAS CHANGED!`
Si destruyes y vuelves a crear el contenedor `sim-ec2-al2`, `ssh-keygen -A` genera una clave de host nueva y Windows bloquea la conexión por discrepancia con `known_hosts`.

**Solución:** Limpia la entrada antigua antes de volver a conectar:
```powershell
ssh-keygen -R "[localhost]:2222"
ssh-keygen -R "[127.0.0.1]:2222"
```

---

## Paso 5: Convertir `.pem` a `.ppk` y conectarse con PuTTY (Método B)

Para practicar el flujo clásico de Windows con PuTTY:

1. **Convertir clave con PuTTYgen:**
   - Abre **PuTTYgen**.
   - Haz clic en **Load**, cambia el filtro inferior derecho de `*.ppk` a **All Files (*.*)** y selecciona `C:\aws-labs\ec2-lab\EC2Tutorial.pem`.
   - Pulsa **Aceptar** en el aviso de importación exitosa.
   - Haz clic en **Save private key** (pulsa **Sí** para guardar sin passphrase en este laboratorio) y guárdalo como `EC2Tutorial.ppk` en la misma carpeta.

2. **Configurar y abrir sesión en PuTTY:**
   - Abre **PuTTY**.
   - En **Session**:
     - **Host Name (or IP address):** `ec2-user@127.0.0.1`
     - **Port:** `2222`
     - **Connection type:** `SSH`
   - En el panel izquierdo despliega **Connection > SSH > Auth > Credentials**, pulsa **Browse** en *Private key file for authentication* y selecciona `EC2Tutorial.ppk`.
   - Vuelve arriba a **Session**, escribe `LocalStack-EC2` en *Saved Sessions*, haz clic en **Save** y luego en **Open**.
   - Acepta la alerta de clave de host pulsando **Accept**.

* **Verificación:** Se abrirá la terminal de PuTTY autenticada directamente como `ec2-user` sin pedir contraseña.

---

## Paso 6: Limpieza del laboratorio al terminar

Cuando acabes las pruebas, destruye el contenedor y limpia los recursos en LocalStack:

```powershell
# 1. Eliminar contenedor Docker
docker rm -f sim-ec2-al2

# 2. Limpiar recursos en LocalStack
awslocal ec2 terminate-instances --instance-ids $instanceId
awslocal ec2 delete-security-group --group-id $sgId
awslocal ec2 delete-key-pair --key-name EC2Tutorial
```

* **Verificación:** Ejecuta `docker ps -a` para confirmar que no queda ningún contenedor residual (`sim-ec2-al2`).