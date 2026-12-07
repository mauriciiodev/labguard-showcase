# LabGuard | Windows Endpoint Management

**Estudo de caso técnico — Infraestrutura, automação e administração de sistemas**

![.NET](https://img.shields.io/badge/.NET-8-512BD4?style=flat-square) ![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4?style=flat-square) ![PowerShell](https://img.shields.io/badge/PowerShell-Automation-5391FE?style=flat-square)

## Visão geral

Projeto de gerenciamento local de estações Windows em ambientes compartilhados, concebido para facilitar diagnósticos, auditoria e manutenção sem exigir mudanças nas políticas de domínio.

## Solução proposta

- Serviço Windows para monitoramento local.
- Painel administrativo e interface de linha de comando.
- Diagnóstico de compatibilidade e registro de eventos.
- Relatórios PDF gerados localmente.
- Automação de empacotamento, instalação e desinstalação.

## Arquitetura conceitual

```mermaid
flowchart TD
    A[Estação Windows] --> B[Serviço local]
    B --> C[Registro de auditoria]
    D[Painel administrativo] --> B
    E[CLI] --> B
    C --> F[Relatórios PDF]
```

## Tecnologias

| Componente | Tecnologia |
| --- | --- |
| Aplicação | C# / .NET 8 |
| Interface | WPF |
| Persistência | SQLite |
| Comunicação local | Windows Named Pipes |
| Automação | PowerShell |
| Relatórios | QuestPDF |

## Engenharia e qualidade

O projeto adota uma abordagem de auditoria antes da aplicação de restrições, com testes automatizados, diagnóstico somente leitura e procedimentos de instalação e reversão. A documentação original descreve testes de componentes, relatórios, comunicação local e empacotamento.

## Estado do projeto

Projeto em desenvolvimento e homologação. Este estudo de caso não afirma implantação em produção nem apresenta métricas de desempenho não verificadas.

## Privacidade

Este repositório demonstrativo apresenta apenas uma visão conceitual. Não inclui código operacional, configurações reais, registros de usuários, credenciais, dados institucionais ou detalhes de uma infraestrutura específica.
