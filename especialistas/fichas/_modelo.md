# Ficha de contexto: <APELIDO DO CLIENTE>

> Regra: só apelidos. Nada de IP, senha, token, connection string, nome real de servidor, banco, usuário ou e-mail.

## Geral
- Meu papel: <ex.: DBA consultor, aprovador de produção>
- Prioridade atual: <1) ..., 2) ..., 3) ...>

## SQL Server
- Versão e edição: <ex.: SQL Server 2019 Standard, CU xx>
- Hospedagem: <on-prem / VM Azure / Azure SQL DB / Managed Instance>
- Bancos principais: <BANCO-PRINCIPAL, BANCO-SECUNDARIO>
- Destino (se houver migração): <ex.: Azure SQL DB General Purpose>
- Bloqueios conhecidos: <ex.: cross-database, linked server, CLR>
- Integrações que leem/gravam no banco: <ex.: CDC, ETL, APIs, ERP>
- Tabelas sensíveis (exigem ⚠️ RISCO antes de alterar): <ex.: as lidas por CDC>
- Monitoramento: <ferramenta de alertas, rotinas próprias>
- Permissões: <ex.: sysadmin em DEV, sem admin em PRD>
- Janela de manutenção: <dia/horário>

## Databricks
- Cloud e workspace: <AWS/Azure/GCP, apelido do workspace>
- Unity Catalog: <sim/não>
- Origem dos dados: <apelido do banco de origem>
- Ingestão: <CDC / Federation / batch>
- Rede: <ex.: serverless alcança ou não a origem>
- Organização das camadas: <ex.: bronze/silver/gold, estrutura de pastas>
- Entregas externas e SLA: <ex.: Delta Sharing, horário de refresh>
- Permissões: <o que é meu e o que depende de outro time>
- CI/CD: <existe ou não>

## GitHub / deploy de banco
- Repositório: <apelido, ex.: REPO-BANCO>
- Abordagem: <DACPAC / Flyway / Liquibase>
- Ambientes: <SRV-DEV, SRV-HML, SRV-PRD e restrições de rede entre eles>
- Runners: <GitHub-hosted / self-hosted, como serviço ou sessão>
- Branches e gatilhos: <ex.: uat = HML automático; main = PRD agendado>
- Aprovações: <quem aprova o quê, em papéis, não em nomes>
- Proteções: <ex.: main bloqueada contra push direto>
- Scripts de dados: <como são aplicados>

## Decisões já tomadas (não rediscutir)
- <decisão> (<mês/ano>)
