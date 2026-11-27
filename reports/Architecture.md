# Arquitetura — stress-test-order-manager

## Atual
```mermaid
flowchart LR
  A["Operador"] --> B["Script Node.js de carga"] --> C["Endpoint de Order Manager configurado"]
```

## Destino
```mermaid
flowchart LR
  A["Ferramenta de apoio"] --> B["Sem hospedagem ACA ou AKS neste lote"]
```

| Componente | Alteração | Tipo |
|---|---|---|
| Script de carga | Nenhuma; execução exige ambiente autorizado | Teste |
