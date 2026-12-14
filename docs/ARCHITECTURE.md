# Arquitetura

## Visão geral

O projeto terá três alvos distintos:

| Alvo | Tecnologia | Papel |
|---|---|---|
| GBA | C e ferramentas do projeto pokeemerald | ROM hack compatível com Game Boy Advance |
| Android | Godot | Jogo nativo com interface touch e suporte a gamepad |
| PC | Godot | Distribuição posterior com teclado e gamepad |

A edição GBA e a edição Godot não compartilham automaticamente o mesmo código executável. A integração será feita por dados neutros, especificações e regras documentadas, com adaptadores próprios para cada plataforma.

## Camadas

### 1. Conteúdo compartilhado
Textos, definições de itens, missões, tabelas de recompensas, parâmetros de encontros e metadados em formatos neutros (JSON/CSV/TSV quando adequado). Cada arquivo deve declarar versão e identificadores estáveis.

### 2. Regras de domínio
Especificações independentes de interface para progressão, missões, conquistas, aniversário, economia e recompensas. Quando uma regra não couber na GBA, registrar a diferença de plataforma explicitamente.

### 3. Adaptador GBA
Implementação em C integrada à base pokeemerald. Deve respeitar limites de memória, tamanho de ROM, desempenho, RTC e estrutura do save.

### 4. Cliente Godot
Implementação nativa dos sistemas para Android e PC. Interface touch desde o início, gamepad e teclado como métodos adicionais. Não depender de um emulador GBA.

## Estrutura de diretórios planejada

```text
/
├── docs/                 # documentação técnica
├── design/               # narrativa, UX e especificações
├── planning/             # roadmap, decisões e tarefas
├── shared-data/          # dados neutros e versionados
├── gba/                  # integração/adaptador GBA (futura)
├── godot/                # projeto Godot (futuro)
├── tools/                # conversores e validações
└── tests/                # testes automatizados e fixtures
```

A árvore poderá mudar após a importação e auditoria da base pokeemerald. Não mover nem duplicar arquivos upstream sem registrar a origem.

## Fluxo de integração

1. Definir o formato neutro e seus identificadores.
2. Validar dados com scripts e fixtures.
3. Gerar/transformar dados para o formato consumido pelo alvo GBA.
4. Carregar os mesmos dados no Godot por recursos ou importadores.
5. Testar comportamento equivalente nos dois alvos, permitindo diferenças justificadas por hardware.

## Decisões técnicas

- GBA usa a descompilação Emerald como base principal.
- Hacks FireRed são referências conceituais, não bases de código intercambiáveis.
- Godot é a base para Android e PC.
- Dados compartilhados não devem conter lógica dependente de relógio, filesystem ou APIs específicas sem um adaptador.
- Cada recurso deve ter classificação: GBA, Godot ou compartilhado.
