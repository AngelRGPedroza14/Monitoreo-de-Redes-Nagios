# Sistema de Monitoreo de Infraestructura con Nagios

## Descripción del proyecto

Este proyecto implementa un sistema de **monitoreo de infraestructura de red y servicios** utilizando Nagios Core, una herramienta de código abierto para la supervisión de sistemas.  

El objetivo es monitorear en tiempo real servidores, dispositivos de red y servicios críticos, detectando fallos o comportamientos anómalos para mejorar la disponibilidad y estabilidad de la infraestructura.

---

## Objetivos

- Monitorear hosts locales y remotos en la red
- Supervisar servicios críticos (HTTP, SSH, DNS, FTP, etc.)
- Detectar fallos de conectividad y rendimiento
- Generar alertas automáticas ante incidentes
- Mejorar la disponibilidad de la infraestructura
- Centralizar la administración del monitoreo

---

## Arquitectura del sistema

El sistema se compone de:

- Servidor de monitoreo (Nagios Core)
- Hosts monitoreados (Linux / Windows / dispositivos de red)
- Plugins de monitoreo
- Interfaz web de visualización

### Flujo de monitoreo

Nagios Server → Plugins → Hosts/Servicios → Estado (OK / WARNING / CRITICAL)

---

## Tecnologías utilizadas

- Nagios Core
- Linux (Ubuntu Server v.22.05)
- Apache Web Server
- Nagios Plugins
- Protocolos de red (ICMP, HTTP, SSH, DNS)
- Bash scripting

---

Sistema de alertas

Nagios maneja tres estados principales:

- OK → Servicio funcionando correctamente
- WARNING → Posible problema o degradación
- CRITICAL → Falla del servicio

Las alertas pueden enviarse por:

- Correo electrónico
- Scripts personalizados
- Integraciones externas

## Resultados
- Monitoreo en tiempo real de infraestructura
- Detección temprana de fallos
- Centralización del estado de servicios
- Mejor control de la red
- Interfaz web para administración

## Autor

Angel Rodrigo Gutiérrez Pedroza

Estudiante de proceso de Residencias de Ingeniería en Sistemas Computacionales
