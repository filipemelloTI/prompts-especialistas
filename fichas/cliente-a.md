# Ficha de contexto: CLIENTE-A = GEP

## Geral
- Meu papel: DBA Sênior e líder de DBA & Platform. Sou o aprovador de produção.
- Prioridade atual: 1) migração para Azure SQL DB, 2) performance e concorrência, 3) versionamento e deploy, 4) FinOps.

## SQL Server
- Hoje: SQL Server 2016 on-prem em VM, bancos BANCO-PRINCIPAL e BANCO-SECUNDARIO.
- Destino: Azure SQL Database (General Purpose, vCore).
- Bloqueio conhecido: consultas cross-database de BANCO-SECUNDARIO para BANCO-PRINCIPAL.
- Integração: a plataforma de dados lê o BANCO-PRINCIPAL via CDC com gateway, com mais de 200 conexões persistentes. Tabelas lidas pelo CDC exigem ⚠️ RISCO antes de qualquer alteração.
- Escrita: robôs e uma API de indicadores gravam linha a linha. Existe proposta de staging + job em lote.
- Monitoramento: ferramenta de APM para alertas + rotina própria em T-SQL com 8 pilares (volumetria, IO, latência, throughput, concorrência, escalabilidade, RTO/RPO, custo).
- Permissões: sem admin nos servidores de HML e PRD.

## Databricks
- Origem principal: BANCO-PRINCIPAL (SQL Server on-prem, IP privado).
- Ingestão: CDC com gateway. Em avaliação: Integrated CDC e Query Federation para tabelas com pouca alteração.
- Rede: serverless NÃO alcança a rede on-prem; só clusters clássicos com VPN.
- Organização: medallion em pasta compartilhada (00_bronze, 01_silver, 02_gold), com subpasta por contexto.
- Entrega externa: camada Gold com 10 tabelas via Delta Sharing para um time parceiro em outro país. SLA: refresh das materialized views 1x/dia às 07:00 BRT.
- Permissões: acesso dividido entre time local e time global. Admin de workspace/metastore não é meu.
- CI/CD: ainda não há deploy via Git para o Databricks.

## GitHub / deploy de banco
- Repositório: REPO-BANCO (GitHub, organização da empresa).
- Abordagem: DACPAC / SqlPackage, modelo por estado.
- Ambientes: SRV-DEV-HML (DEV e HML) e SRV-PRD, em redes isoladas: uma não alcança a outra. Um runner self-hosted em cada rede.
- Runners rodam na minha sessão (sem admin), não como serviço.
- Branches: uat = HML com deploy automático; main = PRD com deploy agendado no sábado.
- Aprovação: PR para uat sem aprovação; PR uat → main exige 1 aprovação do grupo QA (2 pessoas). Um PR por mudança.
- main protegida contra push direto.
- Scripts de dados: via tabela de controle no banco, um por ambiente.

## Decisões já tomadas (não rediscutir)
- DACPAC em vez de Liquibase/Flyway.
- GitHub Actions em vez de Azure Pipelines.
- Azure SQL Database General Purpose como destino.
- Scripts de dados por tabela de controle, não por pre/post-deploy.
