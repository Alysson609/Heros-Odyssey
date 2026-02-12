<script>

  import { onMount } from 'svelte';

  let mostrandoItens = false; 
  let pocoesRestantes = 3;
  let musicaJogo;

  // --- ESTADOS DO JOGO ---

  let telaAtual = "selecaoPersonagem"; 

  let monstroVivo = true; 

  let estadosInimigos = {

    principal: { vivo: true, x: 50, y: 32 },

    sala2: { vivo: true, x: 50, y: 32 }, // Goblin no meio da sala

    sala3: { vivo: true, x: 50, y: 32 },

    sala4: { vivo: true, x: 60, y: 50 },

    sala5: { vivo: true, x: 40, y: 50 },

    sala_superior: { vivo: true, x: 50, y: 40 } // A sala que fica acima da principal

  };

  let travado = false; 

  let exibirDialogo = false;

  let exibindoConfirmacaoSaida = false;

  let opcaoSairSelecionada = "YES"; 

  let mensagemDialogo = ""; 

  let nomeExibido = "";

  let fechandoCirculo = false; 

  let monstroHP = 100;

  let playerHP = 100; 

  let espacoPressionado = false;

  let teclasPressionadas = {};

  let turnoDoPlayer = true;



  // --- LÓGICA DE PERSEGUIÇÃO ---

  let goblinAtordoado = false; 



  // --- HABILIDADES ---

  let habilidadeAtiva = false;    

  let habilidadeQAtiva = false;   

  let bonusDefesaGuerreiro = false;

  let tempoRestanteE = 0;

  let tempoRestanteQ = 0;



  // --- CONTROLE DE MAPA ---

  let imagemMapa = "/images/20260126_224319.png"; 

  let salaAtualId = "principal"; 



  // --- POSIÇÕES ---

  let playerX = 50; let playerY = 85; 

  let goblinX = 50; let goblinY = 32;

  let goblinEspelhado = false;

  let gifAtual = ""; 

  let olhandoParaEsquerda = false;

  let nomePersonagem = ""; 

  let idPersonagem = ""; 

  

function todosMonstrosMortos() {
    // Verifica se todos os inimigos no objeto estadosInimigos estão com vivo = false
    return Object.values(estadosInimigos).every(inimigo => !inimigo.vivo);
}



  const esperar = async (ms) => {

    const start = Date.now();

    return new Promise(r => {

      const check = setInterval(() => {

        if (espacoPressionado || (Date.now() - start) >= ms) {

          clearInterval(check); r();

        }

      }, 50);

    });

  };



