# Perfis, personagens e saves

## Estrutura

- Até 5 perfis/personagens independentes.
- Cada perfil pode manter até 5 campanhas independentes.
- A identidade do personagem pertence ao perfil; roupas e acessórios podem mudar no guarda-roupa sem alterar sua origem.

## Criação do personagem

Campos planejados:
- Gênero: masculino ou feminino.
- Modelo/base visual de protagonista.
- Nome do protagonista e nome do rival.
- Aniversário: dia e mês.
- Aparência: corpo/modelo, cabelo, corte e cor, tom de pele, olhos, roupa, cores e acessórios.
- Origem/região, cidade natal, escola e história de fundo.

Cidade natal, escola e origem podem influenciar diálogos, NPCs, missões e conhecimento inicial. Esses efeitos precisam ser definidos em tabelas de dados e não devem bloquear a campanha principal.

## Navegação

1. Abertura com cutscene, logo e indicação de iniciar.
2. Seleção de até cinco slots de personagem.
3. Em cada personagem: New Game, Continue, Load, Options e Extras.
4. Load permite gerenciar campanhas: carregar, renomear, excluir e consultar progresso/tempo.
5. Excluir exige confirmação explícita e identificação clara do slot.

## Integridade

- Perfil e campanha devem possuir IDs diferentes.
- Não reutilizar slot sem confirmação.
- Cada campanha registra versão do schema, versão do jogo e checksum/assinatura apropriada.
- Dados inválidos devem gerar recuperação segura, não sobrescrita silenciosa.
- Migrações devem ser testadas com saves de versões anteriores.
- New Game inicia campanha sem apagar identidade nem campanhas existentes.

## Limites por plataforma

A GBA possui limites de memória e armazenamento muito inferiores aos dispositivos modernos. O formato lógico pode ser compartilhado, mas o formato físico do save será específico por plataforma. Não assumir que cinco campanhas por perfil cabem sem medir e otimizar.
