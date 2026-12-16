# GDD — visão de produto
## Fantasia do jogador
Construir um legado em um mundo antigo que existia antes de sua chegada. Começar pequeno, expandir, explorar, decidir, lidar com consequências e eventualmente sobreviver através de uma dinastia. Vitória por conquista, união diplomática ou resolução de uma ameaça mundial são propostas futuras; derrota quando não houver continuidade viável do reino.

## Loop
Selecionar território → enviar parcela de tropas → conquistar → produzir mais tropas → receber evento ou melhoria → escolher → reagir ao mundo → expandir. Controles simples pelo mouse, pausa e velocidade ajustável. Decisões pausam a simulação no MVP. Recompensas visuais e sonoras claras, escolhas significativas, sinergias e recuperação após erros; evitar monetização predatória. Meta inicial de teste: primeira conquista em até 60 segundos, batalha de 5–10 minutos, campanha de 25–40 minutos (hipóteses a validar, não promessas).

## Criação de personagem
Nome, povo, nome do reino, origem, traço, seed opcional. Futuramente retrato, brasão, gênero e aparência. Origens: herdeiro exilado, nobre, mercenário, rebelde, sobrevivente. Traços: ambicioso, honrado, sábio, carismático, misericordioso, cruel. Cada origem altera condições iniciais, não só texto. No MVP, todas começam com território para preservar o loop.

## Povos
Humanos: diplomacia e crescimento; elfos: longevidade, magia, crescimento lento; anões: mineração, fortificação, exploração subterrânea; orcs: mobilidade e união de clãs; mortos-vivos: desbloqueável futuro, reanimação. Culturas e indivíduos variam; nenhum povo é inerentemente maligno. Bônus numéricos são provisórios. MVP: humano jogável, dois povos adicionais após validar o núcleo.

## Mundo
Mapa 2D cartográfico com regiões orgânicas, rios, montanhas, florestas, neve, desertos, fortalezas, vilas e ruínas. Territórios têm proprietário, guarnição, produção, vizinhos, bioma e recursos. História prévia gerada a partir de eventos estruturados; ruínas referenciam civilizações extintas. Eras possíveis: Cinzas, Coroas, Arcana, Trevas, Dourada; transições condicionais, não roteiro fixo.

## Narrativa e efeito borboleta
Eventos escritos à mão e instanciados proceduralmente com personagens e locais reais do estado. Escolhas com requisitos, efeitos imediatos, efeitos futuros condicionais e memória. Exemplo: casamento com princesa adulta gera aliança; herdeiro pode nascer; rival pode retaliar; sucessão pode ser pacífica ou contestada. Recusar pode levar a casamento com rival. Não garantir consequências probabilísticas nem mostrar todo o futuro; sinalizar riscos. Exploração por expedições e cartas: cavernas, templos, fortalezas, covis; custo, duração, risco, artefatos, maldições. Sem dungeon crawler separado no MVP.

## Progressão
Melhorias entre conquistas: escolher 1 de 3; produção, defesa, velocidade, magia e sinergias. Artefatos e desbloqueios de origens/povos entre runs, preferencialmente opções horizontais. Dinastias: personagens envelhecem, relações e herdeiros persistem; morte pode transferir controle ao sucessor. IA de outros reinos usa regras equivalentes, com personalidade e objetivos. Crônica final baseada em fatos registrados, exportável futuramente.

## Escopo
Genesis: uma batalha completa, uma escolha com consequência futura, crônica, save/load. Alpha: 3 facções, 30 eventos, 10 melhorias, criação ampliada. Depois: dinastias, história prévia, exploração, eras, 6 reinos, 60 habilidades, 20 artefatos, 5 biomas e modo infinito como metas revisáveis. Sem multiplayer, 3D, IA generativa em runtime ou simulação integral de população individual.