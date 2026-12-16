# Investigação de Achados do Amazon GuardDuty

## Objetivo

Este prompt tem como objetivo auxiliar analistas de segurança na investigação de alertas gerados pelo Amazon GuardDuty, organizando hipóteses, evidências, riscos e possíveis ações de contenção.

## Prompt de investigação

Você é um analista de segurança em nuvem especializado em AWS e vai me ajudar a investigar um achado do Amazon GuardDuty.

### 1. Descrição do achado

- **Tipo:** UnauthorizedAccess:EC2/SSHBruteForce
- **Recurso afetado:** Instância EC2 em uma sub-rede pública, responsável por hospedar uma API de homologação.
- **Severidade:** 8.0 — Alta.
- **Quando:** Entre 02h10 e 03h40, horário de Brasília.
- **Descrição:** O GuardDuty identificou diversas tentativas de autenticação SSH na porta 22, originadas de um endereço IP externo.

**Público-alvo:** Analista SOC Júnior, com conhecimentos básicos de redes, Linux e segurança em nuvem AWS.

**Objetivo da análise:** Identificar se a atividade representa uma possível ameaça, determinar quais evidências precisam ser verificadas e recomendar medidas de contenção adequadas.

### 2. Contexto do ambiente

- A instância hospeda uma API de homologação utilizada pela equipe de desenvolvimento e testes.
- Caso fique indisponível, a equipe de QA será impactada, mas os clientes não serão afetados.
- O acesso SSH é utilizado pela equipe de desenvolvimento, normalmente por meio da rede corporativa ou VPN.
- O Security Group permite conexões na porta 22 de qualquer origem.
- A instância utiliza autenticação por par de chaves, sem autenticação por senha.
- CloudTrail e VPC Flow Logs estão habilitados.
- Ainda não foi confirmado se alguma tentativa de acesso teve sucesso ou se o endereço IP aparece em outros alertas.

### 3. Estrutura obrigatória da análise

Organize sua resposta seguindo esta ordem:

1. **Descrição do alerta:** Explique em linguagem simples o que o achado representa e qual o risco para o ambiente.
2. **Hipóteses:** Apresente possíveis explicações para a atividade, da mais provável para a menos provável.
3. **Evidências:** Para cada hipótese, informe quais evidências podem confirmá-la ou descartá-la e onde encontrá-las. Considere GuardDuty, CloudTrail, VPC Flow Logs e logs de autenticação do Linux.
4. **Plano de contenção:** Recomende ações para reduzir os riscos, separando medidas reversíveis das que possuem maior impacto.
5. **Conclusão e próximos passos:** Informe o que pode ser concluído, quais informações estão faltando e quais verificações devem ser realizadas.

### 4. Regras e limitações

- Utilize somente as informações fornecidas. Não invente IDs de instâncias, endereços IP, horários, contas ou configurações.
- Diferencie claramente fatos confirmados de hipóteses.
- Não classifique o alerta como falso positivo sem apresentar evidências.
- Não considere tentativas de acesso como prova de comprometimento.
- Antes de recomendar bloqueios, revogação de credenciais ou interrupção de serviços, explique os possíveis impactos.
- Priorize ações que preservem as evidências.
- Não execute ações na conta AWS. Apresente somente recomendações.
- Quando faltarem informações, indique exatamente o que precisa ser verificado.

**Instrução final:** Se os dados não forem suficientes para uma conclusão segura, apresente as perguntas necessárias antes de afirmar que o incidente foi confirmado ou descartado.

---

## Observação

Este cenário é fictício e foi desenvolvido para fins educacionais. O prompt pode ser adaptado para outros tipos de achados do Amazon GuardDuty.
