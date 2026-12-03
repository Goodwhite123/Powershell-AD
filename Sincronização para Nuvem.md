# Forçar Sincronização com Microsoft Entra ID

Este documento contém os comandos utilizados para forçar manualmente a sincronização do Active Directory local com o Microsoft Entra ID através do Microsoft Entra Connect.

## 💻 Script PowerShell

```powershell
# Importa o módulo do Microsoft Entra Connect
Import-Module ADSync

# Força uma sincronização Delta
Start-ADSyncSyncCycle -PolicyType Delta
```

## 📋 Verificar o Agendador de Sincronização

```powershell
Get-ADSyncScheduler
```

## 🔄 Sincronização Completa

Caso seja necessário executar uma sincronização completa:

```powershell
Start-ADSyncSyncCycle -PolicyType Initial
```

Para alterações normais, como criação ou modificação de utilizadores, normalmente utilize:

```powershell
Start-ADSyncSyncCycle -PolicyType Delta
```