const i18n = {

    en: {

      ataque: "ATTACK", habilidade: "ABILITY", item: "ITEM", fugir: "FLEE",

      perguntaSair: "Do you wish to leave?",

      dicaHabilidade: "Hint: Press 'E' to use your character's passive!",

      avisoEspaco: " Also, you can hold 'Space' to skip dialogues.",

      avisoBruxa: "Note: As a Witch, you have two passives! Use 'Q' for Essence Drain and 'E' for Invisibility.",

      avisoGuerreiro: "Note: As a Warrior, use 'E' for Defensive Stance, glowing gold and mitigating damage.",

      avisoAndarilho: "Note: As a Drifter, use 'E' for Stealthy Steps, gaining speed and ignoring monsters.",

      

      vitoria: {

        cavaleiro: {

          facil: "(That was too easy... barely dented my armor.)",

          medio: "(A worthy fight, but my swordsmanship is superior.)",

          dificil: "(Gasps... my honor kept me standing, but it was close.)",

        },

        bruxa: {

          facil: "(Your essence was weak... didn't even need to spend my mana.)",

          medio: "(A persistent soul, but now your memories belong to me.)",

          dificil: "(Curse it... I almost let my own flame go out.)"

        },

        andarilho: {

          facil: "(Thought it would be more work. Easy money.)",

          medio: "(Nothing a few quick steps couldn't solve.)",

          dificil: "(Almost became monster food... need to be more careful.)"

        }

      },



      titulosFinais: {

        cavaleiro: "ENDING 1: THE DISHONORED COWARD",

        bruxa: "ENDING 1: THE FUGITIVE CHARLATAN",

        andarilho: "ENDING 1: THE ETERNAL RUNAWAY"

      },

      titulosMorte: {

        cavaleiro: "ENDING 2: THE END OF HONOR",

        bruxa: "ENDING 2: ECLIPSE OF THE SOUL",

        andarilho: "ENDING 2: DEATH IN THE DARK"

      },

      falasMorte: {

        cavaleiro: ["(I failed my order...)", "(My sword... it broke...)", "(I never imagined I'd die to such a worm...)"],

        bruxa: ["(My essence... is fading...)", "(Forbidden knowledge didn't save me...)", "(I feel the cold of death embracing me...)"],

        andarilho: ["(Damn it... I just wanted to leave rich...)", "(No coin is worth this price...)", "(I'm going to rot in this hole...)"]

      },

      prologos: {

        cavaleiro: [

          "(I am Valerius, a former commander of the Royal Guard.)",

          "(I heard the elders in the capital whisper about this cursed place...)",

          "(I came seeking the Silver Chalice to clear my name...)",

          "(My honor depends on what I face here.)"

        ],

        bruxa: [

          "(I am Morgana, a weaver of the forbidden arts.)",

          "(I found references to this dungeon in moldy scrolls...)",

          "(This place hides Malakor's forbidden tome...)",

          "(With it, I will finally be respected... or feared.)"

        ],

        andarilho: [

          "(They call me Kael, just a traveler who knows where to step.)",

          "(I heard a mercenary swear this place is lined with gold...)",

          "(I'm only here for the gold...)",

          "(They say I seek power, but I only want the silence.)"

        ]

      },

      bloqueioPersonalizado: {

        cavaleiro: "(I shouldn't run... a knight faces his fears!)",

        bruxa: "(The monster saw me! I could have used my Invisibility...)",

        andarilho: "(He heard me! If only I had used my Stealthy Steps...)"

      },

      fugas: {

        cavaleiro: ["(My honor... I've lost it.)", "(Goodbye...)"],

        bruxa: ["(My spells are useless here...)", "(Survival is all that matters...)"],

        andarilho: ["(Not worth dying for coins...)", "(I'm out!)"]

      },

      // --- AS NOVAS MENSAGENS QUE VOCÊ PRECISA ESTÃO AQUI EMBAIXO ---

      mensagensFinais: {

        furtivo: "(Yes! They didn't even feel my presence. The treasure is mine and so is my freedom. Let them rot in this maze, I'm out!)",

        heroico: {

          cavaleiro: "(Honor has been restored. The labyrinth is cleansed and my name will be remembered as the hero who banished these beasts.)",

          bruxa: "(Malakor's knowledge is now mine. With the labyrinth purified, no one will dare challenge my power.)",

          andarilho: "(Me, a fighter? Who would have thought... But I admit, the feeling of being the only one alive in here is better than gold.)"

        }

      },

      bloqueioMonstros: "The magical barrier glows intensely... I feel it will only open when the last monster of this place falls."

    }

  };



  function processarTimers() {

    if (telaAtual === "mapa" && !travado) {

      if (tempoRestanteE > 0) {

        tempoRestanteE -= 16; 

        if (tempoRestanteE <= 0) { habilidadeAtiva = false; bonusDefesaGuerreiro = false; }

      }

      if (tempoRestanteQ > 0) {

        tempoRestanteQ -= 16;

        if (tempoRestanteQ <= 0) { habilidadeQAtiva = false; }

      }

    }

  }



  function loopMovimento() {

    if (travado || telaAtual !== "mapa" || exibindoConfirmacaoSaida) return;

    processarTimers(); 

    let vel;

    if (idPersonagem === "cavaleiro") vel = 0.38;

    else if (idPersonagem === "bruxa") vel = 0.52;

    else vel = habilidadeAtiva ? 1.1 : 0.7;



    let dx = 0; let dy = 0;

    if (teclasPressionadas['ArrowUp'] || teclasPressionadas['w']) dy -= vel;

    if (teclasPressionadas['ArrowDown'] || teclasPressionadas['s']) dy += vel;

    if (teclasPressionadas['ArrowLeft'] || teclasPressionadas['a']) { dx -= vel; olhandoParaEsquerda = true; }

    if (teclasPressionadas['ArrowRight'] || teclasPressionadas['d']) { dx += vel; olhandoParaEsquerda = false; }

    if (dx !== 0 || dy !== 0) processarMovimento(playerX + dx, playerY + dy, true);

  }



