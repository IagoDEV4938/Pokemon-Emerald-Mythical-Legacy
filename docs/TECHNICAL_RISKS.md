# Riscos técnicos e restrições

## Base e compatibilidade

- A ROM compilada não substitui o código-fonte. A edição GBA deve partir de uma árvore de descompilação verificável.
- Pokémon Emerald e hacks baseados em FireRed têm estruturas diferentes. Não presumir que scripts, mapas, engine ou binários sejam intercambiáveis.
- Cada referência externa precisa ser identificada por versão, licença e evidência observável.

## Limites do Game Boy Advance

Valores de referência da plataforma:
- EWRAM: 256 KiB.
- IWRAM: 32 KiB.
- VRAM: 96 KiB.
- ROM convencional: até 32 MiB sem mecanismos especiais.

Uma ROM maior não aumenta a RAM disponível durante a execução. Sistemas novos competem por memória, ciclos de CPU, espaço de dados e espaço de save. Medir antes de expandir.

## RTC e calendário

O hardware GBA não garante um relógio de tempo real presente em todos os cartuchos/emuladores. O aniversário deve ter fallback determinístico e não pode bloquear progresso caso a data não esteja disponível.

## Save e corrupção

- Adotar identificadores estáveis e versão explícita.
- Validar tamanho, assinatura e faixas de valores.
- Fazer migração transacional sempre que possível.
- Não apagar saves antigos em caso de erro de migração.
- Testar interrupção durante gravação e dados parcialmente corrompidos.

## Android e PC

- Godot será uma implementação nativa, não um wrapper de emulador.
- Testar consumo de memória, aquecimento, bateria, resolução e escalonamento de UI em aparelhos modestos.
- Suporte a touch e gamepad precisa coexistir.
- PC deve reutilizar dados e regras, não depender de caminhos exclusivos do Android.

## Direitos e distribuição

- Não versionar ROM comercial, BIOS, música, sprites ou outros assets protegidos sem autorização.
- Auditar licenças de pokeemerald, ferramentas, dependências e contribuições.
- Não copiar código ou assets de outros hacks sem licença/permissão.
- Distribuição de patches e builds deve seguir as regras aplicáveis e evitar incluir material protegido não autorizado.

## Riscos ainda não resolvidos

- Compatibilidade real de Mega Evolução na base GBA escolhida.
- Custo de Pokémon seguindo o jogador e conteúdo multigeracional.
- Formato final de saves e política de migração.
- Limites de tamanho da ROM e do save em flashcarts/emuladores.
- Pipeline de importação de dados entre GBA e Godot.
