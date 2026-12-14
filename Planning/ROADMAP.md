# Roadmap

## Fase 0 — Pré-produção
- [x] Definir Emerald como base GBA.
- [x] Definir Godot nativo para Android e PC.
- [x] Registrar arquitetura, prioridades e riscos.
- [ ] Confirmar licenças e versões de ferramentas.
- [ ] Auditar a árvore pokeemerald e estabelecer baseline reproduzível.

## Fase 1 — Repositório e baseline
- [ ] Importar ou conectar a base decompilada em estratégia que preserve histórico/licenças.
- [ ] Compilar ROM original de referência e comparar hash esperado.
- [ ] Registrar toolchain, dependências e instruções de build.
- [ ] Automatizar build e testes em CI.
- [ ] Criar política de branches e revisão.

## Fase 2 — Vertical slice GBA
- [ ] Alteração visual pequena e reversível.
- [ ] Primeiro fluxo de idioma/textos.
- [ ] Primeiro sistema de missão mínimo.
- [ ] Save versionado com teste de migração.
- [ ] Validar em emulador e, quando disponível, hardware.

## Fase 3 — Sistemas centrais GBA
- [ ] Perfis/campanhas dentro dos limites de save.
- [ ] Diário e capítulos.
- [ ] Conquistas e progressão.
- [ ] Aniversário com fallback.
- [ ] Recompensas e economia.
- [ ] Revisão de performance e tamanho.

## Fase 4 — Android (Godot)
- [ ] Protótipo inicial e navegação touch.
- [ ] Importador de dados compartilhados.
- [ ] Sistema de perfis e saves nativos.
- [ ] Vertical slice narrativa.
- [ ] Controles e gamepad.
- [ ] Testes em aparelhos Android reais.

## Fase 5 — PC
- [ ] Exportação desktop.
- [ ] Teclado/gamepad e opções de acessibilidade.
- [ ] Testes de save multiplataforma, se a sincronização for aprovada.
- [ ] Empacotamento e distribuição compatível com licenças.

## Regra de avanço

Não iniciar uma fase como concluída apenas porque seus documentos existem. Cada marco exige evidência: build, teste, revisão ou demonstração reproduzível.
