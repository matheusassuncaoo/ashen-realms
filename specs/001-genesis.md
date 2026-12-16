# SPEC-001 — Genesis / primeira fatia vertical
Status: proposta pronta para implementação incremental. Prioridade P0. Objetivo: provar que conquistar e decidir é divertido antes de construir a simulação completa.

## Requisitos e aceitação
- G01: iniciar com `love .`, menu Nova Campanha, Sair; criação simples de nome, reino e seed. Seed vazia gera valor exibido. Aceite: campos inválidos não iniciam; seed válida reproduz mapa.
- G02: gerar 12–20 territórios conectados, sem sobreposição de interiores, com vizinhança simétrica; jogador, IA e neutros. Aceite: 100 seeds testadas, sem territórios inacessíveis, posições válidas e condições iniciais jogáveis. Voronoi é preferência, não obrigação.
- G03: selecionar território próprio e enviar 50% da guarnição (arredondar para baixo), apenas a vizinho; produção automática com limite. Aceite: não enviar de inimigo, não enviar zero, não criar tropas ao transferir; destino aliado recebe reforço; destino hostil resolve por subtração, empate mantém dono com zero; excedente atacante captura. Regras provisórias configuráveis.
- G04: IA usa comandos idênticos, escolhe alvo por força e oportunidade, sem ler futuro. Aceite: partida termina ou entra em limite de tempo configurado; IA não atua durante pausa.
- G05: ao atingir duas conquistas, oferecer evento com duas escolhas (ex.: explorar ruína ou selá-la). Explorar concede benefício imediato e agenda risco; selar concede alternativa. Aceite: efeito imediato aplicado uma vez, consequência futura revalida condição e registra causa; save/load antes do vencimento preserva resultado.
- G06: vitória ao dominar todos os territórios, derrota ao perder territórios e tropas restantes, empate por limite de tempo (proposta 10 minutos de simulação). Aceite: tela final com crônica factual e opção reiniciar.
- G07: salvar e carregar campanha local. Aceite: roundtrip preserva estado, RNG e efeitos; save inválido exibe erro e não substitui campanha atual.
- G08: UI 2D legível, mapa, números, feedback de captura, pausa, velocidade 1x/2x, opções de volume; fallback sem assets. Aceite: 1280x720 e 1920x1080, mouse funciona após redimensionar, sem depender de cor exclusivamente.

## Testes obrigatórios
RNG determinístico; geração conectada; conservação de tropas em transferência; combate e empate; comandos inválidos; pausa; efeito futuro único; cancelamento condicional; crônica; save/load e replay. Teste manual de partida completa. Registrar comandos e saídas reais. Meta de desempenho proposta: 60 FPS em PC alvo, medir antes de afirmar.

## Fora do escopo
Dinastias completas, simulação de séculos, múltiplas eras, exploração visual de cavernas, multiplayer, loja, geração de arte por runtime. Não implementar stubs vazios para todos os motores.