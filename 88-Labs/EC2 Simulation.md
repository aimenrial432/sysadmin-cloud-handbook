# Taller Práctico: Simulación EC2 Real en Local (LocalStack + Docker AL2 + User Data + SSH / PuTTY)

**Objetivo:** Simular el flujo completo de AWS EC2 sin gastar créditos reales:
1. Registrar la infraestructura de API (Key Pair, Security Group e Instancia) en **LocalStack**.
2. Levantar una máquina **Amazon Linux 2** real con **Docker** ejecutando el script `user-data.sh` (servidor web Apache `httpd`).
3. Conectarse por **SSH** tanto desde **PowerShell (`.pem`)** como desde **PuTTY (`.ppk`)** y validar el servidor web.

---

## Prerrequisitos
* **Docker Desktop** arrancado en Windows.
* **LocalStack** arrancado (`localstack start -d`) y CLI `awslocal` operativo.
* **PuTTY** y **PuTTYgen** instalados en Windows.

---

## Paso 1: Preparar la carpeta de trabajo y generar las claves en LocalStack
Abre **PowerShell**, crea una carpeta limpia para el laboratorio y genera el par de claves `.pem` desde LocalStack junto con su clave pública `.pub`:

```powershell
# Crear carpeta de laboratorio y entrar en ella
mkdir C:\aws-labs\ec2-lab -Force
cd C:\aws-labs\ec2-lab

# 1. Crear el Key Pair en LocalStack y guardar la clave privada (.pem)
awslocal ec2 create-key-pair --key-name EC2Tutorial --query 'KeyMaterial' --output text | Out-File -Encoding ascii -FilePath EC2Tutorial.pem

#Corrección para la extracción y permisos ante un error como el siguiente:
PS C:\aws-labs\ec2-lab> awslocal ec2 create-key-pair --key-name EC2Tutorial --query 'KeyMaterial' --output text | Out-File -Encoding ascii -FilePath EC2Tutorial.pem PS C:\aws-labs\ec2-lab> ls Directorio: C:\aws-labs\ec2-lab Mode LastWriteTime Length Name ---- ------------- ------ ---- -a---- 06/12/2026 18:57 1704 EC2Tutorial.pem PS C:\aws-labs\ec2-lab> ssh-keygen -y -f EC2Tutorial.pem > EC2Tutorial.pub Bad permissions. Try removing permissions for user: BUILTIN\\Usuarios (S-1-5-32-545) on file C:/aws-labs/ec2-lab/EC2Tutorial.pem. @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@ @ WARNING: UNPROTECTED PRIVATE KEY FILE! @ @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@ Permissions for 'EC2Tutorial.pem' are too open. It is required that your private key files are NOT accessible by others. This private key will be ignored. Load key "EC2Tutorial.pem": bad permissions PS C:\aws-labs\ec2-lab>

#Comando para solucion zona trubbleshoting para el taller
icacls EC2Tutorial.pem /inheritance:r /grant:r "$($env:USERNAME):(R)"

# 2. Extraer la clave pública (.pub) para inyectarla en el contenedor Linux
ssh-keygen -y -f EC2Tutorial.pem > EC2Tutorial.pub
```
* **Verificación:** Ejecuta `ls EC2Tutorial.*` y confirma que existen `EC2Tutorial.pem` y `EC2Tutorial.pub` (ambos > 0 KB).

---

## Paso 2: Crear el Security Group y registrar la instancia en LocalStack
Simulamos la creación del firewall (puertos `22` SSH y `80` HTTP) y el registro de la instancia en la API de AWS:

