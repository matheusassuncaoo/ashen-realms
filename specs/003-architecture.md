# TDD — arquitetura e contratos
## Princípios
Monólito modular. Domínio Lua puro, sem love.*; apresentação depende da aplicação, não o inverso. Um WorldState serializável, IDs estáveis, referências por ID. Comandos validados são a única entrada para mutações externas. Sistemas alteram apenas seus dados autorizados; eventos de domínio são fatos imutáveis, processados em fila FIFO após a transação. Evitar ciclos e reentrância; limite de eventos por tick com diagnóstico. Não criar abstrações vazias para motores futuros.

## Módulos
- Simulation Core: tick fixo (proposta 20 Hz), pausa, relógio lógico, ordem explícita, command queue, event bus, scheduler, RNG.
- World: polígonos Voronoi ou alternativa testada, adjacência, biomas, geração conectada.
- History: pré-história por eventos e referências persistentes (futuro).
- Character: identidade, traços, relações, idade, sucessão (incremental).
- Kingdom: propriedade, produção, recursos e estabilidade.
- Warfare: envio, movimento, resolução e captura; tropas agregadas, partículas apenas visuais.
- Diplomacy: tratados, guerra, alianças, reputação (futuro).
- Narrative: elegibilidade, seleção ponderada, escolhas, templates.
- Consequence: fila de efeitos futuros, revalidação, cancelamento e registro.
- Exploration: expedições, locais, risco, loot (futuro).
- AI: decisões por utilidade, mesma interface de comandos.
- Chronicle: fatos em ordem, templates de texto sem inventar acontecimentos.
- Progression: modificadores, recompensas e desbloqueios (futuro).
- Persistence: schema versionado, validação, backup, recuperação.

## Contratos
WorldState: schema_version, seed, tick, rng_states, next_id, territories, kingdoms, characters, armies, relationships, flags, scheduled_events, chronicle, player_id, pending_commands, active_event. Entidades possuem id; mapas indexados por ID com iteração ordenada quando afeta simulação. RNG explícito por subsistema, estado salvo; nunca usar math.random global no domínio. Seed + mesmos comandos + mesma versão devem reproduzir resultado. Não prometer determinismo entre plataformas sem testar.

Command: {id, type, actor_id, tick, payload}. Event: {id, type, tick, actor_id, target_id, payload, cause_id}. ScheduledEffect: {id, due_tick, condition, effect, cause_id, status}. Evento narrativo: id, weight, conditions, choices[]; escolha: id, label_key, requirements, effects[], scheduled[]. Operadores permitidos em whitelist, sem eval ou código arbitrário vindo de dados. Efeitos agendados persistem e executam no máximo uma vez; empate por ID. Referências inválidas falham com diagnóstico, não corrompem estado.

## Tick
Validar comandos → produção → IA (em intervalo fixo) → movimento → combate/captura → consequências vencidas → eventos e narrativa → crônica → snapshot de leitura. Pausa congela tick, mas permite resolver escolha pendente. UI interpola visualmente sem modificar domínio. Relógio de campanha inicialmente abstrato; anos/dias de dinastia serão definidos depois.

## Estrutura proposta
```
main.lua
conf.lua
src/core/       # simulation, rng, event_bus, scheduler
src/domain/     # state, invariants, commands
src/engines/    # world, warfare, kingdom, narrative, consequence, ai, chronicle
src/application/
src/presentation/ # screens, rendering, input, audio
src/infrastructure/ # save, serialization
 data/           # races, events, localization, upgrades
assets/         # fonts, music, sfx, sprites
 tests/          # unit, integration, fixtures
 docs/           # decisões e execução
```
Usar Lua puro para testes headless (Busted se disponível; runner simples caso contrário). LÖVE filesystem somente no adaptador de persistência. Save versionado com checksum opcional, arquivo temporário e backup; não alegar atomicidade sem validar plataforma. Localização por chaves pt-BR/en, sem strings de UI espalhadas. Não adicionar dependência sem justificativa/licença.