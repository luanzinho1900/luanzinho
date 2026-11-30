// Lista das 7 cobrancas de penalti (dificuldade aumentando aos poucos)
const desafiosDeChute = [
  {
    nivel: "Cobrança 1 • Nível Fácil",
    pergunta: "Adolfo quer bater um chute colocado e com muita precisão no canto, sem arriscar mandar para fora. Qual parte do pé ele deve usar?",
    opcoes: [
      "A parte interna (de dentro) do pé, abrindo bem o tornozelo",
      "A ponta do dedão (bico), para a bola ir girando",
      "O calcanhar, virando de costas para o gol"
    ],
    correta: 0,
    direcaoGol: "esquerda",
    explicacaoAcerto: "Na gaveta! A parte interna do pé tem uma área maior de contato com a bola, garantindo controle e precisão no canto.",
    explicacaoErro: "Quase! Chutar de bico ou calcanhar tira o controle da direção. Para ter precisão no pênalti, use a parte interna (de dentro) do pé."
  },
  {
    nivel: "Cobrança 2 • Nível Fácil",
    pergunta: "Antes de tocar na bola, onde Adolfo deve pisar com o pé de apoio (o pé que não vai chutar)?",
    opcoes: [
      "Bem atrás da bola, apontando para a arquibancada",
      "Ao lado da bola, com a ponta do pé apontada na direção do gol",
      "Em cima da bola para ganhar impulso"
    ],
    correta: 1,
    direcaoGol: "direita",
    explicacaoAcerto: "Golaço! O pé de apoio funciona como uma mira: colocá-lo firme ao lado da bola e apontado para o alvo dá equilíbrio e direção.",
    explicacaoErro: "A bola subiu demais! Se o pé de apoio ficar muito atrás da bola, o corpo inclina para trás e o chute vai por cima do travessão."
  },
  {
    nivel: "Cobrança 3 • Nível Médio",
    pergunta: "O goleiro é muito alto e chega rápido nos cantos. Adolfo decide bater um chute forte e firme. Qual parte do pé dá mais potência?",
    opcoes: [
      "A sola da chuteira, empurrando a bola",
      "O peito do pé (região do cadarço), mantendo o tornozelo firme",
      "A parte de fora do mindinho, bem devagar"
    ],
    correta: 1,
    direcaoGol: "esquerda",
    explicacaoAcerto: "Bomba no ângulo! O peito do pé (onde fica o cadarço) transfere toda a força da perna para o centro da bola com velocidade.",
    explicacaoErro: "Faltou força e o goleiro chegou! Para bater firme e potente, usamos o peito do pé (região do cadarço) com o tornozelo travado."
  },
  {
    nivel: "Cobrança 4 • Nível Médio",
    pergunta: "Para a bola não subir e ir por cima do travessão na hora de um chute forte, como deve ficar o tronco (o corpo) de Adolfo?",
    opcoes: [
      "Inclinado para trás, olhando para o céu",
      "Totalmente reto e duro, sem mexer os braços",
      "Levemente inclinado para frente, sobre a bola no momento do impacto"
    ],
    correta: 2,
    direcaoGol: "direita",
    explicacaoAcerto: "Perfeito! Inclinar o tronco levemente para frente mantém o centro de gravidade sobre a bola, evitando que ela suba demais.",
    explicacaoErro: "Isolou a bola! Quando jogamos o tronco para trás na hora do chute, o pé pega embaixo da bola e ela sobe por cima do gol."
  },
  {
    nivel: "Cobrança 5 • Nível Médio",
    pergunta: "O que Adolfo deve fazer com os braços durante a corrida e o momento do chute para não perder o equilíbrio?",
    opcoes: [
      "Deixar os braços abertos e ativos para equilibrar o giro do quadril",
      "Colar os dois braços junto ao corpo como um soldado",
      "Colocar as mãos na cintura para parecer tranquilo"
    ],
    correta: 0,
    direcaoGol: "esquerda",
    explicacaoAcerto: "Isso aí! Na Educação Física, chamamos isso de coordenação motora: os braços abertos equilibram a rotação do tronco e da perna.",
    explicacaoErro: "Sem usar os braços, o corpo perde estabilidade na hora da passada e o chute sai mascado! Os braços ajudam no equilíbrio."
  },
  {
    nivel: "Cobrança 6 • Nível Difícil",
    pergunta: "O goleiro está tentando adivinhar o lado antes da batida. Qual é o jeito mais seguro de Adolfo enganá-lo sem errar o alvo?",
    opcoes: [
      "Fechar os olhos e chutar com toda força para qualquer lado",
      "Manter a cabeça erguida para observar o goleiro até o último instante e bater firme no lado oposto",
      "Parar completamente a corrida na frente da bola e dar um pulinho"
    ],
    correta: 1,
    direcaoGol: "direita",
    explicacaoAcerto: "Categoria pura! Olhar o movimento do goleiro sem tirar o foco da bola permite deslocá-lo com segurança (e parar totalmente antes do chute é falta pela regra!).",
    explicacaoErro: "O goleiro pegou! Parar totalmente antes de chutar é infração na regra do futebol, e fechar os olhos tira a precisão."
  },
  {
    nivel: "Cobrança 7 • Decisão Final",
    pergunta: "Última cobrança da final! Adolfo quer fazer um chute com efeito (curva) para tirar do alcance do goleiro. Como ele deve tocar na bola?",
    opcoes: [
      "Bater bem no meio da bola com o calcanhar",
      "Bater com a parte interna do pé um pouco na lateral da bola, fazendo o movimento de envolver",
      "Bater por baixo da bola com a ponta do pé para ela quicar"
    ],
    correta: 1,
    direcaoGol: "esquerda",
    explicacaoAcerto: "É CAMPEÃO! Ao tocar na lateral da bola com a parte interna do pé, ela gira no ar (efeito) e faz curva para longe do goleiro!",
    explicacaoErro: "Por pouco! Para fazer a bola fazer curva no ar, é preciso bater na lateral dela com a parte interna do pé, gerando rotação."
  }
];