```powershell
# 1. Crear Security Group y abrir puertos 22 (SSH) y 80 (HTTP)
$sgId = awslocal ec2 create-security-group --group-name launch-wizard-1 --description "Allow SSH and HTTP" --query 'GroupId' --output text

awslocal ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 22 --cidr 0.0.0.0/0

awslocal ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 80 --cidr 0.0.0.0/0

#Salidas
PS C:\aws-labs\ec2-lab> awslocal ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 22 --cidr 0.0.0.0/0                                                                                   {                                                                                                                                                                                                                      "Return": true,                                                                                                                                                                                                    "SecurityGroupRules": [                                                                                                                                                                                                {                                                                                                                                                                                                                      "SecurityGroupRuleId": "sgr-a4dbbecbc8a142772",                                                                                                                                                                    "GroupId": "sg-efeee42156dc4d446",                                                                                                                                                                                 "GroupOwnerId": "000000000000",                                                                                                                                                                                    "IsEgress": false,                                                                                                                                                                                                 "IpProtocol": "tcp",                                                                                                                                                                                               "FromPort": 22,                                                                                                                                                                                                    "ToPort": 22,                                                                                                                                                                                                      "CidrIpv4": "0.0.0.0/0",                                                                                                                                                                                           "SecurityGroupRuleArn": "arn:aws:ec2:us-east-1:000000000000:security-group-rule/sgr-a4dbbecbc8a142772"                                                                                                         }                                                                                                                                                                                                              ]                                                                                                                                                                                                              }                                                                                                                                                                                                                                                                                                                                                                                                                                     PS C:\aws-labs\ec2-lab> awslocal ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 80 --cidr 0.0.0.0/0                                                                                   {                                                                                                                                                                                                                      "Return": true,                                                                                                                                                                                                    "SecurityGroupRules": [                                                                                                                                                                                                {                                                                                                                                                                                                                      "SecurityGroupRuleId": "sgr-9a298779ac44308dd",                                                                                                                                                                    "GroupId": "sg-efeee42156dc4d446",                                                                                                                                                                                 "GroupOwnerId": "000000000000",                                                                                                                                                                                    "IsEgress": false,                                                                                                                                                                                                 "IpProtocol": "tcp",                                                                                                                                                                                               "FromPort": 80,                                                                                                                                                                                                    "ToPort": 80,                                                                                                                                                                                                      "CidrIpv4": "0.0.0.0/0",                                                                                                                                                                                           "SecurityGroupRuleArn": "arn:aws:ec2:us-east-1:000000000000:security-group-rule/sgr-9a298779ac44308dd"                                                                                                         }                                                                                                                                                                                                              ]                                                                                                                                                                                                              }                                    


# 2. Crear el script user-data.sh adaptado para Docker (sin systemd)
[System.IO.File]::WriteAllText("$PWD\user-data.sh", "#!/bin/bash`nyum update -y`nyum install -y httpd`necho `"<h1>Hello World from `$(hostname -f)</h1>`" > /var/www/html/index.html`n/usr/sbin/httpd`n")

# 3. Registrar la instancia EC2 en LocalStack
$instanceId = awslocal ec2 run-instances --image-id ami-0c55b159cbfafe1f0 --instance-type t2.micro --key-name EC2Tutorial --security-group-ids $sgId --user-data file://user-data.sh --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=MyFirstInstance}]' --query 'Instances[0].InstanceId' --output text

# 4. Comprobar estado y metadatos en LocalStack
awslocal ec2 describe-instances --instance-ids $instanceId --query 'Reservations[0].Instances[0].{ID:InstanceId,State:State.Name,PublicIP:PublicIpAddress,PrivateIP:PrivateIpAddress}' --output table

#Salida
----------------------------------------------------------------------                                                                                                                                             |                          DescribeInstances                         |                                                                                                                                             +---------------------+-----------------+-----------------+----------+                                                                                                                                             |         ID          |    PrivateIP    |    PublicIP     |  State   |                                                                                                                                             +---------------------+-----------------+-----------------+----------+                                                                                                                                             |  i-e6832f56312ebbf3e|  10.187.76.154  |  54.214.114.96  |  running |                                                                                                                                             +---------------------+-----------------+-----------------+----------+ 
```
* **Verificación:** La tabla mostrará el ID de la instancia (`i-...`), estado `running` y sus IPs simuladas. *(Nota: Asegúrate de que en el paso 2 la línea `'@` no tenga espacios delante).*

