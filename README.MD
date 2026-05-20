 Após cada deploy, recebo um email com os custos da infraestrutura + 3 sugestões de otimização geradas por IA.

O problema: como saber quanto cada projeto custa na AWS sem entrar no console todo dia?

A solução: FinOps automatizado no pipeline CI/CD.

 Como funciona:
→ Deploy termina com sucesso
→ Script Python consulta AWS Cost Explorer
→ Filtra custos pela tag Project=MidiaFlow
→ Envia dados para Bedrock Claude 3 Haiku
→ Claude analisa e gera 3 insights acionáveis
→ Relatório HTML enviado por email via SES

 O que o email contém:
→ Custo total dos últimos 30 dias (por serviço)
→ Comparação com mês anterior (variação %)
→ Barras visuais de proporção por serviço
→ 3 recomendações de AI para reduzir custos

 Exemplo de insights gerados:
1. "CloudFront: restringir geo para South America (-30%)"
2. "Lambda: 3 funções com 256MB executariam mais rápido com 128MB"
3. "DynamoDB: padrão de uso sugere provisioned mode (-40%)"

 Custos:
→ Cost Explorer: $0.00 (incluso)
→ Bedrock Claude: $0.005/relatório
→ SES Email: $0.00 (free tier)
→ Total FinOps: ~$0.15/mês (1 deploy/dia)

📐 Implementação:
→ 1 script Python (cost-report.py)
→ 1 step no GitHub Actions
→ Tags em todos os recursos (Project=MidiaFlow)
→ Custo real do projeto: $0.83/mês