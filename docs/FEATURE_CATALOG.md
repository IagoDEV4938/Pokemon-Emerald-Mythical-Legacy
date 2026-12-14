# Catálogo de funcionalidades

Este catálogo registra intenções, não funcionalidades concluídas. Cada item só muda para **Implementado** após código, testes e validação na plataforma indicada.

## P0 — Fundação

- [ ] Sistema de idioma e textos externos à lógica sempre que viável.
- [ ] Menu inicial e fluxo de seleção de personagem.
- [ ] Perfis independentes e campanhas separadas.
- [ ] Diário de missões principais e secundárias.
- [ ] Estrutura narrativa por capítulos e objetivos.
- [ ] Save versionado, validação, backup e migração.
- [ ] Opções essenciais: idioma, velocidade de texto, áudio e controles.

## P1 — Progressão e qualidade de vida

- [ ] Criação de personagem e rival.
- [ ] Conquistas e registro de progresso.
- [ ] Pokémon seguindo o jogador (avaliar custo e compatibilidade GBA).
- [ ] Busca direcionada/DexNav inspirado em experiências de hacks.
- [ ] Revanche de treinadores.
- [ ] Evento de aniversário com fallback para plataformas sem RTC.
- [ ] Pokégacha com moeda obtida no jogo, odds transparentes e proteção contra azar extremo.
- [ ] New Game+ com seleção explícita do progresso preservado.

## P2 — Sistemas avançados

- [ ] Mega Evolução: prova técnica antes de assumir implementação GBA.
- [ ] Torneios e instalações de batalha adicionais.
- [ ] Acampamento, crafting e minigames.
- [ ] Conteúdo pós-jogo expandido.
- [ ] Recursos exclusivos Godot que excedam limites razoáveis da GBA.

## Regras já decididas

### Aniversário
- A data é dia e mês; não exigir ano de nascimento.
- Recompensas são itens, cosméticos ou moedas; nunca Pokémon.
- Uma recompensa anual por personagem.
- GBA precisa de fallback se RTC estiver ausente ou incorreto.
- Na versão Godot, usar calendário local do dispositivo e explicar efeitos de alteração de data.

### Pokégacha
- Usa apenas moeda obtida jogando; sem dinheiro real.
- Exibir probabilidades antes de cada tentativa.
- Definir categorias, tabela de recompensas e proteção contra sequências ruins.
- Pokémon, shinies, formas e recompensas especiais devem respeitar progressão e balanceamento.

### New Game+
- Campanha adicional após concluir os requisitos da história.
- Preservar apenas dados explicitamente selecionados e validados.
- Nunca sobrescrever a campanha original automaticamente.

## Critérios de aceite comuns

Cada sistema precisa de:
1. Especificação de comportamento e limites por plataforma.
2. Casos de teste normais, extremos e dados inválidos.
3. Integração com save versionado.
4. Revisão de acessibilidade e controles.
5. Evidência de execução na plataforma-alvo.