---

## Paso 3: Levantar la instancia real Amazon Linux 2 en Docker
Arrancamos un contenedor oficial `amazonlinux:2` mapeando los puertos `2222 -> 22` (SSH) y `8080 -> 80` (HTTP), creando el usuario `ec2-user` con `sudo`, inyectando la clave pública y ejecutando `user-data.sh` al arranque:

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
* **Verificación (espera ~20 segundos a que termine `yum install`):**
  1. Ejecuta `docker ps` y comprueba que `sim-ec2-al2` está `Up`.
  2. Ejecuta `curl.exe http://localhost:8080` (o ábrelo en tu navegador): debe responder `<h1>Hello World from ...</h1>`.
  3. *(Si tardase un poco, revisa el progreso de instalación con `docker logs -f sim-ec2-al2` hasta ver `Server listening on 0.0.0.0 port 22`).*

---

## Paso 4: Conectarse por SSH (Método A: PowerShell con `.pem`)
Prueba primero la conexión estándar de Windows 10/11 usando el archivo `.pem`:

```powershell
ssh -i EC2Tutorial.pem -p 2222 ec2-user@localhost
```
* **Verificación:** Escribe `yes` cuando te pregunte por la autenticidad del host. Entrarás como `[ec2-user@... ~]$`. Prueba `whoami`, `sudo yum list installed | grep httpd` y sal con `exit`.
* *(Si Windows te diera error de permisos `UNPROTECTED PRIVATE KEY FILE`, restringe el acceso al `.pem` con: `icacls EC2Tutorial.pem /inheritance:r /grant:r "$($env:USERNAME):(R)"`).*

---

## Paso 5: Convertir `.pem` a `.ppk` y conectarse con PuTTY (Método B)
Para practicar el flujo clásico de Windows con PuTTY:

1. **Convertir clave con PuTTYgen:**
   * Abre **PuTTYgen**.
   * Haz clic en **Load**, cambia el filtro inferior derecho de `*.ppk` a **All Files (*.*)** y selecciona `C:\aws-labs\ec2-lab\EC2Tutorial.pem`.
   * Pulsa **Aceptar** en el aviso de importación exitosa.
   * Haz clic en **Save private key** (pulsa **Sí** para guardar sin *passphrase* en este laboratorio) y guárdalo como `EC2Tutorial.ppk` en la misma carpeta.

2. **Configurar y abrir sesión en PuTTY:**
   * Abre **PuTTY**.
   * En **Session**:
     * **Host Name (or IP address):** `ec2-user@localhost`
     * **Port:** `2222`
     * **Connection type:** `SSH`
   * En el panel izquierdo despliega **Connection > SSH > Auth > Credentials**, pulsa **Browse** en *Private key file for authentication* y selecciona `EC2Tutorial.ppk`.
   * Vuelve arriba a **Session**, escribe `LocalStack-EC2` en *Saved Sessions*, haz clic en **Save** y luego en **Open**.
   * Acepta la alerta de clave de host pulsando **Accept**.
* **Verificación:** Se abrirá la terminal de PuTTY autenticada directamente como `ec2-user` sin pedir contraseña.

---

## Paso 6: Limpieza del laboratorio al terminar
Cuando acabes de trastear, destruye el contenedor y limpia los recursos en LocalStack:

```powershell
# Eliminar contenedor Docker
docker rm -f sim-ec2-al2

# Limpiar recursos en LocalStack
awslocal ec2 terminate-instances --instance-ids $instanceId
awslocal ec2 delete-security-group --group-id $sgId
awslocal ec2 delete-key-pair --key-name EC2Tutorial
```
* **Verificación:** Ejecuta `docker ps -a` para confirmar que no queda ningún contenedor residual.