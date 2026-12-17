# Estrutura das automações

Mapa público das automações de mídia. Não inclui campanhas, contas, históricos nem credenciais.

## Peças

Um processo Node recebe eventos, guarda o estado em arquivos locais e só avança com aprovação. A execução real fica atrás dessa fila.

```text
evento
  │
  ▼
recebido
  │
  ▼
em análise
  │
  ▼
aguardando aprovação
  │
  ├── rejeitado
  └── aprovado
        │
        ▼
     simulado
        │
        ▼
  pronto para execução
```

Os arquivos de estado ficam numa pasta `data/` nesta máquina: eventos, histórico, simulações, tentativas e memória do operador. Essa pasta não entra no repositório.

## Fluxo

1. O evento chega e vira uma tarefa.
2. A tarefa é analisada e, se for sensível, espera aprovação.
3. Depois da aprovação, a ação é simulada.
4. Só então ela fica pronta para execução.
5. Qualquer falha deixa a tarefa bloqueada, sem seguir adiante.

## O que não entra aqui

- Campanhas, anúncios e métricas
- Tokens de plataformas
- Histórico e memória gravados em `data/`
