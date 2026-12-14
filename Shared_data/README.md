[README.md](https://github.com/user-attachments/files/36339024/README.md)
# Dados compartilhados

Esta pasta receberá dados neutros usados como fonte para os adaptadores GBA e Godot.

## Convenções

- UTF-8.
- IDs estáveis em `snake_case` ou namespace documentado; não usar texto localizado como chave.
- Cada conjunto deve declarar `schema_version`.
- Conteúdo localizado deve separar chave e idioma.
- Não incluir ROMs, sprites, música ou material de terceiros sem autorização.
- Não armazenar estado de save nesta pasta; aqui ficam definições estáticas do jogo.

## Estrutura sugerida

```text
shared-data/
├── locales/
│   ├── pt-BR/
│   └── en-US/
├── missions/
├── items/
├── achievements/
└── schemas/
```

## Exemplo de registro

```json
{
  "schema_version": 1,
  "id": "mission_example_001",
  "title_key": "mission.example.title",
  "description_key": "mission.example.description",
  "platforms": ["gba", "godot"],
  "prerequisites": [],
  "objectives": [],
  "reward_table_id": "rewards_example_001"
}
```

Os arquivos de exemplo são especificações, não conteúdo final. Validadores serão adicionados antes de importar grandes conjuntos de dados.