async function processarMovimento(proxX, proxY, foiOPlayerQueMoveu) {
    if (travado) return;



    const noVaoLateral = (proxY > 35 && proxY < 65);

    const noVaoVertical = (proxX > 40 && proxX < 60);



    // --- 1. LÓGICA DE SAÍDA E FINAIS (SALA PRINCIPAL E SUPERIOR) ---

    

    // Sair do jogo (Fundo da Principal)

    if (salaAtualId === "principal" && proxY > 98) {

        travado = true; teclasPressionadas = {}; nomeExibido = "System"; exibindoConfirmacaoSaida = true; return;

    }



    // Tentar zerar o jogo (Topo da Sala Superior)

// Tentar zerar o jogo (Topo da Sala Superior)
    if (salaAtualId === "sala_superior" && proxY < 2) {
        
        // 1. CASO ESPECIAL: ANDARILHO FURTIVO (Passa direto)
        if (idPersonagem === "andarilho" && habilidadeAtiva) {
            travado = true;
            fechandoCirculo = true;
            setTimeout(() => { telaAtual = "finalFurtivo"; }, 1000);
            return;
        }

        // 2. VERIFICA SE O CAMINHO ESTÁ LIVRE (Matou todos os monstros)
        if (todosMonstrosMortos()) {
            travado = true;
            fechandoCirculo = true;
            setTimeout(() => { telaAtual = "finalHeroico"; }, 1000);
            return;
        } else {
            // 3. BLOQUEIO: Não matou todos e não é o andarilho invisível
            teclasPressionadas = {}; // Para o player parar de andar
            await recuarAutomatico("cima"); 
            return;
        }
    }



    // --- 2. TRANSIÇÕES VERTICAIS (CIMA / BAIXO) ---

    

    // Subir

    if (proxY < 0 && noVaoVertical) {

        if (salaAtualId === "principal") {

            if (monstroVivo && !habilidadeAtiva) { recuarAutomatico("cima"); return; }

            salaAtualId = "sala_superior"; imagemMapa = "/images/20260126_224319.png"; playerY = 90;

        } else if (salaAtualId === "sala2") {

            if (monstroVivo && !habilidadeAtiva) { recuarAutomatico("cima"); return; }

            salaAtualId = "sala4"; imagemMapa = "/images/Sala 4.png"; playerY = 90;

        } else if (salaAtualId === "sala3") {

            if (monstroVivo && !habilidadeAtiva) { recuarAutomatico("cima"); return; }

            salaAtualId = "sala5"; imagemMapa = "/images/Sala 5.png"; playerY = 90;

        }

        carregarEstadoSala(); return;

    }



    // Descer (Voltar)

    if (proxY > 100 && noVaoVertical) {

        if (salaAtualId === "sala_superior") {

            salaAtualId = "principal"; imagemMapa = "/images/20260126_224319.png"; playerY = 10;

        } else if (salaAtualId === "sala4") {

            salaAtualId = "sala2"; imagemMapa = "/images/Sala 2.png"; playerY = 10;

        } else if (salaAtualId === "sala5") {

            salaAtualId = "sala3"; imagemMapa = "/images/Sala 3.png"; playerY = 10;

        }

        carregarEstadoSala(); return;

    }



    // --- 3. TRANSIÇÕES LATERAIS (ESQUERDA / DIREITA) ---



    // Direita

    if (proxX > 100 && noVaoLateral) {

        if (salaAtualId === "principal") {

            if (monstroVivo && !habilidadeAtiva) { recuarAutomatico("direita"); return; }

            salaAtualId = "sala3"; imagemMapa = "/images/Sala 3.png"; playerX = 10;

        } else if (salaAtualId === "sala2") {

            salaAtualId = "principal"; imagemMapa = "/images/20260126_224319.png"; playerX = 10;

        } else if (salaAtualId === "sala4") {

            salaAtualId = "sala_superior"; imagemMapa = "/images/20260126_224319.png"; playerX = 10;

        } else if (salaAtualId === "sala_superior") {

            salaAtualId = "sala5"; imagemMapa = "/images/Sala 5.png"; playerX = 10;

        }

        carregarEstadoSala(); return;

    }



    // Esquerda

    if (proxX < 0 && noVaoLateral) {

        if (salaAtualId === "principal") {

            if (monstroVivo && !habilidadeAtiva) { recuarAutomatico("esquerda"); return; }

            salaAtualId = "sala2"; imagemMapa = "/images/Sala 2.png"; playerX = 90;

        } else if (salaAtualId === "sala3") {

            salaAtualId = "principal"; imagemMapa = "/images/20260126_224319.png"; playerX = 90;

        } else if (salaAtualId === "sala5") {

            salaAtualId = "sala_superior"; imagemMapa = "/images/20260126_224319.png"; playerX = 90;

        } else if (salaAtualId === "sala_superior") {

            salaAtualId = "sala4"; imagemMapa = "/images/Sala 4.png"; playerX = 90;

        }

        carregarEstadoSala(); return;

    }



    // --- 4. COLISÕES COM PAREDES ---

    const limiteE = 12, limiteD = 88, limiteT = 15, limiteB = 88;

    if (!noVaoLateral && (proxX < limiteE || proxX > limiteD)) return;

    if (!noVaoVertical && (proxY < limiteT || proxY > limiteB)) return;



    // --- 5. MOVIMENTO E ENCONTRO ---

    playerX = proxX; playerY = proxY;

    const dist = Math.sqrt(Math.pow(playerX - goblinX, 2) + Math.pow(playerY - goblinY, 2));

    if (dist < 8 && monstroVivo && !goblinAtordoado) {

        if (habilidadeAtiva && idPersonagem === "andarilho") return;

        teclasPressionadas = {}; iniciarEncontro(foiOPlayerQueMoveu);

    }

  }



  function carregarEstadoSala() {

    monstroVivo = estadosInimigos[salaAtualId].vivo;

    goblinX = estadosInimigos[salaAtualId].x;

    goblinY = estadosInimigos[salaAtualId].y;

    monstroHP = 100;

  }



  function moverGoblin() {

    if (!monstroVivo || telaAtual !== "mapa" || travado || goblinAtordoado) return;

    if (habilidadeAtiva && (idPersonagem === "bruxa" || idPersonagem === "andarilho")) {

        goblinX += (Math.random() - 0.5) * 2; goblinY += (Math.random() - 0.5) * 2;

    } else {

        let v = (Math.random() < 0.30) ? 3.5 : 1.8; 

        if (goblinX < playerX) goblinX += v; else goblinX -= v;

        if (goblinY < playerY) goblinY += v; else goblinY -= v;

        const dist = Math.sqrt(Math.pow(playerX - goblinX, 2) + Math.pow(playerY - goblinY, 2));

        if (dist < 8 && monstroVivo) {

            if (!(habilidadeAtiva && idPersonagem === "andarilho")) iniciarEncontro(false); 

        }

    }

    goblinEspelhado = (goblinX > playerX);

  }



