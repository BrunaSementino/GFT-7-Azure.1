# GFT-7-Azure.1
Resumo Do Lab — Configuração De Banco De Dados No Microsoft Azure 
Este repositório documenta, de forma prática e objetiva, a configuração de uma instância gerenciada de banco de dados no Azure (Azure SQL Managed Instance), além de reunir resumos, anotações e dicas para apoiar estudos e futuras implementações. Toda a atividade foi concluída com sucesso.

Objetivos De Aprendizagem 
Aplicar os conceitos vistos em aula em um ambiente real do Azure.

Documentar o processo técnico com clareza e estrutura.

Publicar no GitHub para compartilhamento e consulta futura.

Ambiente E Ferramentas
Microsoft Azure (Portal do Azure)

Azure SQL Managed Instance (rede privada)

Azure Virtual Network + Subnets + NSG

Jumpbox/VM Windows na mesma VNet (para administração via SSMS)

SQL Server Management Studio (SSMS 19+)

GitHub para versionamento e documentação

Arquitetura Implantada (Visão Geral)
scss
Copiar
Editar
Resource Group
├─ Virtual Network (VNet)
│  ├─ Subnet-MI (para a Managed Instance)
│  └─ Subnet-Management (para Jumpbox/VM)
├─ Network Security Groups (NSGs)
├─ Azure SQL Managed Instance
└─ Jumpbox VM (Windows) + SSMS para administração
Passo A Passo Realizado
Resource Group: criado para isolar todos os recursos do lab.

VNet + Subnets: configuradas duas sub-redes (MI e Management) conforme pré-requisitos do MI.

NSG: aplicado às subnets com regras mínimas necessárias.

Azure SQL Managed Instance:

Seleção de SKU/vCores e armazenamento conforme orçamento.

Provisionamento em Subnet-MI (tempo de criação observado e finalizado com sucesso).

Jumpbox (VM Windows):

Criada na Subnet-Management para acesso interno à MI.

Conexão via RDP/Bastion conforme políticas da assinatura.

Administração (SSMS):

Conexão à MI com autenticação SQL.

Criação de banco e objetos para testes.

Validação:

Execução de SELECT e verificação de latência/estabilidade.

Teste de permissões e criatividade de objetos (tabelas/índices).

Custos e Governança:

Análise de SKU, parada programada da VM Jumpbox quando ociosa, tags nos recursos.

Documentação:

Criação deste README, notas e dicas no repositório GitHub.

Observação: A MI opera em rede privada; o acesso direto público não é recomendado. O uso de Jumpbox/Bastion/VPN atende as boas práticas de segurança.

Scripts T-SQL Utilizados (Exemplo)
Executei estes comandos no SSMS para validar a instância.

sql
Copiar
Editar
-- 1) Criar Banco
CREATE DATABASE LabDioDb;
GO

-- 2) Criar Tabela De Exemplo
USE LabDioDb;
GO
CREATE TABLE dbo.Clientes (
    Id INT IDENTITY(1,1) PRIMARY KEY,
    Nome NVARCHAR(120) NOT NULL,
    Email NVARCHAR(255) UNIQUE,
    CriadoEm DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME()
);
GO

-- 3) Inserir Dados
INSERT INTO dbo.Clientes (Nome, Email)
VALUES ('Ada Lovelace', 'ada@example.com'),
       ('Grace Hopper', 'grace@example.com');
GO

-- 4) Consultar
SELECT * FROM dbo.Clientes;
GO
Strings De Conexão (Exemplo)
Ajuste <NOME-DA-MI>, banco e credenciais conforme o seu ambiente.

ADO.NET

pgsql
Copiar
Editar
Server=<NOME-DA-MI>.public.<regiao>.database.windows.net,3342;
Database=LabDioDb;
User ID=sqladmin;
Password=<SUA_SENHA>;
Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;
ODBC

ini
Copiar
Editar
Driver={ODBC Driver 18 for SQL Server};
Server=tcp:<NOME-DA-MI>.public.<regiao>.database.windows.net,3342;
Database=LabDioDb;
Uid=sqladmin;Pwd=<SUA_SENHA>;
Encrypt=yes;TrustServerCertificate=no;
Nota: Em muitos cenários de MI, a conectividade é privada; as strings acima ilustram o formato, mas a conexão costuma ocorrer de dentro da VNet (Jumpbox/VM ou VPN).

Boas Práticas E Dicas
Segurança Primeiro: prefira acesso privado (Jumpbox/Bastion/VPN) e políticas de senha fortes.

Governança: use Tags, Naming Convention e Resource Groups por ambiente.

Custos: escolha SKUs compatíveis com o uso; desligue VMs ociosas; monitore consumo.

Backups/HA: MI fornece capacidades robustas; entenda retention e RPO/RTO.

Observabilidade: habilite Azure Monitor/Logs para métricas e auditoria.
