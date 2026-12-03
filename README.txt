================================================================
 PENTESTING A KIOPTRIX: LEVEL 1 (VulnHub)
 Parcial Practico - Curso Hacking Etico
================================================================

Autor:        Oscar Julian Mojica Calderon
Institucion:  Universidad de Tecnologia de Santander (UTS)
Programa:     Ingenieria de Sistemas / Ingenieria de Software
Fecha:        Noviembre de 2026

----------------------------------------------------------------
 DESCRIPCION
----------------------------------------------------------------
Este repositorio contiene la bitacora, evidencias e informe
tecnico del ejercicio practico de Hacking Etico realizado sobre
la maquina vulnerable "Kioptrix: Level 1" (VulnHub).

El objetivo fue ejecutar un pentest de caja negra de extremo a
extremo dentro de un laboratorio aislado en VirtualBox, siguiendo
el modelo de 5 fases: preparacion, descubrimiento, enumeracion,
analisis de vulnerabilidades y acceso con reporte.

Nota: la guia del docente propone como maquina objetivo "Basic
Pentesting: 1". Para este ejercicio se utilizo, con la misma
estructura de laboratorio (VirtualBox + Kali Linux + red aislada
Host-Only), la maquina Kioptrix: Level 1, tambien catalogada de
nivel principiante.

----------------------------------------------------------------
 ENTORNO DE LABORATORIO
----------------------------------------------------------------
- Atacante:   Kali Linux
- Victima:    Kioptrix: Level 1 (VulnHub), IP 192.168.56.100
- Red:        VirtualBox, adaptador Solo-Anfitrion (Host-Only),
              segmento 192.168.56.0/24, sin salida a Internet
- Alcance:    unicamente la maquina victima dentro del laboratorio
              virtual; ningun otro host fue escaneado ni atacado

----------------------------------------------------------------
 RESUMEN DE HALLAZGOS
----------------------------------------------------------------
1) Samba 2.2.1a - desbordamiento de bufer en trans2open
   CVE-2003-0201 | CVSS v2: 10.0 (Critico)
   Explotado con exito mediante Metasploit
   (exploit/linux/samba/trans2open), obteniendo acceso remoto
   con privilegios de root.

2) Apache / mod_ssl / OpenSSL - desbordamiento de bufer SSLv2
   CVE-2002-0082 | CVSS v2: 7.5 (Alto)
   Intento de explotacion con la herramienta "OpenFuck" contra el
   puerto 443. La conexion fue rechazada (Connection refused);
   el exploit no llego a ejecutarse. Vector documentado como
   hallazgo potencial, pendiente de reintentar.

3) Servicios y kernel obsoletos (Linux 2.4.20-8)
   Mas de 20 anios sin parches de seguridad; condicion base que
   agrava la explotabilidad de los hallazgos 1 y 2.

El acceso con privilegios de root fue confirmado con los comandos
id, whoami y uname -a, y validado por el script de verificacion
del laboratorio (check_challenge.sh), que reporto la escalada de
privilegios y la captura exitosa de la bandera (flag).

----------------------------------------------------------------
 METODOLOGIA (5 FASES)
----------------------------------------------------------------
1. Preparacion     -> Aislamiento de red (NAT + Host-Only), snapshot
2. Descubrimiento  -> arp-scan -l
3. Enumeracion     -> nmap -sC -sV -oN kioptrix1_scan.txt
4. Analisis        -> searchsploit samba 2.2.1a
5. Acceso y reporte -> OpenFuck (fallido, puerto 443) y
                       exploit/linux/samba/trans2open (exitoso)

----------------------------------------------------------------
 CONTENIDO DEL REPOSITORIO
----------------------------------------------------------------
- Informe_Tecnico_Parcial_Practico_Kioptrix1_Oscar_Mojica.docx
    Informe completo: resumen ejecutivo, alcance y reglas de
    enfrentamiento, metodologia, hallazgos con severidad (CVSS),
    evidencias (capturas y comandos), recomendaciones de
    mitigacion y conclusiones.
- capturas/
    Capturas de pantalla de cada fase del laboratorio
    (configuracion de red, arp-scan, nmap, searchsploit,
    intento OpenFuck, explotacion con Metasploit, acceso root).
- README.txt
    Este archivo.

----------------------------------------------------------------
 RECOMENDACIONES PRINCIPALES DE MITIGACION
----------------------------------------------------------------
- Actualizar Samba a una version soportada y parchada; deshabilitar
  el servicio si no es estrictamente necesario; ejecutar smbd con
  privilegios minimos.
- Actualizar OpenSSL/mod_ssl y deshabilitar SSLv2, habilitando
  unicamente TLS 1.2/1.3.
- Actualizar el sistema operativo base y reducir la superficie de
  ataque deshabilitando servicios innecesarios.
- Implementar un IDS/IPS con reglas de deteccion para patrones de
  explotacion conocidos (trans2open, ataques SSLv2).
- Establecer un proceso periodico de gestion de vulnerabilidades
  (escaneo y parcheo).

----------------------------------------------------------------
 ALCANCE ETICO
----------------------------------------------------------------
Este ejercicio se realizo integramente dentro de un laboratorio
virtual aislado, con fines academicos, como parte de la evaluacion
del curso Hacking Etico de la UTS. Ninguna tecnica aqui documentada
fue aplicada fuera de este entorno controlado.

================================================================