async function iniciarEncontro(foiBravura) {

    if (travado || telaAtual === "combate" || goblinAtordoado) return;

    if (habilidadeAtiva && idPersonagem === "cavaleiro") bonusDefesaGuerreiro = true;

    

    travado = true; 

    exibirDialogo = true; 

    turnoDoPlayer = foiBravura;

    

    let nomeReal = (idPersonagem === "bruxa") ? "Morgana" : (idPersonagem === "cavaleiro" ? "Valerius" : "Kael");

    nomeExibido = nomeReal;

    

    if (idPersonagem === "bruxa") {

        mensagemDialogo = foiBravura ? "(What a filthy creature...)" : "(He intercepted me!)";

    } else if (idPersonagem === "andarilho") {

        mensagemDialogo = foiBravura ? "(Golden opportunity...)" : "(Damn! He caught me on the jump!)";

    } else if (idPersonagem === "cavaleiro") {

        mensagemDialogo = foiBravura ? "(A test for my blade...)" : "(Was I caught off guard?!)";

    }

    await esperar(2000);

    

    exibirDialogo = false; 

    telaAtual = "combate"; 

    travado = false;



    if (!turnoDoPlayer) {

      await esperar(800);

      executarTurnoMonstro();

    }

  }



  async function realizarAtaque() {

    if (!turnoDoPlayer || travado) return;

    travado = true;



    let dano = 25;

    if (habilidadeQAtiva && idPersonagem === "bruxa") { 

      dano = 35; 

      playerHP = Math.min(100, playerHP + 10); 

    }

    

    monstroHP -= dano;

    if (monstroHP <= 0) { 

      monstroHP = 0;

      monstroVivo = false; 

      // Esta linha é a mais importante: salva que o bicho morreu nesta sala específica

      estadosInimigos[salaAtualId].vivo = false;

      

      telaAtual = 'mapa';

      exibirDialogo = true;

      let nomeReal = (idPersonagem === "bruxa") ? "Morgana" : (idPersonagem === "cavaleiro" ? "Valerius" : "Kael");

      nomeExibido = nomeReal;



      let nivel;

      if (playerHP > 70) nivel = "facil";

      else if (playerHP >= 50) nivel = "medio";

      else nivel = "dificil";



      mensagemDialogo = i18n.en.vitoria[idPersonagem][nivel];



      await esperar(3500);

      exibirDialogo = false;

      travado = false;

    } else {

      turnoDoPlayer = false;

      await esperar(1000);

      executarTurnoMonstro();

    }

  }



  async function executarTurnoMonstro() {

    if (telaAtual !== "combate" || !monstroVivo) return;

    travado = true;



    let danoInimigo = Math.floor(Math.random() * 15) + 15; 

    if (idPersonagem === "cavaleiro" && bonusDefesaGuerreiro) danoInimigo = Math.floor(danoInimigo * 0.4); 



    playerHP -= danoInimigo;



    if (playerHP <= 0) {

      playerHP = 0;

      processarMorte();

    } else {

      await esperar(800);

      turnoDoPlayer = true;

      travado = false;

    }

  }



  async function processarMorte() {

    travado = true;

    telaAtual = "mapa"; 

    fechandoCirculo = true;

    exibirDialogo = true;



    let nomeReal = (idPersonagem === "bruxa") ? "Morgana" : (idPersonagem === "cavaleiro" ? "Valerius" : "Kael");

    nomeExibido = nomeReal;



    for (let msg of i18n.en.falasMorte[idPersonagem]) {

      mensagemDialogo = msg;

      await esperar(2500);

    }



    nomeExibido = "Goblin";

    mensagemDialogo = "*CRUNCH... NHAC!* (A criatura devora você violentamente)";

    await esperar(3000);



    telaAtual = "finalTragico";

    setTimeout(() => location.reload(), 7000);

  }



  function fugirDoCombate() {

    if (!turnoDoPlayer || travado) return;

    goblinAtordoado = true; telaAtual = 'mapa';

    setTimeout(() => { goblinAtordoado = false; }, 3000);

  }



  onMount(() => {

    const intG = setInterval(moverGoblin, 350);

    const intM = setInterval(loopMovimento, 16);

    return () => { clearInterval(intG); clearInterval(intM); };

  });



  function handleKeyDown(event) {

    teclasPressionadas[event.key] = true;

    if (event.key === " ") espacoPressionado = true;

    if (event.key.toLowerCase() === "e") {

        if (habilidadeAtiva || travado) return;

        habilidadeAtiva = true; tempoRestanteE = 10000;

        if (idPersonagem === "cavaleiro") bonusDefesaGuerreiro = true;

    }

    if (event.key.toLowerCase() === "q" && idPersonagem === "bruxa") {

        if (habilidadeQAtiva || travado) return;

        habilidadeQAtiva = true; tempoRestanteQ = 10000;

    }

    if (exibindoConfirmacaoSaida) {

      if (event.key === "ArrowRight" || event.key === "ArrowLeft") opcaoSairSelecionada = (opcaoSairSelecionada === "YES") ? "NO" : "YES";

      if (event.key === "Enter") handleConfirmarSaida();

    }

  }



  async function handleConfirmarSaida() {

    if (opcaoSairSelecionada === "YES") {

        exibindoConfirmacaoSaida = false; fechandoCirculo = true; exibirDialogo = true;

        let nomeReal = (idPersonagem === "bruxa") ? "Morgana" : (idPersonagem === "cavaleiro" ? "Valerius" : "Kael");

        nomeExibido = nomeReal;

        for (let msg of i18n.en.fugas[idPersonagem]) { mensagemDialogo = msg; await esperar(2200); }

        telaAtual = "finalCovarde";

        setTimeout(() => location.reload(), 6000);

    } else {

        exibindoConfirmacaoSaida = false; playerY = 80; travado = false;

    }

  }



  function selecionarHeroi(id, nome, img) {

    idPersonagem = id; nomePersonagem = nome; gifAtual = img;

    playerX = 50; playerY = 85; telaAtual = "mapa";

    if (musicaJogo) {
        musicaJogo.play().catch(e => console.log(e));
    }

    setTimeout(async () => {

        travado = true; 

        exibirDialogo = true; 

        

        let nomeReal = (id === "bruxa") ? "Morgana" : (id === "cavaleiro" ? "Valerius" : "Kael");



        // Prólogo do Personagem

        for (let i = 0; i < i18n.en.prologos[idPersonagem].length; i++) {

            // Se for a primeira frase, mostramos o nome da classe, depois o nome Real

            if (i === 0) {

              nomeExibido = nomePersonagem; // Ex: GUERREIRO

              mensagemDialogo = i18n.en.prologos[idPersonagem][i];

              await esperar(1500);

              nomeExibido = nomeReal; // Ex: Valerius

              await esperar(1500);

            } else {

              nomeExibido = nomeReal; // Garante que continua o nome real

              mensagemDialogo = i18n.en.prologos[idPersonagem][i];

              await esperar(3500);

            }

        }

        

        // --- AQUI ESTAVA O PROBLEMA ---

        // Forçamos o nome para "Sistema" antes de mostrar os avisos de botões

        nomeExibido = "System"; 

        

        let avisoHabilidade = "";

        if (idPersonagem === "bruxa") avisoHabilidade = i18n.en.avisoBruxa;

        else if (idPersonagem === "cavaleiro") avisoHabilidade = i18n.en.avisoGuerreiro;

        else if (idPersonagem === "andarilho") avisoHabilidade = i18n.en.avisoAndarilho;

        

        // Corrigi aqui também para garantir que i18n.en.avisoEspaco seja usado (estava avisoCtrl)

        mensagemDialogo = avisoHabilidade + (i18n.en.avisoEspaco || "");

        

        await esperar(4500);

        exibirDialogo = false; 

        travado = false;

    }, 400);

  }