// Variaveis de estado do jogo
let rodadaAtual = 0;
let golsMarcados = 0;
let historicoRodadas = [];
let tempoInicio = 0;
let bloqueado = false;

// Elementos da tela
const telaInicio = document.getElementById("tela-inicio");
const telaJogo = document.getElementById("tela-jogo");
const telaFim = document.getElementById("tela-fim");

const placarTexto = document.getElementById("placar-texto");
const textoRodada = document.getElementById("texto-rodada");
const bolinhasPlacar = document.getElementById("bolinhas-placar");
const etiquetaDificuldade = document.getElementById("etiqueta-dificuldade");
const perguntaTexto = document.getElementById("pergunta-texto");
const listaOpcoes = document.getElementById("lista-opcoes");

const caixaFeedback = document.getElementById("caixa-feedback");
const feedbackTitulo = document.getElementById("feedback-titulo");
const feedbackExplicacao = document.getElementById("feedback-explicacao");
const botaoProximo = document.getElementById("botao-proximo");

const bolaElemento = document.getElementById("bola");
const goleiroElemento = document.getElementById("goleiro");

const emojiFinal = document.getElementById("emoji-final");
const tituloFinal = document.getElementById("titulo-final");
const placarFinal = document.getElementById("placar-final");
const mensagemFinal = document.getElementById("mensagem-final");

// Botoes principais
document.getElementById("botao-comecar").addEventListener("click", iniciarJogo);
document.getElementById("botao-reiniciar").addEventListener("click", iniciarJogo);
botaoProximo.addEventListener("click", avancarRodada);
document.getElementById("botao-tema").addEventListener("click", alternarTema);

// Inicia ou reinicia uma partida completa
function iniciarJogo() {
  rodadaAtual = 0;
  golsMarcados = 0;
  historicoRodadas = new Array(desafiosDeChute.length).fill(null);
  tempoInicio = Date.now();
  bloqueado = false;

  atualizarPlacarTopo();
  mostrarTela(telaJogo);
  carregarRodada();
  avisarAlturaPortal();
}

// Alterna entre tela inicial, jogo e fim
function mostrarTela(telaEscolhida) {
  telaInicio.hidden = true;
  telaJogo.hidden = true;
  telaFim.hidden = true;
  telaEscolhida.hidden = false;
}

// Atualiza o contador de gols no topo
function atualizarPlacarTopo() {
  placarTexto.textContent = "Gols: " + golsMarcados + " / " + desafiosDeChute.length;
}

// Desenha as 7 bolinhas de progresso das cobrancas
function desenharBolinhas() {
  bolinhasPlacar.innerHTML = "";
  for (let i = 0; i < desafiosDeChute.length; i++) {
    const bolinha = document.createElement("span");
    bolinha.className = "bolinha";

    if (i === rodadaAtual) {
      bolinha.classList.add("atual");
    }
    if (historicoRodadas[i] === true) {
      bolinha.classList.add("gol");
    } else if (historicoRodadas[i] === false) {
      bolinha.classList.add("erro");
    }

    bolinhasPlacar.appendChild(bolinha);
  }
}

// Coloca bola e goleiro de volta na posicao inicial
function resetarCampo() {
  bolaElemento.className = "bola";
  goleiroElemento.className = "goleiro";
}

// Carrega a pergunta e as opcoes da rodada atual
function carregarRodada() {
  bloqueado = false;
  caixaFeedback.hidden = true;
  resetarCampo();
  desenharBolinhas();

  const desafio = desafiosDeChute[rodadaAtual];
  textoRodada.textContent = "Cobrança " + (rodadaAtual + 1) + " de " + desafiosDeChute.length;
  etiquetaDificuldade.textContent = desafio.nivel;
  perguntaTexto.textContent = desafio.pergunta;

  listaOpcoes.innerHTML = "";

  desafio.opcoes.forEach(function(textoOpcao, indice) {
    const botao = document.createElement("button");
    botao.type = "button";
    botao.className = "botao-opcao";
    botao.textContent = textoOpcao;
    botao.addEventListener("click", function() {
      verificarChute(indice, botao);
    });
    listaOpcoes.appendChild(botao);
  });

  avisarAlturaPortal();
}

