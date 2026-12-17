# Gatilho dos saldos

Este repositório só tem o agendador do sistema financeiro: a cada 5 minutos o GitHub Actions chama
`POST {APP_URL}/api/integracoes/executar`, e o sistema consulta as APIs das empresas cujo prazo venceu.

- O segredo (`CRON_SECRET`) fica no cofre do GitHub (Settings > Secrets and variables > Actions), nunca em arquivo.
- O endereço do sistema fica na variável `APP_URL`.
- Para pausar: Actions > "Atualizar saldos" > menu "..." > Disable workflow.
- Não há código do sistema aqui.