async function usarPocao() {
    if (!turnoDoPlayer || travado || pocoesRestantes <= 0) return;
    
    travado = true;
    pocoesRestantes -= 1;
    playerHP = 100; // Cura a vida toda
    
    nomeExibido = "System";
    mensagemDialogo = "Você usou uma Poção de Vida! HP Restaurado.";
    exibirDialogo = true;
    
    await esperar(2000);
    exibirDialogo = false;
    
    // Passa o turno para o monstro
    turnoDoPlayer = false;
    await esperar(800);
    executarTurnoMonstro();
  }

async function recuarAutomatico(lado) {

    travado = true; 

    teclasPressionadas = {}; 

    

    let nomeReal = (idPersonagem === "bruxa") ? "Morgana" : (idPersonagem === "cavaleiro" ? "Valerius" : "Kael");

    nomeExibido = nomeReal;

    

    // Mostra a fala de erro fatal

    mensagemDialogo = i18n.en.bloqueioPersonalizado[idPersonagem];

    exibirDialogo = true; 

    await esperar(3000); 

    

    // Mostra a dica

    nomeExibido = "Dica"; 

    mensagemDialogo = i18n.en.dicaHabilidade;

    await esperar(2500); 

    

    exibirDialogo = false;

    

    // Lógica de empurrão (Recuo)

    if (lado === "cima") {

        // Empurra para baixo se tentou subir

        for (let i = 0; i < 40; i++) {

            await new Promise(r => setTimeout(r, 20)); 

            playerY += 0.6; 

        }

    } else {

        // Mantém a lógica lateral (esquerda/direita)

        olhandoParaEsquerda = (lado === "direita"); 

        for (let i = 0; i < 40; i++) {

            await new Promise(r => setTimeout(r, 20)); 

            playerX += (lado === "esquerda" ? 0.6 : -0.6);

        }

    }

    

    travado = false;

  }

