# Pokémon Emerald: Mythical Legacy

**Status:** pré-produção / planejamento técnico.  
**Responsável pelo projeto:** IAGOO-Dev.

Pokémon Emerald: Mythical Legacy é um projeto de fangame/ROM hack com duas linhas planejadas: uma edição GBA baseada na descompilação de Pokémon Emerald e, posteriormente, uma edição nativa para Android em Godot, seguida de uma versão para PC.

> Este repositório não inclui ROM comercial, BIOS, arquivos proprietários ou assets extraídos de jogos. Cada pessoa deve obter legalmente os arquivos necessários. O projeto não é afiliado, patrocinado ou aprovado pela Nintendo, The Pokémon Company ou Game Freak.

## Direção do projeto

- **GBA:** base técnica principal `pokeemerald` (descompilação de Pokémon Emerald).
- **Android:** experiência nativa reconstruída em Godot; não será apenas um emulador empacotado.
- **PC:** etapa posterior, compartilhando dados e regras portáveis com a edição Godot.
- **Referências de design:** Pokémon Unbound, Pokémon Journey e Pokémon Super Emerald serão estudados como referências; não presumimos compatibilidade nem copiamos seus códigos ou assets.
- **Idioma padrão planejado:** Português brasileiro.

## Estado atual

O repositório começa com documentação de pré-produção. Nenhuma funcionalidade de gameplay descrita nos documentos deve ser considerada implementada até existir código, teste e evidência correspondente.

## Documentos

- [Arquitetura](docs/ARCHITECTURE.md)
- [Catálogo de funcionalidades](docs/FEATURE_CATALOG.md)
- [Riscos técnicos](docs/TECHNICAL_RISKS.md)
- [Roadmap](planning/ROADMAP.md)
- [Narrativa e mundo](design/STORY_BIBLE.md)
- [Perfis e saves](design/PROFILE_AND_SAVE_DESIGN.md)
- [Sistemas de jogo](design/GAME_SYSTEMS.md)
- [Dados compartilhados](shared-data/README.md)

## Princípios

1. Preservar a identidade e o ritmo de Pokémon Emerald na edição GBA.
2. Implementar recursos em etapas pequenas, verificáveis e compatíveis com os limites do hardware.
3. Separar regras e dados portáveis das implementações específicas de GBA e Godot.
4. Versionar saves e validar migrações antes de alterar formatos.
5. Não prometer sistemas antes de protótipos e testes.
6. Respeitar licenças, marcas, direitos autorais e permissões de terceiros.

## Licenciamento

A licença do código original `pokeemerald`, das dependências e de qualquer contribuição deve ser verificada antes de redistribuir código ou builds. Este repositório não concede direitos sobre Pokémon, personagens, nomes, marcas, músicas ou artes de terceiros.
