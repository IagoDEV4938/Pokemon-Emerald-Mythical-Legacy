# Especificação inicial dos sistemas de jogo

## Missões e capítulos

Missões possuem ID estável, título localizado, descrição, pré-requisitos, objetivos, recompensas e estado. O diário separa história principal, secundárias e atividades. Conclusão deve ser idempotente: carregar um save ou repetir evento não concede recompensa duplicada.

## Aniversário

O evento ocorre uma vez por ano por personagem, com cutscene na casa inicial e participação variável de familiares, rival, professor e personagens conhecidos. O presente contém somente itens, cosméticos ou moedas — nunca Pokémon. A lista de recompensas deve ser controlada por tabela e não pode quebrar a progressão.

Na GBA, a data depende de RTC ou de uma alternativa definida pelo jogador/sistema. Se a data não puder ser confirmada, o evento não deve bloquear conteúdo.

## Pokégacha

Máquinas aparecem em lojas e locais específicos. A moeda é obtida jogando e não é comprada com dinheiro real. As probabilidades devem estar visíveis. A tabela pode conter itens e Pokémon, incluindo raridades, shinies e formas especiais, conforme progressão.

Definir antes da implementação:
- odds por categoria e por recompensa;
- sistema de proteção contra azar (pity);
- limites diários ou por campanha, se necessários ao balanceamento;
- prevenção de duplicatas ou compensação;
- persistência de resultados e auditoria de RNG.

## Conquistas

Cada conquista tem ID, critérios, texto localizado, recompensa opcional e política de retroatividade. A recompensa deve ser concedida uma única vez.

## Pokémon seguindo o jogador

Recurso desejado, sujeito a prova de conceito. Avaliar sprites, animações, colisões, mapas, transições, custo de ROM e comportamento em eventos.

## DexNav / busca direcionada

Referência de qualidade de vida. Especificar alcance, encontros, informação revelada, custo e equilíbrio. A implementação deve respeitar dados e tabelas de encontros da região.

## Revanche de treinadores

Definir regras de rematch, escala de níveis, equipes, cooldown e recompensas. Não permitir escalonamento que torne áreas iniciais incoerentes.

## Mega Evolução

Sistema de alta complexidade para a edição GBA. Não prometer até validar espaço de dados, sprites, animações, lógica de batalha e compatibilidade. A edição Godot pode ter escopo próprio.

## New Game+

Desbloqueio após critérios de conclusão. Antes de iniciar, apresentar exatamente o que será preservado e o que será reiniciado. Nunca alterar o save original sem criar uma nova campanha e validar o espaço disponível.
