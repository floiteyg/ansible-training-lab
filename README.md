# Ansible Training Lab

Entorno práctico de entrenamiento con Ansible, Vagrant y Libvirt, orientado a Linux, automatización y preparación técnica para escenarios tipo RHCE.

Este proyecto fue diseñado y mantenido por:

- **Fernando Loitey** — Infraestructura, Linux, Red Hat, OpenShift y automatización.
- **ChatGPT de OpenAI** — Asistencia en arquitectura, diseño técnico, documentación y revisión del proyecto.

## Objetivo

Proporcionar un laboratorio reproducible y fácil de desplegar para practicar Ansible sobre nodos Rocky Linux 9, manteniendo SELinux y firewalld activos.

## Características

- Rocky Linux 9
- Vagrant con Libvirt/KVM
- Nodo de control Ansible
- Nodo web
- Nodo de base de datos
- Inventario preparado
- Acceso SSH entre nodos
- Enfoque práctico y reproducible
- Orientación a RHCE y administración Linux empresarial

## Requisitos

- Vagrant
- vagrant-libvirt
- Libvirt/KVM
- Git

## Inicio rápido

```bash
git clone <URL_DEL_REPOSITORIO>
cd ansible-training-lab
vagrant up
