# GHOST GAME TURBO

Otimizador gamer Android original do GHOST. Servidor de atualização do app: o `update.json` deste repositório é consultado pelo GAME TURBO (Resumo → Verificar se há atualizações) e, havendo versão nova, o app pergunta "Quer atualizar?" antes de baixar e instalar por cima, com confirmação do Android. Nada é silencioso.

## Especificações

- **Versão atual:** 12.7 (versionCode 1270) — gráfico do Início ao vivo corrigido
- **Pacote:** `br.com.gameturbo.app`
- **Funciona em qualquer marca Android** (Samsung, Motorola, Xiaomi, Realme, Poco, Infinix e outras), dependendo do aparelho: cada celular mostra suas próprias especificações reais (tela Hz máxima, RAM, bateria, temperatura) ou oculta o que não dá pra medir. Sem número inventado: Hz de tela não é FPS.
- **Só o APK já funciona.** Shizuku e AxManager são **opcionais** (extras): sem eles, o app funciona; com eles, destravam detecção de jogo de qualquer lugar e os módulos Guardians no AxManager.
- **Acessibilidade opcional:** percebe abertura de jogo; não lê tela nem senhas.
- **Sem root.** Sem mexer em arquivos/processos do jogo, sem promessa de FPS/ping, sem desligar proteções térmicas.
- 7 abas: Início, Jogo, Sistema, Novidades, Módulos, Resumo e Sessão. HUD flutuante, mira central editável, gravador de tela real sem áudio, TCP REAL GUARDIAN, resumo semanal e relatório de sessão com dados reais.
- Temas só dentro do app, nunca no celular.
- Alguns aparelhos bloqueiam APK fora da Play Store (verificação de desenvolvedor); nesses casos, siga o fluxo oficial do Android.

## Atualização

- Manifesto fixo: `https://raw.githubusercontent.com/ghost25-cell/ghost-game-turbo-updates/main/update.json`
- Canais: Estável e Dev. O app compara o versionCode, pergunta Sim/Não, baixa o APK, confere o SHA-256 e instala por cima preservando os dados.