// Verifica se o jogador escolheu a tecnica certa e anima o chute
function verificarChute(indiceEscolhido, botaoClicado) {
  if (bloqueado) return;
  bloqueado = true;

  const desafio = desafiosDeChute[rodadaAtual];
  const acertou = indiceEscolhido === desafio.correta;
  const todosBotoes = listaOpcoes.querySelectorAll(".botao-opcao");

  todosBotoes.forEach(function(btn, idx) {
    btn.disabled = true;
    if (idx === desafio.correta) {
      btn.classList.add("correta");
    }
  });

  historicoRodadas[rodadaAtual] = acertou;

  if (acertou) {
    golsMarcados++;
    atualizarPlacarTopo();
    caixaFeedback.className = "feedback acerto";
    feedbackTitulo.textContent = "⚽ GOOOL DE ADOLFO!";
    feedbackExplicacao.textContent = desafio.explicacaoAcerto;

    if (desafio.direcaoGol === "esquerda") {
      bolaElemento.classList.add("gol-esquerda");
      goleiroElemento.classList.add("pula-direita");
    } else {
      bolaElemento.classList.add("gol-direita");
      goleiroElemento.classList.add("pula-esquerda");
    }
  } else {
    botaoClicado.classList.add("errada");
    caixaFeedback.className = "feedback erro";
    feedbackTitulo.textContent = "❌ Não entrou!";
    feedbackExplicacao.textContent = desafio.explicacaoErro;

    if (rodadaAtual % 2 === 0) {
      bolaElemento.classList.add("chute-fora");
      goleiroElemento.classList.add("pula-esquerda");
    } else {
      bolaElemento.classList.add("chute-defendido");
    }
  }

  desenharBolinhas();

  if (rodadaAtual === desafiosDeChute.length - 1) {
    botaoProximo.textContent = "Ver Resultado Final";
  } else {
    botaoProximo.textContent = "Próxima Cobrança";
  }

  caixaFeedback.hidden = false;
  avisarAlturaPortal();
}

// Passa para a proxima cobranca ou encerra a partida
function avancarRodada() {
  rodadaAtual++;
  if (rodadaAtual < desafiosDeChute.length) {
    carregarRodada();
  } else {
    finalizarJogo();
  }
}

// Mostra a tela final e envia os pontos para o portal
function finalizarJogo() {
  mostrarTela(telaFim);

  const total = desafiosDeChute.length;
  const venceu = golsMarcados >= 4;
  const tempoTotalMs = Date.now() - tempoInicio;

  placarFinal.textContent = "Você marcou " + golsMarcados + " de " + total + " gols!";

  if (venceu) {
    emojiFinal.textContent = "🏆";
    tituloFinal.textContent = "Adolfo virou o Herói do Jogo!";
    mensagemFinal.textContent =
      "Parabéns! Você acertou mais da metade das cobranças e mostrou que domina o posicionamento do corpo e do pé no chute.";
  } else {
    emojiFinal.textContent = "👟";
    tituloFinal.textContent = "Quase lá! Continue treinando!";
    mensagemFinal.textContent =
      "Você precisava de pelo menos 4 gols para vencer. Releia as dicas sobre o pé de apoio e o peito do pé e tente de novo!";
  }

  window.parent.postMessage(
    {
      type: "vrgame:finish",
      score: golsMarcados,
      maxScore: total,
      timeMs: tempoTotalMs,
      detail: { jogo: "adolfo-reserva-de-ouro" }
    },
    "*"
  );

  avisarAlturaPortal();
}

// Troca o tema entre claro e escuro
function alternarTema() {
  const temaAtual = document.documentElement.getAttribute("data-theme");
  const novoTema = temaAtual === "dark" ? "light" : "dark";
  aplicarTema(novoTema);
}

function aplicarTema(tema) {
  if (tema === "dark") {
    document.documentElement.setAttribute("data-theme", "dark");
  } else {
    document.documentElement.removeAttribute("data-theme");
  }
}

// Comunicacao obrigatoria com o Portal de Jogos Escolares
function avisarAlturaPortal() {
  const altura = document.documentElement.scrollHeight;
  window.parent.postMessage(
    {
      type: "vrgame:resize",
      height: altura
    },
    "*"
  );
}

window.addEventListener("message", function(evento) {
  const dados = evento.data;
  if (!dados || typeof dados !== "object") return;

  if (dados.type === "vrgame:theme" && dados.theme) {
    aplicarTema(dados.theme);
  }

  if (dados.type === "vrgame:fullscreen") {
    if (dados.fullscreen && !document.fullscreenElement) {
      if (document.documentElement.requestFullscreen) {
        document.documentElement.requestFullscreen().catch(function() {});
      }
    } else if (!dados.fullscreen && document.fullscreenElement) {
      if (document.exitFullscreen) {
        document.exitFullscreen().catch(function() {});
      }
    }
    setTimeout(avisarAlturaPortal, 100);
  }
});

window.addEventListener("resize", avisarAlturaPortal);

window.addEventListener("DOMContentLoaded", function() {
  window.parent.postMessage({ type: "vrgame:ready" }, "*");
  avisarAlturaPortal();
});