</script>



<svelte:window on:keydown={handleKeyDown} on:keyup={(e) => {teclasPressionadas[e.key] = false; if(e.key === " ") espacoPressionado = false;}} />



<main style="width: 100vw; height: 100vh; overflow: hidden; position: fixed; top: 0; left: 0;">
<audio bind:this={musicaJogo} src="/images/Celtic Harp Music - Fairy Dust Town [PkvjroAhQM0].mp3" loop></audio>
  

{#if telaAtual === "mapa" || telaAtual === "combate"}

  <button 

    style="position: absolute; top: 20px; right: 20px; z-index: 9999; background: rgba(0, 0, 0, 0.8); color: gold; border: 2px solid gold; border-radius: 5px; padding: 8px 12px; font-family: 'Courier New'; font-weight: bold; cursor: pointer;"

    on:click={() => location.reload()}>

    BACK TO MENU

  </button>

{/if}  

  

  {#if telaAtual === "selecaoPersonagem"}

    <div class="tela-cheia" style="height: 100vh; overflow: hidden;">

      <h1 style="font-family: 'Courier New'; font-weight: bold; color: #B22222; text-shadow: 2px 2px 4px #000;">

      HERO'S ODYSSEY

    </h1>

      <h3 style="font-family: 'Courier New'; font-weight: bold; color: #A9A9A9;">SELECT YOUR HERO</h3>

      <div class="grid-herois">

        <button on:click={() => selecionarHeroi('cavaleiro', 'Warrior', '/images/Knight_Gallery.gif')}>

          <img src="/images/Knight_Gallery.gif" alt="H" /> <p style="font-family: 'Courier New'; font-weight: bold;">WARRIOR</p>

        </button>

        <button on:click={() => selecionarHeroi('bruxa', 'Witch', '/images/Witch of the Mist.gif')}>

          <img src="/images/Witch of the Mist.gif" alt="H" /> <p style="font-family: 'Courier New'; font-weight: bold;">WITCH</p>

        </button>

        <button on:click={() => selecionarHeroi('andarilho', 'Drifter', '/images/Forasteiro.gif')}>

          <img src="/images/Forasteiro.gif" alt="H" /> <p style="font-family: 'Courier New'; font-weight: bold;">DRIFTER</p>

        </button>

      </div>

    </div>

  {:else if telaAtual === "mapa"}

    <div class="container-full" style="height: 100vh; overflow: hidden;">

      <img src={imagemMapa} alt="M" class="mapa-bg" />

      <img src={gifAtual} alt="P" class="sprite player" class:espelhado={olhandoParaEsquerda} 

           style="top: {playerY}%; left: {playerX}%; filter: {

             habilidadeQAtiva && idPersonagem === 'bruxa' ? 'drop-shadow(0 0 15px #ff0000) drop-shadow(0 0 5px #000000) contrast(1.4) brightness(0.8)' : 

             habilidadeAtiva && idPersonagem === 'bruxa' ? 'opacity(0.3) contrast(1.5) drop-shadow(0 0 5px purple)' : 

             habilidadeAtiva && idPersonagem === 'cavaleiro' ? 'drop-shadow(0 0 12px #ffd700)' : 

             habilidadeAtiva && idPersonagem === 'andarilho' ? 'drop-shadow(0 0 10px #0000ff) opacity(0.5)' : 'none'

           };" />

      {#if monstroVivo}

        <img src="/images/ezgif-52d71fa51b32734c.gif" alt="G" class="sprite goblin" 

             class:espelhado={goblinEspelhado} 

             style="top: {goblinY}%; left: {goblinX}%; opacity: {goblinAtordoado ? 0.6 : 1}; filter: {goblinAtordoado ? 'grayscale(100%)' : 'none'};" />

      {/if}

  {#if exibirDialogo || exibindoConfirmacaoSaida}

        <div class="caixa-dialogo" style="position: absolute; bottom: 50px; left: 50%; transform: translateX(-50%); width: 80%; max-width: 800px; min-height: 120px; background: rgba(0, 0, 0, 0.9); border: 4px solid gold; border-radius: 10px; box-shadow: 0 0 20px rgba(0,0,0,0.8); z-index: 10000; padding: 15px;">

          

          <div class="nome-container" style="position: absolute; top: -25px; left: 20px; background: gold; color: black; padding: 2px 15px; font-weight: bold; font-family: 'Courier New'; border-radius: 5px;">

            <span>{nomeExibido}</span>

          </div>



          <div class="fala-container" style="margin-top: 10px; font-family: 'Courier New'; color: white; font-size: 1.1rem; line-height: 1.4;">

            {#if exibindoConfirmacaoSaida}

                <div class="confirm-content" style="text-align: center;">

                    <p>{i18n.en.perguntaSair}</p>

                    <div class="btn-row" style="display: flex; justify-content: center; gap: 30px; margin-top: 15px;">

                        <span class:active={opcaoSairSelecionada === "YES"} style="cursor: pointer; padding: 5px 15px; border: 1px solid transparent;">YES</span>

                        <span class:active={opcaoSairSelecionada === "NO"} style="cursor: pointer; padding: 5px 15px; border: 1px solid transparent;">NO</span>

                    </div>

                </div>

            {:else}

                <p style="margin: 0;">{mensagemDialogo}</p>

            {/if}

          </div>



          {#if !exibindoConfirmacaoSaida}

            <div class="indicador-pular" style="position: absolute; bottom: 10px; right: 15px; display: flex; align-items: center; gap: 5px;">

              <span style="font-size: 10px; color: gold; border: 1px solid gold; padding: 1px 4px; border-radius: 3px; font-weight: bold;">ESPAÇO</span>

              <span style="color: gold; font-weight: bold; animation: pulse 1s infinite;">≫</span>

            </div>

          {/if}

        </div>

      {/if}

      <div class="vinheta" class:fechar={fechandoCirculo}></div>

    </div>

{:else if telaAtual === "combate"}
    <div style="position: absolute; top: 0; left: 0; width: 100vw; height: 100vh; background: radial-gradient(circle, #222 0%, #000 100%); display: flex; flex-direction: column; justify-content: center; align-items: center; overflow: hidden;">

        <div style="position: relative; margin-bottom: 30px; display: flex; flex-direction: column; align-items: center;">
            <div style="width: 200px; margin-bottom: 10px; text-align: center;">
                <span style="color: #fff; font-size: 0.9rem; font-family: 'Courier New'; font-weight: bold; text-shadow: 1px 1px 2px black;">GOBLIN</span>
                <div style="height: 10px; background: #000; border: 1px solid #444; border-radius: 5px; overflow: hidden; margin-top: 4px;">
                    <div style="height: 100%; background: #ff0000; transition: width 0.3s; width: {monstroHP}%"></div>
                </div>
            </div>
            
            <img src="/images/ezgif-52d71fa51b32734c.gif" alt="B" style="width: 250px;" />
        </div>

        <div style="width: 100%; position: absolute; bottom: 0; background: rgba(20, 20, 20, 0.95); border-top: 4px solid gold; padding: 15px 0; display: flex; flex-direction: column; align-items: center; gap: 10px; height: 160px; justify-content: center;">
            
            <div style="display: flex; gap: 15px; justify-content: center; width: 90%;">
                {#if !mostrandoItens}
                    <button on:click={realizarAtaque} disabled={!turnoDoPlayer || travado} style="flex: 1; max-width: 140px; padding: 12px; font-weight: bold; background: #333; color: white; border: 2px solid #555; cursor: pointer; font-family: 'Courier New';">ATTACK</button>
                    <button disabled style="flex: 1; max-width: 140px; padding: 12px; font-weight: bold; background: #222; color: #666; border: 2px solid #444; font-family: 'Courier New';">HABILITY</button>
                    
                    <button on:click={() => { mostrandoItens = true; }} disabled={!turnoDoPlayer || travado} style="flex: 1; max-width: 140px; padding: 12px; font-weight: bold; background: #333; color: white; border: 2px solid #555; cursor: pointer; font-family: 'Courier New';">ITEM</button>
                    
                    <button on:click={fugirDoCombate} disabled={!turnoDoPlayer || travado} style="flex: 1; max-width: 140px; padding: 12px; font-weight: bold; background: #333; color: white; border: 2px solid #555; cursor: pointer; font-family: 'Courier New';">FLEE</button>
                {:else}
                    <button on:click={() => { mostrandoItens = false; usarPocao(); }} disabled={pocoesRestantes <= 0 || travado} style="flex: 2; max-width: 280px; padding: 12px; font-weight: bold; background: #2d5a27; color: white; border: 2px solid #4caf50; cursor: pointer; font-family: 'Courier New';">POTION OF LIFE ({pocoesRestantes}x)</button>
                    <button on:click={() => { mostrandoItens = false; }} style="flex: 1; max-width: 140px; padding: 12px; font-weight: bold; background: #555; color: white; border: 2px solid #777; cursor: pointer; font-family: 'Courier New';">VOLTAR</button>
                {/if}
            </div>

            <div style="width: 60%; max-width: 500px; display: flex; align-items: center; gap: 15px; margin-top: 5px;">
                <span style="color: gold; font-family: 'Courier New'; font-weight: bold; min-width: 100px;">{nomePersonagem?.toUpperCase() || "HERÓI"}</span>
                <div style="flex-grow: 1; height: 15px; background: #000; border: 1px solid #444; border-radius: 8px; overflow: hidden;">
                    <div style="height: 100%; background: #00ff00; transition: width 0.3s; width: {playerHP}%"></div>
                </div>
                <span style="color: white; font-family: 'Courier New'; font-size: 0.8rem;">{playerHP}/100</span>
            </div>
        </div>
    </div>


  {:else if telaAtual === "finalCovarde"}

    <div class="tela-final" style="height: 100vh; overflow: hidden;">

        <div class="stack-final">

            <h1 class="shaking">{i18n.en.titulosFinais[idPersonagem]}</h1>

            <h2 class="sub-final">({nomePersonagem})</h2>

        </div>

    </div>

  {:else if telaAtual === "finalTragico"}
    <div class="tela-final" style="background: radial-gradient(circle, #400 0%, #000 100%); height: 100vh; overflow: hidden;">
        <div class="stack-final">
            <h1 class="shaking" style="color: #ff2222;">{i18n.en.titulosMorte[idPersonagem]}</h1>
            <h2 class="sub-final" style="color: #888;">({nomePersonagem})</h2>
        </div>
    </div>

  {:else if telaAtual === "finalHeroico"}
    <div class="tela-final" style="background: radial-gradient(circle, #1a3300 0%, #000 100%); height: 100vh; display: flex; align-items: center; justify-content: center;">
        <div style="text-align: center; color: white; font-family: 'Courier New'; padding: 20px;">
            <h1 style="color: gold; text-shadow: 0 0 15px gold;">FINAL: THE LIBERATOR OF THE LABYRINTH</h1>
            <p style="font-size: 1.2rem; max-width: 600px; margin: 20px auto;">{i18n.en.mensagensFinais.heroico[idPersonagem]}</p>
            <button on:click={() => location.reload()} style="margin-top: 30px; padding: 10px 20px; background: gold; border: none; font-weight: bold; cursor: pointer;">RESTART</button>
        </div>
    </div>

  {:else if telaAtual === "finalFurtivo"}
    <div class="tela-final" style="background: radial-gradient(circle, #001a33 0%, #000 100%); height: 100vh; display: flex; align-items: center; justify-content: center;">
        <div style="text-align: center; color: white; font-family: 'Courier New'; padding: 20px;">
            <h1 style="color: #00ffff; text-shadow: 0 0 15px #00ffff;">FINAL: THE PERFECT ESCAPE</h1>
            <p style="font-size: 1.2rem; max-width: 600px; margin: 20px auto;">{i18n.en.mensagensFinais.furtivo}</p>
            <button on:click={() => location.reload()} style="margin-top: 30px; padding: 10px 20px; background: #00ffff; border: none; font-weight: bold; cursor: pointer;">RESTART</button>
        </div>
    </div>
  {/if}

</main>





<style>

    /* Estilos originais preservados */

    .hud-combate {

        position: absolute;

        bottom: 0;

        width: 100%;

        height: 30%;

        background: #1a1a1a;

        border-top: 4px solid gold;

        display: flex;

        justify-content: center;

        align-items: center;

    }

    

</style>