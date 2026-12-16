# guardduty-threat-investigationguardduty-threat-investigation
Prompts e estudos práticos para investigação de ameaças e resposta a incidentes na AWS.

# AWS GuardDuty Threat Investigation

Projeto de estudos em Segurança da Informação com foco na investigação de ameaças em ambientes AWS, utilizando o Amazon GuardDuty e inteligência artificial como apoio à análise de alertas.

## Objetivo

Desenvolver prompts estruturados para auxiliar analistas de segurança na investigação de achados do Amazon GuardDuty, organizando hipóteses, evidências, riscos e possíveis medidas de contenção.

O projeto busca demonstrar conceitos de SOC, Blue Team, análise de logs e resposta a incidentes em ambientes de nuvem.

## Tecnologias e serviços

- Amazon GuardDuty
- AWS CloudTrail
- Amazon VPC Flow Logs
- AWS IAM
- Amazon EC2
- AWS Security Groups
- Inteligência Artificial Generativa
- Markdown e GitHub

## Estrutura do projeto

```text
prompts/          → Prompts para investigação de alertas
scenarios/        → Cenários simulados de ameaças
investigations/   → Modelos de documentação de incidentes
docs/             → Estudos sobre serviços de segurança AWS
```

## Cenários de investigação

| Cenário | Achado do GuardDuty | Objetivo |
|---|---|---|
| SSH Brute Force | UnauthorizedAccess:EC2/SSHBruteForce | Investigar tentativas de força bruta |
| Root Credential Usage | Policy:IAMUser/RootCredentialUsage | Analisar uso de credenciais root |
| Port Probing | Recon:EC2/PortProbeUnprotectedPort | Investigar atividades de reconhecimento de portas |

## Metodologia

As investigações seguem uma estrutura baseada em:

1. Identificação e contextualização do alerta.
2. Levantamento de hipóteses.
3. Identificação de evidências e fontes de logs.
4. Avaliação de riscos e possíveis impactos.
5. Recomendações de contenção.
6. Documentação da conclusão e próximos passos.

A IA é utilizada como ferramenta de apoio, sem substituir a validação técnica e a tomada de decisão do analista.

## Observação

Os cenários e exemplos deste repositório são educacionais e simulados. Não representam incidentes reais nem dados de contas AWS de produção.

As recomendações apresentadas devem ser avaliadas antes de qualquer execução em ambientes reais.

## Objetivo profissional

Este projeto faz parte dos meus estudos e desenvolvimento de conhecimentos em Segurança da Informação, com foco em operações de segurança (SOC), Blue Team, segurança em nuvem e resposta a incidentes.
