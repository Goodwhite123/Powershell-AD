# Criação de Utilizador no Active Directory

Este documento contém um exemplo simples em PowerShell para criar um utilizador no Active Directory local com Departamento, Cargo, Manager e OU definidos.

## 📋 Script PowerShell

```powershell
# Importa o módulo do Active Directory
Import-Module ActiveDirectory

# Define a senha inicial
$Senha = ConvertTo-SecureString "CyberLab@123!" -AsPlainText -Force

# Localiza o gestor no Active Directory
$Manager = Get-ADUser -Identity "maria.saes"

# Cria o utilizador
New-ADUser `
    -Name "Marcela Oliveira" `
    -GivenName "Marcela" `
    -Surname "Oliveira" `
    -SamAccountName "marcela.oliveira" `
    -UserPrincipalName "marcela.oliveira@cyberlab.local" `
    -Department "Financeiro" `
    -Title "Analista Financeira Jr" `
    -Manager $Manager.DistinguishedName `
    -Path "OU=Financeiro,OU=Matriz,DC=cyberlab,DC=local" `
    -AccountPassword $Senha `
    -Enabled $true `
    -ChangePasswordAtLogon $true
```

## 📌 Resultado

O utilizador será criado na OU:

```text
OU=Financeiro,OU=Matriz,DC=cyberlab,DC=local
```

Com os seguintes atributos:

```text
Nome: Marcela Oliveira
Login: marcela.oliveira
UPN: marcela.oliveira@cyberlab.local
Departamento: Financeiro
Cargo: Analista Financeira Jr
Manager: maria.saes
```
