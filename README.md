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

## Cenário demonstrativo (conceitual)

1. Uma estação Windows apresenta um problema de compatibilidade.
2. O serviço local registra os eventos relevantes.
3. O administrador consulta o painel ou a CLI, revisa o diagnóstico e utiliza o relatório para orientar a manutenção.

| Componente | Benefício esperado |
| --- | --- |
| Serviço local | Centralizar a coleta de informações da própria estação |
| Painel e CLI | Facilitar a investigação técnica |
| Auditoria e relatórios | Organizar evidências para manutenção e revisão |

Este cenário descreve a proposta técnica, sem representar uma captura da aplicação ou uma implantação institucional. O código e as telas reais permanecem privados.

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
