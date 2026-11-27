# Status — stress-test-order-manager

> Atualizado em 2026-11-27.

- **Classificação:** ferramenta Node.js que gera carga e cria pedidos; não é serviço implantável.
- **AWS:** scanner encontrou zero uso de SDK/serviços AWS nos arquivos de aplicação.
- **Runtime/reprodutibilidade:** versão Node não pinada; não há `package-lock.json`.
- **Validação:** `node --check index.js` passou. `npm test` executa o gerador e não foi iniciado.
- **Segurança operacional:** não executar nem implantar em ACA/AKS sem alvo autorizado, limites, janela e limpeza aprovados.
- **Operações:** sem tráfego, alterações de código ou recursos Azure consultados/alterados.

Consulte o [assessment](./Application-Assessment-Report.md) e a [arquitetura](./Architecture.md).
