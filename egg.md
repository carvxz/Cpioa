-- made by Cpioa
if not game:IsLoaded() then
	game.Loaded:Wait()
end

local function getService(name)
	local svc = game:GetService(name)
	return cloneref and cloneref(svc) or svc
end

local Players = getService("Players")
local RunService = getService("RunService")
local UserInputService = getService("UserInputService")
local TweenService = getService("TweenService")
local CollectionService = getService("CollectionService")
local ReplicatedStorage = getService("ReplicatedStorage")
local HttpService = getService("HttpService")
local Lighting = getService("Lighting")
local Workspace = getService("Workspace")

local localPlayer = Players.LocalPlayer
while not localPlayer do
	task.wait(0.1)
	localPlayer = Players.LocalPlayer
end

local playerGui = localPlayer:WaitForChild("PlayerGui", 30)
if not playerGui then
	return
end

local env = type(getgenv) == "function" and getgenv() or _G
if type(env.CpioaCleanup) == "function" then
	pcall(env.CpioaCleanup)
end
if type(env.MilkMovementCleanup) == "function" then
	pcall(env.MilkMovementCleanup)
end

local previous = playerGui:FindFirstChild("CPIOA")
if previous then
	previous:Destroy()
end

local i18n = {
    language = env.CpioaLanguage == "EN" and "EN" or "PT",
    bindings = setmetatable({}, {__mode="k"}), roots = setmetatable({}, {__mode="k"}),
    aliases = {}, templates = {}, cache = {PT={},EN={}}, cacheCount = {PT=0,EN=0}, closed = false,
}

do
    local entries = {
        {"Troll", "Troll", "Troll"},
        {"INTERCEPTAR OVOS", "INTERCEPTAR OVOS", "INTERCEPT EGGS"},
        {"Derrubar quem carrega ovos", "Derrubar quem carrega ovos", "Knock eggs out of players’ hands"},
        {"Segue o mesmo jogador de perto, alternando armas ate ele soltar o ovo. Desative a opcao para interromper.", "Segue o mesmo jogador de perto, alternando armas até ele soltar o ovo. Desative a opção para interromper.", "Stays close to the same player, cycling weapons until they drop the egg. Disable this option to stop."},
        {"Troll desativado", "Troll desativado", "Troll disabled"},
        {"Aguardando os sistemas do Troll", "Aguardando os sistemas do Troll", "Waiting for Troll systems"},
        {"Aguardando jogadores carregarem ovos", "Aguardando jogadores carregarem ovos", "Waiting for players to pick up eggs"},
        {"Aguardando area com combate liberado", "Aguardando área com combate liberado", "Waiting for an area where combat is allowed"},
        {"Ovo solto; aguardando outro alvo", "Ovo solto; aguardando outro alvo", "Egg dropped; waiting for another target"},
        {"Alvo com ovo: %s", "Alvo com ovo: %s", "Egg carrier: %s"},
        {"Equipe uma arma de combate", "Equipe uma arma de combate", "Equip a combat weapon"},
        {"Troll: erro. Ative novamente.", "Troll: erro. Ative novamente.", "Troll: error. Enable it again."},
        {"Troll interrompido por outra automacao", "Troll interrompido por outra automação", "Troll interrupted by another automation"},
        {"Desative o Troll para coletar manualmente", "Desative o Troll para coletar manualmente", "Disable Troll before collecting manually"},
        {"Alternando armas contra o alvo", "Alternando armas contra o alvo", "Cycling weapons against the target"},
        {"Aguardando as armas recarregarem", "Aguardando as armas recarregarem", "Waiting for weapon cooldowns"},
        {"Desviando do golpe do alvo", "Desviando do golpe do alvo", "Dodging the target attack"},
        {"Retomando o ataque", "Retomando o ataque", "Resuming the attack"},
        {"Aguardando area segura para desviar", "Aguardando área segura para desviar", "Waiting for a safe place to dodge"},
        {"Auto", "Auto", "Auto"},
        {"Parar auto", "Parar auto", "Stop auto"},
        {"Pegar e Dropar (auto)", "Pegar e soltar (auto)", "Pick up and drop (auto)"},
        {"Auto: aguardando ovos", "Auto: aguardando ovos", "Auto: waiting for eggs"},
        {"Auto desativado", "Auto desativado", "Auto disabled"},
        {"Auto interrompido", "Auto interrompido", "Auto interrupted"},
        {"Auto interrompido por outra automacao", "Auto interrompido por outra automação", "Auto interrupted by another automation"},
        {"Auto: coleta demorou. Ative novamente.", "Auto: coleta demorou. Ative novamente.", "Auto: collection timed out. Enable it again."},
        {"Auto: erro. Ative novamente.", "Auto: erro. Ative novamente.", "Auto: error. Enable it again."},
        {"Desative as outras automacoes para iniciar", "Desative as outras automações para iniciar", "Disable other automations before starting"},
        {"Desative o Auto para coletar manualmente", "Desative o Auto para coletar manualmente", "Disable Auto before collecting manually"},
        {"Pegando a bateria da sala extra", "Pegando a bateria da sala extra", "Picking up the bonus room battery"},
        {"Instalando a bateria no receptor", "Instalando a bateria no receptor", "Inserting the battery into the receiver"},
        {"Coletando o bau de bonus", "Coletando o baú de bônus", "Collecting the bonus chest"},
        {"Resolvendo o cofre do bunker", "Resolvendo o cofre do bunker", "Cracking the bunker safe"},
        {"Resolvendo os simbolos da porta", "Resolvendo os símbolos da porta", "Solving the door symbols"},
        {"Coletando o tesouro alienigena", "Coletando o tesouro alienígena", "Collecting the alien cache"},
        {"Abrindo o cofre com o cartao", "Abrindo o cofre com o cartão", "Unlocking the vault with the keycard"},
        {"Coletando a recompensa do cofre", "Coletando a recompensa do cofre", "Collecting the vault reward"},
        {"Aguardando confirmacao do bonus do bunker", "Aguardando confirmação do bônus do bunker", "Waiting for bunker bonus confirmation"},
        {"Auto Cacadas Completo", "Auto Caçadas Completo", "Complete Auto Bounties"},
        {"Recompensas: circuitos, nucleos e cacadas", "Recompensas: circuitos, núcleos e caçadas", "Rewards: circuits, cores and bounties"},
        {"Localiza, escava, enfrenta o alvo, resolve desafios extras, coleta premios e entrega. Usa o cartao disponivel nos cofres.", "Localiza, escava, enfrenta o alvo, resolve desafios extras, coleta prêmios e entrega. Usa o cartão disponível nos cofres.", "Locates, digs, fights the target, solves bonus puzzles, collects rewards and turns in. Uses an available keycard for vaults."},
        {"Cacadas indisponiveis neste servidor", "Caçadas indisponíveis neste servidor", "Bounties unavailable on this server"},
        {"Speed insuficiente para iniciar cacadas", "Speed insuficiente para iniciar caçadas", "Not enough speed to start bounties"},
        {"Equipe uma arma para enfrentar a cacada", "Equipe uma arma para enfrentar a caçada", "Equip a weapon for the bounty"},
        {"Aguardando as ferramentas da cacada", "Aguardando as ferramentas da caçada", "Waiting for bounty tools"},
        {"Aguardando o Gunner aparecer", "Aguardando o Gunner aparecer", "Waiting for Gunner to appear"},
        {"Aguardando a entrada do bunker", "Aguardando a entrada do bunker", "Waiting for the bunker entrance"},
        {"Destravando a fechadura do bunker", "Destravando a fechadura do bunker", "Unlocking the bunker hatch"},
        {"Aguardando o interior do bunker", "Aguardando o interior do bunker", "Waiting for the bunker interior"},
        {"Enfrentando o alvo da cacada", "Enfrentando o alvo da caçada", "Fighting the bounty target"},
        {"Aguardando o alvo ou a confirmacao da captura", "Aguardando o alvo ou a confirmação da captura", "Waiting for the target or capture confirmation"},
        {"Coletando circuitos e nucleos do bunker", "Coletando circuitos e núcleos do bunker", "Collecting bunker circuits and cores"},
        {"Saindo do bunker para entregar a cacada", "Saindo do bunker para entregar a caçada", "Leaving the bunker to turn in the bounty"},
        {"Aguardando os sistemas das cacadas", "Aguardando os sistemas das caçadas", "Waiting for the bounty systems"},
        {"Aguardando personagem para retomar a cacada", "Aguardando personagem para retomar a caçada", "Waiting for character to resume the bounty"},
        {"Cacada pausada durante a invasao do evento", "Caçada pausada durante a invasão do evento", "Bounty paused during the event invasion"},
        {"Aguardando o contrato da cacada", "Aguardando o contrato da caçada", "Waiting for the bounty contract"},
        {"Entregando a cacada ao Gunner", "Entregando a caçada ao Gunner", "Turning in the bounty to Gunner"},
        {"Aguardando a proxima janela de cacadas", "Aguardando a próxima janela de caçadas", "Waiting for the next bounty window"},
        {"Aguardando entrada ou retorno ao bunker", "Aguardando entrada ou retorno ao bunker", "Waiting to enter or return to the bunker"},
        {"Proxima tempestade em %d:%02d", "Próxima tempestade em %d:%02d", "Next snowstorm in %d:%02d"},
        {"Encontrando o Gunner para iniciar as cacadas", "Encontrando o Gunner para iniciar as caçadas", "Meeting Gunner to start bounties"},
        {"Aguardando o Gunner liberar o proximo contrato", "Aguardando o Gunner liberar o próximo contrato", "Waiting for Gunner to issue the next contract"},
        {"Pegando o detector e a pa com o Gunner", "Pegando o detector e a pá com o Gunner", "Collecting the detector and shovel from Gunner"},
        {"Aguardando a localizacao do bunker", "Aguardando a localização do bunker", "Waiting for the bunker location"},
        {"Localizando o bunker com o detector", "Localizando o bunker com o detector", "Locating the bunker with the detector"},
        {"Escavando a entrada do bunker", "Escavando a entrada do bunker", "Digging out the bunker entrance"},
        {"Entrando no bunker da cacada", "Entrando no bunker da caçada", "Entering the bounty bunker"},
        {"Missoes", "Missões", "Quests"},
        {"MISSOES AUTOMATICAS", "MISSÕES AUTOMÁTICAS", "AUTOMATIC QUESTS"},
        {"Ative uma missao por vez. O progresso e salvo pelo jogo.", "Ative uma missão por vez. O progresso é salvo pelo jogo.", "Run one quest at a time. The game saves your progress."},
        {"Laboratorio abandonado", "Laboratório abandonado", "Abandoned laboratory"},
        {"Cachorro Echo", "Cachorro Echo", "Echo the dog"},
        {"Companheiro Wisp", "Companheiro Wisp", "Wisp companion"},
        {"Resgatar dragao", "Resgatar dragão", "Rescue the dragon"},
        {"Recompensa: Cryo Drill", "Recompensa: Cryo Drill", "Reward: Cryo Drill"},
        {"Recompensas: Haunted Rod + Train Pass", "Recompensas: Haunted Rod + Train Pass", "Rewards: Haunted Rod + Train Pass"},
        {"Recompensa: acesso a arvore encantada", "Recompensa: acesso à árvore encantada", "Reward: access to the enchanted tree"},
        {"Recompensa: dragao da missao inicial", "Recompensa: dragão da missão inicial", "Reward: starter quest dragon"},
        {"Entra no laboratorio, investiga o robo, resolve o codigo e pega a broca.", "Entra no laboratório, investiga o robô, resolve o código e pega a broca.", "Enters the laboratory, investigates the robot, solves the code and collects the drill."},
        {"Encontra os quatro objetos, acompanha Echo e completa a perseguicao.", "Encontra os quatro objetos, acompanha Echo e completa a perseguição.", "Finds the four items, follows Echo and completes the chase."},
        {"Coleta ovos, prepara a fusao e devolve o Wisp. A fusao consome 3 mascotes iguais, sem favorito e fora de uso.", "Coleta ovos, prepara a fusão e devolve o Wisp. A fusão consome 3 mascotes iguais, sem favorito e fora de uso.", "Collects eggs, prepares a fusion and returns the Wisp. Fusion consumes 3 matching pets that are unequipped and not favorites."},
        {"Executa as etapas e resgata as recompensas quando a missao estiver disponivel.", "Executa as etapas e resgata as recompensas quando a missão estiver disponível.", "Completes the steps and claims rewards when the quest is available."},
        {"Iniciar", "Iniciar", "Start"},
        {"Concluida", "Concluída", "Completed"},
        {"Indisponivel", "Indisponível", "Unavailable"},
        {"Missao concluida", "Missão concluída", "Quest completed"},
        {"Laboratorio indisponivel neste servidor", "Laboratório indisponível neste servidor", "Laboratory unavailable on this server"},
        {"Evento do cachorro desativado neste servidor", "Evento do cachorro desativado neste servidor", "Dog event disabled on this server"},
        {"Speed insuficiente para o evento do cachorro", "Speed insuficiente para o evento do cachorro", "Not enough speed for the dog event"},
        {"Conclua o tutorial do guarda primeiro", "Conclua o tutorial do guarda primeiro", "Complete the guard tutorial first"},
        {"Wisp indisponivel neste servidor", "Wisp indisponível neste servidor", "Wisp unavailable on this server"},
        {"Requer 50 bilhoes de speed", "Requer 50 bilhões de speed", "Requires 50 billion speed"},
        {"Floresta encantada ainda bloqueada", "Floresta encantada ainda bloqueada", "Enchanted forest still locked"},
        {"Missao do dragao indisponivel neste servidor", "Missão do dragão indisponível neste servidor", "Dragon quest unavailable on this server"},
        {"Pronta para iniciar", "Pronta para iniciar", "Ready to start"},
        {"Iniciando missao", "Iniciando missão", "Starting quest"},
        {"Finalizando a acao anterior", "Finalizando a ação anterior", "Finishing the previous action"},
        {"Missao interrompida", "Missão interrompida", "Quest stopped"},
        {"Servidor demorou para responder. Tente novamente.", "Servidor demorou para responder. Tente novamente.", "Server response timed out. Try again."},
        {"Falha na acao. Tentando novamente.", "Falha na ação. Tentando novamente.", "Action failed. Retrying."},
        {"Servidor recusou a etapa. Tentando novamente.", "Servidor recusou a etapa. Tentando novamente.", "Server rejected the step. Retrying."},
        {"Repetindo teleporte apos correcao de posicao", "Repetindo teleporte após correção de posição", "Retrying teleport after position correction"},
        {"Aguardando o mapa da missao", "Aguardando o mapa da missão", "Waiting for the quest map"},
        {"Entrando no laboratorio", "Entrando no laboratório", "Entering the laboratory"},
        {"Investigando o robo", "Investigando o robô", "Investigating the robot"},
        {"Resolvendo o codigo do computador", "Resolvendo o código do computador", "Solving the computer code"},
        {"Aguardando o codigo do laboratorio", "Aguardando o código do laboratório", "Waiting for the laboratory code"},
        {"Assistindo a gravacao do laboratorio", "Assistindo à gravação do laboratório", "Watching the laboratory recording"},
        {"Abrindo a passagem da estante", "Abrindo a passagem da estante", "Opening the bookshelf passage"},
        {"Pegando a Cryo Drill", "Pegando a Cryo Drill", "Collecting the Cryo Drill"},
        {"Aguardando ovos da etapa no mapa", "Aguardando ovos da etapa no mapa", "Waiting for quest eggs to spawn"},
        {"Coletando e entregando ovo da missao", "Coletando e entregando ovo da missão", "Collecting and delivering a quest egg"},
        {"Aguardando a base do jogador", "Aguardando a base do jogador", "Waiting for the player plot"},
        {"Plantando ovos para preparar a fusao", "Plantando ovos para preparar a fusão", "Planting eggs for fusion"},
        {"Abra espaco na base para os ovos", "Abra espaço na base para os ovos", "Make room for eggs in your plot"},
        {"Chocando ovos para preparar a fusao", "Chocando ovos para preparar a fusão", "Hatching eggs for fusion"},
        {"Aguardando crescimento natural dos ovos para a fusao", "Aguardando crescimento natural dos ovos para a fusão", "Waiting for fusion eggs to grow naturally"},
        {"Concluindo o nascimento do mascote", "Concluindo o nascimento do mascote", "Finishing the pet hatch"},
        {"Aguardando a fusao em andamento", "Aguardando a fusão em andamento", "Waiting for the current fusion"},
        {"Recebendo o ovo da fusao", "Recebendo o ovo da fusão", "Collecting the fusion egg"},
        {"Aguardando confirmacao da fusao", "Aguardando confirmação da fusão", "Waiting for fusion confirmation"},
        {"Esvazie a maquina de fusao antes de iniciar", "Esvazie a máquina de fusão antes de iniciar", "Empty the fusion machine before starting"},
        {"Buscando tres mascotes compativeis da floresta", "Buscando três mascotes compatíveis da floresta", "Finding three matching forest pets"},
        {"Aguardando moedas para a fusao", "Aguardando moedas para a fusão", "Waiting for coins for fusion"},
        {"Abra espaco no inventario de ovos", "Abra espaço no inventário de ovos", "Make room in your egg inventory"},
        {"Fundindo tres mascotes da floresta", "Fundindo três mascotes da floresta", "Fusing three forest pets"},
        {"Encontrando e aceitando a missao do Wisp", "Encontrando e aceitando a missão do Wisp", "Finding and accepting the Wisp quest"},
        {"Etapa %d/3 - progresso %d/%d", "Etapa %d/3 - progresso %d/%d", "Step %d/3 - progress %d/%d"},
        {"Aguardando uma etapa reconhecida pelo jogo", "Aguardando uma etapa reconhecida pelo jogo", "Waiting for a supported quest objective"},
        {"Levando o Wisp ate a arvore encantada", "Levando o Wisp até a árvore encantada", "Taking the Wisp to the enchanted tree"},
        {"Pescando e desviando das minas", "Pescando e desviando das minas", "Fishing and dodging sea mines"},
        {"Perseguicao interrompida. Tente novamente.", "Perseguição interrompida. Tente novamente.", "Chase stopped. Try again."},
        {"Entrando no evento do cachorro", "Entrando no evento do cachorro", "Entering the dog event"},
        {"Aguardando o portal do evento", "Aguardando o portal do evento", "Waiting for the event portal"},
        {"Aguardando o dialogo da missao", "Aguardando o diálogo da missão", "Waiting for the quest dialogue"},
        {"Conversando com Echo", "Conversando com Echo", "Talking to Echo"},
        {"Procurando os objetos perdidos de Echo", "Procurando os objetos perdidos de Echo", "Finding Echo's lost items"},
        {"Devolvendo os objetos para Echo", "Devolvendo os objetos para Echo", "Returning Echo's items"},
        {"Acompanhando Echo ate o pescador", "Acompanhando Echo até o pescador", "Following Echo to the fisherman"},
        {"Aguardando confirmacao do Train Pass", "Aguardando confirmação do Train Pass", "Waiting for Train Pass confirmation"},
        {"Resgatando recompensa da etapa do dragao", "Resgatando recompensa da etapa do dragão", "Claiming a dragon quest reward"},
        {"Abrindo o painel de resgate do dragao", "Abrindo o painel de resgate do dragão", "Opening the dragon rescue panel"},
        {"Desative as outras automacoes para iniciar a missao", "Desative as outras automações para iniciar a missão", "Stop other automations to start the quest"},
        {"Etapa recusada varias vezes. Tente novamente.", "Etapa recusada várias vezes. Tente novamente.", "Step rejected repeatedly. Try again."},
        {"Erro na missao. Tente novamente.", "Erro na missão. Tente novamente.", "Quest error. Try again."},
        {"Missao interrompida por outra automacao", "Missão interrompida por outra automação", "Quest stopped by another automation"},
        {"Main", "Principal", "Main"},
        {"Ovos", "Ovos", "Eggs"},
        {"Farm", "Automação", "Farm"},
        {"Misc", "Extras", "Misc"},
        {"Serve", "Servidores", "Servers"},
        {"Config", "Configurações", "Settings"},
        {"COLETA", "COLETA", "COLLECTION"},
        {"MOVIMENTO E PROTECAO", "MOVIMENTO E PROTEÇÃO", "MOVEMENT AND PROTECTION"},
        {"COLETA E INVENTARIO", "COLETA E INVENTÁRIO", "COLLECTION AND INVENTORY"},
        {"ESP E FILTROS", "ESP E FILTROS", "ESP AND FILTERS"},
        {"FARM E EVENTOS", "AUTOMAÇÃO E EVENTOS", "FARM AND EVENTS"},
        {"PROTECAO NOS EVENTOS", "PROTEÇÃO NOS EVENTOS", "EVENT PROTECTION"},
        {"DESEMPENHO", "DESEMPENHO", "PERFORMANCE"},
        {"SESSAO", "SESSÃO", "SESSION"},
        {"INTERFACE", "INTERFACE", "INTERFACE"},
        {"SERVIDORES PUBLICOS", "SERVIDORES PÚBLICOS", "PUBLIC SERVERS"},
        {"Esse Steal é para aqueles que tem o speed baixo e o autoSteal não esteja funcionando", "Use este roubo se sua velocidade for baixa e o roubo automático não estiver funcionando.", "Use this Steal if your speed is low and Auto Steal is not working."},
        {"Selecionar ovo", "Selecionar ovo", "Select egg"},
        {"Selecione um ovo", "Selecione um ovo", "Select an egg"},
        {"Selecione um ovo para iniciar", "Selecione um ovo para iniciar", "Select an egg to start"},
        {"Iniciar coleta", "Iniciar coleta", "Start collection"},
        {"Cancelar", "Cancelar", "Cancel"},
        {"Parar", "Parar", "Stop"},
        {"Executar", "Executar", "Run"},
        {"Todas", "Todas", "All"},
        {"Limpar", "Limpar", "Clear"},
        {"Buscar", "Buscar", "Search"},
        {"Atualizar", "Atualizar", "Refresh"},
        {"Entrar", "Entrar", "Join"},
        {"Entrando...", "Entrando...", "Joining..."},
        {"Resultados", "Resultados", "Results"},
        {"Mais resultados", "Mais resultados", "More results"},
        {"Maximo de jogadores", "Máximo de jogadores", "Maximum players"},
        {"0 = vazio | 1 = uma pessoa antes de voce entrar", "0 = vazio | 1 = uma pessoa antes de você entrar", "0 = empty | 1 = one player before you join"},
        {"Auto Steal [H]", "Roubo automático [H]", "Auto Steal [H]"},
        {"Target Priority", "Prioridade", "Target priority"},
        {"Prioridade", "Prioridade", "Priority"},
        {"Best Value", "Melhor valor", "Best value"},
        {"Minimum Income", "Renda mínima", "Minimum income"},
        {"Heaviest Weight", "Maior peso", "Heaviest weight"},
        {"Largest Size", "Maior tamanho", "Largest size"},
        {"Highest Rarity", "Maior raridade", "Highest rarity"},
        {"Indice", "Índice", "Index"},
        {"Mutations", "Mutações", "Mutations"},
        {"Highest Area", "Área mais alta", "Highest area"},
        {"Nearest", "Mais próximo", "Nearest"},
        {"Furthest", "Mais distante", "Furthest"},
        {"Min $/s", "Mín. $/s", "Min $/s"},
        {"Search values...", "Buscar opções...", "Search options..."},
        {"Speed (Velocity) [V]", "Velocidade [V]", "Speed [V]"},
        {"Velocidade [V]", "Velocidade [V]", "Speed [V]"},
        {"Anti-Trap / Stun / Ragdoll", "Proteção contra armadilhas e atordoamento", "Anti-trap / stun / ragdoll"},
        {"Instant Steal (Hold = 0)", "Roubo instantâneo (sem espera)", "Instant Steal (no hold)"},
        {"Instant Steal (sem espera)", "Roubo instantâneo (sem espera)", "Instant Steal (no hold)"},
        {"ESP de Ovos (nome / mut / dist)", "ESP de ovos (nome / mutações / distância)", "Egg ESP (name / mutations / distance)"},
        {"ESP de Ovos", "ESP de ovos", "Egg ESP"},
        {"ESP Categoria", "Categoria do ESP", "ESP category"},
        {"Categorias do ESP", "Categorias do ESP", "ESP categories"},
        {"Todas categorias", "Todas as categorias", "All categories"},
        {"Buscar categoria...", "Buscar categoria...", "Search categories..."},
        {"ESP So Faltando no Indice", "ESP: somente faltando no índice", "ESP: only missing from index"},
        {"Somente faltando no indice", "Somente faltando no índice", "Only missing from index"},
        {"Plantar Ovos do Inventario", "Plantar ovos do inventário", "Plant inventory eggs"},
        {"Painel Steal Pets", "Painel de roubo de mascotes", "Steal Pets panel"},
        {"Auto Farm Esteira + Ovo", "Automação: esteira + ovos", "Auto Farm: treadmill + eggs"},
        {"Valor minimo ($/s)", "Valor mínimo ($/s)", "Minimum value ($/s)"},
        {"Selecionar por", "Selecionar por", "Collect by"},
        {"Raridade", "Raridade", "Rarity"},
        {"Valor", "Valor", "Value"},
        {"Qualquer raridade, acima do valor informado.", "Qualquer raridade, acima do valor informado.", "Any rarity, above the entered value."},
        {"Coleta somente as raridades selecionadas.", "Coleta somente as raridades selecionadas.", "Collects only the selected rarities."},
        {"Escolha o modo e ative o Farm", "Escolha o modo e ative a automação", "Choose a mode and enable Auto Farm"},
        {"Ex.: 1k, 1m, 1b", "Ex.: 1k, 1m, 1b", "E.g. 1k, 1m, 1b"},
        {"Raridades", "Raridades", "Rarities"},
        {"Selecione raridades", "Selecione raridades", "Select rarities"},
        {"Selecione uma ou mais", "Selecione uma ou mais", "Select one or more"},
        {"Selecione raridades e ative o Farm", "Selecione raridades e ative a automação", "Select rarities and enable Auto Farm"},
        {"Desarmar Obby Anti-TP (eventos)", "Proteção contra teleporte nos eventos", "Event anti-teleport protection"},
        {"Auto Farm Eventos (estrelas / drops)", "Coleta de eventos (estrelas / itens)", "Event farming (stars / drops)"},
        {"Auto Farm de Eventos", "Coleta automática de eventos", "Auto event farming"},
        {"Auto Pescaria (cast perfeito)", "Pesca automática (arremesso perfeito)", "Auto fishing (perfect cast)"},
        {"Auto Pescaria", "Pesca automática", "Auto fishing"},
        {"Protecao nos eventos (anti-TP)", "Proteção nos eventos (anti-TP)", "Event protection (anti-TP)"},
        {"FPS Booster (graficos leves)", "Otimizar FPS (gráficos leves)", "FPS boost (low graphics)"},
        {"FPS Booster", "Otimizar FPS", "FPS boost"},
        {"Anti-AFK (sem kick / sem idle)", "Anti-inatividade (sem expulsão por inatividade)", "Anti-AFK (no idle kick)"},
        {"Anti-AFK", "Anti-inatividade", "Anti-AFK"},
        {"Ocultar Pular Crescimento", "Ocultar pular crescimento", "Hide skip growth"},
        {"Pegar e Dropar (1 ovo)", "Pegar e soltar (1 ovo)", "Pick up and drop (1 egg)"},
        {"Steal", "Roubar", "Steal"},
        {"Coletando", "Coletando", "Collecting"},
        {"Dropando", "Soltando", "Dropping"},
        {"Aguarde", "Aguarde", "Wait"},
        {"Ignorado", "Ignorado", "Ignored"},
        {"B/s", "B/s", "B/s"},
        {"Common", "Comum", "Common"},
        {"Uncommon", "Incomum", "Uncommon"},
        {"SuperRare", "Super-raro", "Super rare"},
        {"Rare", "Raro", "Rare"},
        {"Epic", "Épico", "Epic"},
        {"Legendary", "Lendário", "Legendary"},
        {"Mythic", "Mítico", "Mythic"},
        {"Squishy God", "Deus Squishy", "Squishy God"},
        {"BrainrotGod", "Deus Squishy", "Squishy God"},
        {"Rainbow", "Arco-íris", "Rainbow"},
        {"Prismatic", "Arco-íris", "Rainbow"},
        {"Cosmic", "Cósmico", "Cosmic"},
        {"Secret", "Secreto", "Secret"},
        {"Eternal", "Eterno", "Eternal"},
        {"Limited", "Limitado", "Limited"},
        {"Divine", "Divino", "Divine"},
        {"Transcendent", "Transcendente", "Transcendent"},
        {"Titan", "Titã", "Titan"},
        {"Light & Dark", "Luz e Escuridão", "Light & Dark"},
        {"LightDark", "Luz e Escuridão", "Light & Dark"},
        {"OK", "OK", "OK"},
        {"PT/EN", "PT/EN", "PT/EN"},
        {"CPIOA", "CPIOA", "CPIOA"},
        {"I", "I", "I"},
        {"F", "F", "F"},
        {"Falha na consulta. Tente atualizar.", "Falha na consulta. Tente atualizar.", "Query failed. Try refreshing."},
        {"Consultas limitadas. Aguarde e tente novamente.", "Consultas limitadas. Aguarde e tente novamente.", "Too many requests. Wait and try again."},
        {"Consulta recusada (HTTP %s).", "Consulta recusada (HTTP %s).", "Request rejected (HTTP %s)."},
        {"Consulta recusada pelo servidor.", "Consulta recusada pelo servidor.", "The server rejected the request."},
        {"Consulta HTTP indisponivel neste executor.", "Consulta HTTP indisponível neste executor.", "HTTP requests are unavailable in this executor."},
        {"Resposta de servidores invalida.", "Resposta de servidores inválida.", "Invalid server response."},
        {"%d/%d jogadores", "%d/%d jogadores", "%d/%d players"},
        {"%s | com voce: %d", "%s | com você: %d", "%s | with you: %d"},
        {"Busca interrompida. Clique em Atualizar.", "Busca interrompida. Clique em Atualizar.", "Search stopped. Click Refresh."},
        {"Resultados: %d | busca interrompida", "Resultados: %d | busca interrompida", "Results: %d | search stopped"},
        {"Clique em Buscar para consultar este limite.", "Clique em Buscar para consultar este limite.", "Click Search to query this player limit."},
        {"Aguarde 2 segundos entre consultas.", "Aguarde 2 segundos entre consultas.", "Wait 2 seconds between requests."},
        {"Buscando servidores...", "Buscando servidores...", "Searching for servers..."},
        {"Consultando servidores publicos...", "Consultando servidores públicos...", "Querying public servers..."},
        {"A consulta demorou demais. Tente novamente.", "A consulta demorou demais. Tente novamente.", "The request took too long. Try again."},
        {"Tempo de consulta esgotado.", "Tempo de consulta esgotado.", "Request timed out."},
        {"Nenhum servidor vazio encontrado.", "Nenhum servidor vazio encontrado.", "No empty servers found."},
        {"Nenhum servidor com ate 1 jogador encontrado.", "Nenhum servidor com até 1 jogador encontrado.", "No servers with up to 1 player found."},
        {"Resultados: %d", "Resultados: %d", "Results: %d"},
        {"Destino invalido para reexecucao.", "Destino inválido para reexecução.", "Invalid destination for script reload."},
        {"Reexecucao apos troca indisponivel neste executor.", "Reexecução após troca indisponível neste executor.", "This executor cannot reload scripts after switching servers."},
        {"Script ainda carregando. Tente novamente.", "O script ainda está carregando. Tente novamente.", "The script is still loading. Try again."},
        {"Copia de reexecucao invalida. Execute a versao atualizada.", "Cópia de reexecução inválida. Execute a versão atualizada.", "Invalid reload copy. Run the updated version."},
        {"Falha ao preparar reexecucao. Tente novamente.", "Falha ao preparar reexecução. Tente novamente.", "Could not prepare script reload. Try again."},
        {"Conferindo a lotacao do servidor...", "Conferindo a lotação do servidor...", "Checking server capacity..."},
        {"Entrada demorou demais. Atualize a lista.", "A entrada demorou demais. Atualize a lista.", "Joining took too long. Refresh the list."},
        {"Servidor mudou ou saiu da lista. Atualize.", "O servidor mudou ou saiu da lista. Atualize.", "The server changed or left the list. Refresh."},
        {"Entrando... reexecucao do script preparada.", "Entrando... reexecução do script preparada.", "Joining... script reload is ready."},
        {"Falha ao iniciar a entrada. Tente novamente.", "Falha ao iniciar a entrada. Tente novamente.", "Could not start joining. Try again."},
        {"Clique em Buscar para procurar servidores.", "Clique em Buscar para procurar servidores.", "Click Search to find servers."},
        {"Entrada recusada. Atualize e escolha outro servidor.", "Entrada recusada. Atualize e escolha outro servidor.", "Join rejected. Refresh and choose another server."},
        {"Steal: pronto", "Roubo: pronto", "Steal: ready"},
        {"Entregues: %d", "Entregues: %d", "Delivered: %d"},
        {"Steal: voltando rapido...", "Roubo: voltando rápido...", "Steal: returning quickly..."},
        {"Steal: relay na entrada...", "Roubo: transferência na entrada...", "Steal: entrance relay..."},
        {"Steal: resetando base...", "Roubo: retornando à base...", "Steal: resetting to base..."},
        {"Steal: %s (%s)", "Roubo: %s (%s)", "Steal: %s (%s)"},
        {"Steal: void reset (%s)", "Roubo: reiniciando posição (%s)", "Steal: void reset (%s)"},
        {"Steal: reset sem resposta; recuperando", "Roubo: reinício sem resposta; recuperando", "Steal: reset did not respond; recovering"},
        {"Steal: inventario cheio", "Roubo: inventário cheio", "Steal: inventory full"},
        {"Teste cancelado", "Teste cancelado", "Test cancelled"},
        {"Farm interrompido para Auto Steal", "Automação interrompida para o roubo automático", "Farm stopped for Auto Steal"},
        {"Steal: aguardando char", "Roubo: aguardando personagem", "Steal: waiting for character"},
        {"Steal: sem EggState", "Roubo: estado dos ovos indisponível", "Steal: egg state unavailable"},
        {"Steal: recuperando posicao", "Roubo: recuperando posição", "Steal: recovering position"},
        {"Steal: sem ovo >= %s/s", "Roubo: nenhum ovo com renda >= %s/s", "Steal: no egg earning >= %s/s"},
        {"Steal: sem ovo faltando", "Roubo: nenhum ovo faltando no índice", "Steal: no missing egg found"},
        {"Steal: sem ovos no corredor", "Roubo: nenhum ovo no corredor", "Steal: no eggs in the corridor"},
        {"Steal: erro - %s", "Roubo: erro - %s", "Steal: error - %s"},
        {"Desative o Farm para coletar manualmente", "Desative a automação para coletar manualmente", "Disable Auto Farm to collect manually"},
        {"Alvo invalido", "Alvo inválido", "Invalid target"},
        {"Aguarde ou cancele a coleta atual", "Aguarde ou cancele a coleta atual", "Wait for or cancel the current collection"},
        {"Ovo marcado para ficar no chao", "Ovo marcado para ficar no chão", "Egg marked to stay on the ground"},
        {"Esse ovo nao esta mais disponivel", "Esse ovo não está mais disponível", "This egg is no longer available"},
        {"Ovo fora do corredor suportado", "Ovo fora do corredor suportado", "Egg outside the supported corridor"},
        {"Aguardando personagem", "Aguardando personagem", "Waiting for character"},
        {"EggState indisponivel", "Estado dos ovos indisponível", "Egg state unavailable"},
        {"Entregue o ovo atual primeiro", "Entregue o ovo atual primeiro", "Deliver the current egg first"},
        {"Steal: alvo selecionado", "Roubo: alvo selecionado", "Steal: target selected"},
        {"Ovo entregue", "Ovo entregue", "Egg delivered"},
        {"Coleta nao concluida", "Coleta não concluída", "Collection incomplete"},
        {"Erro: %s", "Erro: %s", "Error: %s"},
        {"Steal: %s", "Roubo: %s", "Steal: %s"},
        {"Teste: %s", "Teste: %s", "Test: %s"},
        {"Ovo indisponivel ou fora do corredor", "Ovo indisponível ou fora do corredor", "Egg unavailable or outside the corridor"},
        {"Aguardando estado do ovo", "Aguardando estado do ovo", "Waiting for egg state"},
        {"Entregue o outro ovo primeiro", "Entregue o outro ovo primeiro", "Deliver the other egg first"},
        {"Confirmacao de entrega indisponivel", "Confirmação de entrega indisponível", "Delivery confirmation unavailable"},
        {"Farm ativo", "Automação ativa", "Auto Farm is active"},
        {"Falha ao iniciar teste", "Falha ao iniciar teste", "Could not start the test"},
        {"Falha ao iniciar confirmacao de entrega", "Falha ao iniciar confirmação de entrega", "Could not start delivery confirmation"},
        {"Teste: coleta persistente iniciada", "Teste: coleta persistente iniciada", "Test: persistent collection started"},
        {"iniciando", "iniciando", "starting"},
        {"personagem", "personagem", "character"},
        {"aguardando estado", "aguardando estado", "waiting for state"},
        {"entregando", "entregando", "delivering"},
        {"recuperando", "recuperando", "recovering"},
        {"pegando", "pegando", "picking up"},
        {"mochila cheia", "mochila cheia", "backpack full"},
        {"aguardando ovo", "aguardando ovo", "waiting for egg"},
        {"aguardando", "aguardando", "waiting"},
        {"Ovo carregado mudou", "O ovo carregado mudou", "The carried egg changed"},
        {"Teste encerrado", "Teste encerrado", "Test ended"},
        {"Erro durante teste", "Erro durante o teste", "Error during the test"},
        {"Acao cancelada", "Ação cancelada", "Action cancelled"},
        {"Ovo carregado nao confirmado", "Ovo carregado não confirmado", "Carried egg not confirmed"},
        {"Personagem indisponivel", "Personagem indisponível", "Character unavailable"},
        {"Ponto de drop indisponivel", "Ponto para soltar indisponível", "Drop point unavailable"},
        {"Retorno para o drop interrompido", "Retorno para soltar interrompido", "Return to drop point interrupted"},
        {"Ponto de drop inacessivel", "Ponto para soltar inacessível", "Drop point unreachable"},
        {"Ovo nao esta mais sendo carregado", "O ovo não está mais sendo carregado", "The egg is no longer being carried"},
        {"Servidor nao confirmou o pedido de drop", "O servidor não confirmou o pedido para soltar", "The server did not confirm the drop request"},
        {"Ovo foi recolhido antes da confirmacao", "O ovo foi recolhido antes da confirmação", "The egg was collected before confirmation"},
        {"Ovo deixado no chao", "Ovo deixado no chão", "Egg left on the ground"},
        {"Drop sem confirmacao; ovo continua ignorado", "Sem confirmação ao soltar; ovo continua ignorado", "Drop not confirmed; egg remains ignored"},
        {"Script encerrado", "Script encerrado", "Script unloaded"},
        {"Aguarde ou cancele a acao atual", "Aguarde ou cancele a ação atual", "Wait for or cancel the current action"},
        {"Funcao de drop indisponivel", "Função de soltar indisponível", "Drop function unavailable"},
        {"Estado do ovo indisponivel", "Estado do ovo indisponível", "Egg state unavailable"},
        {"Solte ou entregue o ovo atual primeiro", "Solte ou entregue o ovo atual primeiro", "Drop or deliver the current egg first"},
        {"Nenhum ovo disponivel para esta prioridade", "Nenhum ovo disponível para esta prioridade", "No egg available for this priority"},
        {"Ovo ja marcado para ficar no chao", "Ovo já marcado para ficar no chão", "Egg already marked to stay on the ground"},
        {"Pegando e levando ao ponto de drop", "Pegando e levando ao ponto para soltar", "Picking up and taking to the drop point"},
        {"Ovo nao esta mais disponivel", "O ovo não está mais disponível", "The egg is no longer available"},
        {"Nao foi possivel pegar o ovo", "Não foi possível pegar o ovo", "Could not pick up the egg"},
        {"Acao nao concluida", "Ação não concluída", "Action incomplete"},
        {"Erro ao pegar e dropar", "Erro ao pegar e soltar", "Error picking up and dropping"},
        {"%d categorias", "%d categorias", "%d categories"},
        {"%s  (R%d | %d ovos)", "%s  (R%d | %d ovos)", "%s  (R%d | %d eggs)"},
        {"%s  (R%d)", "%s  (R%d)", "%s  (R%d)"},
        {"[NOVO]", "[NOVO]", "[NEW]"},
        {"[ALVO]", "[ALVO]", "[TARGET]"},
        {"Boost: ativo (%d)", "Otimização: ativa (%d)", "Boost: active (%d)"},
        {"Boost: desligado", "Otimização: desligada", "Boost: off"},
        {"Anti-AFK: ativo", "Anti-inatividade: ativo", "Anti-AFK: active"},
        {"Anti-AFK: desligado", "Anti-inatividade: desligado", "Anti-AFK: off"},
        {"Pulsos: %d | Bloq: %d", "Pulsos: %d | Bloqueios: %d", "Pulses: %d | Blocked: %d"},
        {"Eventos: pena (%d)", "Eventos: penas (%d)", "Events: feathers (%d)"},
        {"Eventos: drops (%d)", "Eventos: itens (%d)", "Events: drops (%d)"},
        {"Eventos: estrela caindo", "Eventos: estrela caindo", "Events: star falling"},
        {"Eventos: pegando estrela", "Eventos: pegando estrela", "Events: collecting star"},
        {"Eventos: borboleta (%d)", "Eventos: borboletas (%d)", "Events: butterflies (%d)"},
        {"Eventos: ativo (%d)", "Eventos: ativo (%d)", "Events: active (%d)"},
        {"Eventos: desligado", "Eventos: desligado", "Events: off"},
        {"Eventos: estrela (%d)", "Eventos: estrelas (%d)", "Events: stars (%d)"},
        {"Pesca: desligado", "Pesca: desligada", "Fishing: off"},
        {"Pesca: iniciando (%d)", "Pesca: iniciando (%d)", "Fishing: starting (%d)"},
        {"Pesca: pausa (steal)", "Pesca: pausada durante o roubo", "Fishing: paused for Steal"},
        {"Pesca: remotes indisponiveis", "Pesca: comunicação indisponível", "Fishing: communication unavailable"},
        {"Pesca: fechada no servidor", "Pesca: fechada no servidor", "Fishing: closed on this server"},
        {"Pesca: va a dimensao", "Pesca: vá à dimensão", "Fishing: go to the dimension"},
        {"Pesca: velocidade baixa", "Pesca: velocidade baixa", "Fishing: speed too low"},
        {"Pesca: aguardando boneco", "Pesca: aguardando personagem", "Fishing: waiting for character"},
        {"Pesca: sem vara na mochila", "Pesca: nenhuma vara na mochila", "Fishing: no rod in backpack"},
        {"Pesca: aproxime da agua", "Pesca: aproxime-se da água", "Fishing: move closer to the water"},
        {"Pesca: carregando (%d)", "Pesca: carregando (%d)", "Fishing: charging (%d)"},
        {"Pesca: %s", "Pesca: %s", "Fishing: %s"},
        {"Pesca: nada (%d)", "Pesca: nenhuma captura (%d)", "Fishing: no catch (%d)"},
        {"Pesca: esperando (%d)", "Pesca: esperando (%d)", "Fishing: waiting (%d)"},
        {"Pesca: puxando (%d)", "Pesca: recolhendo (%d)", "Fishing: reeling (%d)"},
        {"Pesca: %d | %s", "Pesca: %d | %s", "Fishing: %d | %s"},
        {"Pesca: mochila cheia", "Pesca: mochila cheia", "Fishing: backpack full"},
        {"Pesca: escapou (%d)", "Pesca: escapou (%d)", "Fishing: escaped (%d)"},
        {"falhou", "falhou", "failed"},
        {"ok", "ok", "ok"},
        {"delivery failed", "a entrega falhou", "delivery failed"},
        {"inventory is full", "inventário cheio", "inventory is full"},
        {"skip growth", "pular crescimento", "skip growth"},
        {"pular crescimento", "pular crescimento", "skip growth"},
        {"Plantar (%d)", "Plantar (%d)", "Plant (%d)"},
        {"Plantio cancelado", "Plantio cancelado", "Planting cancelled"},
        {"Modulos de plantio indisponiveis", "Módulos de plantio indisponíveis", "Planting modules unavailable"},
        {"Base nao encontrada", "Base não encontrada", "Base not found"},
        {"Nenhum ovo no inventario", "Nenhum ovo no inventário", "No eggs in inventory"},
        {"Parar (%d/%d)", "Parar (%d/%d)", "Stop (%d/%d)"},
        {"Plantando %d/%d...", "Plantando %d/%d...", "Planting %d/%d..."},
        {"sem espaco na base", "sem espaço na base", "no space at the base"},
        {"limite da base atingido", "limite da base atingido", "base limit reached"},
        {"Plantados: %d (%s)", "Plantados: %d (%s)", "Planted: %d (%s)"},
        {"Plantados: %d/%d", "Plantados: %d/%d", "Planted: %d/%d"},
        {"Entregues: %d  |  No lote: %d", "Entregues: %d  |  No lote: %d", "Delivered: %d  |  In batch: %d"},
        {"1 selecionada", "1 selecionada", "1 selected"},
        {"%d selecionadas", "%d selecionadas", "%d selected"},
        {"acao da esteira indisponivel", "ação da esteira indisponível", "treadmill action unavailable"},
        {"aguardando servidor", "aguardando servidor", "waiting for server"},
        {"Saindo da esteira", "Saindo da esteira", "Leaving the treadmill"},
        {"Mochila cheia; treinando na esteira", "Mochila cheia; treinando na esteira", "Backpack full; training on the treadmill"},
        {"Treinando na esteira", "Treinando na esteira", "Training on the treadmill"},
        {"Aguardando a esteira da sua base", "Aguardando a esteira da sua base", "Waiting for your base treadmill"},
        {"Voltando para a esteira", "Voltando para a esteira", "Returning to the treadmill"},
        {"aguardando liberacao", "aguardando liberação", "waiting for access"},
        {"aguardando confirmacao", "aguardando confirmação", "waiting for confirmation"},
        {"Esteira: %s", "Esteira: %s", "Treadmill: %s"},
        {"Coletando ovo: %s", "Coletando ovo: %s", "Collecting egg: %s"},
        {"ovo indisponivel", "ovo indisponível", "egg unavailable"},
        {"nova tentativa depois", "tentar novamente depois", "retry later"},
        {"coleta interrompida", "coleta interrompida", "collection interrupted"},
        {"cancelado", "cancelado", "cancelled"},
        {"ocupado", "ocupado", "busy"},
        {"Farm desativado", "Automação desativada", "Auto Farm disabled"},
        {"Iniciando Farm", "Iniciando automação", "Starting Auto Farm"},
        {"Aguardando os sistemas do jogo", "Aguardando os sistemas do jogo", "Waiting for game systems"},
        {"Aguardando estado dos ovos", "Aguardando estado dos ovos", "Waiting for egg state"},
        {"Aguardando identificacao do ovo", "Aguardando identificação do ovo", "Waiting for egg identification"},
        {"Aguardando saida da esteira", "Aguardando saída da esteira", "Waiting to leave the treadmill"},
        {"Farm cancelado", "Automação cancelada", "Auto Farm cancelled"},
        {"Farm: erro; ative novamente", "Automação: erro; ative novamente", "Auto Farm: error; enable it again"},
        {"Coletando: %s", "Coletando: %s", "Collecting: %s"},
        {"Coleta interrompida por outra opcao", "Coleta interrompida por outra opção", "Collection interrupted by another option"},
        {"%s (indisponivel)", "%s (indisponível)", "%s (unavailable)"},
        {"Coleta em andamento", "Coleta em andamento", "Collection in progress"},
        {"Iniciando...", "Iniciando...", "Starting..."},
        {"%s  |  %.0f studs", "%s  |  %.0f unidades", "%s  |  %.0f studs"},
        {"Aguarde a coleta atual", "Aguarde a coleta atual", "Wait for the current collection"},
        {"Ovo indisponivel", "Ovo indisponível", "Egg unavailable"},
        {"Ovo selecionado; pressione iniciar coleta", "Ovo selecionado; pressione iniciar coleta", "Egg selected; press Start collection"},
        {"Acao indisponivel", "Ação indisponível", "Action unavailable"},
        {"Selecione um ovo primeiro", "Selecione um ovo primeiro", "Select an egg first"},
        {"Desative o Farm para iniciar", "Desative a automação para iniciar", "Disable Auto Farm to start"},
        {"Tentando ate confirmar a entrega", "Tentando até confirmar a entrega", "Retrying until delivery is confirmed"},
        {"Coleta encerrada", "Coleta encerrada", "Collection ended"},
        {"Coleta cancelada", "Coleta cancelada", "Collection cancelled"},
        {"Coletando o ovo selecionado...", "Coletando o ovo selecionado...", "Collecting the selected egg..."},
        {"%d Pets", "%d Mascotes", "%d Pets"},
        {"Nenhum pet com $1B/s ou mais", "Nenhum mascote com $1B/s ou mais", "No pet earning $1B/s or more"},
        {"Nenhum ovo disponivel", "Nenhum ovo disponível", "No egg available"},
        {"Farm interrompido por outra opcao", "Automação interrompida por outra opção", "Auto Farm interrupted by another option"},
        {"FPS: --", "FPS: --", "FPS: --"},
        {"FPS: %d", "FPS: %d", "FPS: %d"},
        {"Traps neutras: %d", "Armadilhas neutralizadas: %d", "Traps neutralized: %d"},
        {"Bypass AC: ativo", "Proteção de movimento: ativa", "Movement protection: active"},
        {"Bypass AC: pronto", "Proteção de movimento: pronta", "Movement protection: ready"},
        {"Bypass AC: indisponivel", "Proteção de movimento: indisponível", "Movement protection: unavailable"},
        {"Alvos no mapa: %d/%d", "Alvos no mapa: %d/%d", "Targets on map: %d/%d"},
        {"Achado: %s (R%d)", "Encontrado: %s (R%d)", "Found: %s (R%d)"},
        {"Alvo: nenhum aqui", "Alvo: nenhum aqui", "Target: none here"},
        {"Faltam Indice: %d/%d", "Faltam no índice: %d/%d", "Missing from index: %d/%d"},
        {"Falta: %s (R%d)", "Falta: %s (R%d)", "Missing: %s (R%d)"},
        {"Indice: completo aqui", "Índice: completo aqui", "Index: complete here"},
        {"Ovos livres: %d", "Ovos livres: %d", "Available eggs: %d"},
        {"Melhor: %s (R%d)", "Melhor: %s (R%d)", "Best: %s (R%d)"},
        {"Melhor: --", "Melhor: --", "Best: --"},
        {"WalkSpeed: --", "Velocidade: --", "Walk speed: --"},
        {"WalkSpeed: %.1f", "Velocidade: %.1f", "Walk speed: %.1f"},
        {"Auto Steal: entregando (%.0f)", "Roubo automático: entregando (%.0f)", "Auto Steal: delivering (%.0f)"},
        {"Ovo: %s", "Ovo: %s", "Egg: %s"},
        {"Ovo: livre", "Ovo: livre", "Egg: none"},
        {"carregando", "carregando", "carrying"},
        {"Farm encerrado", "Automação encerrada", "Auto Farm ended"},
        {"Erro na acao. Tente novamente.", "Erro na ação. Tente novamente.", "Action failed. Try again."},
        {"Pets", "Mascotes", "Pets"},
        {"PETS", "MASCOTES", "PETS"},
        {"Steal Pets", "Roubar mascotes", "Steal Pets"},
        {"ativo", "ativo", "active"},
        {"desligado", "desligado", "off"},
        {"pronto", "pronto", "ready"},
        {"indisponivel", "indisponível", "unavailable"},
    }
    local function escapePattern(value)
        return (value:gsub("([%^%$%(%)%%%.%[%]%*%+%-%?])","%%%1"))
    end
    local function compileTemplate(value)
        local pattern,offset,kinds,prefix = {},1,{},nil
        while true do
            local first,last,kind = value:find("%%[%d%.%-%+]*([sdf])",offset)
            if not first then table.insert(pattern,escapePattern(value:sub(offset))) break end
            local literal = value:sub(offset,first-1)
            if prefix == nil then prefix = literal end
            table.insert(pattern,escapePattern(literal))
            table.insert(pattern,kind == "s" and "(.-)" or "([%d%+%-%.,]+)")
            table.insert(kinds,kind)
            offset = last+1
        end
        if #kinds == 0 then return nil end
        return "^"..table.concat(pattern).."$",kinds,prefix or ""
    end
    local seenTemplates = {}
    for _,entry in ipairs(entries) do i18n.aliases[entry[1]] = entry end
    for _,entry in ipairs(entries) do
        for index=1,3 do
            local alias = entry[index]
            if not i18n.aliases[alias] then i18n.aliases[alias] = entry end
            local pattern,kinds,prefix = compileTemplate(alias)
            if pattern and not seenTemplates[alias] then
                seenTemplates[alias] = true
                table.insert(i18n.templates,{pattern=pattern,kinds=kinds,prefix=prefix,entry=entry,
                    score=#alias:gsub("%%[%d%.%-%+]*[sdf]","")})
            end
        end
    end
    table.sort(i18n.templates,function(a,b) return a.score > b.score end)

    local function renderTemplate(format,captures,kinds,language,depth)
        local offset,index,parts = 1,0,{}
        while true do
            local first,last = format:find("%%[%d%.%-%+]*[sdf]",offset)
            if not first then table.insert(parts,format:sub(offset)) break end
            index += 1
            table.insert(parts,format:sub(offset,first-1))
            local value = captures[index] or ""
            table.insert(parts,kinds[index] == "s" and i18n.translate(value,language,depth+1) or value)
            offset = last+1
        end
        return table.concat(parts)
    end
    local function translateUncached(value,language,depth)
        local entry = i18n.aliases[value]
        if entry then return entry[language == "EN" and 3 or 2] end
        if value:find("stack traceback",1,true) or value:find("attempt to ",1,true) or value:match(":%d+:") then
            return i18n.translate("Erro na acao. Tente novamente.",language,depth+1)
        end
        for _,template in ipairs(i18n.templates) do
            if template.prefix == "" or value:sub(1,#template.prefix) == template.prefix then
                local captures = table.pack(value:match(template.pattern))
                if captures[1] ~= nil then
                    return renderTemplate(template.entry[language == "EN" and 3 or 2],captures,template.kinds,language,depth)
                end
            end
        end
        local leading,center,trailing = value:match("^(%s*)(.-)(%s*)$")
        if center and center ~= value then return leading..i18n.translate(center,language,depth+1)..trailing end
        local label,arrow = value:match("^(.-)(  [v%^])$")
        if label then return i18n.translate(label,language,depth+1)..arrow end
        local checkbox,rest = value:match("^(%[[ x]%] )(.+)$")
        if checkbox then return checkbox..i18n.translate(rest,language,depth+1) end
        local tag,remainder = value:match("^%[(.-)%](.*)$")
        if tag and (i18n.aliases[tag] or i18n.aliases["["..tag.."]"]) then
            local translatedTag = i18n.aliases[tag] and ("["..i18n.translate(tag,language,depth+1).."]")
                or i18n.translate("["..tag.."]",language,depth+1)
            return translatedTag..i18n.translate(remainder,language,depth+1)
        end
        if value:find("\n",1,true) then
            local lines = {}
            for line in (value.."\n"):gmatch("(.-)\n") do table.insert(lines,i18n.translate(line,language,depth+1)) end
            return table.concat(lines,"\n")
        end
        for _,separator in ipairs({" | ",", "}) do
            local first,last = value:find(separator,1,true)
            if first then
                local parts,offset = {},1
                while first do
                    table.insert(parts,i18n.translate(value:sub(offset,first-1),language,depth+1))
                    offset = last+1
                    first,last = value:find(separator,offset,true)
                end
                table.insert(parts,i18n.translate(value:sub(offset),language,depth+1))
                return table.concat(parts,separator)
            end
        end
        return value
    end
    function i18n.translate(value,language,depth)
        value = tostring(value or "")
        language = language == "EN" and "EN" or (language == "PT" and "PT" or i18n.language)
        depth = depth or 0
        if depth > 10 or value == "" then return value end
        local cache = i18n.cache[language]
        if cache[value] ~= nil then return cache[value] end
        local translated = translateUncached(value,language,depth)
        if i18n.cacheCount[language] >= 1024 then table.clear(cache) i18n.cacheCount[language] = 0 end
        if cache[value] == nil then i18n.cacheCount[language] += 1 end
        cache[value] = translated
        return translated
    end
    local accents = {
        ["á"]="a",["à"]="a",["â"]="a",["ã"]="a",["ä"]="a",["Á"]="a",["À"]="a",["Â"]="a",["Ã"]="a",["Ä"]="a",
        ["é"]="e",["ê"]="e",["è"]="e",["ë"]="e",["É"]="e",["Ê"]="e",["È"]="e",["Ë"]="e",
        ["í"]="i",["ì"]="i",["î"]="i",["Í"]="i",["Ì"]="i",["Î"]="i",
        ["ó"]="o",["ô"]="o",["õ"]="o",["ö"]="o",["Ó"]="o",["Ô"]="o",["Õ"]="o",["Ö"]="o",
        ["ú"]="u",["ü"]="u",["Ú"]="u",["Ü"]="u",["ç"]="c",["Ç"]="c",
    }
    local function normalize(value)
        value = tostring(value or ""):lower()
        for character,replacement in pairs(accents) do value = value:gsub(character,replacement) end
        return value
    end
    function i18n.matches(value,query)
        query = normalize(query)
        return query == "" or normalize(value):find(query,1,true) ~= nil
            or normalize(i18n.translate(value,"PT")):find(query,1,true) ~= nil
            or normalize(i18n.translate(value,"EN")):find(query,1,true) ~= nil
    end
    local function paint(object,property,record)
        record.rendered = i18n.translate(record.source)
        if object[property] ~= record.rendered then object[property] = record.rendered end
    end
    function i18n.unbind(object)
        local properties = i18n.bindings[object]
        if not properties then return end
        i18n.bindings[object] = nil
        for _,record in pairs(properties) do
            if record.link then pcall(function() record.link:Disconnect() end) end
        end
    end
    function i18n.watchNode(object)
        if i18n.closed or i18n.bindings[object] then return end
        local property
        if object:IsA("TextLabel") or object:IsA("TextButton") then property = "Text"
        elseif object:IsA("TextBox") then property = "PlaceholderText"
        else return end
        local record = {source=object[property]}
        local properties = {[property]=record}
        i18n.bindings[object] = properties
        object.AutoLocalize = false
        record.link = object:GetPropertyChangedSignal(property):Connect(function()
            if i18n.closed or i18n.bindings[object] ~= properties then return end
            local value = object[property]
            if value == record.rendered then return end
            record.source = value
            paint(object,property,record)
        end)
        properties.destroy = {link=object.Destroying:Connect(function() i18n.unbind(object) end)}
        paint(object,property,record)
    end
    function i18n.unwatchRoot(root)
        local links = i18n.roots[root]
        if not links then return end
        i18n.roots[root] = nil
        for _,link in ipairs(links) do pcall(function() link:Disconnect() end) end
    end
    function i18n.watchRoot(root)
        if i18n.closed or i18n.roots[root] then return end
        i18n.watchNode(root)
        local links = {}
        i18n.roots[root] = links
        table.insert(links,root.DescendantAdded:Connect(i18n.watchNode))
        table.insert(links,root.Destroying:Connect(function() i18n.unwatchRoot(root) end))
        for _,object in ipairs(root:GetDescendants()) do i18n.watchNode(object) end
    end
    function i18n.setLanguage(language)
        if i18n.closed or (language ~= "PT" and language ~= "EN") then return false end
        i18n.language,env.CpioaLanguage = language,language
        for object,properties in pairs(i18n.bindings) do
            for property,record in pairs(properties) do
                if property ~= "destroy" then
                    pcall(function()
                        local current = object[property]
                        if current ~= record.rendered then record.source = current end
                        paint(object,property,record)
                    end)
                end
            end
        end
        if i18n.control then i18n.control:SetAttribute("CurrentLanguage",language) end
        if i18n.gui then i18n.gui:SetAttribute("Language",language) end
        return true
    end
    function i18n.cleanup()
        if i18n.closed then return end
        i18n.closed = true
        local roots = {}
        for root in pairs(i18n.roots) do table.insert(roots,root) end
        for _,root in ipairs(roots) do i18n.unwatchRoot(root) end
        local objects = {}
        for object in pairs(i18n.bindings) do table.insert(objects,object) end
        for _,object in ipairs(objects) do i18n.unbind(object) end
        i18n.control,i18n.gui = nil,nil
    end
    env.CpioaLanguage = i18n.language
end

local function create(className, properties, parent)
	local instance = Instance.new(className)
	for property, value in pairs(properties) do
		instance[property] = value
	end
	instance.Parent = parent
    i18n.watchNode(instance)
	return instance
end

local function corner(parent, radius)
	create("UICorner", { CornerRadius = UDim.new(0, radius) }, parent)
end

local function stroke(parent, transparency)
	return create("UIStroke", {
		Color = Color3.fromRGB(225, 235, 255),
		Transparency = transparency,
		Thickness = 1,
		ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
	}, parent)
end

local function gradient(parent, first, last)
	create("UIGradient", {
		Color = ColorSequence.new(first, last),
		Rotation = 120,
	}, parent)
end

local function text(parent, name, content, x, y, width, height, size, color)
	return create("TextLabel", {
		Name = name,
		Text = content,
		Position = UDim2.fromOffset(x, y),
		Size = UDim2.fromOffset(width, height),
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		Font = Enum.Font.GothamBold,
		TextSize = size,
		TextColor3 = color or Color3.fromRGB(231, 234, 240),
		TextXAlignment = Enum.TextXAlignment.Left,
	}, parent)
end

local function button(parent, name, content, x, y, width, height)
	return create("TextButton", {
		Name = name,
		Text = content,
		Position = UDim2.fromOffset(x, y),
		Size = UDim2.fromOffset(width, height),
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		Font = Enum.Font.GothamBold,
		TextSize = 16,
		TextColor3 = Color3.fromRGB(190, 202, 217),
		AutoButtonColor = false,
		Selectable = true,
	}, parent)
end

local gui = create("ScreenGui", {
	Name = "CPIOA",
	ResetOnSpawn = false,
	IgnoreGuiInset = true,
	ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
	DisplayOrder = 20,
}, playerGui)
pcall(function()
	gui.ScreenInsets = Enum.ScreenInsets.None
end)
i18n.gui = gui
gui:SetAttribute("Language",i18n.language)
i18n.watchRoot(gui)

local panel = create("Frame", {
	Name = "Panel",
	AnchorPoint = Vector2.new(0.5, 0.5),
	Position = UDim2.fromScale(0.5, 0.5),
	Size = UDim2.fromOffset(640, 427),
	BackgroundColor3 = Color3.fromRGB(41, 48, 60),
	BackgroundTransparency = 0.16,
	BorderSizePixel = 0,
	ClipsDescendants = true,
	Active = true,
	ZIndex = 10,
}, gui)
corner(panel, 12)
stroke(panel, 0.72)
gradient(panel, Color3.fromRGB(61, 69, 83), Color3.fromRGB(12, 17, 24))
local scale = create("UIScale", { Scale = 1 }, panel)

create("Frame", {
	Name = "TopReflection",
	Position = UDim2.new(0, 12, 0, 1),
	Size = UDim2.new(1, -24, 0, 1),
	BorderSizePixel = 0,
	BackgroundColor3 = Color3.new(1, 1, 1),
	BackgroundTransparency = 0.87,
}, panel)
create("Frame", {
	Name = "SidebarDivider",
	Position = UDim2.fromOffset(178, 0),
	Size = UDim2.new(0, 1, 1, 0),
	BorderSizePixel = 0,
	BackgroundColor3 = Color3.fromRGB(225, 235, 255),
	BackgroundTransparency = 0.9,
}, panel)

local brandBar = create("Frame", {
	Name = "BrandBar",
	Position = UDim2.fromOffset(0, 0),
	Size = UDim2.fromOffset(178, 56),
	BackgroundTransparency = 1,
	Active = true,
}, panel)
local brand = text(panel, "Brand", "CPIOA", 19, 19, 150, 21, 15)
brand.Font = Enum.Font.GothamBlack

local main = button(panel, "Main", "", 9, 57, 160, 40)
main.TextSize = 12
main.TextXAlignment = Enum.TextXAlignment.Left
main.BackgroundTransparency = 0.88
main.BackgroundColor3 = Color3.fromRGB(219, 234, 255)
local mainLabel = text(main, "Label", "Main", 42, 0, 110, 40, 12)
corner(main, 6)
local mainStroke = stroke(main, 0.92)
local indicator = create("Frame", {
	Position = UDim2.fromOffset(0, 9),
	Size = UDim2.fromOffset(2, 22),
	BackgroundColor3 = Color3.fromRGB(203, 221, 235),
	BorderSizePixel = 0,
}, main)
corner(indicator, 2)
local mainIconParts = {}
local points = {
	Vector2.new(22, 11),
	Vector2.new(15, 21),
	Vector2.new(21, 21),
	Vector2.new(20, 30),
	Vector2.new(29, 17),
	Vector2.new(22, 17),
	Vector2.new(22, 11),
}
for index = 1, #points - 1 do
	local a, b = points[index], points[index + 1]
	local delta = b - a
	table.insert(mainIconParts, create("Frame", {
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromOffset((a.X + b.X) / 2, (a.Y + b.Y) / 2),
		Size = UDim2.fromOffset(delta.Magnitude, 1.5),
		Rotation = math.deg(math.atan2(delta.Y, delta.X)),
		BorderSizePixel = 0,
		BackgroundColor3 = Color3.fromRGB(220, 232, 245),
	}, main))
end

local eggsTab = button(panel, "Ovos", "", 9, 105, 160, 40)
eggsTab.TextSize = 12
eggsTab.TextXAlignment = Enum.TextXAlignment.Left
eggsTab.BackgroundTransparency = 1
eggsTab.BackgroundColor3 = Color3.fromRGB(219, 234, 255)
local eggsLabel = text(eggsTab, "Label", "Ovos", 42, 0, 110, 40, 12, Color3.fromRGB(161, 170, 184))
corner(eggsTab, 6)
local eggsStroke = stroke(eggsTab, 1)
local eggsIndicator = create("Frame", {
	Position = UDim2.fromOffset(0, 9),
	Size = UDim2.fromOffset(2, 22),
	BackgroundColor3 = Color3.fromRGB(203, 221, 235),
	BorderSizePixel = 0,
	Visible = false,
}, eggsTab)
corner(eggsIndicator, 2)
local eggsIconOuter = create("Frame", {
	Position = UDim2.fromOffset(16, 12),
	Size = UDim2.fromOffset(12, 16),
	BackgroundTransparency = 1,
	BorderSizePixel = 0,
}, eggsTab)
corner(eggsIconOuter, 8)
local eggsIconStroke = create("UIStroke", {
	Color = Color3.fromRGB(161, 170, 184),
	Thickness = 1.6,
	ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
}, eggsIconOuter)
local eggsIconDot = create("Frame", {
	Position = UDim2.fromOffset(20, 21),
	Size = UDim2.fromOffset(4, 4),
	BackgroundColor3 = Color3.fromRGB(161, 170, 184),
	BorderSizePixel = 0,
}, eggsTab)
corner(eggsIconDot, 4)

local misc = button(panel, "Misc", "", 9, 153, 160, 40)
misc.TextSize = 12
misc.TextXAlignment = Enum.TextXAlignment.Left
misc.BackgroundTransparency = 1
misc.BackgroundColor3 = Color3.fromRGB(219, 234, 255)
local miscLabel = text(misc, "Label", "Misc", 42, 0, 110, 40, 12, Color3.fromRGB(161, 170, 184))
corner(misc, 6)
local miscStroke = stroke(misc, 1)
local miscIndicator = create("Frame", {
	Position = UDim2.fromOffset(0, 9),
	Size = UDim2.fromOffset(2, 22),
	BackgroundColor3 = Color3.fromRGB(203, 221, 235),
	BorderSizePixel = 0,
	Visible = false,
}, misc)
corner(miscIndicator, 2)
local miscIconParts = {}
for _, pos in ipairs({ Vector2.new(15, 13), Vector2.new(23, 13), Vector2.new(15, 21), Vector2.new(23, 21) }) do
	local cell = create("Frame", {
		Position = UDim2.fromOffset(pos.X, pos.Y),
		Size = UDim2.fromOffset(6, 6),
		BorderSizePixel = 0,
		BackgroundColor3 = Color3.fromRGB(161, 170, 184),
	}, misc)
	corner(cell, 2)
	table.insert(miscIconParts, cell)
end

local configTab = button(panel, "Config", "", 9, 201, 160, 40)
configTab.TextSize = 12
configTab.TextXAlignment = Enum.TextXAlignment.Left
configTab.BackgroundTransparency = 1
configTab.BackgroundColor3 = Color3.fromRGB(219, 234, 255)
local configLabel = text(configTab, "Label", "Config", 42, 0, 110, 40, 12, Color3.fromRGB(161, 170, 184))
corner(configTab, 6)
local configStroke = stroke(configTab, 1)
local configIndicator = create("Frame", {
	Position = UDim2.fromOffset(0, 9),
	Size = UDim2.fromOffset(2, 22),
	BackgroundColor3 = Color3.fromRGB(203, 221, 235),
	BorderSizePixel = 0,
	Visible = false,
}, configTab)
corner(configIndicator, 2)
local configIconParts = {}
for _, bar in ipairs({
	{ y = 14, knobX = 18 },
	{ y = 20, knobX = 24 },
	{ y = 26, knobX = 16 },
}) do
	local line = create("Frame", {
		Position = UDim2.fromOffset(14, bar.y),
		Size = UDim2.fromOffset(16, 2),
		BorderSizePixel = 0,
		BackgroundColor3 = Color3.fromRGB(161, 170, 184),
	}, configTab)
	corner(line, 1)
	table.insert(configIconParts, line)
	local dot = create("Frame", {
		Position = UDim2.fromOffset(bar.knobX, bar.y - 2),
		Size = UDim2.fromOffset(4, 6),
		BorderSizePixel = 0,
		BackgroundColor3 = Color3.fromRGB(161, 170, 184),
	}, configTab)
	corner(dot, 2)
	table.insert(configIconParts, dot)
end

local header = create("Frame", {
	Name = "Header",
	Position = UDim2.fromOffset(179, 0),
	Size = UDim2.fromOffset(461, 56),
	BackgroundTransparency = 1,
	Active = true,
}, panel)
local heading = text(header, "Title", "Main", 21, 0, 250, 56, 13)
heading.Font = Enum.Font.GothamBlack
create("Frame", {
	Position = UDim2.new(0, 0, 1, -1),
	Size = UDim2.new(1, 0, 0, 1),
	BackgroundColor3 = Color3.fromRGB(225, 235, 255),
	BackgroundTransparency = 0.92,
	BorderSizePixel = 0,
}, header)
local minimize = button(header, "Minimize", "-", 375, 14, 24, 28)
local close = button(header, "Close", "×", 409, 14, 24, 28)
i18n.control = button(header,"LanguageToggle","PT/EN",298,14,66,28)
i18n.control.TextSize = 11
i18n.control.BackgroundColor3 = Color3.fromRGB(22,30,42)
i18n.control.BackgroundTransparency = 0.28
i18n.control.TextColor3 = Color3.fromRGB(222,234,246)
i18n.control:SetAttribute("CurrentLanguage",i18n.language)
corner(i18n.control,7)
stroke(i18n.control,0.82)

local content = create("Frame", {
	Name = "Settings",
	Position = UDim2.fromOffset(200, 68),
	Size = UDim2.fromOffset(418, 348),
	BackgroundTransparency = 1,
}, panel)

local eggsContent = create("Frame", {
	Name = "EggsSettings",
	Position = UDim2.fromOffset(200, 68),
	Size = UDim2.fromOffset(418, 348),
	BackgroundTransparency = 1,
	Visible = false,
}, panel)

local miscContent = create("Frame", {
	Name = "MiscSettings",
	Position = UDim2.fromOffset(200, 68),
	Size = UDim2.fromOffset(418, 348),
	BackgroundTransparency = 1,
	Visible = false,
}, panel)

local configContent = create("Frame", {
	Name = "ConfigSettings",
	Position = UDim2.fromOffset(200, 68),
	Size = UDim2.fromOffset(418, 348),
	BackgroundTransparency = 1,
	Visible = false,
}, panel)

local connections = {}
table.insert(connections,i18n.control.Activated:Connect(function()
    i18n.setLanguage(i18n.language == "PT" and "EN" or "PT")
end))

local troll = {active=false,generation=0,moving=false,links={},skipUntil={}}

local missions = {
    modules = {}, rows = {}, generation = 0, nextRefresh = 0,
    definitions = {
        {id="bounty", title="Auto Cacadas Completo", reward="Recompensas: circuitos, nucleos e cacadas", description="Localiza, escava, enfrenta o alvo, resolve desafios extras, coleta premios e entrega. Usa o cartao disponivel nos cofres."},
        {id="lab", title="Laboratorio abandonado", reward="Recompensa: Cryo Drill", description="Entra no laboratorio, investiga o robo, resolve o codigo e pega a broca."},
        {id="echo", title="Cachorro Echo", reward="Recompensas: Haunted Rod + Train Pass", description="Encontra os quatro objetos, acompanha Echo e completa a perseguicao."},
        {id="wisp", title="Companheiro Wisp", reward="Recompensa: acesso a arvore encantada", description="Coleta ovos, prepara a fusao e devolve o Wisp. A fusao consome 3 mascotes iguais, sem favorito e fora de uso."},
        {id="dragon", title="Resgatar dragao", reward="Recompensa: dragao da missao inicial", description="Executa as etapas e resgata as recompensas quando a missao estiver disponivel."},
    },
}

do
    missions.tab = button(panel,"Missions","",9,201,160,40)
    missions.tab.BackgroundTransparency = 1
    missions.tab.BackgroundColor3 = Color3.fromRGB(219,234,255)
    corner(missions.tab,6)
    missions.tabStroke = stroke(missions.tab,1)
    missions.tabLabel = text(missions.tab,"Label","Missoes",42,0,110,40,12,Color3.fromRGB(161,170,184))
    missions.tabIcon = text(missions.tab,"Icon","M",15,0,22,40,15,Color3.fromRGB(161,170,184))
    missions.tabIcon.TextXAlignment = Enum.TextXAlignment.Center
    missions.indicator = create("Frame",{
        Position=UDim2.fromOffset(0,9), Size=UDim2.fromOffset(2,22),
        BackgroundColor3=Color3.fromRGB(203,221,235), BorderSizePixel=0, Visible=false,
    },missions.tab)
    corner(missions.indicator,2)
    missions.page = create("Frame",{
        Name="MissionsSettings", Position=UDim2.fromOffset(200,68),
        Size=UDim2.fromOffset(418,348), BackgroundTransparency=1, Visible=false,
    },panel)
    text(missions.page,"Title","MISSOES AUTOMATICAS",0,0,418,22,12)
    local note = text(missions.page,"Note","Ative uma missao por vez. O progresso e salvo pelo jogo.",0,25,418,32,11,Color3.fromRGB(161,170,184))
    note.TextWrapped = true
    missions.list = create("ScrollingFrame",{
        Name="MissionList", Position=UDim2.fromOffset(0,63), Size=UDim2.fromOffset(418,285),
        BackgroundTransparency=1, BorderSizePixel=0, ScrollBarThickness=3,
        ScrollBarImageColor3=Color3.fromRGB(128,151,170),
        CanvasSize=UDim2.fromOffset(0,0), AutomaticCanvasSize=Enum.AutomaticSize.Y,
        ScrollingDirection=Enum.ScrollingDirection.Y,
    },missions.page)
    create("UIListLayout",{Padding=UDim.new(0,8),SortOrder=Enum.SortOrder.LayoutOrder},missions.list)
    create("UIPadding",{PaddingBottom=UDim.new(0,4),PaddingRight=UDim.new(0,6)},missions.list)
    for index, definition in ipairs(missions.definitions) do
        local card = create("Frame",{
            Name=definition.id, Size=UDim2.new(1,0,0,145), LayoutOrder=index,
            BackgroundColor3=Color3.fromRGB(22,32,43), BackgroundTransparency=0.14, BorderSizePixel=0,
        },missions.list)
        corner(card,8)
        stroke(card,1).Transparency = 0.88
        text(card,"Title",definition.title,12,7,384,22,12,Color3.fromRGB(231,234,240))
        text(card,"Reward",definition.reward,12,31,384,18,10,Color3.fromRGB(162,224,188))
        local description = text(card,"Description",definition.description,12,53,384,42,11,Color3.fromRGB(175,190,208))
        description.TextWrapped = true
        description.TextYAlignment = Enum.TextYAlignment.Top
        local status = text(card,"Status","Aguardando os sistemas do jogo",12,103,284,34,10,Color3.fromRGB(245,220,145))
        status.TextWrapped = true
        local control = button(card,"Run","Iniciar",304,108,90,27)
        control.TextSize = 11
        corner(control,6)
        missions.rows[definition.id] = {card=card,status=status,control=control}
        table.insert(connections,control.Activated:Connect(function()
            if missions.start then missions.start(definition.id) end
        end))
    end
end


local autoFarm = {
	active=false, generation=0, moving=false, selected={}, options={},
	modules={}, links={}, skipUntil={}, delivered=0, remaining=0,
	blockedUntil=0, bound=false, ownsTraining=false,
}
if type(env.CpioaFarmRarities) == "table" then
	for key,value in pairs(env.CpioaFarmRarities) do
		if type(key) == "string" and value == true then autoFarm.selected[key] = true end
	end
end
env.CpioaFarmRarities = autoFarm.selected

do
	autoFarm.tab = button(panel,"Farm","",9,153,160,40)
	autoFarm.tab.TextSize = 12
	autoFarm.tab.BackgroundTransparency = 1
	autoFarm.tab.BackgroundColor3 = Color3.fromRGB(219,234,255)
	corner(autoFarm.tab,6)
	autoFarm.tabStroke = stroke(autoFarm.tab,1)
	autoFarm.tabLabel = text(autoFarm.tab,"Label","Farm",42,0,110,40,12,Color3.fromRGB(161,170,184))
	autoFarm.tabIcon = text(autoFarm.tab,"Icon","F",15,0,22,40,15,Color3.fromRGB(161,170,184))
	autoFarm.tabIcon.TextXAlignment = Enum.TextXAlignment.Center
	autoFarm.indicator = create("Frame",{
		Position=UDim2.fromOffset(0,9),Size=UDim2.fromOffset(2,22),
		BackgroundColor3=Color3.fromRGB(203,221,235),BorderSizePixel=0,Visible=false,
	},autoFarm.tab)
	corner(autoFarm.indicator,2)
	autoFarm.page = create("Frame",{
		Name="FarmSettings",Position=UDim2.fromOffset(200,68),Size=UDim2.fromOffset(418,348),
		BackgroundTransparency=1,Visible=false,
	},panel)
	misc.Position = UDim2.fromOffset(9,249)
end


local function toggle(name, label, y, container, defaultValue)
	if gui:GetAttribute(name) == nil then
		gui:SetAttribute(name, defaultValue == true)
	end
	local row = create("Frame", {
		Name = name,
		Position = UDim2.fromOffset(0, y),
		Size = UDim2.fromOffset(418, 42),
		BackgroundColor3 = Color3.fromRGB(220, 231, 250),
		BackgroundTransparency = 0.95,
		BorderSizePixel = 0,
	}, container or content)
	corner(row, 10)
	stroke(row, 0.9)
	text(row, "Label", label, 16, 0, 310, 42, 12)
	local control = button(row, "Toggle", "", 365, 11, 37, 20)
	control.BackgroundTransparency = 0.32
	control.BackgroundColor3 = Color3.fromRGB(12, 19, 28)
	corner(control, 20)
	local outline = stroke(control, 0.9)
	local knob = create("Frame", {
		Name = "Knob",
		Position = UDim2.fromOffset(2, 2),
		Size = UDim2.fromOffset(16, 16),
		BackgroundColor3 = Color3.fromRGB(155, 170, 188),
		BorderSizePixel = 0,
	}, control)
	corner(knob, 16)
	table.insert(connections, control.Activated:Connect(function()
		gui:SetAttribute(name, not (gui:GetAttribute(name) == true))
	end))
	local function updateToggle()
		local enabled = gui:GetAttribute(name) == true
		outline.Transparency = enabled and 0.65 or 0.9
		control.BackgroundColor3 = enabled and Color3.fromRGB(87, 124, 112)
			or Color3.fromRGB(12, 19, 28)
		TweenService:Create(knob, TweenInfo.new(0.18), {
			Position = UDim2.fromOffset(enabled and 19 or 2, 2),
			BackgroundColor3 = enabled and Color3.fromRGB(213, 237, 224)
				or Color3.fromRGB(155, 170, 188),
		}):Play()
	end
	table.insert(connections, gui:GetAttributeChangedSignal(name):Connect(updateToggle))
	updateToggle()
	return row
end

local function toggleWithValue(name, valueAttr, label, y, container, defaultEnabled, defaultVal, minVal, maxVal)
	local row = toggle(name, label, y, container, defaultEnabled)
	local lbl = row:FindFirstChild("Label")
	if lbl and lbl:IsA("TextLabel") then
		lbl.Size = UDim2.fromOffset(252, 42)
	end
	if gui:GetAttribute(valueAttr) == nil then
		gui:SetAttribute(valueAttr, defaultVal)
	end
	local box = create("TextBox", {
		Name = "ValueBox",
		Position = UDim2.fromOffset(280, 9),
		Size = UDim2.fromOffset(72, 24),
		BackgroundColor3 = Color3.fromRGB(12, 19, 28),
		BackgroundTransparency = 0.32,
		BorderSizePixel = 0,
		Font = Enum.Font.GothamBold,
		Text = tostring(gui:GetAttribute(valueAttr)),
		TextSize = 12,
		TextColor3 = Color3.fromRGB(220, 232, 245),
		ClearTextOnFocus = false,
	}, row)
	corner(box, 7)
	stroke(box, 0.88)
	table.insert(connections, box.FocusLost:Connect(function()
		local parsed = tonumber(box.Text)
		if parsed then
			local clamped = math.clamp(math.floor(parsed), minVal, maxVal)
			gui:SetAttribute(valueAttr, clamped)
			box.Text = tostring(clamped)
		else
			box.Text = tostring(gui:GetAttribute(valueAttr) or defaultVal)
		end
	end))
	return row, box
end

local function statusCard(name, y, container, visible)
	local card = create("Frame", {
		Name = name,
		Visible = visible ~= false,
		Position = UDim2.fromOffset(0, y),
		Size = UDim2.fromOffset(418, 42),
		BackgroundColor3 = Color3.fromRGB(220, 231, 250),
		BackgroundTransparency = 0.96,
		BorderSizePixel = 0,
	}, container)
	corner(card, 10)
	stroke(card, 0.92)
	local leftLbl = text(card, "Left", "", 16, 0, 185, 42, 11, Color3.fromRGB(175, 190, 208))
	local rightLbl = text(card, "Right", "", 206, 0, 196, 42, 11, Color3.fromRGB(175, 190, 208))
	rightLbl.TextXAlignment = Enum.TextXAlignment.Right
	return card, leftLbl, rightLbl
end

local STEAL_PRIORITIES = {
	"Best Value",
	"Minimum Income",
	"Heaviest Weight",
	"Largest Size",
	"Highest Rarity",
	"Indice",
	"Mutations",
	"Highest Area",
	"Nearest",
	"Furthest",
}

local function parseCompactNumber(raw)
	local s = tostring(raw or ""):lower():gsub("%s+", ""):gsub(",", ".")
	local numStr, suffix = s:match("^([%d%.]+)([kmbt]?)$")
	local n = tonumber(numStr)
	if not n then
		return nil
	end
	if suffix == "k" then
		n *= 1e3
	elseif suffix == "m" then
		n *= 1e6
	elseif suffix == "b" then
		n *= 1e9
	elseif suffix == "t" then
		n *= 1e12
	end
	return math.max(0, math.floor(n))
end

local function formatCompactNumber(n)
	n = tonumber(n) or 0
	if n >= 1e12 then
		return string.format("%.2ft", n / 1e12):gsub("%.?0+t$", "t")
	elseif n >= 1e9 then
		return string.format("%.2fb", n / 1e9):gsub("%.?0+b$", "b")
	elseif n >= 1e6 then
		return string.format("%.2fm", n / 1e6):gsub("%.?0+m$", "m")
	elseif n >= 1e3 then
		return string.format("%.1fk", n / 1e3):gsub("%.0k$", "k")
	end
	return tostring(math.floor(n))
end

if gui:GetAttribute("StealPriority") == nil then
	gui:SetAttribute("StealPriority", "Highest Rarity")
end
if gui:GetAttribute("StealMinIncome") == nil then
	gui:SetAttribute("StealMinIncome", 0)
end

-- Main controls
toggle("AutoStealEnabled", "Auto Steal [H]", 0, content, false)

local priorityRow = create("Frame", {
	Name = "StealPriorityRow",
	Position = UDim2.fromOffset(0, 50),
	Size = UDim2.fromOffset(418, 42),
	BackgroundColor3 = Color3.fromRGB(220, 231, 250),
	BackgroundTransparency = 0.95,
	BorderSizePixel = 0,
}, content)
corner(priorityRow, 10)
stroke(priorityRow, 0.9)
text(priorityRow, "Label", "Target Priority", 16, 0, 120, 42, 12)

local minIncomeBox = create("TextBox", {
	Name = "MinIncomeBox",
	Position = UDim2.fromOffset(124, 9),
	Size = UDim2.fromOffset(102, 24),
	BackgroundColor3 = Color3.fromRGB(16, 22, 32),
	BackgroundTransparency = 0.25,
	BorderSizePixel = 0,
	Font = Enum.Font.GothamSemibold,
	TextSize = 11,
	TextColor3 = Color3.fromRGB(215, 228, 240),
	PlaceholderText = "Min $/s",
	PlaceholderColor3 = Color3.fromRGB(120, 134, 152),
	Text = formatCompactNumber(gui:GetAttribute("StealMinIncome")),
	ClearTextOnFocus = false,
	Visible = gui:GetAttribute("StealPriority") == "Minimum Income",
}, priorityRow)
corner(minIncomeBox, 6)
stroke(minIncomeBox, 0.85)

local priorityBtn = button(priorityRow, "PrioritySelect", tostring(gui:GetAttribute("StealPriority")) .. "  v", 232, 7, 174, 28)
priorityBtn.TextSize = 11
priorityBtn.BackgroundTransparency = 0.28
priorityBtn.BackgroundColor3 = Color3.fromRGB(22, 30, 42)
priorityBtn.TextColor3 = Color3.fromRGB(222, 234, 246)
corner(priorityBtn, 7)
stroke(priorityBtn, 0.82)

local priorityMenu = create("Frame", {
	Name = "StealPriorityMenu",
	Position = UDim2.fromOffset(200, 162),
	Size = UDim2.fromOffset(418, 252),
	BackgroundColor3 = Color3.fromRGB(19, 25, 35),
	BackgroundTransparency = 0.04,
	BorderSizePixel = 0,
	Visible = false,
	ZIndex = 40,
}, panel)
corner(priorityMenu, 10)
stroke(priorityMenu, 0.72)

local prioritySearch = create("TextBox", {
	Name = "SearchBox",
	Position = UDim2.fromOffset(10, 8),
	Size = UDim2.fromOffset(398, 28),
	BackgroundColor3 = Color3.fromRGB(12, 17, 25),
	BackgroundTransparency = 0.15,
	BorderSizePixel = 0,
	Font = Enum.Font.GothamMedium,
	TextSize = 12,
	TextXAlignment = Enum.TextXAlignment.Left,
	TextColor3 = Color3.fromRGB(228, 235, 244),
	PlaceholderText = "Search values...",
	PlaceholderColor3 = Color3.fromRGB(128, 140, 156),
	Text = "",
	ClearTextOnFocus = false,
	ZIndex = 42,
}, priorityMenu)
corner(prioritySearch, 7)
stroke(prioritySearch, 0.85)
create("UIPadding", { PaddingLeft = UDim.new(0, 10), PaddingRight = UDim.new(0, 10) }, prioritySearch)

local priorityScroll = create("ScrollingFrame", {
	Name = "Options",
	Position = UDim2.fromOffset(10, 42),
	Size = UDim2.fromOffset(398, 202),
	CanvasSize = UDim2.fromOffset(0, #STEAL_PRIORITIES * 32),
	BackgroundTransparency = 1,
	BorderSizePixel = 0,
	ScrollBarThickness = 3,
	ScrollBarImageColor3 = Color3.fromRGB(161, 170, 184),
	ScrollBarImageTransparency = 0.4,
	ElasticBehavior = Enum.ElasticBehavior.Never,
	ZIndex = 42,
}, priorityMenu)

local priorityOptionBtns = {}
local function refreshPriorityUi()
	local current = tostring(gui:GetAttribute("StealPriority") or "Highest Rarity")
	priorityBtn.Text = current .. "  v"
	minIncomeBox.Visible = (current == "Minimum Income")
	local query = prioritySearch.Text:lower():gsub("^%s+", ""):gsub("%s+$", "")
	local visIdx = 0
	for _, entry in ipairs(priorityOptionBtns) do
		local match = i18n.matches(entry.name,query)
		entry.btn.Visible = match
		if match then
			entry.btn.Position = UDim2.fromOffset(0, visIdx * 32)
			visIdx += 1
		end
		local selected = (entry.name == current)
		entry.btn.BackgroundColor3 = selected and Color3.fromRGB(48, 86, 82) or Color3.fromRGB(28, 36, 48)
		entry.btn.BackgroundTransparency = selected and 0.25 or 0.55
		entry.btn.TextColor3 = selected and Color3.fromRGB(224, 246, 234) or Color3.fromRGB(205, 214, 228)
	end
	priorityScroll.CanvasSize = UDim2.fromOffset(0, math.max(visIdx * 32, 32))
end

for _, optName in ipairs(STEAL_PRIORITIES) do
	local optBtn = button(priorityScroll, "Opt_" .. optName:gsub("%s+", ""), optName, 0, 0, 390, 28)
	optBtn.TextSize = 12
	optBtn.TextXAlignment = Enum.TextXAlignment.Left
	optBtn.ZIndex = 44
	corner(optBtn, 6)
	create("UIPadding", { PaddingLeft = UDim.new(0, 12) }, optBtn)
	table.insert(priorityOptionBtns, { name = optName, lower = optName:lower(), btn = optBtn })
	table.insert(connections, optBtn.Activated:Connect(function()
		gui:SetAttribute("StealPriority", optName)
		priorityMenu.Visible = false
		prioritySearch.Text = ""
		refreshPriorityUi()
	end))
end

table.insert(connections, priorityBtn.Activated:Connect(function()
	priorityMenu.Visible = not priorityMenu.Visible
	if priorityMenu.Visible then
		prioritySearch.Text = ""
		refreshPriorityUi()
	end
end))
table.insert(connections, prioritySearch:GetPropertyChangedSignal("Text"):Connect(refreshPriorityUi))
table.insert(connections, gui:GetAttributeChangedSignal("StealPriority"):Connect(refreshPriorityUi))
table.insert(connections, minIncomeBox.FocusLost:Connect(function()
	local parsed = parseCompactNumber(minIncomeBox.Text)
	if parsed ~= nil then
		gui:SetAttribute("StealMinIncome", parsed)
		minIncomeBox.Text = formatCompactNumber(parsed)
	else
		minIncomeBox.Text = formatCompactNumber(gui:GetAttribute("StealMinIncome"))
	end
end))
refreshPriorityUi()

toggleWithValue("SpeedEnabled", "SpeedValue", "Speed (Velocity) [V]", 100, content, false, 160, 16, 400)
toggle("AntiTrapEnabled", "Anti-Trap / Stun / Ragdoll", 200, content, true)
local _, stealStatusLabel, stealCountLabel = statusCard("StealStatus", 250, content, false)
local _, mainAcLabel, mainCarryLabel = statusCard("MainStatus", 300, content, false)

-- Ovos controls
toggle("InstantStealEnabled", "Instant Steal (Hold = 0)", 0, eggsContent, true)
toggle("EggEspEnabled", "ESP de Ovos (nome / mut / dist)", 50, eggsContent, false)

local espSelectedEggs = {}
local espSelectedCount = 0
gui:SetAttribute("EggEspFilterCount", 0)

local espFilterRow = create("Frame", {
	Name = "EggEspFilterRow",
	Position = UDim2.fromOffset(0, 100),
	Size = UDim2.fromOffset(418, 42),
	BackgroundColor3 = Color3.fromRGB(25, 31, 41),
	BackgroundTransparency = 0.25,
	BorderSizePixel = 0,
}, eggsContent)
corner(espFilterRow, 10)
stroke(espFilterRow, 0.9)
text(espFilterRow, "Label", "ESP Categoria", 16, 0, 175, 42, 12)

local espFilterBtn = button(espFilterRow, "EggFilterSelect", "Todas categorias  v", 198, 7, 208, 28)
espFilterBtn.TextSize = 11
espFilterBtn.BackgroundTransparency = 0.28
espFilterBtn.BackgroundColor3 = Color3.fromRGB(22, 30, 42)
espFilterBtn.TextColor3 = Color3.fromRGB(222, 234, 246)
corner(espFilterBtn, 7)
stroke(espFilterBtn, 0.82)

local espFilterMenu = create("Frame", {
	Name = "EggEspFilterMenu",
	Position = UDim2.fromOffset(200, 152),
	Size = UDim2.fromOffset(418, 262),
	BackgroundColor3 = Color3.fromRGB(19, 25, 35),
	BackgroundTransparency = 0.04,
	BorderSizePixel = 0,
	Visible = false,
	ZIndex = 40,
}, panel)
corner(espFilterMenu, 10)
stroke(espFilterMenu, 0.72)

local espFilterSearch = create("TextBox", {
	Name = "SearchBox",
	Position = UDim2.fromOffset(10, 8),
	Size = UDim2.fromOffset(266, 28),
	BackgroundColor3 = Color3.fromRGB(12, 17, 25),
	BackgroundTransparency = 0.15,
	BorderSizePixel = 0,
	Font = Enum.Font.GothamMedium,
	TextSize = 12,
	TextXAlignment = Enum.TextXAlignment.Left,
	TextColor3 = Color3.fromRGB(228, 235, 244),
	PlaceholderText = "Buscar categoria...",
	PlaceholderColor3 = Color3.fromRGB(128, 140, 156),
	Text = "",
	ClearTextOnFocus = false,
	ZIndex = 42,
}, espFilterMenu)
corner(espFilterSearch, 7)
stroke(espFilterSearch, 0.85)
create("UIPadding", { PaddingLeft = UDim.new(0, 10), PaddingRight = UDim.new(0, 10) }, espFilterSearch)

local espFilterClearBtn = button(espFilterMenu, "ClearFilter", "Limpar", 282, 8, 62, 28)
espFilterClearBtn.TextSize = 11
espFilterClearBtn.BackgroundTransparency = 0.28
espFilterClearBtn.BackgroundColor3 = Color3.fromRGB(58, 34, 38)
espFilterClearBtn.TextColor3 = Color3.fromRGB(242, 200, 200)
espFilterClearBtn.ZIndex = 42
corner(espFilterClearBtn, 7)
stroke(espFilterClearBtn, 0.82)

local espFilterDoneBtn = button(espFilterMenu, "DoneFilter", "OK", 350, 8, 58, 28)
espFilterDoneBtn.TextSize = 11
espFilterDoneBtn.BackgroundTransparency = 0.28
espFilterDoneBtn.BackgroundColor3 = Color3.fromRGB(34, 62, 58)
espFilterDoneBtn.TextColor3 = Color3.fromRGB(215, 244, 230)
espFilterDoneBtn.ZIndex = 42
corner(espFilterDoneBtn, 7)
stroke(espFilterDoneBtn, 0.82)

local espFilterScroll = create("ScrollingFrame", {
	Name = "Options",
	Position = UDim2.fromOffset(10, 42),
	Size = UDim2.fromOffset(398, 212),
	CanvasSize = UDim2.fromOffset(0, 32),
	BackgroundTransparency = 1,
	BorderSizePixel = 0,
	ScrollBarThickness = 3,
	ScrollBarImageColor3 = Color3.fromRGB(161, 170, 184),
	ScrollBarImageTransparency = 0.4,
	ElasticBehavior = Enum.ElasticBehavior.Never,
	ZIndex = 42,
}, espFilterMenu)

local espFilterEntries = {}
local espFilterBuilt = false
local refreshEspFilterUi

toggle("EggEspMissingIndex", "ESP So Faltando no Indice", 150, eggsContent, false)

local plantAllRow = create("Frame", {
	Name = "PlantAllEggsRow",
	Position = UDim2.fromOffset(0, 200),
	Size = UDim2.fromOffset(418, 42),
	BackgroundColor3 = Color3.fromRGB(25, 31, 41),
	BackgroundTransparency = 0.25,
	BorderSizePixel = 0,
}, eggsContent)
corner(plantAllRow, 10)
stroke(plantAllRow, 0.9)
local plantAllLabel = text(plantAllRow, "Label", "Plantar Ovos do Inventario", 16, 0, 248, 42, 12)
local plantAllBtn = button(plantAllRow, "PlantAllButton", "Plantar (0)", 276, 7, 130, 28)
plantAllBtn.TextSize = 11
plantAllBtn.BackgroundTransparency = 0.25
plantAllBtn.BackgroundColor3 = Color3.fromRGB(34, 62, 58)
plantAllBtn.TextColor3 = Color3.fromRGB(215, 244, 230)
corner(plantAllBtn, 7)
stroke(plantAllBtn, 0.82)

local _, eggsCountLabel, eggsBestLabel = statusCard("EggsStatus", 250, eggsContent, false)
toggle("StealPetsPanelEnabled", "Painel Steal Pets", 250, eggsContent, false)


-- Farm controls
toggle("AutoFarmEnabled", "Auto Farm Esteira + Ovo", 0, autoFarm.page, false)
do
    local mode = env.CpioaFarmSelectionMode
    if mode ~= "Value" and mode ~= "Rarity" then
        mode = type(env.CpioaFarmMinIncome) == "number" and env.CpioaFarmMinIncome > 0 and "Value" or "Rarity"
    end
    gui:SetAttribute("FarmSelectionMode",mode)
end
autoFarm.modeRow = create("Frame",{
    Name="FarmSelectionModeRow",Position=UDim2.fromOffset(0,50),Size=UDim2.fromOffset(418,42),
    BackgroundColor3=Color3.fromRGB(220,231,250),BackgroundTransparency=0.95,BorderSizePixel=0,ZIndex=40,
},autoFarm.page)
corner(autoFarm.modeRow,10)
stroke(autoFarm.modeRow,0.9)
text(autoFarm.modeRow,"Label","Selecionar por",16,0,180,42,12).ZIndex = 42
autoFarm.rarityModeButton = button(autoFarm.modeRow,"RarityMode","Raridade",206,7,94,28)
autoFarm.valueModeButton = button(autoFarm.modeRow,"ValueMode","Valor",306,7,100,28)
for _,control in ipairs({autoFarm.rarityModeButton,autoFarm.valueModeButton}) do
    control.TextSize = 11
    control.ZIndex = 42
    corner(control,7)
    stroke(control,0.85)
end
table.insert(connections,autoFarm.rarityModeButton.Activated:Connect(function()
    gui:SetAttribute("FarmSelectionMode","Rarity")
end))
table.insert(connections,autoFarm.valueModeButton.Activated:Connect(function()
    gui:SetAttribute("FarmSelectionMode","Value")
end))
autoFarm.rarityRow = create("Frame",{
    Name="FarmRaritySelectRow",Position=UDim2.fromOffset(0,100),Size=UDim2.fromOffset(418,42),
    BackgroundColor3=Color3.fromRGB(220,231,250),BackgroundTransparency=0.95,BorderSizePixel=0,ZIndex=40,
},autoFarm.page)
corner(autoFarm.rarityRow,10)
stroke(autoFarm.rarityRow,0.9)
autoFarm.rarityLabel = text(autoFarm.rarityRow,"Label","Raridades",16,0,200,42,12)
autoFarm.rarityLabel.ZIndex = 42
autoFarm.raritySelect = button(autoFarm.rarityRow,"SelectRarities","",232,7,174,28)
autoFarm.raritySelect.BackgroundTransparency = 0.28
autoFarm.raritySelect.BackgroundColor3 = Color3.fromRGB(22,30,42)
autoFarm.raritySelect.ZIndex = 42
corner(autoFarm.raritySelect,7)
stroke(autoFarm.raritySelect,0.82)
autoFarm.rarityValue = text(autoFarm.raritySelect,"SelectedRarities","Selecione raridades",8,0,146,28,11,Color3.fromRGB(222,234,246))
autoFarm.rarityValue.TextXAlignment = Enum.TextXAlignment.Center
autoFarm.rarityValue.TextTruncate = Enum.TextTruncate.AtEnd
autoFarm.rarityValue.ZIndex = 44
autoFarm.rarityArrow = text(autoFarm.raritySelect,"Arrow","v",154,0,14,28,11,Color3.fromRGB(222,234,246))
autoFarm.rarityArrow.TextXAlignment = Enum.TextXAlignment.Center
autoFarm.rarityArrow.ZIndex = 44
autoFarm.rarityDismiss = button(autoFarm.page,"CloseRarityMenu","",0,0,418,348)
autoFarm.rarityDismiss.ZIndex,autoFarm.rarityDismiss.Visible,autoFarm.rarityDismiss.Selectable = 30,false,false
autoFarm.rarityMenu = create("Frame",{
    Name="FarmRarityMenu",Position=UDim2.fromOffset(0,148),Size=UDim2.fromOffset(418,196),
    BackgroundColor3=Color3.fromRGB(19,25,35),BackgroundTransparency=0.04,
    BorderSizePixel=0,Visible=false,ZIndex=40,
},autoFarm.page)
corner(autoFarm.rarityMenu,10)
stroke(autoFarm.rarityMenu,0.72)
text(autoFarm.rarityMenu,"Hint","Selecione uma ou mais",12,8,250,26,11,Color3.fromRGB(165,184,204)).ZIndex = 44
autoFarm.allButton = button(autoFarm.rarityMenu,"SelectAllRarities","Todas",278,8,61,26)
autoFarm.clearButton = button(autoFarm.rarityMenu,"ClearRarities","Limpar",345,8,61,26)
for _,control in ipairs({autoFarm.allButton,autoFarm.clearButton}) do
    control.TextSize = 11
    control.BackgroundColor3 = Color3.fromRGB(34,47,59)
    control.BackgroundTransparency = 0.25
    control.ZIndex = 44
    corner(control,6)
    stroke(control,0.86)
end
autoFarm.rarityScroll = create("ScrollingFrame",{
    Name="FarmRarities",Position=UDim2.fromOffset(10,42),Size=UDim2.fromOffset(398,146),
    CanvasSize=UDim2.fromOffset(0,0),BackgroundTransparency=1,ClipsDescendants=true,
    BorderSizePixel=0,ScrollBarThickness=3,ScrollBarImageTransparency=0.4,
    ScrollBarImageColor3=Color3.fromRGB(161,170,184),ElasticBehavior=Enum.ElasticBehavior.Never,ZIndex=42,
},autoFarm.rarityMenu)
do
    local saved = env.CpioaFarmMinIncome
    if type(saved) ~= "number" or saved ~= saved or saved < 0 or saved >= math.huge then saved = 0 end
    gui:SetAttribute("FarmMinIncome",math.floor(saved))
    autoFarm.minIncomeRow = create("Frame",{
        Name="FarmMinIncomeRow",Position=UDim2.fromOffset(0,100),Size=UDim2.fromOffset(418,42),
        BackgroundColor3=Color3.fromRGB(220,231,250),BackgroundTransparency=0.95,BorderSizePixel=0,
    },autoFarm.page)
    corner(autoFarm.minIncomeRow,10)
    stroke(autoFarm.minIncomeRow,0.9)
    text(autoFarm.minIncomeRow,"Label","Valor minimo ($/s)",16,0,200,42,12)
    autoFarm.minIncomeBox = create("TextBox",{
        Name="FarmMinIncomeBox",Position=UDim2.fromOffset(232,7),Size=UDim2.fromOffset(174,28),
        BackgroundColor3=Color3.fromRGB(16,22,32),BackgroundTransparency=0.25,BorderSizePixel=0,
        Font=Enum.Font.GothamSemibold,TextSize=11,TextColor3=Color3.fromRGB(215,228,240),
        PlaceholderText="Ex.: 1k, 1m, 1b",PlaceholderColor3=Color3.fromRGB(120,134,152),
        Text="0",ClearTextOnFocus=false,
    },autoFarm.minIncomeRow)
    corner(autoFarm.minIncomeBox,7)
    stroke(autoFarm.minIncomeBox,0.85)
    local function refresh()
        local current = gui:GetAttribute("FarmMinIncome")
        local value = current
        if type(value) ~= "number" or value ~= value or value < 0 or value >= math.huge then value = 0 end
        value = math.floor(value)
        if current ~= value then gui:SetAttribute("FarmMinIncome",value) end
        env.CpioaFarmMinIncome = value
        if not autoFarm.minIncomeBox:IsFocused() then autoFarm.minIncomeBox.Text = formatCompactNumber(value) end
    end
    table.insert(connections,autoFarm.minIncomeBox.FocusLost:Connect(function()
        local parsed = parseCompactNumber(autoFarm.minIncomeBox.Text)
        if parsed ~= nil and parsed < math.huge then gui:SetAttribute("FarmMinIncome",parsed) end
        refresh()
    end))
    table.insert(connections,gui:GetAttributeChangedSignal("FarmMinIncome"):Connect(refresh))
    refresh()
end
autoFarm.filterHint = text(autoFarm.page,"FarmFilterHint","Coleta somente as raridades selecionadas.",8,148,402,30,11,Color3.fromRGB(151,172,190))
autoFarm.filterHint.TextWrapped = true
function autoFarm.refreshMode()
    local byValue = gui:GetAttribute("FarmSelectionMode") == "Value"
    env.CpioaFarmSelectionMode = byValue and "Value" or "Rarity"
    autoFarm.rarityRow.Visible,autoFarm.minIncomeRow.Visible = not byValue,byValue
    autoFarm.rarityModeButton.BackgroundColor3 = byValue and Color3.fromRGB(22,30,42) or Color3.fromRGB(48,86,82)
    autoFarm.valueModeButton.BackgroundColor3 = byValue and Color3.fromRGB(48,86,82) or Color3.fromRGB(22,30,42)
    autoFarm.rarityModeButton.BackgroundTransparency = byValue and 0.55 or 0.22
    autoFarm.valueModeButton.BackgroundTransparency = byValue and 0.22 or 0.55
    autoFarm.filterHint.Text = byValue and "Qualquer raridade, acima do valor informado." or "Coleta somente as raridades selecionadas."
    if byValue then
        autoFarm.rarityMenu.Visible,autoFarm.rarityDismiss.Visible = false,false
        autoFarm.rarityArrow.Text = "v"
    end
end
table.insert(connections,gui:GetAttributeChangedSignal("FarmSelectionMode"):Connect(autoFarm.refreshMode))
autoFarm.refreshMode()
autoFarm.statusLabel = text(autoFarm.page,"FarmStatus","Escolha o modo e ative o Farm",8,190,402,22,11,Color3.fromRGB(181,202,218))
autoFarm.statusLabel.TextTruncate = Enum.TextTruncate.AtEnd
autoFarm.countLabel = text(autoFarm.page,"FarmCount","Entregues: 0  |  No lote: 0",8,216,402,20,11,Color3.fromRGB(151,172,190))
table.insert(connections,autoFarm.allButton.Activated:Connect(function()
    if autoFarm.selectAll then autoFarm.selectAll(true) end
end))
table.insert(connections,autoFarm.clearButton.Activated:Connect(function()
    if autoFarm.selectAll then autoFarm.selectAll(false) end
end))
table.insert(connections,autoFarm.raritySelect.Activated:Connect(function()
    if autoFarm.setRarityMenuOpen then autoFarm.setRarityMenuOpen(not autoFarm.rarityMenu.Visible) end
end))
table.insert(connections,autoFarm.rarityDismiss.Activated:Connect(function()
    if autoFarm.setRarityMenuOpen then autoFarm.setRarityMenuOpen(false) end
end))

-- Misc controls
toggle("ObbyBypassEnabled", "Desarmar Obby Anti-TP (eventos)", 0, miscContent, true)
toggle("AutoEventsEnabled", "Auto Farm Eventos (estrelas / drops)", 50, miscContent, false)
toggle("AutoFishingEnabled", "Auto Pescaria (cast perfeito)", 100, miscContent, false)
local _, eventStatusLabel, fishStatusLabel = statusCard("EventFishStatus", 150, miscContent, false)
local _, miscWsLabel, miscTrapLabel = statusCard("MiscStatus", 200, miscContent, false)

-- Config controls
toggle("FpsBoosterEnabled", "FPS Booster (graficos leves)", 0, configContent, false)
toggle("AntiAfkEnabled", "Anti-AFK (sem kick / sem idle)", 50, configContent, false)
toggle("HideSkipGrowthEnabled", "Ocultar Pular Crescimento", 100, configContent, false)
local _, configFpsLabel, configBoostLabel = statusCard("ConfigStatus", 150, configContent)
local _, configAfkLabel, configAfkPulseLabel = statusCard("ConfigAfkStatus", 200, configContent, false)

local grabDropControl = {autoActive=false,autoGeneration=0}
do
    local control = grabDropControl
    local row = create("Frame", {
        Name="GrabDropRow", Position=UDim2.fromOffset(0,100), Size=UDim2.fromOffset(418,42),
        BackgroundColor3=Color3.fromRGB(220,231,250), BackgroundTransparency=0.95, BorderSizePixel=0,
    },content)
    corner(row,10)
    stroke(row,0.9)
    control.label = text(row,"Label","Pegar e Dropar (1 ovo)",16,0,208,42,12)
    control.label.TextTruncate = Enum.TextTruncate.AtEnd
    control.button = button(row,"RunGrabDrop","Executar",232,7,82,28)
    control.button.TextSize, control.button.BackgroundTransparency = 11,0.25
    corner(control.button,7)
    stroke(control.button,0.82)
    control.autoButton = button(row,"AutoGrabDrop","Auto",322,7,84,28)
    control.autoButton.TextSize,control.autoButton.BackgroundTransparency = 11,0.25
    corner(control.autoButton,7)
    stroke(control.autoButton,0.82)
    control.revision = 0
    function control.render(active,message)
        if not row.Parent then return end
        control.revision += 1
        local revision = control.revision
        local automatic = control.autoActive == true
        control.button.Active,control.button.AutoButtonColor = not automatic,not automatic
        control.button.TextTransparency = automatic and 0.55 or 0
        control.button.Text = active and not automatic and "Parar" or "Executar"
        control.autoButton.Text = automatic and "Parar auto" or "Auto"
        control.autoButton.BackgroundColor3 = automatic and Color3.fromRGB(39,91,65) or Color3.fromRGB(34,62,58)
        control.autoButton.TextColor3 = automatic and Color3.fromRGB(220,255,231) or Color3.fromRGB(215,244,230)
        control.button.BackgroundColor3 = active and not automatic and Color3.fromRGB(82,38,42) or Color3.fromRGB(34,62,58)
        control.button.TextColor3 = active and not automatic and Color3.fromRGB(246,210,210) or Color3.fromRGB(215,244,230)
        control.label.Text = message or (automatic and "Pegar e Dropar (auto)" or "Pegar e Dropar (1 ovo)")
        if message and not active and not automatic then
            task.delay(4,function()
                if row.Parent and control.revision==revision then control.render(false) end
            end)
        end
    end
    control.render(false)
end


do
    troll.tab = button(panel,"Troll","",9,229,160,40)
    troll.tab.BackgroundTransparency = 1
    troll.tab.BackgroundColor3 = Color3.fromRGB(219,234,255)
    corner(troll.tab,6)
    troll.tabStroke = stroke(troll.tab,1)
    troll.tabLabel = text(troll.tab,"Label","Troll",42,0,110,40,12,Color3.fromRGB(161,170,184))
    troll.tabIcon = text(troll.tab,"Icon","T",15,0,22,40,15,Color3.fromRGB(161,170,184))
    troll.tabIcon.TextXAlignment = Enum.TextXAlignment.Center
    troll.indicator = create("Frame",{
        Position=UDim2.fromOffset(0,9),Size=UDim2.fromOffset(2,22),
        BackgroundColor3=Color3.fromRGB(203,221,235),BorderSizePixel=0,Visible=false,
    },troll.tab)
    corner(troll.indicator,2)
    troll.page = create("Frame",{
        Name="TrollSettings",Position=UDim2.fromOffset(200,68),Size=UDim2.fromOffset(418,348),
        BackgroundTransparency=1,Visible=false,
    },panel)
    text(troll.page,"Title","INTERCEPTAR OVOS",0,0,418,24,12)
    toggle("TrollEnabled","Derrubar quem carrega ovos",40,troll.page,false)
    local description = text(troll.page,"Description","Segue o mesmo jogador de perto, alternando armas ate ele soltar o ovo. Desative a opcao para interromper.",8,96,402,66,11,Color3.fromRGB(175,190,208))
    description.TextWrapped = true
    description.TextYAlignment = Enum.TextYAlignment.Top
    troll.statusLabel = text(troll.page,"Status","Troll desativado",8,177,402,48,11,Color3.fromRGB(162,224,188))
    troll.statusLabel.TextWrapped = true
    troll.statusLabel.TextYAlignment = Enum.TextYAlignment.Top
end


do
    local function organizePage(container, sections)
        local y = 0
        for index, section in ipairs(sections) do
            text(container, "SectionTitle" .. index, section.title,
                4, y, 410, 18, 10, Color3.fromRGB(149, 169, 187))
            y += 22
            for _, name in ipairs(section.rows) do
                local row = container:FindFirstChild(name)
                if row then
                    row.Position = UDim2.fromOffset(0, y)
                    y += 48
                end
            end
            y += 8
        end
    end
    local function renameOption(container, name, value)
        local row = container:FindFirstChild(name)
        local label = row and row:FindFirstChild("Label")
        if label then label.Text = value end
    end
    local function positionMenu(menu, row)
        local parent = row.Parent
        local minimum = parent.Position.Y.Offset
        local maximum = math.max(minimum, panel.Size.Y.Offset - menu.Size.Y.Offset - 12)
        local below = minimum + row.Position.Y.Offset + row.Size.Y.Offset + 6
        menu.Position = UDim2.fromOffset(parent.Position.X.Offset, math.clamp(below, minimum, maximum))
    end

    organizePage(content, {
        {title="COLETA", rows={"AutoStealEnabled", "StealPriorityRow", "GrabDropRow"}},
        {title="MOVIMENTO E PROTECAO", rows={"SpeedEnabled", "AntiTrapEnabled"}},
    })
    organizePage(eggsContent, {
        {title="COLETA E INVENTARIO", rows={"StealPetsPanelEnabled", "InstantStealEnabled", "PlantAllEggsRow"}},
        {title="ESP E FILTROS", rows={"EggEspEnabled", "EggEspFilterRow", "EggEspMissingIndex"}},
    })
    organizePage(miscContent, {
        {title="FARM E EVENTOS", rows={"AutoEventsEnabled", "AutoFishingEnabled"}},
        {title="PROTECAO NOS EVENTOS", rows={"ObbyBypassEnabled"}},
    })
    organizePage(configContent, {
        {title="DESEMPENHO", rows={"FpsBoosterEnabled", "ConfigStatus"}},
        {title="SESSAO", rows={"AntiAfkEnabled"}},
        {title="INTERFACE", rows={"HideSkipGrowthEnabled"}},
    })

    renameOption(content, "AutoStealEnabled", "Auto Steal [H]")
    renameOption(content, "SpeedEnabled", "Velocidade [V]")
    renameOption(content, "StealPriorityRow", "Prioridade")
    renameOption(eggsContent, "InstantStealEnabled", "Instant Steal (sem espera)")
    renameOption(eggsContent, "EggEspEnabled", "ESP de Ovos")
    renameOption(eggsContent, "EggEspMissingIndex", "Somente faltando no indice")
    renameOption(eggsContent, "EggEspFilterRow", "Categorias do ESP")
    renameOption(miscContent, "AutoEventsEnabled", "Auto Farm de Eventos")
    renameOption(miscContent, "AutoFishingEnabled", "Auto Pescaria")
    renameOption(miscContent, "ObbyBypassEnabled", "Protecao nos eventos (anti-TP)")
    renameOption(configContent, "FpsBoosterEnabled", "FPS Booster")
    renameOption(configContent, "AntiAfkEnabled", "Anti-AFK")

    positionMenu(priorityMenu, priorityRow)
    positionMenu(espFilterMenu, espFilterRow)
end


local serverBrowser = {
    items = {}, byId = {}, rows = {}, links = {}, seenCursors = {},
    limit = 1, generation = 0, joining = false, searching = false,
    closed = false, nextRequestAt = 0, rowHeight = 54, queuedJobs = {},
}

do
    local ui = serverBrowser
    local teleportService = getService("TeleportService")
    local requestFunction = type(request) == "function" and request
        or type(http_request) == "function" and http_request
        or (type(http) == "table" and type(http.request) == "function" and http.request)
        or (type(syn) == "table" and type(syn.request) == "function" and syn.request)

    local function connect(signal, callback)
        local connection = signal:Connect(callback)
        ui.links[#ui.links+1] = connection
        return connection
    end
    local function alive(token)
        return not ui.closed and gui.Parent ~= nil and ui.generation == token
    end
    local function paintButton(control, enabled)
        control.Active, control.Selectable = enabled, enabled
        control.TextColor3 = enabled and Color3.fromRGB(215,244,230) or Color3.fromRGB(133,147,163)
        control.BackgroundColor3 = enabled and Color3.fromRGB(34,62,58) or Color3.fromRGB(26,33,44)
    end
    local function notice(message)
        if not ui.closed then ui.resultsLabel.Text = message end
    end
    local function normalize(record)
        if type(record) ~= "table" or type(record.id) ~= "string" or record.id == "" or record.id == game.JobId then return end
        local playing, maximum = tonumber(record.playing), tonumber(record.maxPlayers)
        if not playing or not maximum or playing ~= playing or maximum ~= maximum then return end
        if playing < 0 or playing % 1 ~= 0 or maximum < 1 or maximum % 1 ~= 0 or maximum == math.huge then return end
        if playing >= maximum then return end
        return {id=record.id, playing=playing, maximum=maximum}
    end

    function ui.readPage(cursor)
        local url = string.format("https://games.roblox.com/v1/games/%d/servers/Public?sortOrder=Asc&limit=100&excludeFullGames=true", game.PlaceId)
        if cursor then url ..= "&cursor=" .. HttpService:UrlEncode(cursor) end
        local body
        if requestFunction then
            local ok, response = pcall(requestFunction, {
                Url=url, Method="GET", Headers={Accept="application/json"}, Timeout=12,
            })
            if not ok or type(response) ~= "table" then return nil, "Falha na consulta. Tente atualizar." end
            local code = tonumber(response.StatusCode or response.Status)
            if code == 429 then return nil, "Consultas limitadas. Aguarde e tente novamente." end
            if response.Success == false or (code and (code < 200 or code >= 300)) then
                return nil, code and ("Consulta recusada (HTTP " .. code .. ").") or "Consulta recusada pelo servidor."
            end
            body = response.Body
        else
            local ok, value = pcall(function() return game:HttpGet(url) end)
            if not ok then return nil, "Consulta HTTP indisponivel neste executor." end
            body = value
        end
        if type(body) ~= "string" then return nil, "Resposta de servidores invalida." end
        local ok, page = pcall(HttpService.JSONDecode, HttpService, body)
        if not ok or type(page) ~= "table" or type(page.data) ~= "table" then
            return nil, "Resposta de servidores invalida."
        end
        return page
    end

    function ui.render()
        if ui.closed then return end
        local busy = ui.searching or ui.joining
        ui.searchButton.Text = ui.searching and "Parar" or (ui.hasSearched and "Atualizar" or "Buscar")
        paintButton(ui.searchButton, not ui.joining)
        paintButton(ui.moreButton, not busy)
        ui.limitBox.TextEditable = not busy
        ui.moreButton.Visible = ui.nextCursor ~= nil and not ui.searching
        ui.empty.Visible = #ui.items == 0
        local first = math.max(1, math.floor(ui.scroll.CanvasPosition.Y / ui.rowHeight))
        for slot, row in ipairs(ui.rows) do
            local index = first + slot - 1
            local item = ui.items[index]
            row.root.Visible = item ~= nil
            row.id = item and item.id or nil
            if item then
                row.root.Position = UDim2.fromOffset(0, (index-1)*ui.rowHeight)
                row.title.Text = string.format("%d/%d jogadores", item.playing, item.maximum)
                row.detail.Text = string.format("%s | com voce: %d", item.id:sub(1,8), item.playing+1)
                row.enter.Text = ui.joining == item.id and "Entrando..." or "Entrar"
                paintButton(row.enter, not busy)
            end
        end
    end
    local function updateCanvas()
        ui.scroll.CanvasSize = UDim2.fromOffset(0, #ui.items*ui.rowHeight)
        local maximum = math.max(0, #ui.items*ui.rowHeight-ui.scroll.AbsoluteSize.Y)
        if ui.scroll.CanvasPosition.Y > maximum then ui.scroll.CanvasPosition = Vector2.new(0,maximum) end
    end
    function ui.cancelSearch()
        if not ui.searching then return end
        ui.generation += 1
        ui.searching = false
        ui.empty.Text = "Busca interrompida. Clique em Atualizar."
        notice(string.format("Resultados: %d | busca interrompida", #ui.items))
        ui.render()
    end
    function ui.setLimit(value)
        if ui.closed or ui.joining then return end
        local limit = tonumber(value)
        if not limit or limit ~= limit or math.abs(limit) == math.huge then limit = ui.limit end
        limit = math.clamp(math.floor(limit),0,1)
        ui.limitBox.Text = tostring(limit)
        if limit == ui.limit then return end
        ui.cancelSearch()
        ui.limit, ui.nextCursor = limit, nil
        ui.items, ui.byId, ui.seenCursors = {}, {}, {}
        ui.scroll.CanvasPosition = Vector2.zero
        updateCanvas()
        ui.empty.Text = "Clique em Buscar para consultar este limite."
        notice("Resultados")
        ui.render()
    end
    function ui.search(more)
        if ui.closed or ui.joining then return end
        if ui.searching then ui.cancelSearch() return end
        ui.setLimit(ui.limitBox.Text)
        if os.clock() < ui.nextRequestAt then notice("Aguarde 2 segundos entre consultas.") return end
        local cursor = more and ui.nextCursor or nil
        if more and not cursor then return end
        if not more then
            ui.items, ui.byId, ui.seenCursors = {}, {}, {}
            ui.nextCursor = nil
            ui.scroll.CanvasPosition = Vector2.zero
            updateCanvas()
        end
        ui.generation += 1
        local token = ui.generation
        ui.hasSearched, ui.searching = true, true
        ui.nextRequestAt = os.clock()+2
        ui.empty.Text = "Buscando servidores..."
        notice("Consultando servidores publicos...")
        ui.render()
        task.delay(20,function()
            if alive(token) and ui.searching then
                ui.cancelSearch()
                ui.empty.Text = "A consulta demorou demais. Tente novamente."
                notice("Tempo de consulta esgotado.")
            end
        end)
        task.spawn(function()
            local page, problem = ui.readPage(cursor)
            if not alive(token) then return end
            ui.searching = false
            if not page then
                ui.empty.Text = problem
                notice(problem)
                ui.render()
                return
            end
            local cursorKey = cursor or ""
            ui.seenCursors[cursorKey] = true
            local count, allAboveLimit = 0, #page.data > 0
            for _, record in ipairs(page.data) do
                local playing = type(record) == "table" and tonumber(record.playing)
                if not playing or playing <= ui.limit then allAboveLimit = false end
                local item = normalize(record)
                if item and item.playing <= ui.limit and not ui.byId[item.id] then
                    item.cursor = cursor
                    ui.byId[item.id] = item
                    ui.items[#ui.items+1] = item
                    count += 1
                end
            end
            table.sort(ui.items,function(a,b)
                if a.playing ~= b.playing then return a.playing < b.playing end
                return a.id < b.id
            end)
            local nextCursor = page.nextPageCursor
            ui.nextCursor = type(nextCursor) == "string" and nextCursor ~= ""
                and not ui.seenCursors[nextCursor] and not allAboveLimit and nextCursor or nil
            updateCanvas()
            ui.empty.Text = ui.limit == 0 and "Nenhum servidor vazio encontrado."
                or "Nenhum servidor com ate 1 jogador encontrado."
            notice(string.format("Resultados: %d",#ui.items))
            ui.render()
        end)
    end
    function ui.finishJoin(message)
        if ui.closed then return end
        ui.generation += 1
        ui.joining = false
        notice(message)
        ui.render()
    end
    function ui.prepareAutoExecute(id)
        if ui.closed or type(id) ~= "string" or id == "" or id == game.JobId then
            return false, "Destino invalido para reexecucao."
        end
        if ui.queuedJobs[id] then return true end
        local queueFunction = type(queue_on_teleport) == "function" and queue_on_teleport
            or type(queueonteleport) == "function" and queueonteleport
            or (type(syn) == "table" and type(syn.queue_on_teleport) == "function" and syn.queue_on_teleport)
        if not queueFunction then return false, "Reexecucao apos troca indisponivel neste executor." end
        if not ui.replaySource then
            local template = ui.replayTemplate
            if type(template) ~= "string" then return false, "Script ainda carregando. Tente novamente." end
            local equals = "="
            while template:find("]" .. equals .. "]",1,true) do equals ..= "=" end
            local quoted = "[" .. equals .. "[" .. template .. "]" .. equals .. "]"
            local source, count = template:gsub("__CPIOA_REPLAY_" .. "TEMPLATE__",function() return quoted end,1)
            if count ~= 1 then return false, "Copia de reexecucao invalida. Execute a versao atualizada." end
            ui.replaySource = source
        end
        local prefix = string.format([=[
if not game:IsLoaded() then game.Loaded:Wait() end
if game.PlaceId ~= %d or game.JobId ~= %q then return end
do
    local replayEnvironment = type(getgenv) == "function" and getgenv() or _G
    if replayEnvironment.CpioaAutoReloadJob == game.JobId then return end
    replayEnvironment.CpioaAutoReloadJob = game.JobId
    replayEnvironment.CpioaLanguage = %q
end
]=],game.PlaceId,id,i18n.language)
        local ok, result = pcall(queueFunction,prefix .. ui.replaySource)
        if not ok or result == false then return false, "Falha ao preparar reexecucao. Tente novamente." end
        ui.queuedJobs[id] = true
        return true
    end
    function ui.join(id)
        if ui.closed or ui.searching or ui.joining then return false end
        local item = ui.byId[id]
        if not item then return false end
        ui.generation += 1
        local token = ui.generation
        ui.joining = id
        notice("Conferindo a lotacao do servidor...")
        ui.render()
        task.delay(20,function()
            if alive(token) and ui.joining then ui.finishJoin("Entrada demorou demais. Atualize a lista.") end
        end)
        task.spawn(function()
            local page, problem = ui.readPage(item.cursor)
            if not alive(token) then return end
            if not page then ui.finishJoin(problem) return end
            local fresh
            for _, record in ipairs(page.data) do
                if type(record) == "table" and record.id == id then fresh = normalize(record) break end
            end
            if not fresh or fresh.playing > ui.limit then
                ui.finishJoin("Servidor mudou ou saiu da lista. Atualize.")
                return
            end
            item.playing, item.maximum = fresh.playing, fresh.maximum
            local prepared, reason = ui.prepareAutoExecute(id)
            if not prepared then ui.finishJoin(reason) return end
            notice("Entrando... reexecucao do script preparada.")
            ui.render()
            local ok = pcall(function() teleportService:TeleportToPlaceInstance(game.PlaceId,id,localPlayer) end)
            if not ok and alive(token) then ui.finishJoin("Falha ao iniciar a entrada. Tente novamente.") end
        end)
        return true
    end
    function ui.cleanup()
        if ui.closed then return end
        ui.closed = true
        ui.generation += 1
        ui.searching, ui.joining = false, false
        for _, connection in ipairs(ui.links) do connection:Disconnect() end
        table.clear(ui.links)
        table.clear(ui.items)
        table.clear(ui.byId)
    end

    ui.tab = button(panel,"Serve","",9,297,160,40)
    configTab.Position = UDim2.fromOffset(9,345)
    ui.tab.TextSize, ui.tab.BackgroundTransparency = 12, 1
    ui.tab.BackgroundColor3 = Color3.fromRGB(219,234,255)
    corner(ui.tab,6)
    ui.outline = stroke(ui.tab,1)
    ui.label = text(ui.tab,"Label","Serve",42,0,110,40,12,Color3.fromRGB(161,170,184))
    ui.indicator = create("Frame",{Position=UDim2.fromOffset(0,9),Size=UDim2.fromOffset(2,22),
        BackgroundColor3=Color3.fromRGB(203,221,235),BorderSizePixel=0,Visible=false},ui.tab)
    corner(ui.indicator,2)
    ui.iconParts = {}
    for i=1,3 do
        local rack = create("Frame",{Position=UDim2.fromOffset(15,10+i*6),Size=UDim2.fromOffset(16,4),
            BackgroundColor3=Color3.fromRGB(161,170,184),BorderSizePixel=0},ui.tab)
        corner(rack,1)
        ui.iconParts[i] = rack
    end
    ui.content = create("Frame",{Name="ServeSettings",Position=UDim2.fromOffset(200,68),
        Size=UDim2.fromOffset(418,348),BackgroundTransparency=1,Visible=false},panel)
    text(ui.content,"SectionTitle","SERVIDORES PUBLICOS",4,0,410,18,10,Color3.fromRGB(149,169,187))
    local filters = create("Frame",{Name="ServerFilters",Position=UDim2.fromOffset(0,22),
        Size=UDim2.fromOffset(418,42),BackgroundColor3=Color3.fromRGB(220,231,250),
        BackgroundTransparency=0.95,BorderSizePixel=0},ui.content)
    corner(filters,10)
    stroke(filters,0.9)
    text(filters,"Label","Maximo de jogadores",16,0,174,42,12)
    ui.limitBox = create("TextBox",{Name="PlayerLimit",Position=UDim2.fromOffset(192,9),
        Size=UDim2.fromOffset(44,24),Text="1",ClearTextOnFocus=false,Font=Enum.Font.GothamBold,
        TextSize=12,TextColor3=Color3.fromRGB(220,232,245),BackgroundColor3=Color3.fromRGB(12,19,28),
        BackgroundTransparency=0.32,BorderSizePixel=0},filters)
    corner(ui.limitBox,7)
    stroke(ui.limitBox,0.88)
    ui.searchButton = button(filters,"SearchServers","Buscar",250,7,156,28)
    ui.searchButton.TextSize, ui.searchButton.BackgroundTransparency = 12,0.25
    corner(ui.searchButton,7)
    stroke(ui.searchButton,0.85)
    text(ui.content,"LimitHint","0 = vazio | 1 = uma pessoa antes de voce entrar",4,69,410,16,10,Color3.fromRGB(149,169,187))
    ui.resultsLabel = text(ui.content,"ResultsTitle","Resultados",4,89,410,18,11,Color3.fromRGB(190,206,222))
    ui.resultsLabel.TextTruncate = Enum.TextTruncate.AtEnd
    ui.scroll = create("ScrollingFrame",{Name="ServerList",Position=UDim2.fromOffset(0,112),
        Size=UDim2.fromOffset(418,186),CanvasSize=UDim2.fromOffset(0,0),BackgroundTransparency=1,
        BorderSizePixel=0,ScrollBarThickness=4,ScrollBarImageColor3=Color3.fromRGB(149,169,187),
        ElasticBehavior=Enum.ElasticBehavior.Never,ScrollingDirection=Enum.ScrollingDirection.Y},ui.content)
    ui.empty = text(ui.scroll,"Empty","Clique em Buscar para procurar servidores.",8,0,398,136,12,Color3.fromRGB(161,176,193))
    ui.empty.TextWrapped, ui.empty.TextXAlignment = true,Enum.TextXAlignment.Center
    ui.moreButton = button(ui.content,"MoreServers","Mais resultados",0,308,418,30)
    ui.moreButton.TextSize, ui.moreButton.BackgroundTransparency = 12,0.25
    corner(ui.moreButton,7)
    stroke(ui.moreButton,0.85)
    for i=1,6 do
        local root = create("Frame",{Name="ServerRow"..i,Size=UDim2.new(1,-10,0,48),
            BackgroundColor3=Color3.fromRGB(220,231,250),BackgroundTransparency=0.95,
            BorderSizePixel=0,Visible=false},ui.scroll)
        corner(root,8)
        stroke(root,0.92)
        local row = {root=root}
        row.title = text(root,"Players","",12,4,270,20,12)
        row.detail = text(root,"Details","",12,25,270,16,10,Color3.fromRGB(149,169,187))
        row.enter = button(root,"JoinServer","Entrar",302,9,94,30)
        row.enter.TextSize, row.enter.BackgroundTransparency = 12,0.25
        corner(row.enter,7)
        stroke(row.enter,0.85)
        connect(row.enter.Activated,function() ui.join(row.id) end)
        ui.rows[i] = row
    end
    function ui.setTab(active, visible)
        ui.tab.BackgroundTransparency = active and 0.88 or 1
        ui.outline.Transparency = active and 0.92 or 1
        ui.indicator.Visible = active
        ui.label.TextColor3 = active and Color3.fromRGB(231,234,240) or Color3.fromRGB(161,170,184)
        for _, part in ipairs(ui.iconParts) do
            part.BackgroundColor3 = active and Color3.fromRGB(220,232,245) or Color3.fromRGB(161,170,184)
        end
        ui.content.Visible = active and visible
    end
    connect(ui.searchButton.Activated,function() ui.search(false) end)
    connect(ui.moreButton.Activated,function() ui.search(true) end)
    connect(ui.limitBox.FocusLost,function() ui.setLimit(ui.limitBox.Text) end)
    connect(ui.scroll:GetPropertyChangedSignal("CanvasPosition"),ui.render)
    connect(teleportService.TeleportInitFailed,function(player,_,_,placeId)
        if player == localPlayer and ui.joining and (placeId == nil or placeId == game.PlaceId) then
            ui.finishJoin("Entrada recusada. Atualize e escolha outro servidor.")
        end
    end)
    connect(gui.Destroying,ui.cleanup)
    ui.render()
end


do
    for i,tab in ipairs({main,eggsTab,autoFarm.tab,missions.tab,troll.tab,misc,serverBrowser.tab,configTab}) do
        tab.Position = UDim2.fromOffset(9,57+(i-1)*43)
    end
end

local fitScreen
local dragging, dragStart, startPosition = false, nil, nil
local minimized = false
local activeTab = "Main"
local minimizedPosition = env.CpioaMinimizedPosition or UDim2.fromScale(0.5, 0.5)

local function applyTabVisuals()
	local isMain = activeTab == "Main"
	local isOvos = activeTab == "Ovos"
	local isMisc = activeTab == "Misc"
	local isConfig = activeTab == "Config"
    local isServe = activeTab == "Serve"
    local isFarm = activeTab == "Farm"
	local activeText = Color3.fromRGB(231, 234, 240)
	local inactiveText = Color3.fromRGB(161, 170, 184)
	local activeIcon = Color3.fromRGB(220, 232, 245)
	heading.Text = activeTab
    local isMissions = activeTab == "Missoes"
    missions.tab.BackgroundTransparency = isMissions and 0.88 or 1
    missions.tabStroke.Transparency = isMissions and 0.92 or 1
    missions.indicator.Visible = isMissions
    missions.tabLabel.TextColor3 = isMissions and activeText or inactiveText
    missions.tabIcon.TextColor3 = isMissions and activeIcon or inactiveText
    missions.page.Visible = (not minimized) and isMissions
    local isTroll = activeTab == "Troll"
    troll.tab.BackgroundTransparency = isTroll and 0.88 or 1
    troll.tabStroke.Transparency = isTroll and 0.92 or 1
    troll.indicator.Visible = isTroll
    troll.tabLabel.TextColor3 = isTroll and activeText or inactiveText
    troll.tabIcon.TextColor3 = isTroll and activeIcon or inactiveText
    troll.page.Visible = (not minimized) and isTroll
	autoFarm.tab.BackgroundTransparency = isFarm and 0.88 or 1
	autoFarm.tabStroke.Transparency = isFarm and 0.92 or 1
	autoFarm.indicator.Visible = isFarm
	autoFarm.tabLabel.TextColor3 = isFarm and activeText or inactiveText
	autoFarm.tabIcon.TextColor3 = isFarm and activeIcon or inactiveText
	autoFarm.page.Visible = (not minimized) and isFarm

	main.BackgroundTransparency = isMain and 0.88 or 1
	mainStroke.Transparency = isMain and 0.92 or 1
	indicator.Visible = isMain
	mainLabel.TextColor3 = isMain and activeText or inactiveText
	for _, part in ipairs(mainIconParts) do
		part.BackgroundColor3 = isMain and activeIcon or inactiveText
	end

	eggsTab.BackgroundTransparency = isOvos and 0.88 or 1
	eggsStroke.Transparency = isOvos and 0.92 or 1
	eggsIndicator.Visible = isOvos
	eggsLabel.TextColor3 = isOvos and activeText or inactiveText
	eggsIconStroke.Color = isOvos and activeIcon or inactiveText
	eggsIconDot.BackgroundColor3 = isOvos and activeIcon or inactiveText

	misc.BackgroundTransparency = isMisc and 0.88 or 1
	miscStroke.Transparency = isMisc and 0.92 or 1
	miscIndicator.Visible = isMisc
	miscLabel.TextColor3 = isMisc and activeText or inactiveText
	for _, part in ipairs(miscIconParts) do
		part.BackgroundColor3 = isMisc and activeIcon or inactiveText
	end

	configTab.BackgroundTransparency = isConfig and 0.88 or 1
	configStroke.Transparency = isConfig and 0.92 or 1
	configIndicator.Visible = isConfig
	configLabel.TextColor3 = isConfig and activeText or inactiveText
	for _, part in ipairs(configIconParts) do
		part.BackgroundColor3 = isConfig and activeIcon or inactiveText
	end

	content.Visible = (not minimized) and isMain
	eggsContent.Visible = (not minimized) and isOvos
	miscContent.Visible = (not minimized) and isMisc
	configContent.Visible = (not minimized) and isConfig
    serverBrowser.setTab(isServe, not minimized)
    if minimized or not isFarm then
        autoFarm.rarityMenu.Visible = false
        autoFarm.rarityDismiss.Visible = false
        autoFarm.rarityArrow.Text = "v"
    end
	if minimized or not isMain then
		priorityMenu.Visible = false
	end
	if minimized or not isOvos then
		espFilterMenu.Visible = false
	end
end

local function selectTab(tabName)
    if tabName == "Troll" then
        activeTab = "Troll"
	elseif tabName == "Missoes" then
        activeTab = "Missoes"
    elseif tabName == "Farm" then
		activeTab = "Farm"
	elseif tabName == "Ovos" then
		activeTab = "Ovos"
	elseif tabName == "Misc" then
		activeTab = "Misc"
	elseif tabName == "Serve" then
        activeTab = "Serve"
	elseif tabName == "Config" then
		activeTab = "Config"
	else
		activeTab = "Main"
	end
	applyTabVisuals()
end

local function setMinimized(value)
	dragging = false
	if minimized then
		minimizedPosition = panel.Position
		env.CpioaMinimizedPosition = minimizedPosition
	end
	minimized = value
	panel.Size = UDim2.fromOffset(640, minimized and 57 or 427)
	main.Visible = not minimized
	autoFarm.tab.Visible = not minimized
    missions.tab.Visible = not minimized
    troll.tab.Visible = not minimized
	eggsTab.Visible = not minimized
	misc.Visible = not minimized
	configTab.Visible = not minimized
    serverBrowser.tab.Visible = not minimized
	applyTabVisuals()
	brand.Position = UDim2.fromOffset(19, minimized and 18 or 19)
	brand.TextXAlignment = minimized and Enum.TextXAlignment.Center or Enum.TextXAlignment.Left
	brand.Size = UDim2.fromOffset(minimized and 140 or 150, 21)
	if fitScreen then
		fitScreen()
	end
	panel.Position = minimized and minimizedPosition or UDim2.fromScale(0.5, 0.5)
end

table.insert(connections, minimize.Activated:Connect(function()
	setMinimized(not minimized)
end))
table.insert(connections, main.Activated:Connect(function()
	selectTab("Main")
	if minimized then
		setMinimized(false)
	end
end))
table.insert(connections, eggsTab.Activated:Connect(function()
	selectTab("Ovos")
	if minimized then
		setMinimized(false)
	end
end))
table.insert(connections, misc.Activated:Connect(function()
	selectTab("Misc")
	if minimized then
		setMinimized(false)
	end
end))
table.insert(connections, configTab.Activated:Connect(function()
	selectTab("Config")
	if minimized then
		setMinimized(false)
	end
end))

table.insert(connections,troll.tab.Activated:Connect(function()
    selectTab("Troll")
    if minimized then setMinimized(false) end
end))
table.insert(connections, missions.tab.Activated:Connect(function()
    selectTab("Missoes")
    if minimized then setMinimized(false) end
    if missions.refresh then missions.refresh(os.clock(),true) end
end))
table.insert(connections, autoFarm.tab.Activated:Connect(function()
    selectTab("Farm")
    if autoFarm.refreshCatalog then autoFarm.refreshCatalog() end
    if minimized then setMinimized(false) end
end))
table.insert(connections, serverBrowser.tab.Activated:Connect(function()
    selectTab("Serve")
    if minimized then setMinimized(false) end
end))
applyTabVisuals()

local function beginDrag(inputObj)
	if inputObj.UserInputType == Enum.UserInputType.MouseButton1
		or inputObj.UserInputType == Enum.UserInputType.Touch then
		dragging = true
		dragStart = inputObj.Position
		startPosition = panel.Position
	end
end

table.insert(connections, header.InputBegan:Connect(beginDrag))
table.insert(connections, brandBar.InputBegan:Connect(beginDrag))
table.insert(connections, UserInputService.InputEnded:Connect(function(inputObj)
	if inputObj.UserInputType == Enum.UserInputType.MouseButton1
		or inputObj.UserInputType == Enum.UserInputType.Touch then
		dragging = false
	end
end))
table.insert(connections, UserInputService.InputChanged:Connect(function(inputObj)
	if dragging and (inputObj.UserInputType == Enum.UserInputType.MouseMovement
		or inputObj.UserInputType == Enum.UserInputType.Touch) then
		local delta = inputObj.Position - dragStart
		panel.Position = UDim2.new(
			startPosition.X.Scale,
			startPosition.X.Offset + delta.X,
			startPosition.Y.Scale,
			startPosition.Y.Offset + delta.Y
		)
		if minimized then
			minimizedPosition = panel.Position
			env.CpioaMinimizedPosition = minimizedPosition
		end
	end
end))

local cameraConnection
fitScreen = function()
	local camera = Workspace.CurrentCamera
	if camera then
		local viewport = camera.ViewportSize
		scale.Scale = math.min(
			1,
			math.max(0.1, (viewport.X - 32) / 640),
			math.max(0.1, (viewport.Y - 80) / 427)
		)
		panel.Position = minimized and minimizedPosition or UDim2.fromScale(0.5, 0.5)
	end
end

local function watchCamera()
	if cameraConnection then
		cameraConnection:Disconnect()
		cameraConnection = nil
	end
	if Workspace.CurrentCamera then
		cameraConnection = Workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(fitScreen)
	end
	fitScreen()
end

table.insert(connections, Workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(watchCamera))
watchCamera()

-- Movement, Anti-Trap, ContentCatalog Bypass & Safe Carry
local charConnections = {}
local eggSignalConns = {}
local wasSpeedMoving = false
local lastTrapSweep = 0
local disarmedTraps = 0
local hadObbyAttr = Workspace:GetAttribute("ClientObbyAntiTp")

local SUSPEND_TOKEN = {}
local acSuspendTable = nil
local acRecord = nil

local carry = {
	isCarrying = false,
	areaId = nil,
	uid = nil,
	known = false,
}

local function flag(name)
	return gui:GetAttribute(name) == true
end

local function numAttr(name, fallback)
	local v = gui:GetAttribute(name)
	return type(v) == "number" and v or fallback
end

local function clearCharConns()
	for _, conn in ipairs(charConnections) do
		if conn and conn.Disconnect then
			pcall(function()
				conn:Disconnect()
			end)
		end
	end
	table.clear(charConnections)
end

local function getCharacterParts()
	local char = localPlayer.Character
	if not char then
		return nil, nil, nil
	end
	local hum = char:FindFirstChildOfClass("Humanoid")
	local hrp = char:FindFirstChild("HumanoidRootPart")
	if not hum or not hrp or not hrp:IsA("BasePart") or hum.Health <= 0 then
		return nil, nil, nil
	end
	return char, hum, hrp
end

local function getSeparationLine()
	local world = Workspace:FindFirstChild("World")
	local areas = world and world:FindFirstChild("Areas")
	local line = areas and areas:FindFirstChild("SeparationLine")
	return (line and line:IsA("BasePart")) and line or nil
end

-- localiza tabela interna de suspensao e record do ContentCatalog mantendo heartbeat ProbeSatchel ativo
local function findAcSuspendTable()
	if not getconnections or not getupvalues or not getconstants then
		return nil, nil
	end
	for _, conn in ipairs(getconnections(RunService.PostSimulation)) do
		local fn = conn.Function
		if type(fn) == "function" then
			local src = debug.info and debug.info(fn, "s") or ""
			if src:find("ContentCatalog", 1, true) and not src:find("ContentCatalog.", 1, true) then
				local ok, ups = pcall(getupvalues, fn)
				if ok and type(ups) == "table" then
					local foundSuspend, foundRecord = nil, nil
					for _, upVal in pairs(ups) do
						if
							type(upVal) == "table"
							and not table.isfrozen(upVal)
							and rawget(upVal, "ValidationLocked") ~= nil
							and rawget(upVal, "MovementMode") ~= nil
						then
							foundRecord = upVal
						elseif type(upVal) == "function" and not foundSuspend then
							local okC, consts = pcall(getconstants, upVal)
							if okC and type(consts) == "table" then
								local hasNext, hasAttr = false, false
								for _, cv in pairs(consts) do
									if cv == "next" then
										hasNext = true
									elseif cv == "GetAttribute" then
										hasAttr = true
									end
								end
								if hasNext and hasAttr then
									local okU2, subUps = pcall(getupvalues, upVal)
									if okU2 and type(subUps) == "table" then
										local confirmed = false
										for _, sv in pairs(subUps) do
											if type(sv) == "table" and table.find(sv, "InBossArena") then
												confirmed = true
												break
											end
										end
										if confirmed then
											for _, sv in pairs(subUps) do
												if
													type(sv) == "table"
													and not table.isfrozen(sv)
													and not table.find(sv, "InBossArena")
													and not (type(sv[1]) == "number" and type(sv[2]) == "table")
												then
													foundSuspend = sv
													break
												end
											end
										end
									end
								end
							end
						end
					end
					if foundSuspend or foundRecord then
						return foundSuspend, foundRecord
					end
				end
			end
		end
	end
	return nil, nil
end

acSuspendTable, acRecord = findAcSuspendTable()

local function setAcValidationLock(locked)
	if acRecord == nil then
		local sTbl, rTbl = findAcSuspendTable()
		acSuspendTable = acSuspendTable or sTbl
		acRecord = acRecord or rTbl
	end
	if type(acRecord) == "table" then
		pcall(function()
			if locked then
				acRecord.ValidationLocked = true
				acRecord.MovementMode = "Initializing"
			else
				acRecord.ValidationLocked = false
			end
		end)
	end
end

local eggs = {
	byUid = {},
	promptOriginals = {},
	hadFastPickupAttr = Workspace:GetAttribute("FastEggPickupTime"),
	lastPromptSweep = 0,
	lastUiRefresh = 0,
	eggStateMod = nil,
	assetsMod = nil,
	areasMod = nil,
	mutationsMod = nil,
	balanceMod = nil,
	slotIdentityMod = nil,
	saveMod = nil,
	espPool = {},
	espLayer = nil,
}

local cleaned = false
local syncAntiCheatBypass
local loadEggModules
local autoEvents

local STEAL_CORRIDOR_Z = -363.92
local STEAL_VOID_POS = Vector3.new(5954.285, 17002.164, 15683.981)
local STEAL_LIFT_Y = 42.6
local STEAL_OUT_STEP = 1500
local STEAL_OUT_PAUSE = 0.02
local STEAL_HOLD_EGG = 0.60
local STEAL_VOID_TIMEOUT = 1.5
local STEAL_RET_STEP = 320
local STEAL_RET_PAUSE = 0.074
local STEAL_DROP_HOLD = 0.20
local STEAL_REGRAB_HOLD = 0.22
local STEAL_DROP_WAITS = { 0.20, 0.42, 0.68 }
local STEAL_DROP_POINTS = {
	Vector3.new(590.43, 71.02, -416.29),
	Vector3.new(596.67, 71.02, -323.25),
	Vector3.new(583.50, 71.02, -371.58),
}

local autoSteal = {
	active = false,
	token = 0,
	claimed = 0,
	dropIdx = 0,
	lockedAc = false,
	lastClaimedAt = 0,
	lastRelocateAt = 0,
	lastRelocatePos = nil,
	lastDeliveryFailedAt = 0,
	lastInvFullAt = 0,
	lastError = nil,
	skipUntil = {},
    leftDropped = {},
	status = "Steal: pronto",
	statusColor = Color3.fromRGB(175, 190, 208),
}

local function setStealStatus(txt, col)
	autoSteal.status = txt
	autoSteal.statusColor = col or Color3.fromRGB(175, 190, 208)
	if stealStatusLabel and stealStatusLabel.Parent then
		stealStatusLabel.Text = txt
		stealStatusLabel.TextColor3 = autoSteal.statusColor
	end
end

local function refreshStealCount()
	if stealCountLabel and stealCountLabel.Parent then
		stealCountLabel.Text = string.format("Entregues: %d", autoSteal.claimed)
	end
end

function autoSteal.isAlive(myToken)
	return autoSteal.token == myToken and (flag("AutoStealEnabled") or autoSteal.manualUid ~= nil) and not cleaned
end

function autoSteal.sleep(seconds, myToken)
	local deadline = os.clock() + seconds
	while os.clock() < deadline do
		if not autoSteal.isAlive(myToken) then
			return false
		end
		task.wait(math.min(0.05, math.max(0.01, deadline - os.clock())))
	end
	return autoSteal.isAlive(myToken)
end

function autoSteal.getSepX()
	local line = getSeparationLine()
	return line and line.Position.X or 552.2
end

function autoSteal.getStartPos()
	return Vector3.new(autoSteal.getSepX() - 23.86, 70.57, STEAL_CORRIDOR_Z)
end

function autoSteal.safeReadCarry(eggState)
	if eggState and type(eggState.ReadCarryState) == "function" then
		local okS, st = pcall(eggState.ReadCarryState)
		if okS and type(st) == "table" and type(st.IsCarrying) == "boolean" then
			return st
		end
	end
	return nil
end

function autoSteal.readLiveEgg(eggState, uid)
	if eggState and type(eggState.ReadFieldEgg) == "function" then
		local okR, rec = pcall(eggState.ReadFieldEgg, uid)
		if okR and type(rec) == "table" then
			return rec
		end
	end
	return eggs.byUid[uid]
end

function autoSteal.tpTo(pos, myToken)
	if not autoSteal.isAlive(myToken) then
		return false
	end
	local char, hum, hrp = getCharacterParts()
	if not char or not hum or not hrp then
		return false
	end
	autoSteal.lockedAc = true
	setAcValidationLock(true)
	if hrp.Anchored then
		hrp.Anchored = false
	end
	if hum.PlatformStand then
		hum.PlatformStand = false
	end
	if hum.Sit then
		hum.Sit = false
	end
	hrp.AssemblyLinearVelocity = Vector3.zero
	hrp.AssemblyAngularVelocity = Vector3.zero
	hrp.CFrame = CFrame.new(pos)
	return true
end

function autoSteal.hopCorridorX(targetX, cruiseY, stepSize, pauseSec, myToken, checkFn)
	local _, _, hrp = getCharacterParts()
	if not hrp then
		return false
	end
	local curX = hrp.Position.X
	local dir = targetX >= curX and 1 or -1
	while (targetX - curX) * dir > stepSize + 24 do
		if not autoSteal.isAlive(myToken) then
			return false
		end
		if checkFn and not checkFn() then
			return false
		end
		curX += dir * stepSize
		if not autoSteal.tpTo(Vector3.new(curX, cruiseY, STEAL_CORRIDOR_Z), myToken) then
			return false
		end
		if not autoSteal.sleep(pauseSec, myToken) then
			return false
		end
	end
	return autoSteal.isAlive(myToken)
end


function autoSteal.returnSafe(myToken)
	if not autoSteal.isAlive(myToken) then return false end
	if autoSteal.dropOnlyUid and autoSteal.dropPickupSent then return false end
	local _, _, hrp = getCharacterParts()
	if not hrp then return false end
	local startPos = autoSteal.getStartPos()
	if hrp.Position.X > 640 then
		local returned = autoSteal.hopCorridorX(startPos.X, math.max(hrp.Position.Y, startPos.Y + STEAL_LIFT_Y), STEAL_RET_STEP, STEAL_RET_PAUSE, myToken)
		if not returned then return false end
	end
	if not autoSteal.isAlive(myToken) then return false end
	return autoSteal.tpTo(startPos, myToken)
end

function autoSteal.markSkip(uid, seconds)
	autoSteal.skipUntil[uid] = os.clock() + (seconds or 8)
end

local function isBetterStealCandidate(a, b, mode)
	if not b then
		return true
	end
	if mode == "Best Value" or mode == "Minimum Income" then
		if a.income ~= b.income then
			return a.income > b.income
		end
		if a.rank ~= b.rank then
			return a.rank > b.rank
		end
		return a.dist < b.dist
	elseif mode == "Heaviest Weight" then
		if a.weight ~= b.weight then
			return a.weight > b.weight
		end
		if a.scale ~= b.scale then
			return a.scale > b.scale
		end
		return a.income > b.income
	elseif mode == "Largest Size" then
		if a.scale ~= b.scale then
			return a.scale > b.scale
		end
		if a.weight ~= b.weight then
			return a.weight > b.weight
		end
		return a.income > b.income
	elseif mode == "Mutations" then
		if a.hasMut ~= b.hasMut then
			return a.hasMut > b.hasMut
		end
		if a.mutMult ~= b.mutMult then
			return a.mutMult > b.mutMult
		end
		if a.mutCount ~= b.mutCount then
			return a.mutCount > b.mutCount
		end
		return a.income > b.income
	elseif mode == "Highest Area" then
		if a.areaOrder ~= b.areaOrder then
			return a.areaOrder > b.areaOrder
		end
		if a.rank ~= b.rank then
			return a.rank > b.rank
		end
		return a.income > b.income
	elseif mode == "Nearest" then
		if a.dist ~= b.dist then
			return a.dist < b.dist
		end
		if a.income ~= b.income then
			return a.income > b.income
		end
		return a.rank > b.rank
	elseif mode == "Furthest" then
		if a.posX ~= b.posX then
			return a.posX > b.posX
		end
		if a.income ~= b.income then
			return a.income > b.income
		end
		return a.rank > b.rank
	else
		-- Highest Rarity (default)
		if a.rank ~= b.rank then
			return a.rank > b.rank
		end
		if a.mutMult ~= b.mutMult then
			return a.mutMult > b.mutMult
		end
		if a.income ~= b.income then
			return a.income > b.income
		end
		return a.dist < b.dist
	end
end

function autoSteal.pickTarget(originPos)
	local now = os.clock()
	local mode = tostring(gui:GetAttribute("StealPriority") or "Highest Rarity")
	local minIncome = numAttr("StealMinIncome", 0)
	local isIndexMode = (mode == "Indice")
	local idxTbl = isIndexMode and eggs.getIndexTable() or nil
	local ownedEggs = isIndexMode and eggs.getOwnedEggSet() or nil
	local refPos = originPos or autoSteal.getStartPos()
	local bestCand = nil
	for uid, rec in pairs(eggs.byUid) do
		local skipAt = autoSteal.skipUntil[uid]
		if skipAt and now >= skipAt then
			autoSteal.skipUntil[uid] = nil
			skipAt = nil
		end
		if not autoSteal.leftDropped[uid] and not skipAt and rec and (rec.State == "Slot" or rec.State == "Dropped") and eggs.isMainCorridorEgg(rec) and eggs.isReachableEgg(rec, originPos) then
			if isIndexMode and not eggs.isMissingFromIndex(rec, idxTbl, ownedEggs) then
				continue
			end
			local p = rec.BottomCFrame.Position
			local rank = eggs.getMeta(rec.AssetCategory)
			local muts = eggs.getMutations(rec)
			local mutCount = #muts + (rec.HasParasite == true and 1 or 0)
			local mutMult = eggs.getMutationMult(rec, muts)
			local scale = type(rec.AssetScale) == "number" and rec.AssetScale or 1
			local income = eggs.getIncome(rec, scale, muts, mutMult)
			if mode == "Minimum Income" and minIncome > 0 and income < minIncome then
				continue
			end
			local cand = {
				rec = rec,
				rank = rank,
				mutCount = mutCount,
				hasMut = mutCount > 0 and 1 or 0,
				mutMult = mutMult,
				scale = scale,
				income = income,
				weight = eggs.getWeightKg(rec, scale),
				areaOrder = eggs.getAreaOrder(rec.AreaId),
				posX = p.X,
				dist = (p - refPos).Magnitude,
			}
			if isBetterStealCandidate(cand, bestCand, mode) then
				bestCand = cand
			end
		end
	end
	return bestCand and bestCand.rec or nil
end

function autoSteal.slotKeyFor(rec)
	if rec and eggs.slotIdentityMod and type(eggs.slotIdentityMod.LooksLikeFirstAreaUid) == "function" then
		local okF, isFirst = pcall(eggs.slotIdentityMod.LooksLikeFirstAreaUid, rec.Uid)
		if okF and isFirst and type(eggs.slotIdentityMod.SlotKey) == "function" then
			local okK, k = pcall(eggs.slotIdentityMod.SlotKey, rec.AreaId, rec.NestId)
			if okK then
				return k
			end
		end
	end
	return nil
end


function autoSteal.waitCarryState(eggState, targetCarrying, timeoutSec, myToken, expectedUid)
	local deadline = os.clock() + timeoutSec
	while os.clock() < deadline do
		if not autoSteal.isAlive(myToken) then return false end
		local st = autoSteal.safeReadCarry(eggState)
		local carryingNow, currentUid
		if st then
			carryingNow = st.IsCarrying
			currentUid = st.Uid
		elseif carry.known then
			carryingNow = carry.isCarrying
			currentUid = carry.uid
		end
		if carryingNow == targetCarrying and (not targetCarrying or expectedUid == nil or currentUid == expectedUid) then
			return true
		end
		task.wait(0.03)
	end
	return false
end


function autoSteal.tryGrabEgg(eggState, uid, slotKey, myToken)
	if type(uid) ~= "string" or type(eggState) ~= "table" or type(eggState.CarryFieldEgg) ~= "function" then
		return false
	end
	local invMark = autoSteal.lastInvFullAt
	for attempt = 1, 2 do
		if not autoSteal.isAlive(myToken) then return false end
		local current = autoSteal.safeReadCarry(eggState)
		if current and current.IsCarrying then
			return current.Uid == uid
		end
		if autoSteal.dropOnlyUid == uid then autoSteal.dropPickupSent = true end
		local ok, accepted, reason = pcall(eggState.CarryFieldEgg, uid, slotKey)
		if not autoSteal.isAlive(myToken) then return false end
		if ok and accepted == true and autoSteal.waitCarryState(eggState, true, 0.35, myToken, uid) then
			return true
		end
		if not ok then autoSteal.lastError = tostring(accepted)
		elseif accepted ~= true and reason ~= nil then autoSteal.lastError = tostring(reason) end
		if autoSteal.lastInvFullAt > invMark then return false end
		if attempt == 1 and not autoSteal.sleep(0.1, myToken) then return false end
	end
	return false
end

function autoSteal.deliverViaRelay(eggState, carryUid, myToken)
	if not autoSteal.isAlive(myToken) or type(carryUid) ~= "string" or autoSteal.leftDropped[carryUid] then return false end
	local initialCarry = autoSteal.safeReadCarry(eggState)
	if not initialCarry or not initialCarry.IsCarrying or initialCarry.Uid ~= carryUid then return false end
	local claimMark = autoSteal.lastClaimedAt
	autoSteal.dropIdx = (autoSteal.dropIdx % #STEAL_DROP_POINTS) + 1
	local dropPt = STEAL_DROP_POINTS[autoSteal.dropIdx]
	local startPos = autoSteal.getStartPos()

	setStealStatus("Steal: voltando rapido...", Color3.fromRGB(162, 224, 188))
	local _, _, hrp0 = getCharacterParts()
	if hrp0 and hrp0.Position.X <= 640 then
		if autoSteal.sleep(0.18, myToken) then
			local failMark = autoSteal.lastDeliveryFailedAt
			autoSteal.tpTo(startPos, myToken)
			local w0 = os.clock()
			while os.clock() - w0 < 0.85 do
				if not autoSteal.isAlive(myToken) then
					return false
				end
				if autoSteal.lastClaimedAt > claimMark then
					return true
				end
				local stCheck = autoSteal.safeReadCarry(eggState)
				if autoSteal.lastDeliveryFailedAt > failMark then return false end
				if stCheck and stCheck.IsCarrying and stCheck.Uid ~= carryUid then return false end
				task.wait(0.03)
			end
		end
		if not autoSteal.isAlive(myToken) then return false end
		local stPost = autoSteal.safeReadCarry(eggState)
		if stPost and not stPost.IsCarrying then
			return autoSteal.lastClaimedAt > claimMark
		end
	end

	local retCruiseY = math.max(hrp0 and hrp0.Position.Y or dropPt.Y, dropPt.Y)
	if retCruiseY < dropPt.Y + STEAL_LIFT_Y then
		retCruiseY = dropPt.Y + STEAL_LIFT_Y
	end

	local flewBack = autoSteal.hopCorridorX(dropPt.X, retCruiseY, STEAL_RET_STEP, STEAL_RET_PAUSE, myToken, function()
		local st = autoSteal.safeReadCarry(eggState)
		return st ~= nil and st.IsCarrying == true and st.Uid == carryUid
	end)
	if not flewBack then
		if autoSteal.lastClaimedAt > claimMark then
			return true
		end
		autoSteal.returnSafe(myToken)
		return false
	end

	for attempt = 1, #STEAL_DROP_WAITS do
		if not autoSteal.isAlive(myToken) then
			return false
		end
		local stNow = autoSteal.safeReadCarry(eggState)
		if stNow and not stNow.IsCarrying then
			return autoSteal.lastClaimedAt > claimMark
		end
		if not stNow or stNow.Uid ~= carryUid then return false end
		local uid = carryUid

		setStealStatus("Steal: relay na entrada...", Color3.fromRGB(162, 224, 188))
		if not autoSteal.tpTo(dropPt + Vector3.new(0, 2.5, 0), myToken) then
			return false
		end
		if not autoSteal.sleep(STEAL_DROP_HOLD, myToken) then
			return false
		end

		local okDrop, acceptedDrop = pcall(eggState.DropFieldEgg, "PlayerRequest")
		if not autoSteal.isAlive(myToken) then return false end
		if not okDrop or acceptedDrop ~= true then return false end
		if not autoSteal.waitCarryState(eggState, false, 0.75, myToken) then
			if autoSteal.lastClaimedAt > claimMark then
				return true
			end
			autoSteal.returnSafe(myToken)
			return false
		end
		if not autoSteal.sleep(0.03, myToken) then
			return false
		end

		local preDropRec = uid and autoSteal.readLiveEgg(eggState, uid) or nil
		local preDropPos = preDropRec and typeof(preDropRec.BottomCFrame) == "CFrame" and preDropRec.BottomCFrame.Position or nil
		if not preDropRec or not preDropPos or preDropPos.X > 690 then
			autoSteal.tpTo(startPos, myToken)
			return false
		end

		local safeWait = STEAL_DROP_WAITS[attempt]
		autoSteal.tpTo(startPos, myToken)
		if not autoSteal.sleep(safeWait, myToken) then
			return false
		end

		local dropRec = uid and autoSteal.readLiveEgg(eggState, uid) or nil
		local dropPos = dropRec and typeof(dropRec.BottomCFrame) == "CFrame" and dropRec.BottomCFrame.Position or nil
		if not dropRec or not dropPos or dropPos.X > 690 then
			return false
		end

		autoSteal.tpTo(dropPos + Vector3.new(0, 3.0, 0), myToken)
		if not autoSteal.sleep(STEAL_REGRAB_HOLD, myToken) then
			return false
		end
		local regrabKey = (dropRec.State == "Slot") and autoSteal.slotKeyFor(dropRec) or nil
		if not autoSteal.tryGrabEgg(eggState, uid, regrabKey, myToken) then
			autoSteal.tpTo(startPos, myToken)
			return false
		end
		if not autoSteal.sleep(0.02, myToken) then
			return false
		end

		local failMark = autoSteal.lastDeliveryFailedAt
		autoSteal.tpTo(startPos, myToken)
		local waitStart = os.clock()
		local _, humClaim = getCharacterParts()
		while os.clock() - waitStart < 1.15 do
			if not autoSteal.isAlive(myToken) then return false end
			if autoSteal.lastClaimedAt > claimMark then
				if humClaim then
					humClaim:Move(Vector3.zero, false)
				end
				return true
			end
			local stCheck = autoSteal.safeReadCarry(eggState)
			if stCheck and not stCheck.IsCarrying then
				if humClaim then
					humClaim:Move(Vector3.zero, false)
				end
				if autoSteal.lastDeliveryFailedAt > failMark then break end
				task.wait(0.02)
				continue
			end
			if not stCheck or stCheck.Uid ~= carryUid then return false end
			local dt = os.clock() - waitStart
			if humClaim then
				humClaim:Move(Vector3.new(-1, 0, 0), false)
			end
			if dt > 0.14 then
				local wobbleX = startPos.X - math.min((dt - 0.14) * 14, 4.0)
				autoSteal.tpTo(Vector3.new(wobbleX, startPos.Y, STEAL_CORRIDOR_Z), myToken)
			end
			task.wait(0.02)
		end
		if not autoSteal.isAlive(myToken) then return false end
		if humClaim then
			humClaim:Move(Vector3.zero, false)
		end

		local stAfter = autoSteal.safeReadCarry(eggState)
		if stAfter and not stAfter.IsCarrying then
			return autoSteal.lastClaimedAt > claimMark
		end
	end

	return autoSteal.lastClaimedAt > claimMark
end

function autoSteal.takeTarget(eggState, target, myToken)
	local tUid = target.Uid
	local eggPos = target.BottomCFrame.Position
	local standPos = Vector3.new(eggPos.X, eggPos.Y + 3.0, eggPos.Z)
	local startPos = autoSteal.getStartPos()

	local _, _, hrp = getCharacterParts()
	if not hrp then
		return false
	end
	if hrp.Position.X > 640 then
		setStealStatus("Steal: resetando base...", Color3.fromRGB(240, 200, 120))
		if not autoSteal.returnSafe(myToken) then
			return false
		end
		if not autoSteal.sleep(0.06, myToken) then
			return false
		end
	elseif hrp.Position.X > autoSteal.getSepX() - 4 then
		if not autoSteal.tpTo(startPos, myToken) then
			return false
		end
		if not autoSteal.sleep(0.05, myToken) then
			return false
		end
	elseif (hrp.Position - startPos).Magnitude > 18 or hrp.Position.Y > 82 then
		if not autoSteal.tpTo(startPos, myToken) then
			return false
		end
		if not autoSteal.sleep(0.04, myToken) then
			return false
		end
	end

	setStealStatus(string.format("Steal: %s (%s)", tostring(target.AssetCategory), tostring(target.AreaId)), Color3.fromRGB(162, 224, 188))
	local outCruiseY = math.max(startPos.Y, eggPos.Y) + STEAL_LIFT_Y
	local okHop = autoSteal.hopCorridorX(eggPos.X, outCruiseY, STEAL_OUT_STEP, STEAL_OUT_PAUSE, myToken, function()
		local live = autoSteal.readLiveEgg(eggState, tUid)
		return live ~= nil and (live.State == "Slot" or live.State == "Dropped")
	end)
	if not okHop then
		return false
	end

	if not autoSteal.tpTo(standPos, myToken) then
		return false
	end

	local holdStart = os.clock()
	while os.clock() - holdStart < STEAL_HOLD_EGG do
		if not autoSteal.isAlive(myToken) then
			return false
		end
		local liveNow = autoSteal.readLiveEgg(eggState, tUid)
		if not liveNow or (liveNow.State ~= "Slot" and liveNow.State ~= "Dropped") then
			return false
		end
		local _, humNow, hrpNow = getCharacterParts()
		if not humNow or not hrpNow then
			return false
		end
		if (hrpNow.Position - standPos).Magnitude > 6 then
			autoSteal.tpTo(standPos, myToken)
		else
			humNow.Sit = false
			humNow.PlatformStand = false
		end
		task.wait(0.025)
	end

	local livePreVoid = autoSteal.readLiveEgg(eggState, tUid)
	if not livePreVoid or (livePreVoid.State ~= "Slot" and livePreVoid.State ~= "Dropped") then
		return false
	end

	setStealStatus(string.format("Steal: void reset (%s)", tostring(target.AreaId)), Color3.fromRGB(162, 224, 188))
	local relocMark = autoSteal.lastRelocateAt
	if not autoSteal.tpTo(STEAL_VOID_POS, myToken) then
		return false
	end

	local waitRelocStart = os.clock()
	local relocated = false
	while os.clock() - waitRelocStart < STEAL_VOID_TIMEOUT do
		if not autoSteal.isAlive(myToken) then
			return false
		end
		local _, _, hrpNow = getCharacterParts()
		if autoSteal.lastRelocateAt > relocMark then
			relocated = true
			break
		end
		if hrpNow and hrpNow.Position.Y < 500 and (hrpNow.Position - eggPos).Magnitude < 100 then
			relocated = true
			break
		end
		task.wait(0.02)
	end
	if not relocated then
		if autoSteal.isAlive(myToken) then
			autoSteal.markSkip(tUid, 6)
			setStealStatus("Steal: reset sem resposta; recuperando", Color3.fromRGB(240, 200, 120))
			autoSteal.returnSafe(myToken)
		end
		return false
	end
	if not autoSteal.sleep(0.035, myToken) then return false end

	local _, _, hrpAfter = getCharacterParts()
	if not hrpAfter then
		return false
	end
	local distFromEgg = (hrpAfter.Position - eggPos).Magnitude
	if distFromEgg > 45 then
		autoSteal.markSkip(tUid, 6)
		autoSteal.returnSafe(myToken)
		return false
	end
	if distFromEgg > 10 then
		autoSteal.tpTo(standPos, myToken)
		if not autoSteal.sleep(0.025, myToken) then
			return false
		end
	end

	local liveGrab = autoSteal.readLiveEgg(eggState, tUid)
	if not liveGrab or (liveGrab.State ~= "Slot" and liveGrab.State ~= "Dropped") then
		return false
	end

	local invMark = autoSteal.lastInvFullAt
	local slotKey = autoSteal.slotKeyFor(liveGrab)
	if not autoSteal.tryGrabEgg(eggState, tUid, slotKey, myToken) then
		if autoSteal.lastInvFullAt > invMark then
			setStealStatus("Steal: inventario cheio", Color3.fromRGB(230, 145, 130))
			autoSteal.returnSafe(myToken)
			autoSteal.sleep(3.0, myToken)
			return false
		end
		autoSteal.markSkip(tUid, 10)
		autoSteal.returnSafe(myToken)
		return false
	end

	return tUid
end

function autoSteal.stealTarget(eggState, target, myToken)
    if autoSteal.leftDropped[target.Uid] then return false end
    local uid = autoSteal.takeTarget(eggState, target, myToken)
    if not uid or not autoSteal.isAlive(myToken) then return false end
    return autoSteal.deliverViaRelay(eggState, uid, myToken)
end


function autoSteal.stop(keepStatus)
    if grabDropControl.autoActive and grabDropControl.ownedToken == autoSteal.token then
        grabDropControl.stopAuto("Auto interrompido",false)
    end
	autoSteal.token += 1
	autoSteal.active = false
	local testRun = autoSteal.testRun
	if testRun then
		autoSteal.testRun = nil
		autoSteal.disconnectTest(testRun)
		autoSteal.lastTestResult = {
			uid = testRun.uid, success = false, cancelled = true,
			attempts = testRun.attempts, recoveries = testRun.recoveries,
			message = "Teste cancelado", at = os.clock(),
		}
	end
	if autoSteal.dropOnlyUid and not autoSteal.dropPickupSent then
		autoSteal.leftDropped[autoSteal.dropOnlyUid] = nil
	end
	autoSteal.dropOnlyUid, autoSteal.dropPickupSent = nil, nil
	autoSteal.manualUid = nil
	if autoSteal.lockedAc then
		autoSteal.lockedAc = false
		pcall(setAcValidationLock, false)
	end
	pcall(function()
		local _, hum = getCharacterParts()
		if hum then hum:Move(Vector3.zero, false) end
	end)
	if syncAntiCheatBypass then pcall(syncAntiCheatBypass) end
	pcall(grabDropControl.render, false)
	if not keepStatus then
		pcall(setStealStatus, "Steal: pronto", Color3.fromRGB(175, 190, 208))
	end
end

function autoSteal.start()
    if missions.current then missions.stop("Missao interrompida por outra automacao") end
    if missions.retiring then gui:SetAttribute("AutoStealEnabled",false) return end
    if autoFarm.active then autoFarm.disable("Farm interrompido para Auto Steal") end
    if autoSteal.dropOnlyUid then gui:SetAttribute("AutoStealEnabled", false) return end
	if autoSteal.active then
        if autoSteal.manualUid then autoSteal.stop(true) else return end
	end
	if flag("SpeedEnabled") then
		gui:SetAttribute("SpeedEnabled", false)
	end
	autoSteal.token += 1
	local myToken = autoSteal.token
	autoSteal.active = true
	autoSteal.lastError = nil
	table.clear(autoSteal.skipUntil)
	if syncAntiCheatBypass then
		pcall(syncAntiCheatBypass)
	end

	task.spawn(function()
		local ok, problem = xpcall(function()
			while autoSteal.isAlive(myToken) do
				local _, hum, hrp = getCharacterParts()
				if not hum or not hrp then
					setStealStatus("Steal: aguardando char", Color3.fromRGB(240, 200, 120))
					autoSteal.sleep(0.4, myToken)
					continue
				end

				local eggState = eggs.eggStateMod
				if not eggState then
					loadEggModules()
					eggState = eggs.eggStateMod
				end
				if not eggState then
					setStealStatus("Steal: sem EggState", Color3.fromRGB(230, 145, 130))
					autoSteal.sleep(0.8, myToken)
					continue
				end

				if hrp.Position.Y <= 40 or hrp.Position.Y >= 350 or hrp.Position.Z <= -700 or hrp.Position.Z >= 200 then
					setStealStatus("Steal: recuperando posicao", Color3.fromRGB(240, 200, 120))
					autoSteal.returnSafe(myToken)
					autoSteal.sleep(0.4, myToken)
					continue
				end

				local st = autoSteal.safeReadCarry(eggState)
				if st and st.IsCarrying then
					autoSteal.deliverViaRelay(eggState, st.Uid, myToken)
					autoSteal.sleep(0.25, myToken)
					continue
				end

				local target = autoSteal.pickTarget(hrp.Position)
				if not target then
					local mode = tostring(gui:GetAttribute("StealPriority") or "Highest Rarity")
					local minInc = numAttr("StealMinIncome", 0)
					if mode == "Minimum Income" and minInc > 0 then
						setStealStatus("Steal: sem ovo >= " .. formatCompactNumber(minInc) .. "/s", Color3.fromRGB(240, 200, 120))
					elseif mode == "Indice" then
						setStealStatus("Steal: sem ovo faltando", Color3.fromRGB(162, 224, 188))
					else
						setStealStatus("Steal: sem ovos no corredor", Color3.fromRGB(240, 200, 120))
					end
					autoSteal.sleep(0.6, myToken)
					continue
				end

				autoSteal.stealTarget(eggState, target, myToken)
				autoSteal.sleep(0.06, myToken)
			end

		end, function(problem)
			if debug and type(debug.traceback) == "function" then
				return debug.traceback(tostring(problem), 2)
			end
			return tostring(problem)
		end)
		if autoSteal.token ~= myToken then return end
		autoSteal.stop(true)
		if not ok then
			autoSteal.lastError = tostring(problem)
			pcall(function()
				if not cleaned and gui.Parent then
					gui:SetAttribute("AutoStealEnabled", false)
					setStealStatus("Steal: erro - " .. tostring(problem), Color3.fromRGB(230, 145, 130))
				end
			end)
		else
			pcall(setStealStatus, "Steal: pronto", Color3.fromRGB(175, 190, 208))
		end
	end)
end

function autoSteal.requestSingle(uid)
    if missions.current then missions.stop("Missao interrompida por outra automacao") end
    if missions.retiring then return false,"Finalizando a acao anterior" end
    if autoFarm.active then return false, "Desative o Farm para coletar manualmente" end
    if cleaned or type(uid) ~= "string" then return false, "Alvo invalido" end
    if autoSteal.manualUid then return false, "Aguarde ou cancele a coleta atual" end
    if autoSteal.leftDropped and autoSteal.leftDropped[uid] then return false, "Ovo marcado para ficar no chao" end
    local target = eggs.byUid[uid]
    if not target or (target.State ~= "Slot" and target.State ~= "Dropped") then
        return false, "Esse ovo nao esta mais disponivel"
    end
    if not eggs.isMainCorridorEgg(target) then return false, "Ovo fora do corredor suportado" end
    local _, hum, root = getCharacterParts()
    if not hum or not root then return false, "Aguardando personagem" end
    if not eggs.eggStateMod then loadEggModules() end
    local eggState = eggs.eggStateMod
    if not eggState then return false, "EggState indisponivel" end
    local carryState = autoSteal.safeReadCarry(eggState)
    if carryState and carryState.IsCarrying then return false, "Entregue o ovo atual primeiro" end
    if flag("AutoStealEnabled") then gui:SetAttribute("AutoStealEnabled", false) end
    if autoSteal.active then autoSteal.stop(true) end
    if flag("SpeedEnabled") then gui:SetAttribute("SpeedEnabled", false) end
    autoSteal.token += 1
    local token = autoSteal.token
    autoSteal.manualUid, autoSteal.active = uid, true
    autoSteal.lastSingleResult = nil
    if syncAntiCheatBypass then syncAntiCheatBypass() end
    setStealStatus("Steal: alvo selecionado", Color3.fromRGB(162, 224, 188))
    task.spawn(function()
        local ok, success = pcall(function()
            task.wait(0.1)
            if not autoSteal.isAlive(token) then return false end
            local live = autoSteal.readLiveEgg(eggState, uid)
            if not live or (live.State ~= "Slot" and live.State ~= "Dropped") then return false end
            return autoSteal.stealTarget(eggState, live, token)
        end)
        if autoSteal.token ~= token then return end
        autoSteal.manualUid, autoSteal.active = nil, false
        if autoSteal.lockedAc then
            autoSteal.lockedAc = false
            setAcValidationLock(false)
        end
        if syncAntiCheatBypass then syncAntiCheatBypass() end
        local delivered = ok and success == true
        local message = delivered and "Ovo entregue" or (ok and "Coleta nao concluida" or ("Erro: " .. tostring(success)))
        autoSteal.lastSingleResult = {uid=uid, success=delivered, message=message, at=os.clock()}
        setStealStatus("Steal: " .. message, delivered and Color3.fromRGB(162,224,188) or Color3.fromRGB(240,200,120))
    end)
    return true
end


function autoSteal.disconnectTest(run)
	if not run or not run.links then return end
	for _, link in ipairs(run.links) do
		pcall(function() link:Disconnect() end)
	end
	table.clear(run.links)
end

function autoSteal.finishTest(run, success, message, problem)
	autoSteal.disconnectTest(run)
	if autoSteal.testRun ~= run or autoSteal.token ~= run.token then return end
	autoSteal.testRun = nil
	autoSteal.stop(true)
	autoSteal.lastTestResult = {
		uid = run.uid, success = success == true, attempts = run.attempts,
		recoveries = run.recoveries, message = message, error = problem, at = os.clock(),
	}
	if problem then autoSteal.lastError = tostring(problem) end
	pcall(setStealStatus, "Teste: " .. message,
		success and Color3.fromRGB(162, 224, 188) or Color3.fromRGB(240, 200, 120))
end

function autoSteal.readTestEgg(eggState, uid)
	if type(eggState.ReadFieldEgg) ~= "function" then return nil end
	local ok, record = pcall(eggState.ReadFieldEgg, uid)
	if ok and type(record) == "table" and record.Uid == uid then return record end
	return nil
end

function autoSteal.recoverTestEgg(eggState, record, myToken)
	if not autoSteal.isAlive(myToken) or not eggs.isMainCorridorEgg(record) then return false end
	local state = autoSteal.safeReadCarry(eggState)
	if not state then return false end
	if state.IsCarrying then return state.Uid == record.Uid end
	return autoSteal.takeTarget(eggState, record, myToken) == record.Uid
end

function autoSteal.requestTest(uid, farmGeneration, missionGeneration)
    if troll.active then return false,"Desative o Troll para coletar manualmente" end
    if grabDropControl.autoActive then return false,"Desative o Auto para coletar manualmente" end
    if missionGeneration ~= nil and (not missions.current or missions.current.generation ~= missionGeneration) then return false,"cancelado" end
    if missionGeneration == nil and missions.current then missions.stop("Missao interrompida por outra automacao") end
    if missions.retiring then return false,"Finalizando a acao anterior" end
    if farmGeneration ~= nil and not autoFarm.isAlive(farmGeneration) then return false, "cancelado" end
    if autoFarm.active and farmGeneration ~= autoFarm.generation then
        return false, "Desative o Farm para coletar manualmente"
    end
	if cleaned or type(uid) ~= "string" then return false, "Alvo invalido" end
	if autoSteal.manualUid then return false, "Aguarde ou cancele a coleta atual" end
	if autoSteal.leftDropped[uid] then return false, "Ovo marcado para ficar no chao" end
	if not eggs.eggStateMod then loadEggModules() end
	local eggState = eggs.eggStateMod
	if type(eggState) ~= "table" or type(eggState.ReadFieldEgg) ~= "function"
		or type(eggState.ReadCarryState) ~= "function" or type(eggState.CarryFieldEgg) ~= "function" then
		return false, "EggState indisponivel"
	end
	local target = autoSteal.readTestEgg(eggState, uid)
	if not target or type(target.AssetCategory) ~= "string" or not eggs.isMainCorridorEgg(target) then
		return false, "Ovo indisponivel ou fora do corredor"
	end
	local state = autoSteal.safeReadCarry(eggState)
	if not state then return false, "Aguardando estado do ovo" end
	if state.IsCarrying and state.Uid ~= uid then return false, "Entregue o outro ovo primeiro" end
	if not state.IsCarrying and target.State ~= "Slot" and target.State ~= "Dropped" then
		return false, "Esse ovo nao esta mais disponivel"
	end
	if not eggState.FieldClaimed or type(eggState.FieldClaimed.Connect) ~= "function" then
		return false, "Confirmacao de entrega indisponivel"
	end
	local _, hum, root = getCharacterParts()
	if not hum or not root then return false, "Aguardando personagem" end
    if farmGeneration ~= nil and not autoFarm.isAlive(farmGeneration) then return false, "cancelado" end
    if missionGeneration ~= nil and (not missions.current or missions.current.generation ~= missionGeneration) then return false,"cancelado" end
    if autoFarm.active and farmGeneration ~= autoFarm.generation then return false, "Farm ativo" end
	if flag("AutoStealEnabled") then gui:SetAttribute("AutoStealEnabled", false) end
	if autoSteal.active then autoSteal.stop(true) end
	if flag("SpeedEnabled") then gui:SetAttribute("SpeedEnabled", false) end
	autoSteal.token += 1
	local run = {
		uid = uid, category = target.AssetCategory, token = autoSteal.token,
		ownerFarmGeneration = farmGeneration,
        ownerMissionGeneration = missionGeneration,
		attempts = 0, recoveries = 0, links = {}, stage = "iniciando",
		hasCarried = state.IsCarrying == true and state.Uid == uid, delivered = false,
	}
	autoSteal.manualUid, autoSteal.active = uid, true
	autoSteal.testRun = run
	autoSteal.lastTestResult, autoSteal.lastError = nil, nil
    local function deliverCurrent()
        return autoSteal.deliverViaRelay(eggState,uid,run.token)
    end
	local connected, problem = pcall(function()
		table.insert(run.links, eggState.FieldClaimed:Connect(function(feedback)
			if autoSteal.testRun ~= run or not autoSteal.isAlive(run.token) or not run.hasCarried then return end
			if type(feedback) == "table" and feedback.AssetCategory == run.category then
				run.delivered = true
			end
		end))
		if eggState.CarryChanged and type(eggState.CarryChanged.Connect) == "function" then
			table.insert(run.links, eggState.CarryChanged:Connect(function(current)
				if autoSteal.testRun ~= run or not autoSteal.isAlive(run.token) then return end
				if type(current) == "table" and current.IsCarrying == true and current.Uid == uid then
					run.hasCarried = true
				end
			end))
		end
	end)
	if not connected then
		autoSteal.finishTest(run, false, "Falha ao iniciar teste", tostring(problem))
		return false, "Falha ao iniciar confirmacao de entrega"
	end
	if syncAntiCheatBypass then pcall(syncAntiCheatBypass) end
	setStealStatus("Teste: coleta persistente iniciada", Color3.fromRGB(162, 224, 188))
	task.spawn(function()
		local ok, delivered, message = xpcall(function()
			while autoSteal.isAlive(run.token) do
				if run.delivered then return true, "Ovo entregue" end
				local _, currentHum, currentRoot = getCharacterParts()
				if not currentHum or not currentRoot then
					run.stage = "personagem"
					autoSteal.sleep(0.4, run.token)
					continue
				end
				local current = autoSteal.safeReadCarry(eggState)
				if not current then
					run.stage = "aguardando estado"
					autoSteal.sleep(0.35, run.token)
					continue
				end
				if current.IsCarrying then
					if current.Uid ~= uid then return false, "Ovo carregado mudou" end
					run.hasCarried, run.stage = true, "entregando"
					deliverCurrent()
					if not autoSteal.isAlive(run.token) then return false, "Teste cancelado" end
					if run.delivered then return true, "Ovo entregue" end
				else
					local live = autoSteal.readTestEgg(eggState, uid)
					if live and (live.State == "Slot" or live.State == "Dropped") then
						run.attempts += 1
						run.stage = run.hasCarried and "recuperando" or "pegando"
						local invMark = autoSteal.lastInvFullAt
						if live.State == "Dropped" then
							local recovering = run.hasCarried
							if autoSteal.recoverTestEgg(eggState, live, run.token) and recovering then
								run.recoveries += 1
							end
						else
							autoSteal.takeTarget(eggState, live, run.token)
						end
						if not autoSteal.isAlive(run.token) then return false, "Teste cancelado" end
						if run.delivered then return true, "Ovo entregue" end
						local after = autoSteal.safeReadCarry(eggState)
						if after and after.IsCarrying and after.Uid == uid then
							run.hasCarried, run.stage = true, "entregando"
							deliverCurrent()
							if not autoSteal.isAlive(run.token) then return false, "Teste cancelado" end
							if run.delivered then return true, "Ovo entregue" end
						end
						if autoSteal.lastInvFullAt > invMark then
							run.stage = "mochila cheia"
							autoSteal.sleep(2, run.token)
						end
					else
						run.stage = "aguardando ovo"
					end
				end
				if not autoSteal.sleep(0.30, run.token) then break end
			end
			return false, "Teste cancelado"
		end, function(err)
			if debug and type(debug.traceback) == "function" then return debug.traceback(tostring(err), 2) end
			return tostring(err)
		end)
		if ok then
			autoSteal.finishTest(run, delivered, message or "Teste encerrado")
		else
			autoSteal.finishTest(run, false, "Erro durante teste", tostring(delivered))
		end
	end)
	return true
end

function autoSteal.leaveDropped(eggState,uid,myToken)
    if not autoSteal.isAlive(myToken) then return false,"Acao cancelada" end
    local carried = autoSteal.safeReadCarry(eggState)
    if not carried or not carried.IsCarrying or carried.Uid~=uid then
        return false,"Ovo carregado nao confirmado"
    end
    local _,_,root = getCharacterParts()
    if not root then return false,"Personagem indisponivel" end
    autoSteal.dropIdx = (autoSteal.dropIdx % #STEAL_DROP_POINTS)+1
    local dropPoint = STEAL_DROP_POINTS[autoSteal.dropIdx]
    if dropPoint.X <= autoSteal.getSepX()+8 then return false,"Ponto de drop indisponivel" end
    local claimMark = autoSteal.lastClaimedAt
    local cruiseY = math.max(root.Position.Y,dropPoint.Y+STEAL_LIFT_Y)
    local moved = autoSteal.hopCorridorX(dropPoint.X,cruiseY,STEAL_RET_STEP,STEAL_RET_PAUSE,myToken,function()
        local state = autoSteal.safeReadCarry(eggState)
        return state and state.IsCarrying and state.Uid==uid
    end)
    if not moved or not autoSteal.isAlive(myToken) then return false,"Retorno para o drop interrompido" end
    if not autoSteal.tpTo(dropPoint+Vector3.new(0,2.5,0), myToken) then return false,"Ponto de drop inacessivel" end
    if not autoSteal.sleep(STEAL_DROP_HOLD,myToken) then return false,"Acao cancelada" end
    carried = autoSteal.safeReadCarry(eggState)
    if not carried or not carried.IsCarrying or carried.Uid~=uid then
        return false,"Ovo nao esta mais sendo carregado"
    end
    local ok,accepted = pcall(eggState.DropFieldEgg,"PlayerRequest")
    if not autoSteal.isAlive(myToken) then return false,"Acao cancelada" end
    if not ok or accepted~=true then return false,"Servidor nao confirmou o pedido de drop" end
    local deadline = os.clock()+1.5
    repeat
        if not autoSteal.isAlive(myToken) then return false,"Acao cancelada" end
        if autoSteal.lastClaimedAt > claimMark then return false,"Ovo foi recolhido antes da confirmacao" end
        local state = autoSteal.safeReadCarry(eggState)
        local record = autoSteal.readLiveEgg(eggState,uid)
        if state and not state.IsCarrying and record and record.State=="Dropped" then
            autoSteal.tpTo(autoSteal.getStartPos(), myToken)
            return true,"Ovo deixado no chao"
        end
        if state and state.IsCarrying and state.Uid~=uid then return false,"Ovo carregado mudou" end
        task.wait(0.03)
    until os.clock()>=deadline
    return false,"Drop sem confirmacao; ovo continua ignorado"
end

function autoSteal.requestDrop(uid,ownerGeneration)
    if troll.active then return false,"Desative o Troll para coletar manualmente" end
    if grabDropControl.autoActive and ownerGeneration ~= grabDropControl.autoGeneration then
        return false,"Desative o Auto para coletar manualmente"
    end
    if ownerGeneration and (not grabDropControl.isAutoAlive(ownerGeneration) or grabDropControl.autoConflict()) then return false,"Auto interrompido" end
    if missions.current then missions.stop("Missao interrompida por outra automacao") end
    if missions.retiring then return false,"Finalizando a acao anterior" end
    if autoFarm.active then return false, "Desative o Farm para coletar manualmente" end
    if cleaned then return false,"Script encerrado" end
    if autoSteal.manualUid then return false,"Aguarde ou cancele a acao atual" end
    local _,hum,root = getCharacterParts()
    if not hum or not root then return false,"Aguardando personagem" end
    if not eggs.eggStateMod then loadEggModules() end
    local eggState = eggs.eggStateMod
    if type(eggState)~="table" or type(eggState.DropFieldEgg)~="function" then
        return false,"Funcao de drop indisponivel"
    end
    local state = autoSteal.safeReadCarry(eggState)
    if not state then return false,"Estado do ovo indisponivel" end
    if state.IsCarrying then return false,"Solte ou entregue o ovo atual primeiro" end
    if ownerGeneration and (not grabDropControl.isAutoAlive(ownerGeneration) or grabDropControl.autoConflict()) then return false,"Auto interrompido" end
    local target = uid and eggs.byUid[uid] or autoSteal.pickTarget(root.Position)
    if not target or (target.State~="Slot" and target.State~="Dropped") then
        return false,"Nenhum ovo disponivel para esta prioridade"
    end
    uid = target.Uid
    if type(uid)~="string" or autoSteal.leftDropped[uid] then return false,"Ovo ja marcado para ficar no chao" end
    if not eggs.isMainCorridorEgg(target) then return false,"Ovo fora do corredor suportado" end
    if flag("AutoStealEnabled") then gui:SetAttribute("AutoStealEnabled",false) end
    if autoSteal.active then autoSteal.stop(true) end
    if flag("SpeedEnabled") then gui:SetAttribute("SpeedEnabled",false) end
    autoSteal.token += 1
    local token = autoSteal.token
    autoSteal.manualUid,autoSteal.dropOnlyUid,autoSteal.active = uid,uid,true
    autoSteal.dropPickupSent = false
    if ownerGeneration then grabDropControl.ownedToken,grabDropControl.ownedUid = token,uid end
    autoSteal.leftDropped[uid] = true
    autoSteal.lastDropResult = nil
    if syncAntiCheatBypass then syncAntiCheatBypass() end
    grabDropControl.render(true,"Pegando e levando ao ponto de drop")
    task.spawn(function()
        local ok,success,reason = pcall(function()
            if not autoSteal.sleep(0.1,token) then return false,"Acao cancelada" end
            local live = autoSteal.readLiveEgg(eggState,uid)
            if not live or (live.State~="Slot" and live.State~="Dropped") then
                return false,"Ovo nao esta mais disponivel"
            end
            local taken = autoSteal.takeTarget(eggState,live,token)
            if taken~=uid then return false,"Nao foi possivel pegar o ovo" end
            return autoSteal.leaveDropped(eggState,uid,token)
        end)
        if autoSteal.token~=token then return end
        if not autoSteal.dropPickupSent then autoSteal.leftDropped[uid] = nil end
        autoSteal.manualUid,autoSteal.dropOnlyUid,autoSteal.active = nil,nil,false
        autoSteal.dropPickupSent = nil
        if autoSteal.lockedAc then autoSteal.lockedAc=false setAcValidationLock(false) end
        if syncAntiCheatBypass then syncAntiCheatBypass() end
        local dropped = ok and success==true
        local message = ok and (reason or "Acao nao concluida") or "Erro ao pegar e dropar"
        autoSteal.lastDropResult = {uid=uid,token=token,ownerGeneration=ownerGeneration,success=dropped,message=message,error=not ok and tostring(success) or nil,at=os.clock()}
        grabDropControl.render(false,message)
    end)
    return true,token,uid
end

function grabDropControl.isAutoAlive(generation)
    return not cleaned and gui.Parent ~= nil and grabDropControl.autoActive == true
        and grabDropControl.autoGeneration == generation
end

function grabDropControl.autoConflict()
    if missions.current or missions.retiring or autoFarm.active or troll.active then return true end
    for _,name in ipairs({"AutoStealEnabled","AutoFarmEnabled","AutoEventsEnabled","AutoFishingEnabled","SpeedEnabled"}) do
        if flag(name) then return true end
    end
    return false
end

function grabDropControl.autoSleep(seconds,generation)
    local deadline = os.clock()+seconds
    while grabDropControl.isAutoAlive(generation) and os.clock() < deadline do
        task.wait(math.min(0.1,deadline-os.clock()))
    end
    return grabDropControl.isAutoAlive(generation)
end

function grabDropControl.stopAuto(message,cancelOwned)
    local control = grabDropControl
    local token,uid = control.ownedToken,control.ownedUid
    control.autoActive = false
    control.autoGeneration = (control.autoGeneration or 0)+1
    control.ownedToken,control.ownedUid = nil,nil
    if cancelOwned ~= false and token and autoSteal.token == token and autoSteal.dropOnlyUid == uid then
        autoSteal.stop(true)
    end
    control.render(autoSteal.dropOnlyUid ~= nil,message)
end

function grabDropControl.startAuto()
    local control = grabDropControl
    if cleaned or not gui.Parent then return false,"Script encerrado" end
    if control.autoActive then return true end
    if control.autoConflict() then return false,"Desative as outras automacoes para iniciar" end
    if autoSteal.active or autoSteal.manualUid then return false,"Aguarde ou cancele a acao atual" end
    local state = eggs.eggStateMod and autoSteal.safeReadCarry(eggs.eggStateMod)
    if state and state.IsCarrying then return false,"Solte ou entregue o ovo atual primeiro" end
    control.autoGeneration = (control.autoGeneration or 0)+1
    local generation = control.autoGeneration
    control.autoActive = true
    control.render(false,"Auto: aguardando ovos")
    task.spawn(function()
        local ok,problem = xpcall(function()
            while control.isAutoAlive(generation) do
                if control.autoConflict() then control.stopAuto("Auto interrompido por outra automacao") return end
                local started,token,uid = autoSteal.requestDrop(nil,generation)
                if not control.isAutoAlive(generation) then return end
                if not started then
                    local reason = token
                    local current = eggs.eggStateMod and autoSteal.safeReadCarry(eggs.eggStateMod)
                    if current and current.IsCarrying then control.stopAuto(reason) return end
                    control.render(false,reason or "Auto: aguardando ovos")
                    if not control.autoSleep(0.8,generation) then return end
                    continue
                end
                local deadline = os.clock()+120
                local result
                while control.isAutoAlive(generation) do
                    if control.autoConflict() then control.stopAuto("Auto interrompido por outra automacao") return end
                    if autoSteal.token ~= token then control.stopAuto("Auto interrompido",false) return end
                    local last = autoSteal.lastDropResult
                    if last and last.token == token and last.uid == uid and last.ownerGeneration == generation then result=last break end
                    if os.clock() >= deadline then control.stopAuto("Auto: coleta demorou. Ative novamente.") return end
                    if not control.autoSleep(0.1,generation) then return end
                end
                if not control.isAutoAlive(generation) then return end
                control.ownedToken,control.ownedUid = nil,nil
                local current = eggs.eggStateMod and autoSteal.safeReadCarry(eggs.eggStateMod)
                if current and current.IsCarrying then
                    control.stopAuto(result and result.message or "Solte ou entregue o ovo atual primeiro")
                    return
                end
                if not control.autoSleep(result and result.success and 0.35 or 1.2,generation) then return end
            end
        end,tostring)
        if not ok and control.isAutoAlive(generation) then
            autoSteal.lastError = tostring(problem)
            control.stopAuto("Auto: erro. Ative novamente.")
        end
    end)
    return true
end

table.insert(connections,grabDropControl.autoButton.Activated:Connect(function()
    if grabDropControl.autoActive then grabDropControl.stopAuto("Auto desativado") return end
    local ok,reason = grabDropControl.startAuto()
    if not ok then grabDropControl.render(autoSteal.dropOnlyUid ~= nil,reason) end
end))

for _,name in ipairs({"AutoStealEnabled","AutoFarmEnabled","AutoEventsEnabled","AutoFishingEnabled","SpeedEnabled"}) do
    table.insert(connections,gui:GetAttributeChangedSignal(name):Connect(function()
        if flag(name) and grabDropControl.autoActive then grabDropControl.stopAuto("Auto interrompido por outra automacao") end
    end))
end


table.insert(connections,grabDropControl.button.Activated:Connect(function()
    if grabDropControl.autoActive then return end
    if autoSteal.dropOnlyUid then
        local uid = autoSteal.dropOnlyUid
        autoSteal.stop(true)
        autoSteal.lastDropResult = {uid=uid,success=false,message="Acao cancelada",at=os.clock()}
        grabDropControl.render(false,"Acao cancelada")
        return
    end
    local ok,reason = autoSteal.requestDrop()
    if not ok then grabDropControl.render(false,reason) end
end))

local function isSpeedBoostActive()
	return flag("SpeedEnabled") and not autoSteal.active
end

syncAntiCheatBypass = function()
	local needBypass = isSpeedBoostActive() or autoSteal.active or (autoEvents ~= nil and autoEvents.moving) or autoFarm.moving or missions.moving or troll.moving
	if (acSuspendTable == nil or acRecord == nil) and needBypass then
		local sTbl, rTbl = findAcSuspendTable()
		acSuspendTable = acSuspendTable or sTbl
		acRecord = acRecord or rTbl
	end
	if acSuspendTable ~= nil then
		acSuspendTable[SUSPEND_TOKEN] = needBypass and true or nil
	end

	if flag("ObbyBypassEnabled") then
		if Workspace:GetAttribute("ClientObbyAntiTp") ~= false then
			Workspace:SetAttribute("ClientObbyAntiTp", false)
		end
	else
		Workspace:SetAttribute("ClientObbyAntiTp", hadObbyAttr)
	end
end

local function neutralizeTrap(inst)
	if not flag("AntiTrapEnabled") then
		return
	end
	if inst:GetAttribute("Owner") == localPlayer.Name then
		return
	end

	local touchedAny = false
	local function disarm(obj)
		if obj:IsA("BasePart") then
			if obj.CanTouch then
				obj.CanTouch = false
				touchedAny = true
			end
			if obj.CanCollide then
				obj.CanCollide = false
				touchedAny = true
			end
		elseif obj:IsA("TouchTransmitter") then
			touchedAny = true
			pcall(function()
				obj:Destroy()
			end)
		end
	end

	disarm(inst)
	for _, desc in ipairs(inst:GetDescendants()) do
		disarm(desc)
	end
	if touchedAny then
		disarmedTraps += 1
	end
end

local function sweepTraps()
	if not flag("AntiTrapEnabled") then
		return
	end
	for _, tag in ipairs({ "PlacedTrap", "PlacedGravityDisruptor" }) do
		for _, inst in ipairs(CollectionService:GetTagged(tag)) do
			neutralizeTrap(inst)
		end
	end
	local transient = Workspace:FindFirstChild("Transient")
	if transient then
		for _, child in ipairs(transient:GetChildren()) do
			if child.Name == "PlayerTrap" or child.Name == "MineTrap" then
				neutralizeTrap(child)
			end
		end
	end
end

local antiStun = {
	lockUntil = 0,
	lockPos = nil,
	lastSafePos = nil,
	lastSafeAt = 0,
	lastJumpAt = 0,
}

local FOREIGN_MOVER_CLASSES = {
	BodyVelocity = true,
	BodyForce = true,
	BodyAngularVelocity = true,
	BodyThrust = true,
	BodyGyro = true,
	LinearVelocity = true,
	VectorForce = true,
	AngularVelocity = true,
}

local function applyHumanoidStunLock(hum, enabled)
	if not hum then
		return
	end
	local allowRagdoll = not enabled
	pcall(function()
		hum:SetStateEnabled(Enum.HumanoidStateType.Physics, allowRagdoll)
		hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, allowRagdoll)
		hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown, allowRagdoll)
	end)
end

local function isForeignKnockbackObj(obj)
	if not obj or not obj.Parent then
		return false
	end
	if obj.Name == "RagdollLocalLimp" then
		return true
	end
	if obj:GetAttribute("RagdollConstraint") ~= nil or obj:GetAttribute("RagdollAttachment") ~= nil then
		return true
	end
	if FOREIGN_MOVER_CLASSES[obj.ClassName] then
		return true
	end
	if (obj:IsA("BallSocketConstraint") or obj:IsA("HingeConstraint")) and obj.Name:find("Ragdoll", 1, true) then
		return true
	end
	return false
end

local function zeroCharacterVelocities(char, hrp)
	if hrp and hrp.Parent then
		hrp.AssemblyLinearVelocity = Vector3.zero
		hrp.AssemblyAngularVelocity = Vector3.zero
	end
	if not char then
		return
	end
	for _, child in ipairs(char:GetChildren()) do
		if child:IsA("BasePart") then
			child.AssemblyLinearVelocity = Vector3.zero
			child.AssemblyAngularVelocity = Vector3.zero
		end
	end
end

local function uprightCFrame(pos, refCFrame)
	local _, yaw = refCFrame:ToOrientation()
	return CFrame.new(pos) * CFrame.Angles(0, yaw, 0)
end

local function purgeCharConstraints(char)
	if not char then
		return false
	end
	local purged = false
	for _, desc in ipairs(char:GetDescendants()) do
		if isForeignKnockbackObj(desc) then
			purged = true
			pcall(function()
				desc:Destroy()
			end)
		elseif desc:IsA("Motor6D") and not desc.Enabled then
			local part1 = desc.Part1
			if desc:FindFirstAncestorOfClass("Tool") == nil and (part1 == nil or part1:FindFirstAncestorOfClass("Tool") == nil) then
				desc.Enabled = true
				purged = true
			end
		end
	end
	return purged
end

local function triggerAntiKnockback(duration)
	if cleaned or not flag("AntiTrapEnabled") or autoSteal.active or autoFarm.moving or missions.current ~= nil or troll.active then
		return
	end
	local char, hum, hrp = getCharacterParts()
	if not char or not hum or not hrp then
		return
	end
	local now = os.clock()
	if now >= antiStun.lockUntil or antiStun.lockPos == nil then
		local anchor = antiStun.lastSafePos
		if anchor == nil or (now - antiStun.lastSafeAt) > 0.45 or (anchor - hrp.Position).Magnitude > 140 then
			anchor = hrp.Position
		end
		antiStun.lockPos = anchor
	end
	antiStun.lockUntil = math.max(antiStun.lockUntil, now + (duration or 0.65))
	applyHumanoidStunLock(hum, true)
	purgeCharConstraints(char)
	hum.PlatformStand = false
	hum.Sit = false
	if hrp.Anchored then
		hrp.Anchored = false
	end
	local st = hum:GetState()
	if st == Enum.HumanoidStateType.Physics or st == Enum.HumanoidStateType.Ragdoll or st == Enum.HumanoidStateType.FallingDown then
		hum:ChangeState(Enum.HumanoidStateType.Running)
	end
	zeroCharacterVelocities(char, hrp)
	if antiStun.lockPos then
		hrp.CFrame = uprightCFrame(antiStun.lockPos, hrp.CFrame)
	end
end

local function enforceAntiKnockback(isPostSim)
	if cleaned or not flag("AntiTrapEnabled") or autoSteal.active or autoFarm.moving or missions.current ~= nil or troll.active then
		antiStun.lockUntil = 0
		antiStun.lockPos = nil
		antiStun.lastSafePos = nil
		antiStun.lastSafeAt = 0
		return
	end
	local char, hum, hrp = getCharacterParts()
	if not char or not hum or not hrp then
		antiStun.lastSafePos = nil
		antiStun.lastSafeAt = 0
		antiStun.lockPos = nil
		return
	end

	local now = os.clock()
	if hum.Jump or UserInputService:IsKeyDown(Enum.KeyCode.Space) then
		antiStun.lastJumpAt = now
	end
	local jumping = (now - antiStun.lastJumpAt) < 0.6 or hum:GetState() == Enum.HumanoidStateType.Jumping
	local expectedSpd = math.max(hum.WalkSpeed, isSpeedBoostActive() and numAttr("SpeedValue", 160) or 0)

	if not hum.Sit then
		local vel = hrp.AssemblyLinearVelocity
		local flatVel = Vector3.new(vel.X, 0, vel.Z)
		local jumpVel = hum.UseJumpPower
			and math.max(hum.JumpPower, 0)
			or math.sqrt(math.max(Workspace.Gravity, 0) * 2 * math.max(hum.JumpHeight, 0))
		local upwardSpike = (not jumping and vel.Y > 28) or (jumping and vel.Y > (jumpVel + 12))
		local shoveSpike = flatVel.Magnitude > (expectedSpd + 24)
			and (hum.MoveDirection.Magnitude < 0.1 or hum.MoveDirection.Unit:Dot(flatVel.Unit) < 0.35)
		if upwardSpike or shoveSpike then
			triggerAntiKnockback(0.55)
		end
	end

	if now < antiStun.lockUntil then
		hum.PlatformStand = false
		hum.Sit = false
		if hrp.Anchored then
			hrp.Anchored = false
		end
		local st = hum:GetState()
		if st == Enum.HumanoidStateType.Physics or st == Enum.HumanoidStateType.Ragdoll or st == Enum.HumanoidStateType.FallingDown then
			hum:ChangeState(Enum.HumanoidStateType.Running)
		end
		hrp.AssemblyAngularVelocity = Vector3.zero
		for _, child in ipairs(char:GetChildren()) do
			if child:IsA("BasePart") then
				child.AssemblyAngularVelocity = Vector3.zero
			end
		end
		if hum.MoveDirection.Magnitude < 0.05 then
			hrp.AssemblyLinearVelocity = Vector3.zero
			if antiStun.lockPos then
				hrp.CFrame = uprightCFrame(antiStun.lockPos, hrp.CFrame)
			end
		else
			local flatMove = Vector3.new(hum.MoveDirection.X, 0, hum.MoveDirection.Z)
			local curY = hrp.AssemblyLinearVelocity.Y
			local clampedY = jumping and curY or math.min(curY, 0)
			if flatMove.Magnitude > 0.01 then
				flatMove = flatMove.Unit
				hrp.AssemblyLinearVelocity = Vector3.new(flatMove.X * expectedSpd, clampedY, flatMove.Z * expectedSpd)
			else
				hrp.AssemblyLinearVelocity = Vector3.new(0, clampedY, 0)
			end
			hrp.CFrame = uprightCFrame(hrp.Position, hrp.CFrame)
			antiStun.lockPos = hrp.Position
		end
	elseif isPostSim then
		antiStun.lockPos = nil
		if hrp.AssemblyLinearVelocity.Y <= 28 then
			antiStun.lastSafePos = hrp.Position
			antiStun.lastSafeAt = now
		end
	end
end

local function clearTrapDebuffs(char, hum, hrp)
	if not flag("AntiTrapEnabled") then
		return
	end
	if char:GetAttribute("IsTrapped") == true then
		char:SetAttribute("IsTrapped", false)
	end
	if char:GetAttribute("RaygunStunEnds") ~= nil then
		char:SetAttribute("RaygunStunEnds", nil)
		pcall(function()
			RunService:UnbindFromRenderStep("RaygunStunJumpSink")
		end)
	end
	applyHumanoidStunLock(hum, true)
	if hrp.Anchored then
		hrp.Anchored = false
	end
	if hum.PlatformStand then
		hum.PlatformStand = false
	end
	local st = hum:GetState()
	if st == Enum.HumanoidStateType.Physics or st == Enum.HumanoidStateType.Ragdoll or st == Enum.HumanoidStateType.FallingDown then
		hum:ChangeState(Enum.HumanoidStateType.Running)
		triggerAntiKnockback(0.55)
	end
	if purgeCharConstraints(char) then
		triggerAntiKnockback(0.55)
	end
	enforceAntiKnockback(false)
end

local function bindCharacter(char)
	clearCharConns()
	antiStun.lockUntil = 0
	antiStun.lockPos = nil
	antiStun.lastSafePos = nil
	table.insert(charConnections, char:GetAttributeChangedSignal("IsTrapped"):Connect(function()
		if flag("AntiTrapEnabled") and char:GetAttribute("IsTrapped") == true then
			char:SetAttribute("IsTrapped", false)
		end
	end))
	table.insert(charConnections, char:GetAttributeChangedSignal("RaygunStunEnds"):Connect(function()
		if flag("AntiTrapEnabled") and char:GetAttribute("RaygunStunEnds") ~= nil then
			char:SetAttribute("RaygunStunEnds", nil)
			pcall(function()
				RunService:UnbindFromRenderStep("RaygunStunJumpSink")
			end)
		end
	end))
	table.insert(charConnections, char.DescendantAdded:Connect(function(desc)
		if not flag("AntiTrapEnabled") or cleaned then
			return
		end
		if isForeignKnockbackObj(desc) then
			pcall(function()
				desc:Destroy()
			end)
			if desc.Parent then
				task.defer(function()
					if desc.Parent then
						pcall(function()
							desc:Destroy()
						end)
					end
				end)
			end
			triggerAntiKnockback(0.6)
		end
	end))
	task.spawn(function()
		local hum = char:WaitForChild("Humanoid", 10)
		local hrp = char:WaitForChild("HumanoidRootPart", 10)
		if not hum or not hrp or localPlayer.Character ~= char or cleaned then
			return
		end
		antiStun.lastSafePos = hrp.Position
		antiStun.lastSafeAt = os.clock()
		applyHumanoidStunLock(hum, flag("AntiTrapEnabled"))
		table.insert(charConnections, hum:GetPropertyChangedSignal("Jump"):Connect(function()
			if hum.Jump then
				antiStun.lastJumpAt = os.clock()
			end
		end))
		table.insert(charConnections, hum.StateChanged:Connect(function(_, newState)
			if newState == Enum.HumanoidStateType.Jumping then
				antiStun.lastJumpAt = os.clock()
				return
			end
			if not flag("AntiTrapEnabled") or cleaned then
				return
			end
			if newState == Enum.HumanoidStateType.Physics or newState == Enum.HumanoidStateType.Ragdoll or newState == Enum.HumanoidStateType.FallingDown then
				hum:ChangeState(Enum.HumanoidStateType.Running)
				triggerAntiKnockback(0.6)
			end
		end))
	end)
end


local function applyCarryState(info)
	carry.known = type(info) == "table" and type(info.IsCarrying) == "boolean"
	carry.isCarrying = carry.known and info.IsCarrying == true
	carry.uid = carry.isCarrying and type(info.Uid) == "string" and info.Uid or nil
	carry.areaId = carry.isCarrying and type(info.AreaId) == "string" and info.AreaId or nil
	syncAntiCheatBypass()
end

loadEggModules = function()
	local ok1, es = pcall(function()
		local clientFolder = ReplicatedStorage:FindFirstChild("Client")
		local mod = clientFolder and clientFolder:FindFirstChild("EggState")
		return mod and require(mod) or nil
	end)
	if ok1 and type(es) == "table" then
		eggs.eggStateMod = es
	end
	local ok2, am = pcall(function()
		local dataFolder = ReplicatedStorage:FindFirstChild("Data")
		local mod = dataFolder and dataFolder:FindFirstChild("Assets")
		return mod and require(mod) or nil
	end)
	if ok2 and type(am) == "table" then
		eggs.assetsMod = am
	end
	local ok3, si = pcall(function()
		local shared = ReplicatedStorage:FindFirstChild("Shared")
		local util = shared and shared:FindFirstChild("Util")
		local mod = util and util:FindFirstChild("AreaEggSlotIdentity")
		return mod and require(mod) or nil
	end)
	if ok3 and type(si) == "table" then
		eggs.slotIdentityMod = si
	end
	local ok4, sm = pcall(function()
		local shared = ReplicatedStorage:FindFirstChild("Shared")
		local mod = shared and shared:FindFirstChild("Save")
		return mod and require(mod) or nil
	end)
	if ok4 and type(sm) == "table" then
		eggs.saveMod = sm
	end
	local ok5, ar = pcall(function()
		local dataFolder = ReplicatedStorage:FindFirstChild("Data")
		local mod = dataFolder and dataFolder:FindFirstChild("Areas")
		return mod and require(mod) or nil
	end)
	if ok5 and type(ar) == "table" then
		eggs.areasMod = ar
	end
	local ok6, mm = pcall(function()
		local shared = ReplicatedStorage:FindFirstChild("Shared")
		local mods = shared and shared:FindFirstChild("Modules")
		local mod = mods and mods:FindFirstChild("Mutations")
		return mod and require(mod) or nil
	end)
	if ok6 and type(mm) == "table" then
		eggs.mutationsMod = mm
	end
	local ok7, gb = pcall(function()
		local shared = ReplicatedStorage:FindFirstChild("Shared")
		local flags = shared and shared:FindFirstChild("Flags")
		local mod = flags and flags:FindFirstChild("GameplayBalance")
		return mod and require(mod) or nil
	end)
	if ok7 and type(gb) == "table" then
		eggs.balanceMod = gb
	end
    if eggs.invalidateEsp then
        eggs.invalidateEsp(true, true)
        eggs.bindEspSave()
    end
end

function eggs.getMutationMult(rec, muts)
	local list = muts or eggs.getMutations(rec)
	if eggs.mutationsMod and type(eggs.mutationsMod.EarningsFor) == "function" then
		local okM, val = pcall(eggs.mutationsMod.EarningsFor, list)
		if okM and type(val) == "number" and val > 0 then
			return val
		end
	end
	return 1 + #list
end

function eggs.getIncome(rec, scaleVal, muts, mutMultVal)
	local dir = eggs.assetsMod and eggs.assetsMod.Directory
	local entry = dir and dir[rec.AssetCategory]
	local baseRate = entry and tonumber(entry.EarningRate) or 0
	local scale = math.max(scaleVal or (type(rec.AssetScale) == "number" and rec.AssetScale or 1), 0.01)
	local earnCfg = eggs.balanceMod and eggs.balanceMod.Earnings
	local knee = (earnCfg and tonumber(earnCfg.TAPER_KNEE_SCALE)) or 5
	local steep = (earnCfg and tonumber(earnCfg.STEEP_SCALE_POWER)) or 1.85
	local tapered = (earnCfg and tonumber(earnCfg.TAPERED_SCALE_POWER)) or 1.2
	local minRate = (earnCfg and tonumber(earnCfg.MINIMUM_RATE)) or 1
	local scaleFactor = scale <= knee
		and (scale ^ steep)
		or ((knee ^ steep) * ((scale / knee) ^ tapered))
	local mutMult = mutMultVal or eggs.getMutationMult(rec, muts)
	return math.max(math.round(baseRate * scaleFactor * mutMult), minRate)
end

function eggs.getWeightKg(rec, scaleVal)
	local dir = eggs.assetsMod and eggs.assetsMod.Directory
	local entry = dir and dir[rec.AssetCategory]
	local modelWeight = entry and tonumber(entry.ModelWeight) or 1
	local scale = math.max(scaleVal or (type(rec.AssetScale) == "number" and rec.AssetScale or 1), 0)
	local sellCfg = eggs.balanceMod and eggs.balanceMod.SellRewards
	local weightPower = (sellCfg and tonumber(sellCfg.WEIGHT_SCALE_POWER)) or 3
	return modelWeight * (scale ^ weightPower)
end

function eggs.getAreaOrder(areaId)
	local dir = eggs.areasMod and eggs.areasMod.Directory
	local entry = dir and areaId and dir[areaId]
	if type(entry) == "table" then
		if type(entry.ProgressionOrder) == "number" then
			return entry.ProgressionOrder
		end
		if type(entry.Rarity) == "table" and type(entry.Rarity.Rank) == "number" then
			return entry.Rarity.Rank
		end
	end
	return 0
end

function eggs.getIndexTable()
	local saveMod = eggs.saveMod
	if type(saveMod) ~= "table" or type(saveMod.Peek) ~= "function" then
		return nil
	end
	local okP, data = pcall(saveMod.Peek)
	if okP and type(data) == "table" and type(data.Index) == "table" then
		return data.Index
	end
	return nil
end

function eggs.getPlantedSet()
	local planted = {}
	local saveMod = eggs.saveMod
	if type(saveMod) == "table" and type(saveMod.Peek) == "function" then
		local okP, data = pcall(saveMod.Peek)
		if okP and type(data) == "table" and type(data.EggInventory) == "table" then
			for _, entry in pairs(data.EggInventory) do
				if type(entry) == "table" and type(entry.Placement) == "table" and type(entry.AssetCategory) == "string" then
					planted[entry.AssetCategory] = true
				end
			end
		end
	end
	return planted
end

function eggs.getOwnedEggSet()
	local owned = {}
	local saveMod = eggs.saveMod
	if type(saveMod) == "table" and type(saveMod.Peek) == "function" then
		local okP, data = pcall(saveMod.Peek)
		if okP and type(data) == "table" and type(data.EggInventory) == "table" then
			for _, entry in pairs(data.EggInventory) do
				if type(entry) == "table" and type(entry.AssetCategory) == "string" then
					owned[entry.AssetCategory] = true
				end
			end
		end
	end
	return owned
end

function eggs.isMissingFromIndex(rec, idxTbl, plantedSet)
	if not rec or type(rec.AssetCategory) ~= "string" then
		return false
	end
	local cat = rec.AssetCategory
	local planted = plantedSet or eggs.getPlantedSet()
	if planted[cat] == true then
		return false
	end
	local idx = idxTbl or eggs.getIndexTable()
	if not idx then
		return true
	end
	return idx[cat] ~= true
end

function eggs.getMeta(category)
	local dir = eggs.assetsMod and eggs.assetsMod.Directory
	local entry = dir and dir[category]
	local rarity = entry and entry.Rarity
	if type(rarity) == "table" then
		return rarity.Rank or 1,
			rarity.DisplayName or rarity._id or "Common",
			rarity.Color or Color3.fromRGB(210, 220, 235)
	end
	return 1, "Common", Color3.fromRGB(210, 220, 235)
end

function eggs.getMutations(rec)
	local out = {}
	if type(rec.Mutations) == "table" then
		for _, m in ipairs(rec.Mutations) do
			if type(m) == "string" and m ~= "" and m ~= "None" then
				table.insert(out, m)
			end
		end
	end
	if #out == 0 and type(rec.BaseMutation) == "string" and rec.BaseMutation ~= "" and rec.BaseMutation ~= "None" then
		table.insert(out, rec.BaseMutation)
	end
	return out
end

function eggs.scoreRecord(rec)
	local rank = eggs.getMeta(rec.AssetCategory)
	local muts = eggs.getMutations(rec)
	local scale = type(rec.AssetScale) == "number" and rec.AssetScale or 1
	local score = rank * 100 + (#muts * 65)
	if scale >= 2 then
		score += scale * 30
	end
	if rec.HasParasite == true then
		score += 40
	end
	return score
end

function eggs.matchesFilter(rec)
	if espSelectedCount == 0 then
		return true
	end
	if type(rec) ~= "table" or type(rec.AssetCategory) ~= "string" then
		return false
	end
	local _, rarityName = eggs.getMeta(rec.AssetCategory)
	return espSelectedEggs[rarityName] == true
end

local function readableRarityColor(col)
	if typeof(col) ~= "Color3" then
		return Color3.fromRGB(215, 224, 236)
	end
	local lum = 0.299 * col.R + 0.587 * col.G + 0.114 * col.B
	if lum < 0.38 then
		return col:Lerp(Color3.fromRGB(228, 234, 244), 0.58)
	end
	return col
end

local function updateEspFilterButtonText()
    if eggs.invalidateEsp then eggs.invalidateEsp(false, true) end
	gui:SetAttribute("EggEspFilterCount", espSelectedCount)
	if espSelectedCount == 0 then
		espFilterBtn.Text = "Todas categorias  v"
		return
	end
	local names = {}
	for _, entry in ipairs(espFilterEntries) do
		if espSelectedEggs[entry.cat] then
			table.insert(names, entry.cat)
		end
	end
	if #names == 0 then
		for k in pairs(espSelectedEggs) do
			table.insert(names, k)
		end
	end
	local joined = table.concat(names, ", ")
	if #names <= 2 and #joined <= 20 then
		espFilterBtn.Text = joined .. "  v"
	else
		espFilterBtn.Text = string.format("%d categorias  v", espSelectedCount)
	end
end

local FALLBACK_RARITIES = {
	{ name = "Divine", rank = 10, color = Color3.fromRGB(251, 255, 0) },
	{ name = "Eternal", rank = 9, color = Color3.fromRGB(255, 30, 240) },
	{ name = "Secret", rank = 8, color = Color3.fromRGB(185, 195, 210) },
	{ name = "Cosmic", rank = 7, color = Color3.fromRGB(155, 115, 255) },
	{ name = "Mythic", rank = 6, color = Color3.fromRGB(254, 44, 102) },
	{ name = "Legendary", rank = 5, color = Color3.fromRGB(254, 132, 36) },
	{ name = "Epic", rank = 4, color = Color3.fromRGB(196, 2, 255) },
	{ name = "Rare", rank = 3, color = Color3.fromRGB(25, 144, 255) },
	{ name = "Uncommon", rank = 2, color = Color3.fromRGB(0, 255, 0) },
	{ name = "Common", rank = 1, color = Color3.fromRGB(151, 151, 151) },
}

local function ensureEspFilterCatalog()
	loadEggModules()
	local existing = {}
	for _, entry in ipairs(espFilterEntries) do
		existing[entry.cat] = entry
	end

	local rarities = {}
	local dir = eggs.assetsMod and eggs.assetsMod.Directory
	if type(dir) == "table" then
		for _, info in pairs(dir) do
			local r = type(info) == "table" and info.Rarity
			if type(r) == "table" then
				local name = r.DisplayName or r._id or "Common"
				if not rarities[name] then
					rarities[name] = {
						name = name,
						rank = r.Rank or 1,
						color = r.Color or Color3.fromRGB(210, 220, 235),
						count = 0,
					}
				end
				rarities[name].count += 1
			end
		end
	end

	if next(rarities) == nil then
		for _, fb in ipairs(FALLBACK_RARITIES) do
			rarities[fb.name] = {
				name = fb.name,
				rank = fb.rank,
				color = fb.color,
				count = 0,
			}
		end
	end

	for name, info in pairs(rarities) do
		local labelBase = info.count > 0
			and string.format("%s  (R%d | %d ovos)", name, info.rank, info.count)
			or string.format("%s  (R%d)", name, info.rank)
		if existing[name] then
			existing[name].labelBase = labelBase
			existing[name].rank = info.rank
		else
			local optBtn = button(espFilterScroll, "RarityOpt_" .. name:gsub("[^%w_]", "_"), labelBase, 0, 0, 390, 28)
			optBtn.TextSize = 12
			optBtn.TextXAlignment = Enum.TextXAlignment.Left
			optBtn.TextTruncate = Enum.TextTruncate.AtEnd
			optBtn.ZIndex = 44
			corner(optBtn, 6)
			create("UIPadding", { PaddingLeft = UDim.new(0, 10), PaddingRight = UDim.new(0, 8) }, optBtn)
			local entry = {
				cat = name,
				rank = info.rank,
				labelBase = labelBase,
				color = readableRarityColor(info.color),
				search = (name .. " r" .. tostring(info.rank)):lower(),
				btn = optBtn,
			}
			existing[name] = entry
			table.insert(espFilterEntries, entry)
			table.insert(connections, optBtn.Activated:Connect(function()
				if espSelectedEggs[name] then
					espSelectedEggs[name] = nil
					espSelectedCount = math.max(0, espSelectedCount - 1)
				else
					espSelectedEggs[name] = true
					espSelectedCount += 1
					if not flag("EggEspEnabled") then
						gui:SetAttribute("EggEspEnabled", true)
					end
				end
				updateEspFilterButtonText()
				if refreshEspFilterUi then
					refreshEspFilterUi()
				end
			end))
		end
	end
	table.sort(espFilterEntries, function(a, b)
		if a.rank ~= b.rank then
			return a.rank > b.rank
		end
		return a.cat < b.cat
	end)
	espFilterBuilt = true
end

refreshEspFilterUi = function()
	if not espFilterBuilt then
		ensureEspFilterCatalog()
	end
	updateEspFilterButtonText()
	local query = espFilterSearch.Text:lower():gsub("^%s+", ""):gsub("%s+$", "")
	local matched = {}
	for _, entry in ipairs(espFilterEntries) do
		local isMatch = i18n.matches(entry.labelBase,query) or entry.search:find(query,1,true) ~= nil
		if isMatch then
			table.insert(matched, entry)
		else
			entry.btn.Visible = false
		end
	end
	table.sort(matched, function(a, b)
		local sa = espSelectedEggs[a.cat] == true
		local sb = espSelectedEggs[b.cat] == true
		if sa ~= sb then
			return sa
		end
		if a.rank ~= b.rank then
			return a.rank > b.rank
		end
		return a.cat < b.cat
	end)
	for i, entry in ipairs(matched) do
		local selected = espSelectedEggs[entry.cat] == true
		entry.btn.Visible = true
		entry.btn.Position = UDim2.fromOffset(0, (i - 1) * 32)
		entry.btn.Text = (selected and "[x] " or "[ ] ") .. entry.labelBase
		entry.btn.BackgroundColor3 = selected and Color3.fromRGB(48, 86, 82) or Color3.fromRGB(28, 36, 48)
		entry.btn.BackgroundTransparency = selected and 0.22 or 0.55
		entry.btn.TextColor3 = selected and Color3.fromRGB(224, 246, 234) or entry.color
	end
	espFilterScroll.CanvasSize = UDim2.fromOffset(0, math.max(#matched * 32, 32))
end

table.insert(connections, espFilterBtn.Activated:Connect(function()
	espFilterMenu.Visible = not espFilterMenu.Visible
	if espFilterMenu.Visible then
		espFilterSearch.Text = ""
		ensureEspFilterCatalog()
		refreshEspFilterUi()
	end
end))
table.insert(connections, espFilterDoneBtn.Activated:Connect(function()
	espFilterMenu.Visible = false
end))
table.insert(connections, espFilterClearBtn.Activated:Connect(function()
	table.clear(espSelectedEggs)
	espSelectedCount = 0
	espFilterSearch.Text = ""
	updateEspFilterButtonText()
	refreshEspFilterUi()
end))
table.insert(connections, espFilterSearch:GetPropertyChangedSignal("Text"):Connect(function()
	if espFilterMenu.Visible then
		refreshEspFilterUi()
	end
end))
updateEspFilterButtonText()

function eggs.patchPrompt(prompt)
	if not prompt or not prompt:IsA("ProximityPrompt") or prompt.Name ~= "CarryAreaEgg" then
		return
	end
	if flag("InstantStealEnabled") then
		if eggs.promptOriginals[prompt] == nil then
			eggs.promptOriginals[prompt] = prompt.HoldDuration
		end
		if prompt.HoldDuration ~= 0 then
			prompt.HoldDuration = 0
		end
	else
		local orig = eggs.promptOriginals[prompt]
		if orig ~= nil and prompt.HoldDuration ~= orig then
			prompt.HoldDuration = orig
		end
	end
end

function eggs.sweepPrompts()
	if flag("InstantStealEnabled") then
		if Workspace:GetAttribute("FastEggPickupTime") ~= true then
			Workspace:SetAttribute("FastEggPickupTime", true)
		end
	else
		Workspace:SetAttribute("FastEggPickupTime", eggs.hadFastPickupAttr)
	end

	for _, child in ipairs(Workspace:GetChildren()) do
		if child.Name == "SmartPromptPart" then
			local p = child:FindFirstChild("CarryAreaEgg")
			if p then
				eggs.patchPrompt(p)
			end
		end
	end
	local slots = Workspace:FindFirstChild("AreaEggSlotsClient")
	if slots then
		for _, desc in ipairs(slots:GetDescendants()) do
			if desc:IsA("ProximityPrompt") and desc.Name == "CarryAreaEgg" then
				eggs.patchPrompt(desc)
			end
		end
	end
	for prompt in pairs(eggs.promptOriginals) do
		if not prompt.Parent then
			eggs.promptOriginals[prompt] = nil
		end
	end
end

function eggs.restorePrompts()
	Workspace:SetAttribute("FastEggPickupTime", eggs.hadFastPickupAttr)
	for prompt, orig in pairs(eggs.promptOriginals) do
		if prompt and prompt.Parent then
			pcall(function()
				prompt.HoldDuration = orig
			end)
		end
	end
	table.clear(eggs.promptOriginals)
end

function eggs.isMainCorridorEgg(rec)
	if not rec or typeof(rec.BottomCFrame) ~= "CFrame" then
		return false
	end
	local p = rec.BottomCFrame.Position
	return p.X >= 550 and p.X <= 9465 and p.Y >= 64 and p.Y <= 220 and p.Z >= -432 and p.Z <= -296
end

function eggs.isReachableEgg(rec, originPos)
	if not rec or typeof(rec.BottomCFrame) ~= "CFrame" then
		return false
	end
	if eggs.isMainCorridorEgg(rec) then
		if not originPos then
			return true
		end
		return originPos.Y > 40 and originPos.Y < 350 and originPos.Z > -700 and originPos.Z < 200
	end
	if not originPos then
		return false
	end
	return (rec.BottomCFrame.Position - originPos).Magnitude <= 350
end

function eggs.getBestEgg()
	local _, _, hrp = getCharacterParts()
	local originPos = hrp and hrp.Position or nil
	local bestRec, bestScore = nil, -1
	for _, rec in pairs(eggs.byUid) do
		if rec and (rec.State == "Slot" or rec.State == "Dropped") and eggs.isReachableEgg(rec, originPos) then
			local s = eggs.scoreRecord(rec)
			if s > bestScore then
				bestScore = s
				bestRec = rec
			end
		end
	end
	return bestRec
end

function eggs.ingestSnapshot(snapshot)
	if type(snapshot) ~= "table" or type(snapshot.Records) ~= "table" then
		return
	end
	local fresh = {}
	for _, rec in ipairs(snapshot.Records) do
		if type(rec) == "table" and type(rec.Uid) == "string" then
			fresh[rec.Uid] = rec
		end
	end
	eggs.byUid = fresh
    eggs.invalidateEsp(true)
    gui:SetAttribute("StealPetsRevision", (gui:GetAttribute("StealPetsRevision") or 0) + 1)
end

function eggs.ingestSingle(rec)
	if type(rec) ~= "table" or type(rec.Uid) ~= "string" then
		return
	end
	eggs.byUid[rec.Uid] = rec
    eggs.invalidateEspRecord(rec.Uid)
    gui:SetAttribute("StealPetsRevision", (gui:GetAttribute("StealPetsRevision") or 0) + 1)
end

function eggs.removeUid(uid)
	eggs.byUid[uid] = nil
    eggs.invalidateEspRecord(uid)
    gui:SetAttribute("StealPetsRevision", (gui:GetAttribute("StealPetsRevision") or 0) + 1)
end

function eggs.buildEspPool()
	local layer = create("Folder", { Name = "EggEspLayer" }, gui)
	eggs.espLayer = layer
	for i = 1, 35 do
		local tag = create("Frame", {
			Name = "EggTag" .. i,
			AnchorPoint = Vector2.new(0.5, 0.5),
			AutomaticSize = Enum.AutomaticSize.X,
			Size = UDim2.fromOffset(0, 20),
			BackgroundColor3 = Color3.fromRGB(13, 19, 28),
			BackgroundTransparency = 0.24,
			BorderSizePixel = 0,
			Visible = false,
		}, layer)
		corner(tag, 6)
		local tagStroke = create("UIStroke", {
			Color = Color3.fromRGB(200, 220, 240),
			Transparency = 0.25,
			Thickness = 1,
			ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
		}, tag)
		create("UIPadding", {
			PaddingLeft = UDim.new(0, 7),
			PaddingRight = UDim.new(0, 7),
		}, tag)
		local lbl = create("TextLabel", {
			Name = "Text",
			AutomaticSize = Enum.AutomaticSize.X,
			Size = UDim2.fromOffset(0, 20),
			BackgroundTransparency = 1,
			Font = Enum.Font.GothamBold,
			Text = "",
			TextSize = 11,
			TextColor3 = Color3.fromRGB(235, 240, 248),
		}, tag)
		table.insert(eggs.espPool, { frame = tag, stroke = tagStroke, label = lbl })
	end
end

eggs.espCache = {
	rows = {}, candidates = {}, selected = {}, changed = {},
	allDirty = true, dirty = true, nextRefresh = 0, nextText = 0,
	visible = false, saveConns = {}, camera = nil,
	rebuilds = 0, selections = 0,
}

function eggs.invalidateEsp(allRecords, immediate)
	local cache = eggs.espCache
	cache.dirty = true
	if allRecords then cache.allDirty = true end
	if immediate then cache.nextRefresh = 0 end
end

function eggs.invalidateEspRecord(uid)
	local cache = eggs.espCache
	cache.changed[uid] = true
	cache.dirty = true
end

function eggs.bindEspSave()
	local cache, save = eggs.espCache, eggs.saveMod
	if cache.save == save then return end
	for _, connection in ipairs(cache.saveConns) do connection:Disconnect() end
	table.clear(cache.saveConns)
	cache.save = save
	if type(save) ~= "table" then return end
	if save.Changed and type(save.Changed.Connect) == "function" then
		table.insert(cache.saveConns, save.Changed:Connect(function(field)
			if field == "Index" or field == "EggInventory" then eggs.invalidateEsp(false, true) end
		end))
	end
	if save.Loaded and type(save.Loaded.Connect) == "function" then
		table.insert(cache.saveConns, save.Loaded:Connect(function()
			eggs.invalidateEsp(false, true)
		end))
	end
end

function eggs.cacheEspRecord(uid, rec)
	local cache = eggs.espCache
	if not rec or (rec.State ~= "Slot" and rec.State ~= "Dropped") or typeof(rec.BottomCFrame) ~= "CFrame" then
		cache.rows[uid] = nil
		return
	end
	local row = cache.rows[uid] or {uid = uid}
	row.position = rec.BottomCFrame.Position + Vector3.new(0, 3.2, 0)
	local mutations = eggs.getMutations(rec)
	local mutationKey = table.concat(mutations, "/")
	local scale = type(rec.AssetScale) == "number" and rec.AssetScale or 1
	local rank, rarityName, rarityColor = eggs.getMeta(rec.AssetCategory)
	local signature = table.concat({tostring(rec.AssetCategory), tostring(scale), mutationKey,
		tostring(rec.HasParasite), tostring(rank), tostring(rarityName), tostring(rarityColor)}, "\0")
	if row.signature ~= signature or cache.allDirty then
		row.signature = signature
		row.category, row.rarity, row.color = rec.AssetCategory, rarityName, rarityColor
		row.score = eggs.scoreRecord(rec)
		row.stem = string.format("[%s] %s%s%s | ", rarityName,
			#mutations > 0 and ("[" .. mutationKey .. "] ") or "",
			tostring(rec.AssetCategory), scale >= 1.8 and string.format(" %.1fx", scale) or "")
	end
	cache.rows[uid] = row
end

function eggs.rebuildEspCandidates()
	local cache = eggs.espCache
	if cache.allDirty then
		for uid in pairs(cache.rows) do
			if not eggs.byUid[uid] then cache.rows[uid] = nil end
		end
		for uid, rec in pairs(eggs.byUid) do eggs.cacheEspRecord(uid, rec) end
	else
		for uid in pairs(cache.changed) do eggs.cacheEspRecord(uid, eggs.byUid[uid]) end
	end
	table.clear(cache.changed)
	local missing = flag("EggEspMissingIndex")
	local index = missing and eggs.getIndexTable() or nil
	local planted = missing and eggs.getPlantedSet() or nil
	table.clear(cache.candidates)
	for _, row in pairs(cache.rows) do
		local filtered = espSelectedCount == 0 or espSelectedEggs[row.rarity] == true
		local missingMatch = not missing or (not planted[row.category] and (not index or index[row.category] ~= true))
		if filtered and missingMatch then table.insert(cache.candidates, row) end
	end
	table.sort(cache.candidates, function(a, b)
		if a.score ~= b.score then return a.score > b.score end
		return a.uid < b.uid
	end)
	cache.prefix = missing and "[NOVO] " or (espSelectedCount > 0 and "[ALVO] " or "")
	cache.allDirty, cache.dirty = false, false
	cache.rebuilds += 1
end

function eggs.hideEspPool()
	local cache = eggs.espCache
	if not cache.visible then return end
	for _, item in ipairs(eggs.espPool) do
		if item.frame.Visible then item.frame.Visible = false end
	end
	cache.visible = false
end

function eggs.updateEsp(now)
	local cache = eggs.espCache
	if not flag("EggEspEnabled") then
		eggs.hideEspPool()
		cache.nextRefresh = 0
		return
	end
	local camera = Workspace.CurrentCamera
	if not camera then eggs.hideEspPool() return end
	if cache.camera ~= camera then cache.camera, cache.nextRefresh = camera, 0 end
	if now < cache.nextRefresh then return end
	cache.nextRefresh = now + 0.10
	eggs.bindEspSave()
	if cache.dirty then eggs.rebuildEspCandidates() end
	local _, _, root = getCharacterParts()
	local origin = root and root.Position or camera.CFrame.Position
	local selected, limit = cache.selected, #eggs.espPool
	table.clear(selected)
	if limit == 0 then return end
	for _, row in ipairs(cache.candidates) do
		if #selected == limit and row.score < selected[limit].score then break end
		local rec = eggs.byUid[row.uid]
		if not rec or (rec.State ~= "Slot" and rec.State ~= "Dropped") then continue end
		local screen, visible = camera:WorldToViewportPoint(row.position)
		if not visible or screen.Z <= 0 then continue end
		local delta = row.position - origin
		row.distance2 = delta:Dot(delta)
		local low, high = 1, #selected + 1
		while low < high do
			local middle = math.floor((low + high) / 2)
			local other = selected[middle]
			if row.score > other.score or (row.score == other.score and row.distance2 < other.distance2) then
				high = middle
			else
				low = middle + 1
			end
		end
		if low <= limit then
			table.insert(selected, low, row)
			if #selected > limit then table.remove(selected) end
		end
	end
	cache.selections += 1
end

function eggs.renderEsp()
	local cache = eggs.espCache
	local camera = Workspace.CurrentCamera
	if not flag("EggEspEnabled") or not camera then eggs.hideEspPool() return end
	local now = os.clock()
	local refreshText = now >= cache.nextText
	if refreshText then cache.nextText = now + 0.20 end
	local _, _, root = getCharacterParts()
	local origin = root and root.Position or camera.CFrame.Position
	local visibleAny = false
	for i, item in ipairs(eggs.espPool) do
		local row = cache.selected[i]
		local rec = row and eggs.byUid[row.uid]
		local screen, visible
		if rec and (rec.State == "Slot" or rec.State == "Dropped") then
			screen, visible = camera:WorldToViewportPoint(row.position)
		end
		if visible and screen.Z > 0 then
			if item.x ~= screen.X or item.y ~= screen.Y then
				item.x, item.y = screen.X, screen.Y
				item.frame.Position = UDim2.fromOffset(screen.X, screen.Y)
			end
			if item.color ~= row.color then
				item.color = row.color
				item.stroke.Color, item.label.TextColor3 = row.color, row.color
			end
			local stem = cache.prefix .. row.stem
			if refreshText or item.uid ~= row.uid or item.stem ~= stem then
				local label = stem .. tostring(math.floor((row.position - origin).Magnitude)) .. "m"
				if item.text ~= label then item.label.Text, item.text = label, label end
				item.uid, item.stem = row.uid, stem
			end
			if not item.frame.Visible then item.frame.Visible = true end
			visibleAny = true
		elseif item.frame.Visible then
			item.frame.Visible = false
		end
	end
	cache.visible = visibleAny
end

function eggs.cleanupEsp()
	local cache = eggs.espCache
	for _, connection in ipairs(cache.saveConns) do connection:Disconnect() end
	table.clear(cache.saveConns)
	table.clear(cache.rows)
	table.clear(cache.candidates)
	table.clear(cache.selected)
	table.clear(cache.changed)
	eggs.hideEspPool()
end


local function hookEggCarry()
	loadEggModules()
	local eggState = eggs.eggStateMod
	if type(eggState) ~= "table" then
		return
	end
	if type(eggState.ReadCarryState) == "function" then
		local okRead, current = pcall(eggState.ReadCarryState)
		if okRead then
			applyCarryState(current)
		end
	end
	if eggState.CarryChanged and eggState.CarryChanged.Connect then
		table.insert(eggSignalConns, eggState.CarryChanged:Connect(applyCarryState))
	end
	if type(eggState.ReadFieldEggs) == "function" then
		local okField, snap = pcall(eggState.ReadFieldEggs)
		if okField then
			eggs.ingestSnapshot(snap, true)
		end
	end
	if eggState.FieldRefreshed and eggState.FieldRefreshed.Connect then
		table.insert(eggSignalConns, eggState.FieldRefreshed:Connect(function(snap)
			eggs.ingestSnapshot(snap, false)
		end))
	end
	if eggState.FieldShifted and eggState.FieldShifted.Connect then
		table.insert(eggSignalConns, eggState.FieldShifted:Connect(eggs.ingestSingle))
	end
	if eggState.FieldGone and eggState.FieldGone.Connect then
		table.insert(eggSignalConns, eggState.FieldGone:Connect(eggs.removeUid))
	end
	if eggState.FieldClaimed and eggState.FieldClaimed.Connect then
		table.insert(eggSignalConns, eggState.FieldClaimed:Connect(function()
			autoSteal.lastClaimedAt = os.clock()
			if autoSteal.active then
				autoSteal.claimed += 1
				refreshStealCount()
			end
		end))
	end
	pcall(function()
		local shared = ReplicatedStorage:FindFirstChild("Shared")
		local remMod = shared and shared:FindFirstChild("Remotes")
		local rems = remMod and require(remMod)
		local refreshRem = rems and rems.RigSync and rems.RigSync.Refresh
		if typeof(refreshRem) == "Instance" and refreshRem:IsA("RemoteEvent") then
			table.insert(eggSignalConns, refreshRem.OnClientEvent:Connect(function(payload)
				if type(payload) ~= "string" then
					return
				end
				if
					payload:find("Relocate", 1, true)
					or payload:find("BeginImpulse", 1, true)
					or payload:find("BeginRagdoll", 1, true)
					or payload:find("EndRagdoll", 1, true)
				then
					local okDec, decoded = pcall(HttpService.JSONDecode, HttpService, payload)
					if okDec and type(decoded) == "table" then
						local action = decoded.Action
						local args = decoded.Arguments
						if action == "Relocate" then
							autoSteal.lastRelocateAt = os.clock()
							antiStun.lockUntil = 0
							antiStun.lockPos = nil
							antiStun.lastSafePos = nil
							if type(args) == "table" then
								local x, y, z = tonumber(args[1]), tonumber(args[2]), tonumber(args[3])
								if x and y and z then
									autoSteal.lastRelocatePos = Vector3.new(x, y, z)
								end
							end
						elseif (action == "BeginImpulse" or action == "BeginRagdoll") and flag("AntiTrapEnabled") and not autoSteal.active then
							local rawDur = type(args) == "table" and tonumber(args[1]) or nil
							local dur = rawDur and math.clamp(rawDur, 0.55, 1.5) or 0.75
							triggerAntiKnockback(dur)
							task.defer(function()
								enforceAntiKnockback(false)
							end)
						elseif action == "EndRagdoll" and flag("AntiTrapEnabled") and not autoSteal.active then
							local char = localPlayer.Character
							if char then
								purgeCharConstraints(char)
							end
							enforceAntiKnockback(false)
						end
					end
				end
			end))
		end
		local alertsRem = rems and rems.Alerts and rems.Alerts.Raise
		if typeof(alertsRem) == "Instance" and alertsRem:IsA("RemoteEvent") then
			table.insert(eggSignalConns, alertsRem.OnClientEvent:Connect(function(...)
				local txt = ""
				for i = 1, select("#", ...) do
					local v = select(i, ...)
					if type(v) == "string" then
						txt ..= " " .. v
					elseif type(v) == "table" then
						local okE, j = pcall(HttpService.JSONEncode, HttpService, v)
						if okE and type(j) == "string" then
							txt ..= " " .. j
						end
					end
				end
				local lower = txt:lower()
				if lower:find("delivery failed", 1, true) then
					autoSteal.lastDeliveryFailedAt = os.clock()
				end
				if lower:find("inventory is full", 1, true) or lower:find("mochila cheia", 1, true) then
					autoSteal.lastInvFullAt = os.clock()
				end
			end))
		end
	end)
end

local fpsBooster = {
	active = false,
	token = 0,
	count = 0,
	saved = {},
	origLighting = nil,
	origTerrain = nil,
	origQuality = nil,
	conns = {},
	fpsFrames = 0,
	fpsClock = os.clock(),
	fpsValue = 0,
}

local function refreshConfigBoostLabel()
	if not configBoostLabel or not configBoostLabel.Parent then
		return
	end
	if fpsBooster.active then
		configBoostLabel.Text = string.format("Boost: ativo (%d)", fpsBooster.count)
		configBoostLabel.TextColor3 = Color3.fromRGB(162, 224, 188)
	else
		configBoostLabel.Text = "Boost: desligado"
		configBoostLabel.TextColor3 = Color3.fromRGB(175, 190, 208)
	end
end

function fpsBooster.saveProp(inst, prop, newVal)
	local okCur, cur = pcall(function()
		return inst[prop]
	end)
	if not okCur or cur == newVal then
		return false
	end
	local bucket = fpsBooster.saved[inst]
	if not bucket then
		bucket = {}
		fpsBooster.saved[inst] = bucket
	end
	if bucket[prop] == nil then
		bucket[prop] = cur
	end
	local okSet = pcall(function()
		inst[prop] = newVal
	end)
	return okSet
end

function fpsBooster.applyInstance(inst)
	if not fpsBooster.active or cleaned or not inst or not inst.Parent then
		return
	end
	if inst:IsA("PostEffect") then
		if fpsBooster.saveProp(inst, "Enabled", false) then
			fpsBooster.count += 1
		end
	elseif inst:IsA("ParticleEmitter") or inst:IsA("Trail") or inst:IsA("Beam") or inst:IsA("Fire") or inst:IsA("Smoke") or inst:IsA("Sparkles") then
		if fpsBooster.saveProp(inst, "Enabled", false) then
			fpsBooster.count += 1
		end
	elseif inst:IsA("Explosion") then
		if fpsBooster.saveProp(inst, "Visible", false) then
			fpsBooster.count += 1
		end
	elseif inst:IsA("Decal") or inst:IsA("Texture") then
		local charAncestor = inst:FindFirstAncestorOfClass("Model")
		local isCharacter = charAncestor ~= nil and charAncestor:FindFirstChildOfClass("Humanoid") ~= nil
		if not isCharacter and fpsBooster.saveProp(inst, "Transparency", 1) then
			fpsBooster.count += 1
		end
	elseif inst:IsA("BasePart") and not inst:IsA("Terrain") then
		local changed = false
		if fpsBooster.saveProp(inst, "CastShadow", false) then
			changed = true
		end
		if fpsBooster.saveProp(inst, "Material", Enum.Material.SmoothPlastic) then
			changed = true
		end
		if fpsBooster.saveProp(inst, "Reflectance", 0) then
			changed = true
		end
		if changed then
			fpsBooster.count += 1
		end
	end
end

function fpsBooster.clearConns()
	for _, c in ipairs(fpsBooster.conns) do
		if c and c.Disconnect then
			pcall(function()
				c:Disconnect()
			end)
		end
	end
	table.clear(fpsBooster.conns)
end

function fpsBooster.disable(isCleanup)
	fpsBooster.token += 1
	fpsBooster.clearConns()
	if not fpsBooster.active and next(fpsBooster.saved) == nil then
		refreshConfigBoostLabel()
		return
	end
	fpsBooster.active = false

	for inst, props in pairs(fpsBooster.saved) do
		if typeof(inst) == "Instance" and inst.Parent then
			for prop, origVal in pairs(props) do
				pcall(function()
					inst[prop] = origVal
				end)
			end
		end
	end
	table.clear(fpsBooster.saved)

	if fpsBooster.origLighting then
		for prop, origVal in pairs(fpsBooster.origLighting) do
			pcall(function()
				Lighting[prop] = origVal
			end)
		end
		fpsBooster.origLighting = nil
	end

	local terrain = Workspace:FindFirstChildOfClass("Terrain")
	if terrain and fpsBooster.origTerrain then
		for prop, origVal in pairs(fpsBooster.origTerrain) do
			pcall(function()
				terrain[prop] = origVal
			end)
		end
		fpsBooster.origTerrain = nil
	end

	if fpsBooster.origQuality ~= nil then
		pcall(function()
			settings().Rendering.QualityLevel = fpsBooster.origQuality
		end)
		fpsBooster.origQuality = nil
	end

	fpsBooster.count = 0
	if not isCleanup then
		refreshConfigBoostLabel()
	end
end

function fpsBooster.enable()
	if fpsBooster.active or cleaned then
		return
	end
	fpsBooster.token += 1
	local myToken = fpsBooster.token
	fpsBooster.active = true
	fpsBooster.count = 0

	fpsBooster.origLighting = {
		GlobalShadows = Lighting.GlobalShadows,
		Technology = Lighting.Technology,
		ShadowSoftness = Lighting.ShadowSoftness,
		EnvironmentDiffuseScale = Lighting.EnvironmentDiffuseScale,
		EnvironmentSpecularScale = Lighting.EnvironmentSpecularScale,
	}
	pcall(function()
		Lighting.GlobalShadows = false
		Lighting.Technology = Enum.Technology.Compatibility
		Lighting.ShadowSoftness = 0
		Lighting.EnvironmentDiffuseScale = 0
		Lighting.EnvironmentSpecularScale = 0
	end)

	local terrain = Workspace:FindFirstChildOfClass("Terrain")
	if terrain then
		local decoOk, origDeco = pcall(function()
			return terrain.Decoration
		end)
		fpsBooster.origTerrain = {
			WaterWaveSize = terrain.WaterWaveSize,
			WaterWaveSpeed = terrain.WaterWaveSpeed,
			WaterReflectance = terrain.WaterReflectance,
		}
		if decoOk then
			fpsBooster.origTerrain.Decoration = origDeco
		end
		pcall(function()
			terrain.WaterWaveSize = 0
			terrain.WaterWaveSpeed = 0
			terrain.WaterReflectance = 0
			if decoOk then
				terrain.Decoration = false
			end
		end)
	end

	pcall(function()
		local r = settings().Rendering
		fpsBooster.origQuality = r.QualityLevel
		r.QualityLevel = Enum.QualityLevel.Level01
	end)

	fpsBooster.clearConns()
	table.insert(fpsBooster.conns, Lighting.ChildAdded:Connect(function(child)
		if fpsBooster.active and fpsBooster.token == myToken then
			fpsBooster.applyInstance(child)
		end
	end))
	table.insert(fpsBooster.conns, Workspace.DescendantAdded:Connect(function(desc)
		if fpsBooster.active and fpsBooster.token == myToken then
			fpsBooster.applyInstance(desc)
		end
	end))

	for _, child in ipairs(Lighting:GetChildren()) do
		fpsBooster.applyInstance(child)
	end
	refreshConfigBoostLabel()

	task.spawn(function()
		local all = Workspace:GetDescendants()
		for i, desc in ipairs(all) do
			if fpsBooster.token ~= myToken or not fpsBooster.active or cleaned then
				return
			end
			fpsBooster.applyInstance(desc)
			if i % 2500 == 0 then
				refreshConfigBoostLabel()
				task.wait()
			end
		end
		if fpsBooster.token == myToken and fpsBooster.active and not cleaned then
			refreshConfigBoostLabel()
		end
	end)
end

function fpsBooster.sync()
	if flag("FpsBoosterEnabled") then
		fpsBooster.enable()
	else
		fpsBooster.disable(false)
	end
end

local cachedRemotes = nil
local function getGameRemotes()
	if type(cachedRemotes) == "table" then
		return cachedRemotes
	end
	local shared = ReplicatedStorage:FindFirstChild("Shared")
	local remMod = shared and shared:FindFirstChild("Remotes")
	if remMod and remMod:IsA("ModuleScript") then
		local ok, mod = pcall(require, remMod)
		if ok and type(mod) == "table" then
			cachedRemotes = mod
		end
	end
	return cachedRemotes
end

local antiAfk = {
	active = false,
	token = 0,
	pulses = 0,
	kicksBlocked = 0,
	idledConn = nil,
}

local function refreshConfigAfkLabels()
	if configAfkLabel and configAfkLabel.Parent then
		if antiAfk.active then
			configAfkLabel.Text = "Anti-AFK: ativo"
			configAfkLabel.TextColor3 = Color3.fromRGB(162, 224, 188)
		else
			configAfkLabel.Text = "Anti-AFK: desligado"
			configAfkLabel.TextColor3 = Color3.fromRGB(175, 190, 208)
		end
	end
	if configAfkPulseLabel and configAfkPulseLabel.Parent then
		configAfkPulseLabel.Text = string.format("Pulsos: %d | Bloq: %d", antiAfk.pulses, antiAfk.kicksBlocked)
	end
end

function antiAfk.pulse(fromIdled)
	if cleaned then
		return
	end
	if fromIdled then
		antiAfk.kicksBlocked += 1
	end
	if type(mousemoverel) == "function" then
		local focused = type(isrbxactive) ~= "function" or (pcall(isrbxactive) and isrbxactive())
		if focused then
			pcall(mousemoverel, 1, 0)
			task.delay(0.05, function()
				if not cleaned then
					pcall(mousemoverel, -1, 0)
				end
			end)
		end
	end
	if type(getconnections) == "function" then
		local okIn, inConns = pcall(getconnections, UserInputService.InputBegan)
		if okIn and type(inConns) == "table" then
			for _, conn in ipairs(inConns) do
				local fn = conn and conn.Function
				if type(fn) == "function" then
					local src = debug.info and debug.info(fn, "s") or ""
					if src:find("AntiAFKController", 1, true) then
						pcall(fn)
					end
				end
			end
		end
	end
	antiAfk.pulses += 1
	refreshConfigAfkLabels()
end

function antiAfk.disable(isCleanup)
	antiAfk.token += 1
	antiAfk.active = false
	if antiAfk.idledConn then
		pcall(function()
			antiAfk.idledConn:Disconnect()
		end)
		antiAfk.idledConn = nil
	end
	if not isCleanup then
		refreshConfigAfkLabels()
	end
end

function antiAfk.enable()
	if antiAfk.active or cleaned then
		return
	end
	antiAfk.token += 1
	local myToken = antiAfk.token
	antiAfk.active = true

	if antiAfk.idledConn then
		pcall(function()
			antiAfk.idledConn:Disconnect()
		end)
		antiAfk.idledConn = nil
	end
	antiAfk.idledConn = localPlayer.Idled:Connect(function()
		if antiAfk.active and antiAfk.token == myToken and not cleaned then
			antiAfk.pulse(true)
		end
	end)

	antiAfk.pulse(false)
	task.spawn(function()
		while antiAfk.active and antiAfk.token == myToken and not cleaned do
			local deadline = os.clock() + 40
			while os.clock() < deadline do
				if not antiAfk.active or antiAfk.token ~= myToken or cleaned then
					return
				end
				task.wait(0.25)
			end
			if antiAfk.active and antiAfk.token == myToken and not cleaned then
				antiAfk.pulse(false)
			end
		end
	end)
end

function antiAfk.sync()
	if flag("AntiAfkEnabled") then
		antiAfk.enable()
	else
		antiAfk.disable(false)
	end
end

autoEvents = {
	active = false,
	moving = false,
	token = 0,
	collected = 0,
	conns = {},
	star = nil,
	feathers = {},
	scrambleDrops = {},
	butterflies = {},
	lastSwarmSync = 0,
	lastSwingAt = 0,
	lastFireflyAt = 0,
	netClaimTried = false,
	butterflyCatalog = nil,
	butterflyFlags = nil,
	turkeyUtil = nil,
}

local function setEventStatus(txt, col)
	if eventStatusLabel and eventStatusLabel.Parent then
		eventStatusLabel.Text = txt
		eventStatusLabel.TextColor3 = col or Color3.fromRGB(175, 190, 208)
	end
end

function autoEvents.clearConns()
	for _, c in ipairs(autoEvents.conns) do
		if c and c.Disconnect then
			pcall(function()
				c:Disconnect()
			end)
		end
	end
	table.clear(autoEvents.conns)
end

function autoEvents.loadMods()
	local shared = ReplicatedStorage:FindFirstChild("Shared")
	if not shared then
		return
	end
	if not autoEvents.butterflyCatalog then
		local mods = shared:FindFirstChild("Modules")
		local m = mods and mods:FindFirstChild("ButterflyCatalog")
		if m and m:IsA("ModuleScript") then
			local ok, r = pcall(require, m)
			if ok and type(r) == "table" then
				autoEvents.butterflyCatalog = r
			end
		end
	end
	if not autoEvents.butterflyFlags then
		local flags = shared:FindFirstChild("Flags")
		local m = flags and flags:FindFirstChild("ButterflyFlags")
		if m and m:IsA("ModuleScript") then
			local ok, r = pcall(require, m)
			if ok and type(r) == "table" then
				autoEvents.butterflyFlags = r
			end
		end
	end
	if not autoEvents.turkeyUtil then
		local util = shared:FindFirstChild("Util")
		local m = util and util:FindFirstChild("TurkeyRampage")
		if m and m:IsA("ModuleScript") then
			local ok, r = pcall(require, m)
			if ok and type(r) == "table" then
				autoEvents.turkeyUtil = r
			end
		end
	end
end

function autoEvents.sleep(sec, myToken)
	local deadline = os.clock() + sec
	while os.clock() < deadline do
		if not autoEvents.active or autoEvents.token ~= myToken or cleaned then
			return false
		end
		task.wait(math.min(0.05, math.max(0.01, deadline - os.clock())))
	end
	return autoEvents.active and autoEvents.token == myToken and not cleaned
end

function autoEvents.moveNear(targetPos, myToken)
	local char, hum, hrp = getCharacterParts()
	if not char or not hum or not hrp then
		return false
	end
	local goal = targetPos + Vector3.new(0, 3, 0)
	local dist = (hrp.Position - goal).Magnitude
	if dist <= 12 then
		return true
	end
	autoEvents.moving = true
	syncAntiCheatBypass()
	local steps = math.max(1, math.ceil(dist / 280))
	local startPos = hrp.Position
	for i = 1, steps do
		if not autoEvents.active or autoEvents.token ~= myToken or cleaned or autoSteal.active then
			autoEvents.moving = false
			syncAntiCheatBypass()
			return false
		end
		local alpha = i / steps
		local wp = startPos:Lerp(goal, alpha)
		hrp.AssemblyLinearVelocity = Vector3.zero
		hrp.AssemblyAngularVelocity = Vector3.zero
		hrp.CFrame = CFrame.new(wp)
		if i < steps and not autoEvents.sleep(0.07, myToken) then
			autoEvents.moving = false
			syncAntiCheatBypass()
			return false
		end
	end
	autoEvents.moving = false
	syncAntiCheatBypass()
	return true
end

function autoEvents.starPos(starData)
	if type(starData) ~= "table" then
		return nil
	end
	local leg = starData.Leg
	if type(leg) == "table" and typeof(leg.From) == "Vector3" and typeof(leg.To) == "Vector3" then
		local sAt = tonumber(leg.StartAt) or 0
		local aAt = tonumber(leg.ArriveAt) or sAt
		local nowSrv = Workspace:GetServerTimeNow()
		if aAt <= sAt or nowSrv >= aAt then
			return leg.To
		elseif nowSrv <= sAt then
			return leg.From
		else
			local t = math.clamp((nowSrv - sAt) / (aAt - sAt), 0, 1)
			return leg.From:Lerp(leg.To, t)
		end
	end
	local landing = starData.Landing
	if typeof(landing) == "CFrame" then
		return landing.Position
	elseif typeof(landing) == "Vector3" then
		return landing
	end
	return nil
end

function autoEvents.equipNet(char, hum)
	for _, child in ipairs(char:GetChildren()) do
		if child:IsA("Tool") and child:GetAttribute("ButterflyNet") == true then
			return child
		end
	end
	local bp = localPlayer:FindFirstChildOfClass("Backpack")
	if bp then
		for _, child in ipairs(bp:GetChildren()) do
			if child:IsA("Tool") and child:GetAttribute("ButterflyNet") == true then
				pcall(function()
					hum:EquipTool(child)
				end)
				return child
			end
		end
	end
	return nil
end

function autoEvents.collectTurkey(rems)
	if next(autoEvents.feathers) == nil then
		return
	end
	local tRem = rems and rems.TurkeyRampage
	if not (tRem and tRem.Collect and tRem.Collect.FireServer) then
		return
	end
	local nowT = autoEvents.turkeyUtil and type(autoEvents.turkeyUtil.Now) == "function"
		and autoEvents.turkeyUtil.Now()
		or Workspace:GetServerTimeNow()
	local batch = nil
	local batchCount = 0
	for id, rec in pairs(autoEvents.feathers) do
		if type(rec) ~= "table" or (type(rec.ExpiresAt) == "number" and rec.ExpiresAt <= nowT) then
			autoEvents.feathers[id] = nil
		elseif type(rec.MagnetAt) ~= "number" or nowT >= rec.MagnetAt then
			batch = batch or {}
			batch[id] = true
			batchCount += 1
			autoEvents.feathers[id] = nil
		end
	end
	if batch then
		pcall(function()
			tRem.Collect:FireServer(batch)
		end)
		autoEvents.collected += batchCount
		setEventStatus(string.format("Eventos: pena (%d)", autoEvents.collected), Color3.fromRGB(162, 224, 188))
	end
end

function autoEvents.collectScramble(rems)
	if next(autoEvents.scrambleDrops) == nil then
		return
	end
	local sRem = rems and rems.Scramble
	if not (sRem and sRem.Collect and sRem.Collect.FireServer) then
		return
	end
	local nowSrv = Workspace:GetServerTimeNow()
	local nowClk = os.clock()
	local list = {}
	for id, drop in pairs(autoEvents.scrambleDrops) do
		if type(drop) ~= "table" or (type(drop.ExpiresAt) == "number" and drop.ExpiresAt <= nowSrv) then
			autoEvents.scrambleDrops[id] = nil
		elseif #list < 8 and (type(drop.CollectAfter) ~= "number" or drop.CollectAfter <= nowSrv) and nowClk >= (drop.NextTry or 0) then
			drop.NextTry = nowClk + 1
			table.insert(list, id)
		end
	end
	if #list > 0 then
		pcall(function()
			sRem.Collect:FireServer(list)
		end)
		autoEvents.collected += #list
		setEventStatus(string.format("Eventos: drops (%d)", autoEvents.collected), Color3.fromRGB(162, 224, 188))
	end
end

function autoEvents.collectFirefly(rems)
	local bRem = rems and rems.BeanstalkEvent
	if not (bRem and bRem.AskCatchFirefly and bRem.AskCatchFirefly.FireServer) then
		return
	end
	local nowClk = os.clock()
	if nowClk - autoEvents.lastFireflyAt < 0.35 then
		return
	end
	local participating = localPlayer:GetAttribute("BeanstalkParticipating") == true
	if participating then
		autoEvents.lastFireflyAt = nowClk
		pcall(function()
			bRem.AskCatchFirefly:FireServer()
		end)
	end
end

function autoEvents.stepStar(rems, myToken)
	local star = autoEvents.star
	if type(star) ~= "table" or autoSteal.active then
		return false
	end
	local ssRem = rems and rems.ShootingStar
	if not (ssRem and ssRem.Hold and ssRem.Catch) then
		return false
	end
	local nowSrv = Workspace:GetServerTimeNow()
	if type(star.ExpiresAt) == "number" and nowSrv >= star.ExpiresAt then
		autoEvents.star = nil
		return false
	end
	if type(star.LandAt) == "number" and nowSrv < star.LandAt then
		setEventStatus("Eventos: estrela caindo", Color3.fromRGB(245, 220, 145))
		return false
	end
	local pos = autoEvents.starPos(star)
	if not pos then
		return false
	end
	setEventStatus("Eventos: pegando estrela", Color3.fromRGB(245, 220, 145))
	if not autoEvents.moveNear(pos, myToken) then
		return false
	end
	local starId = star.Id
	local holdSec = math.max(tonumber(star.HoldSeconds) or 1.5, 0.4)
	pcall(function()
		ssRem.Hold:FireServer(starId, true)
	end)
	local deadline = os.clock() + holdSec + 0.08
	while os.clock() < deadline do
		if not autoEvents.active or autoEvents.token ~= myToken or cleaned or autoSteal.active or autoEvents.star ~= star then
			pcall(function()
				ssRem.Hold:FireServer(starId, false)
			end)
			return false
		end
		local curPos = autoEvents.starPos(star)
		local _, _, hrp = getCharacterParts()
		if curPos and hrp and (hrp.Position - curPos).Magnitude > 13 then
			autoEvents.moveNear(curPos, myToken)
		end
		task.wait(0.08)
	end
	pcall(function()
		ssRem.Catch:FireServer(starId)
	end)
	autoEvents.sleep(0.35, myToken)
	return true
end

function autoEvents.stepButterfly(rems, myToken)
	if autoSteal.active or next(autoEvents.butterflies) == nil then
		return false
	end
	local bfRem = rems and rems.Butterflies
	if not (bfRem and bfRem.AskSwing) then
		return false
	end
	local char, hum, hrp = getCharacterParts()
	if not char or not hum or not hrp then
		return false
	end
	local net = autoEvents.equipNet(char, hum)
	if not net then
		if not autoEvents.netClaimTried and bfRem.AskClaimNet then
			autoEvents.netClaimTried = true
			pcall(function()
				bfRem.AskClaimNet:InvokeServer()
			end)
		end
		return false
	end
	local nowClk = os.clock()
	local cd = 0.55
	if autoEvents.butterflyFlags and autoEvents.butterflyFlags.SwingCooldownSeconds then
		local okCd, valCd = pcall(function()
			return autoEvents.butterflyFlags.SwingCooldownSeconds:Get()
		end)
		if okCd and type(valCd) == "number" then
			cd = math.max(valCd + 0.05, 0.25)
		end
	end
	if nowClk - autoEvents.lastSwingAt < cd then
		return false
	end
	local reach = 12
	if autoEvents.butterflyFlags and autoEvents.butterflyFlags.NetReach then
		local okR, valR = pcall(function()
			return autoEvents.butterflyFlags.NetReach:Get()
		end)
		if okR and type(valR) == "number" then
			reach = math.max(valR - 2, 6)
		end
	end
	local nowSrv = Workspace:GetServerTimeNow()
	local bestId, bestPos, bestDist = nil, nil, math.huge
	for id, flight in pairs(autoEvents.butterflies) do
		local pos = nil
		if autoEvents.butterflyCatalog and type(autoEvents.butterflyCatalog.PositionAt) == "function" then
			local okP, p = pcall(autoEvents.butterflyCatalog.PositionAt, flight, nowSrv)
			if okP and typeof(p) == "Vector3" then
				pos = p
			end
		end
		if pos then
			local d = (pos - hrp.Position).Magnitude
			if d < bestDist then
				bestDist = d
				bestId = id
				bestPos = pos
			end
		end
	end
	if not bestId or not bestPos then
		return false
	end
	if bestDist > reach then
		if not autoEvents.moveNear(bestPos, myToken) then
			return false
		end
	end
	autoEvents.lastSwingAt = os.clock()
	setEventStatus(string.format("Eventos: borboleta (%d)", autoEvents.collected), Color3.fromRGB(162, 224, 188))
	local okSwing, res = pcall(function()
		return bfRem.AskSwing:InvokeServer(bestId)
	end)
	if okSwing and res == "Caught" then
		autoEvents.butterflies[bestId] = nil
		autoEvents.collected += 1
		setEventStatus(string.format("Eventos: ativo (%d)", autoEvents.collected), Color3.fromRGB(162, 224, 188))
	elseif okSwing and res == "Gone" then
		autoEvents.butterflies[bestId] = nil
	end
	return true
end

function autoEvents.disable(isCleanup)
	autoEvents.token += 1
	autoEvents.active = false
	autoEvents.moving = false
	autoEvents.clearConns()
	autoEvents.star = nil
	table.clear(autoEvents.feathers)
	table.clear(autoEvents.scrambleDrops)
	table.clear(autoEvents.butterflies)
	if not isCleanup then
		syncAntiCheatBypass()
		setEventStatus("Eventos: desligado", Color3.fromRGB(175, 190, 208))
	end
end

function autoEvents.enable()
    if missions.current then missions.stop("Missao interrompida por outra automacao") end
    if missions.retiring then gui:SetAttribute("AutoEventsEnabled",false) return end
	if autoEvents.active or cleaned then
		return
	end
	autoEvents.token += 1
	local myToken = autoEvents.token
	autoEvents.active = true
	autoEvents.netClaimTried = false
	autoEvents.clearConns()
	autoEvents.loadMods()
	setEventStatus(string.format("Eventos: ativo (%d)", autoEvents.collected), Color3.fromRGB(162, 224, 188))

	local rems = getGameRemotes()
	if rems then
		local ss = rems.ShootingStar
		if ss then
			if ss.Fall and ss.Fall.OnClientEvent then
				table.insert(autoEvents.conns, ss.Fall.OnClientEvent:Connect(function(payload)
					if autoEvents.active and type(payload) == "table" then
						autoEvents.star = payload
					end
				end))
			end
			if ss.Wander and ss.Wander.OnClientEvent then
				table.insert(autoEvents.conns, ss.Wander.OnClientEvent:Connect(function(id, leg)
					if autoEvents.active and autoEvents.star and autoEvents.star.Id == id and type(leg) == "table" then
						autoEvents.star.Leg = leg
					end
				end))
			end
			if ss.Claimed and ss.Claimed.OnClientEvent then
				table.insert(autoEvents.conns, ss.Claimed.OnClientEvent:Connect(function(id)
					if autoEvents.star and autoEvents.star.Id == id then
						autoEvents.star = nil
						autoEvents.collected += 1
						setEventStatus(string.format("Eventos: estrela (%d)", autoEvents.collected), Color3.fromRGB(162, 224, 188))
					end
				end))
			end
			if ss.Expired and ss.Expired.OnClientEvent then
				table.insert(autoEvents.conns, ss.Expired.OnClientEvent:Connect(function(id)
					if autoEvents.star and autoEvents.star.Id == id then
						autoEvents.star = nil
					end
				end))
			end
			if ss.AskState and ss.AskState.InvokeServer and Workspace:FindFirstChild("ShootingStarClient") then
				task.spawn(function()
					local okS, cur = pcall(function()
						return ss.AskState:InvokeServer()
					end)
					if okS and type(cur) == "table" and autoEvents.active and autoEvents.token == myToken and not autoEvents.star then
						autoEvents.star = cur
					end
				end)
			end
		end

		local tr = rems.TurkeyRampage
		if tr and tr.Drops and tr.Drops.OnClientEvent then
			table.insert(autoEvents.conns, tr.Drops.OnClientEvent:Connect(function(tbl)
				if autoEvents.active and type(tbl) == "table" then
					for k, rec in pairs(tbl) do
						if type(k) == "string" and type(rec) == "table" then
							autoEvents.feathers[k] = rec
						end
					end
				end
			end))
		end

		local sc = rems.Scramble
		if sc then
			if sc.Drops and sc.Drops.OnClientEvent then
				table.insert(autoEvents.conns, sc.Drops.OnClientEvent:Connect(function(drops)
					if autoEvents.active and type(drops) == "table" then
						for _, d in pairs(drops) do
							if type(d) == "table" and d.Id ~= nil then
								if d.OwnerUserId == nil or d.OwnerUserId == localPlayer.UserId then
									autoEvents.scrambleDrops[d.Id] = d
								end
							end
						end
					end
				end))
			end
			if sc.RemoveDrops and sc.RemoveDrops.OnClientEvent then
				table.insert(autoEvents.conns, sc.RemoveDrops.OnClientEvent:Connect(function(ids)
					if type(ids) == "table" then
						for _, id in pairs(ids) do
							autoEvents.scrambleDrops[id] = nil
						end
					end
				end))
			end
		end

		local bf = rems.Butterflies
		if bf then
			if bf.Spawned and bf.Spawned.OnClientEvent then
				table.insert(autoEvents.conns, bf.Spawned.OnClientEvent:Connect(function(flight)
					if autoEvents.active and type(flight) == "table" and flight.Id ~= nil then
						autoEvents.butterflies[flight.Id] = flight
					end
				end))
			end
			if bf.Escaped and bf.Escaped.OnClientEvent then
				table.insert(autoEvents.conns, bf.Escaped.OnClientEvent:Connect(function(flight)
					if autoEvents.active and type(flight) == "table" and flight.Id ~= nil then
						autoEvents.butterflies[flight.Id] = flight
					end
				end))
			end
			if bf.Removed and bf.Removed.OnClientEvent then
				table.insert(autoEvents.conns, bf.Removed.OnClientEvent:Connect(function(id)
					if id ~= nil then
						autoEvents.butterflies[id] = nil
					end
				end))
			end
		end
	end

	task.spawn(function()
		while autoEvents.active and autoEvents.token == myToken and not cleaned do
			local curRems = getGameRemotes()
			autoEvents.collectTurkey(curRems)
			autoEvents.collectScramble(curRems)
			autoEvents.collectFirefly(curRems)

			if curRems and curRems.Butterflies and curRems.Butterflies.AskSwarm and Workspace:FindFirstChild("ButterflyBloomSwarm") then
				local nowClk = os.clock()
				if nowClk - autoEvents.lastSwarmSync >= 12 then
					autoEvents.lastSwarmSync = nowClk
					local okSw, swarmList = pcall(function()
						return curRems.Butterflies.AskSwarm:InvokeServer()
					end)
					if okSw and type(swarmList) == "table" and autoEvents.active and autoEvents.token == myToken then
						for _, fl in pairs(swarmList) do
							if type(fl) == "table" and fl.Id ~= nil then
								autoEvents.butterflies[fl.Id] = fl
							end
						end
					end
				end
			end

			if not autoEvents.stepStar(curRems, myToken) then
				autoEvents.stepButterfly(curRems, myToken)
			end
			if not autoEvents.sleep(0.18, myToken) then
				return
			end
		end
	end)
end

function autoEvents.sync()
	if flag("AutoEventsEnabled") then
		autoEvents.enable()
	else
		autoEvents.disable(false)
	end
end

local autoFish = {
	active = false,
	token = 0,
	caught = 0,
	activeCastId = 0,
	fishingUtil = nil,
	fishingFlags = nil,
	fishingMastery = nil,
	alienLagoon = nil,
	saveMod = nil,
}

local function setFishStatus(txt, col)
	if fishStatusLabel and fishStatusLabel.Parent then
		fishStatusLabel.Text = txt
		fishStatusLabel.TextColor3 = col or Color3.fromRGB(175, 190, 208)
	end
end

function autoFish.loadMods()
	local shared = ReplicatedStorage:FindFirstChild("Shared")
	if shared then
		if not autoFish.fishingUtil then
			local util = shared:FindFirstChild("Util")
			local m = util and util:FindFirstChild("Fishing")
			if m and m:IsA("ModuleScript") then
				local ok, r = pcall(require, m)
				if ok and type(r) == "table" then
					autoFish.fishingUtil = r
				end
			end
		end
		if not autoFish.fishingFlags then
			local fl = shared:FindFirstChild("Flags")
			local m = fl and fl:FindFirstChild("FishingFlags")
			if m and m:IsA("ModuleScript") then
				local ok, r = pcall(require, m)
				if ok and type(r) == "table" then
					autoFish.fishingFlags = r
				end
			end
		end
		if not autoFish.alienLagoon then
			local util = shared:FindFirstChild("Util")
			local m = util and util:FindFirstChild("AlienLagoon")
			if m and m:IsA("ModuleScript") then
				local ok, r = pcall(require, m)
				if ok and type(r) == "table" then
					autoFish.alienLagoon = r
				end
			end
		end
		if not autoFish.saveMod then
			local m = shared:FindFirstChild("Save")
			if m and m:IsA("ModuleScript") then
				local ok, r = pcall(require, m)
				if ok and type(r) == "table" then
					autoFish.saveMod = r
				end
			end
		end
	end
	if not autoFish.fishingMastery then
		local data = ReplicatedStorage:FindFirstChild("Data")
		local m = data and data:FindFirstChild("FishingMastery")
		if m and m:IsA("ModuleScript") then
			local ok, r = pcall(require, m)
			if ok and type(r) == "table" then
				autoFish.fishingMastery = r
			end
		end
	end
end

function autoFish.flagNum(key, fallback)
	local fl = autoFish.fishingFlags
	local entry = fl and fl[key]
	if entry and type(entry.Get) == "function" then
		local ok, v = pcall(function()
			return entry:Get()
		end)
		if ok and type(v) == "number" then
			return v
		end
	end
	return fallback
end

function autoFish.flagBool(key, fallback)
	local fl = autoFish.fishingFlags
	local entry = fl and fl[key]
	if entry and type(entry.Get) == "function" then
		local ok, v = pcall(function()
			return entry:Get()
		end)
		if ok and type(v) == "boolean" then
			return v
		end
	end
	return fallback
end

function autoFish.sleep(sec, myToken)
	local deadline = os.clock() + sec
	while os.clock() < deadline do
		if not autoFish.active or autoFish.token ~= myToken or cleaned then
			return false
		end
		task.wait(math.min(0.05, math.max(0.01, deadline - os.clock())))
	end
	return autoFish.active and autoFish.token == myToken and not cleaned
end

function autoFish.isRod(tool)
	if not tool or not tool:IsA("Tool") then
		return false
	end
	if autoFish.fishingUtil and type(autoFish.fishingUtil.IsRod) == "function" then
		local ok, r = pcall(autoFish.fishingUtil.IsRod, tool)
		if ok then
			return r == true
		end
	end
	return tool:GetAttribute("GhostDogRod") == true
end

function autoFish.equipRod(char, hum)
	for _, child in ipairs(char:GetChildren()) do
		if autoFish.isRod(child) then
			return child
		end
	end
	local bp = localPlayer:FindFirstChildOfClass("Backpack")
	if bp then
		for _, child in ipairs(bp:GetChildren()) do
			if autoFish.isRod(child) then
				pcall(function()
					hum:EquipTool(child)
				end)
				return child
			end
		end
	end
	return nil
end

function autoFish.holdTimeForCharge(charge)
	local chargeSec = autoFish.flagNum("ChargeSeconds", 1.2)
	local clamped = math.clamp(charge, 0.02, 0.999)
	return chargeSec * (clamped ^ (1 / 1.4))
end

function autoFish.findWaterTarget(char, hrp)
	local util = autoFish.fishingUtil
	if not util or type(util.Aim) ~= "function" or type(util.Probe) ~= "function" then
		return nil, nil
	end
	local pMin = autoFish.flagNum("PerfectMin", 0.8)
	local pMax = autoFish.flagNum("PerfectMax", 0.95)
	local midPerfect = (pMin + pMax) * 0.5
	local origin = hrp.Position
	local ignore = { char }

	local function testDir(dir, chargeVal)
		local okAim, aimPos = pcall(util.Aim, origin, dir, chargeVal)
		if not okAim or typeof(aimPos) ~= "Vector3" then
			return nil
		end
		local okPr, probeRes = pcall(util.Probe, aimPos, ignore)
		if okPr and type(probeRes) == "table" and probeRes.Water and typeof(probeRes.Point) == "Vector3" then
			return probeRes.Point
		end
		return nil
	end

	-- 1) direcao atual do personagem / camera no charge perfeito
	local forward = hrp.CFrame.LookVector
	local pt = testDir(forward, midPerfect)
	if pt then
		return pt, midPerfect
	end
	local cam = Workspace.CurrentCamera
	if cam then
		pt = testDir(cam.CFrame.LookVector, midPerfect)
		if pt then
			return pt, midPerfect
		end
	end

	-- 2) busca 360 graus mantendo charge perfeito
	local perfectCharges = { midPerfect, math.min(pMax - 0.015, 0.99), math.max(pMin + 0.015, 0.05) }
	for _, ch in ipairs(perfectCharges) do
		for i = 0, 23 do
			local ang = i * (math.pi * 2 / 24)
			local dir = Vector3.new(math.cos(ang), 0, math.sin(ang))
			pt = testDir(dir, ch)
			if pt then
				return pt, ch
			end
		end
	end

	-- 3) fallback em outras distancias se a agua estiver muito perto ou longe
	for _, ch in ipairs({ 0.25, 0.45, 0.65, 1.0, 0.1 }) do
		for i = 0, 15 do
			local ang = i * (math.pi * 2 / 16)
			local dir = Vector3.new(math.cos(ang), 0, math.sin(ang))
			pt = testDir(dir, ch)
			if pt then
				return pt, ch
			end
		end
	end

	return nil, nil
end

function autoFish.claimReadyMastery(rems)
	local fm = autoFish.fishingMastery
	local sm = autoFish.saveMod
	local fRem = rems and rems.Fishing
	if not (fm and sm and fRem and fRem.AskClaimMastery) then
		return
	end
	local okOpen, isOpen = pcall(fm.IsOpen, Workspace:GetServerTimeNow())
	if not okOpen or not isOpen then
		return
	end
	local okPeek, saveTbl = pcall(sm.Peek)
	local fmSave = okPeek and type(saveTbl) == "table" and saveTbl.FishingMastery or nil
	if type(fmSave) ~= "table" or type(fmSave.Caught) ~= "number" or type(fmSave.ClaimedMilestoneIds) ~= "table" then
		return
	end
	for _, ms in ipairs(fm.Milestones or {}) do
		if type(ms) == "table" and fmSave.Caught >= (ms.Fish or math.huge) and not fmSave.ClaimedMilestoneIds[ms.Id] then
			pcall(function()
				fRem.AskClaimMastery:InvokeServer(ms.Id)
			end)
		end
	end
end

function autoFish.cancelActive()
	if autoFish.activeCastId ~= 0 then
		local id = autoFish.activeCastId
		autoFish.activeCastId = 0
		local rems = getGameRemotes()
		if rems and rems.Fishing and rems.Fishing.Cancel then
			pcall(function()
				rems.Fishing.Cancel:FireServer(id)
			end)
		end
	end
end

function autoFish.disable(isCleanup)
	autoFish.token += 1
	autoFish.active = false
	autoFish.cancelActive()
	if not isCleanup then
		setFishStatus("Pesca: desligado", Color3.fromRGB(175, 190, 208))
	end
end

function autoFish.enable()
    if missions.current then missions.stop("Missao interrompida por outra automacao") end
    if missions.retiring then gui:SetAttribute("AutoFishingEnabled",false) return end
	if autoFish.active or cleaned then
		return
	end
	autoFish.token += 1
	local myToken = autoFish.token
	autoFish.active = true
	autoFish.loadMods()
	setFishStatus(string.format("Pesca: iniciando (%d)", autoFish.caught), Color3.fromRGB(162, 224, 188))

	task.spawn(function()
		while autoFish.active and autoFish.token == myToken and not cleaned do
			if autoSteal.active then
				setFishStatus("Pesca: pausa (steal)", Color3.fromRGB(245, 220, 145))
				if not autoFish.sleep(0.5, myToken) then
					return
				end
				continue
			end

			autoFish.loadMods()
			local rems = getGameRemotes()
			local fRem = rems and rems.Fishing
			if not (fRem and fRem.Hold and fRem.Cast and fRem.Reel) then
				setFishStatus("Pesca: remotes indisponiveis", Color3.fromRGB(230, 145, 130))
				if not autoFish.sleep(2, myToken) then
					return
				end
				continue
			end

			if not autoFish.flagBool("Enabled", true) then
				setFishStatus("Pesca: fechada no servidor", Color3.fromRGB(230, 145, 130))
				if not autoFish.sleep(2, myToken) then
					return
				end
				continue
			end

			local inHallow = localPlayer:GetAttribute("InHalloweenDimension") == true
			local inSewer = localPlayer:GetAttribute("InSewerCave") == true
			if autoFish.flagBool("DimensionOnly", false) and not inHallow and not inSewer then
				setFishStatus("Pesca: va a dimensao", Color3.fromRGB(245, 220, 145))
				if not autoFish.sleep(1.5, myToken) then
					return
				end
				continue
			end

			if not inHallow and not inSewer and autoFish.alienLagoon and autoFish.saveMod then
				local okPk, sv = pcall(autoFish.saveMod.Peek)
				local spdPow = okPk and type(sv) == "table" and sv.SpeedPower or nil
				local okFast, isFast = pcall(autoFish.alienLagoon.FastEnough, spdPow)
				if okFast and isFast == false then
					setFishStatus("Pesca: velocidade baixa", Color3.fromRGB(230, 145, 130))
					if not autoFish.sleep(2, myToken) then
						return
					end
					continue
				end
			end

			local char, hum, hrp = getCharacterParts()
			if not char or not hum or not hrp then
				setFishStatus("Pesca: aguardando boneco", Color3.fromRGB(175, 190, 208))
				if not autoFish.sleep(0.6, myToken) then
					return
				end
				continue
			end

			local rod = autoFish.equipRod(char, hum)
			if not rod then
				setFishStatus("Pesca: sem vara na mochila", Color3.fromRGB(245, 220, 145))
				if not autoFish.sleep(1.5, myToken) then
					return
				end
				continue
			end
			if rod.Parent ~= char then
				if not autoFish.sleep(0.2, myToken) then
					return
				end
				if rod.Parent ~= char then
					continue
				end
			end

			local waterPoint, usedCharge = autoFish.findWaterTarget(char, hrp)
			if not waterPoint or not usedCharge then
				setFishStatus("Pesca: aproxime da agua", Color3.fromRGB(245, 220, 145))
				if not autoFish.sleep(0.65, myToken) then
					return
				end
				continue
			end

			if hum.MoveDirection.Magnitude < 0.05 then
				local lookTarget = Vector3.new(waterPoint.X, hrp.Position.Y, waterPoint.Z)
				if (lookTarget - hrp.Position).Magnitude > 0.5 then
					hrp.CFrame = CFrame.lookAt(hrp.Position, lookTarget)
				end
			end

			local holdSec = autoFish.holdTimeForCharge(usedCharge)
			setFishStatus(string.format("Pesca: carregando (%d)", autoFish.caught), Color3.fromRGB(162, 224, 188))
			pcall(function()
				fRem.Hold:FireServer()
			end)
			if not autoFish.sleep(holdSec, myToken) then
				return
			end

			local okCast, castRes, castErr = pcall(function()
				return fRem.Cast:InvokeServer(holdSec, waterPoint)
			end)
			if not autoFish.active or autoFish.token ~= myToken or cleaned then
				if okCast and type(castRes) == "table" and castRes.Id then
					pcall(function()
						fRem.Cancel:FireServer(castRes.Id)
					end)
				end
				return
			end

			local castCooldown = autoFish.flagNum("CastCooldown", 1)
			if not okCast or type(castRes) ~= "table" or not castRes.Id then
				local reasonTxt = type(castErr) == "string" and castErr ~= "" and castErr or "falhou"
				if #reasonTxt > 20 then
					reasonTxt = reasonTxt:sub(1, 20)
				end
				setFishStatus("Pesca: " .. reasonTxt, Color3.fromRGB(245, 220, 145))
				if not autoFish.sleep(math.max(castCooldown + 0.35, 1), myToken) then
					return
				end
				continue
			end

			autoFish.activeCastId = castRes.Id
			if castRes.Mode == "Hint" or castRes.Mode == "Nothing" then
				autoFish.cancelActive()
				setFishStatus(string.format("Pesca: nada (%d)", autoFish.caught), Color3.fromRGB(175, 190, 208))
				if not autoFish.sleep(castCooldown + 0.15, myToken) then
					return
				end
				continue
			end

			local waitBite = math.max(tonumber(castRes.Wait) or 2, 0.25) + 0.08
			setFishStatus(string.format("Pesca: esperando (%d)", autoFish.caught), Color3.fromRGB(162, 224, 188))
			if not autoFish.sleep(waitBite, myToken) then
				autoFish.cancelActive()
				return
			end

			local reelStart = autoFish.flagNum("ReelStart", 0.3)
			local reelGain = autoFish.flagNum("ReelClickGain", 0.075)
			local reelDrain = autoFish.flagNum("ReelDrainPerSecond", 0.3)
			local reelMin = autoFish.flagNum("ReelMinSeconds", 0.6)
			local maxCps = autoFish.flagNum("ReelMaxClicksPerSecond", 25)
			local targetCps = math.min(maxCps * 0.72, 18)
			local netRate = math.max(targetCps * reelGain - reelDrain, 0.2)
			local reelWait = math.max(reelMin + 0.18, (1.08 - reelStart) / netRate)
			local clicks = math.max(1, math.min(math.ceil(reelWait * targetCps), math.floor(reelWait * maxCps * 0.85)))

			setFishStatus(string.format("Pesca: puxando (%d)", autoFish.caught), Color3.fromRGB(162, 224, 188))
			if not autoFish.sleep(reelWait, myToken) then
				autoFish.cancelActive()
				return
			end

			local castId = autoFish.activeCastId
			autoFish.activeCastId = 0
			local okReel, caught, reward, reason = pcall(function()
				return fRem.Reel:InvokeServer(castId, "Caught", clicks)
			end)
			if not autoFish.active or autoFish.token ~= myToken or cleaned then
				return
			end

			if okReel and caught == true then
				autoFish.caught += 1
				local rName = type(reward) == "table" and tostring(reward.Name or reward.Id or reward.Kind or "ok") or "ok"
				if #rName > 14 then
					rName = rName:sub(1, 14)
				end
				setFishStatus(string.format("Pesca: %d | %s", autoFish.caught, rName), Color3.fromRGB(162, 224, 188))
				autoFish.claimReadyMastery(rems)
			elseif okReel and autoFish.fishingUtil and reason == autoFish.fishingUtil.BackpackFull then
				setFishStatus("Pesca: mochila cheia", Color3.fromRGB(230, 145, 130))
				if not autoFish.sleep(3, myToken) then
					return
				end
				continue
			else
				setFishStatus(string.format("Pesca: escapou (%d)", autoFish.caught), Color3.fromRGB(245, 220, 145))
			end

			if not autoFish.sleep(castCooldown + 0.15, myToken) then
				return
			end
		end
	end)
end

function autoFish.sync()
	if flag("AutoFishingEnabled") then
		autoFish.enable()
	else
		autoFish.disable(false)
	end
end

local hideSkipGrowth = {
	active = false,
	conns = {},
	watchedPrompts = {},
	hiddenPrompts = {},
	hiddenButtons = {},
}

local function isSkipGrowthPrompt(prompt)
	if not prompt or not prompt:IsA("ProximityPrompt") then
		return false
	end
	local act = tostring(prompt.ActionText or ""):lower()
	local obj = tostring(prompt.ObjectText or ""):lower()
	return act:find("skip growth", 1, true) ~= nil
		or obj:find("skip growth", 1, true) ~= nil
		or act:find("pular crescimento", 1, true) ~= nil
		or obj:find("pular crescimento", 1, true) ~= nil
end

function hideSkipGrowth.applyPrompt(prompt)
	if not hideSkipGrowth.active or cleaned or not prompt or not prompt.Parent then
		return
	end
	if isSkipGrowthPrompt(prompt) then
		hideSkipGrowth.hiddenPrompts[prompt] = true
		if prompt.Enabled then
			prompt.Enabled = false
		end
	elseif hideSkipGrowth.hiddenPrompts[prompt] then
		hideSkipGrowth.hiddenPrompts[prompt] = nil
		if not prompt.Enabled then
			prompt.Enabled = true
		end
	end
end

function hideSkipGrowth.watchPrompt(prompt)
	if not hideSkipGrowth.active or cleaned or not prompt or not prompt:IsA("ProximityPrompt") then
		return
	end
	if hideSkipGrowth.watchedPrompts[prompt] then
		hideSkipGrowth.applyPrompt(prompt)
		return
	end
	if prompt:GetAttribute("PlacedEggPrompt") ~= true and not isSkipGrowthPrompt(prompt) then
		return
	end
	hideSkipGrowth.watchedPrompts[prompt] = true
	table.insert(hideSkipGrowth.conns, prompt:GetPropertyChangedSignal("Enabled"):Connect(function()
		if hideSkipGrowth.active and not cleaned and prompt.Enabled and isSkipGrowthPrompt(prompt) then
			hideSkipGrowth.hiddenPrompts[prompt] = true
			prompt.Enabled = false
		end
	end))
	table.insert(hideSkipGrowth.conns, prompt:GetPropertyChangedSignal("ActionText"):Connect(function()
		hideSkipGrowth.applyPrompt(prompt)
	end))
	table.insert(hideSkipGrowth.conns, prompt.AncestryChanged:Connect(function(_, newParent)
		if newParent == nil then
			hideSkipGrowth.watchedPrompts[prompt] = nil
			hideSkipGrowth.hiddenPrompts[prompt] = nil
		end
	end))
	hideSkipGrowth.applyPrompt(prompt)
end

function hideSkipGrowth.hideMenuSkip(item)
	if not hideSkipGrowth.active or cleaned or not item then
		return
	end
	local spacer = item:FindFirstChild("Spacer")
	local skipBtn = spacer and spacer:FindFirstChild("Skip")
	if skipBtn and skipBtn:IsA("GuiObject") then
		if not hideSkipGrowth.hiddenButtons[skipBtn] then
			hideSkipGrowth.hiddenButtons[skipBtn] = true
			table.insert(hideSkipGrowth.conns, skipBtn:GetPropertyChangedSignal("Visible"):Connect(function()
				if hideSkipGrowth.active and not cleaned and skipBtn.Visible then
					skipBtn.Visible = false
				end
			end))
		end
		if skipBtn.Visible then
			skipBtn.Visible = false
		end
	end
end

function hideSkipGrowth.clearConns()
	for _, c in ipairs(hideSkipGrowth.conns) do
		if c and c.Disconnect then
			pcall(function()
				c:Disconnect()
			end)
		end
	end
	table.clear(hideSkipGrowth.conns)
	table.clear(hideSkipGrowth.watchedPrompts)
end

function hideSkipGrowth.disable()
	hideSkipGrowth.active = false
	hideSkipGrowth.clearConns()
	for prompt in pairs(hideSkipGrowth.hiddenPrompts) do
		if typeof(prompt) == "Instance" and prompt.Parent and isSkipGrowthPrompt(prompt) then
			pcall(function()
				prompt.Enabled = true
			end)
		end
	end
	table.clear(hideSkipGrowth.hiddenPrompts)
	for btn in pairs(hideSkipGrowth.hiddenButtons) do
		if typeof(btn) == "Instance" and btn.Parent then
			pcall(function()
				btn.Visible = true
			end)
		end
	end
	table.clear(hideSkipGrowth.hiddenButtons)
end

function hideSkipGrowth.enable()
	if hideSkipGrowth.active or cleaned then
		return
	end
	hideSkipGrowth.active = true
	hideSkipGrowth.clearConns()

	local function inspectPart(inst)
		if not hideSkipGrowth.active or cleaned or not inst then
			return
		end
		if inst:IsA("ProximityPrompt") then
			hideSkipGrowth.watchPrompt(inst)
		elseif inst.Name == "SmartPromptPart" then
			for _, child in ipairs(inst:GetChildren()) do
				if child:IsA("ProximityPrompt") then
					hideSkipGrowth.watchPrompt(child)
				end
			end
			table.insert(hideSkipGrowth.conns, inst.ChildAdded:Connect(function(ch)
				if ch:IsA("ProximityPrompt") then
					hideSkipGrowth.watchPrompt(ch)
				end
			end))
		end
	end

	for _, child in ipairs(Workspace:GetChildren()) do
		inspectPart(child)
	end
	table.insert(hideSkipGrowth.conns, Workspace.ChildAdded:Connect(function(child)
		if child.Name == "SmartPromptPart" then
			inspectPart(child)
			task.defer(inspectPart, child)
		end
	end))

	local ge = playerGui:FindFirstChild("GrowingEggs")
	local geFrame = ge and ge:FindFirstChild("Frame")
	local geScroll = geFrame and geFrame:FindFirstChild("ScrollingFrame")
	if geScroll then
		for _, item in ipairs(geScroll:GetChildren()) do
			hideSkipGrowth.hideMenuSkip(item)
		end
		table.insert(hideSkipGrowth.conns, geScroll.ChildAdded:Connect(function(item)
			hideSkipGrowth.hideMenuSkip(item)
			task.defer(hideSkipGrowth.hideMenuSkip, item)
		end))
	end
end

function hideSkipGrowth.sync()
	if flag("HideSkipGrowthEnabled") then
		hideSkipGrowth.enable()
	else
		hideSkipGrowth.disable()
	end
end

local plantAll = {
	running = false,
	token = 0,
	statusUntil = 0,
	plotStateMod = nil,
	rendererMod = nil,
}

function plantAll.loadMods()
	loadEggModules()
	local client = ReplicatedStorage:FindFirstChild("Client")
	if client and not plantAll.plotStateMod then
		local m = client:FindFirstChild("PlotState")
		if m and m:IsA("ModuleScript") then
			local ok, r = pcall(require, m)
			if ok and type(r) == "table" then
				plantAll.plotStateMod = r
			end
		end
	end
	local shared = ReplicatedStorage:FindFirstChild("Shared")
	local shEggs = shared and shared:FindFirstChild("Eggs")
	if shEggs and not plantAll.rendererMod then
		local m = shEggs:FindFirstChild("PlacedEggRenderer")
		if m and m:IsA("ModuleScript") then
			local ok, r = pcall(require, m)
			if ok and type(r) == "table" then
				plantAll.rendererMod = r
			end
		end
	end
end

function plantAll.getUnplantedList()
	local list = {}
	local saveMod = eggs.saveMod
	if type(saveMod) ~= "table" or type(saveMod.Peek) ~= "function" then
		return list
	end
	local okP, data = pcall(saveMod.Peek)
	if not okP or type(data) ~= "table" or type(data.EggInventory) ~= "table" then
		return list
	end
	local idx = type(data.Index) == "table" and data.Index or nil
	for uid, rec in pairs(data.EggInventory) do
		if type(uid) == "string" and type(rec) == "table" and rec.Placement == nil then
			local cat = tostring(rec.AssetCategory or "")
			local rank = eggs.getMeta(cat)
			local missing = (idx ~= nil and idx[cat] ~= true) and 1 or 0
			local scale = type(rec.AssetScale) == "number" and rec.AssetScale or 1
			table.insert(list, {
				uid = uid,
				cat = cat,
				rank = rank,
				missing = missing,
				scale = scale,
			})
		end
	end
	table.sort(list, function(a, b)
		if a.missing ~= b.missing then
			return a.missing > b.missing
		end
		if a.rank ~= b.rank then
			return a.rank > b.rank
		end
		if a.scale ~= b.scale then
			return a.scale > b.scale
		end
		return a.uid < b.uid
	end)
	return list
end

function plantAll.refreshButton()
	if not plantAllBtn or not plantAllBtn.Parent then
		return
	end
	if plantAll.running then
		return
	end
	local count = #plantAll.getUnplantedList()
	plantAllBtn.Text = string.format("Plantar (%d)", count)
	if count > 0 then
		plantAllBtn.BackgroundColor3 = Color3.fromRGB(34, 62, 58)
		plantAllBtn.TextColor3 = Color3.fromRGB(215, 244, 230)
	else
		plantAllBtn.BackgroundColor3 = Color3.fromRGB(26, 33, 44)
		plantAllBtn.TextColor3 = Color3.fromRGB(145, 158, 174)
	end
	if plantAllLabel and plantAllLabel.Parent and os.clock() >= plantAll.statusUntil then
		plantAllLabel.Text = "Plantar Ovos do Inventario"
		plantAllLabel.TextColor3 = Color3.fromRGB(231, 234, 240)
	end
end

function plantAll.setSummary(txt, col, duration)
	plantAll.statusUntil = os.clock() + (duration or 4)
	if plantAllLabel and plantAllLabel.Parent then
		plantAllLabel.Text = txt
		plantAllLabel.TextColor3 = col or Color3.fromRGB(162, 224, 188)
	end
end

function plantAll.buildSpots(petArea, centerPoint)
	local occupied = {}
	local saveMod = eggs.saveMod
	if type(saveMod) == "table" and type(saveMod.Peek) == "function" then
		local okP, data = pcall(saveMod.Peek)
		if okP and type(data) == "table" and type(data.EggInventory) == "table" then
			for _, rec in pairs(data.EggInventory) do
				local pl = type(rec) == "table" and rec.Placement
				local lcf = type(pl) == "table" and pl.LocalCFrame
				if type(lcf) == "table" and type(lcf[1]) == "number" and type(lcf[2]) == "number" and type(lcf[3]) == "number" then
					local worldP = centerPoint.CFrame:PointToWorldSpace(Vector3.new(lcf[1], lcf[2], lcf[3]))
					local areaP = petArea.CFrame:PointToObjectSpace(worldP)
					table.insert(occupied, { x = areaP.X, z = areaP.Z })
				end
			end
		end
	end

	local halfX = math.max(petArea.Size.X * 0.5 - 4.0, 1)
	local halfZ = math.max(petArea.Size.Z * 0.5 - 4.0, 1)

	local function isClear(x, z, minDist)
		local minSq = minDist * minDist
		for _, pt in ipairs(occupied) do
			local dx = x - pt.x
			local dz = z - pt.z
			if dx * dx + dz * dz < minSq then
				return false
			end
		end
		return true
	end

	local spots = {}
	local passes = {
		{ step = 6.5, clear = 5.0 },
		{ step = 4.2, clear = 3.4 },
		{ step = 2.6, clear = 2.0 },
	}
	for _, pass in ipairs(passes) do
		local z = -halfZ
		while z <= halfZ do
			local x = -halfX
			while x <= halfX do
				if isClear(x, z, pass.clear) then
					table.insert(spots, { x = x, z = z })
					table.insert(occupied, { x = x, z = z })
				end
				x += pass.step
			end
			z += pass.step
		end
		if #spots >= 80 then
			break
		end
	end
	return spots
end

function plantAll.stop(isCleanup)
	plantAll.token += 1
	plantAll.running = false
	if not isCleanup then
		plantAll.refreshButton()
	end
end

function plantAll.start()
    if missions.current then missions.stop("Missao interrompida por outra automacao") end
    if missions.retiring then return end
	if cleaned then
		return
	end
	if plantAll.running then
		plantAll.stop(false)
		plantAll.setSummary("Plantio cancelado", Color3.fromRGB(245, 220, 145), 3)
		return
	end
	plantAll.loadMods()
	local eggState = eggs.eggStateMod
	local plotState = plantAll.plotStateMod
	if type(eggState) ~= "table" or type(eggState.PlantEgg) ~= "function" or type(plotState) ~= "table" or type(plotState.ResolvePlot) ~= "function" then
		plantAll.setSummary("Modulos de plantio indisponiveis", Color3.fromRGB(230, 145, 130), 3.5)
		return
	end
	local okPl, plot = pcall(plotState.ResolvePlot)
	if not okPl or type(plot) ~= "table" or not plot.PetArea or not plot.CenterPoint then
		plantAll.setSummary("Base nao encontrada", Color3.fromRGB(230, 145, 130), 3.5)
		return
	end
	local queue = plantAll.getUnplantedList()
	if #queue == 0 then
		plantAll.setSummary("Nenhum ovo no inventario", Color3.fromRGB(245, 220, 145), 3)
		plantAll.refreshButton()
		return
	end

	plantAll.token += 1
	local myToken = plantAll.token
	plantAll.running = true
	local total = #queue
	local spots = plantAll.buildSpots(plot.PetArea, plot.CenterPoint)
	local spotIdx = 1
	local plantedCount = 0
	local wornAny = false
	local stopReason = nil

	plantAllBtn.BackgroundColor3 = Color3.fromRGB(82, 38, 42)
	plantAllBtn.TextColor3 = Color3.fromRGB(246, 210, 210)
	plantAllBtn.Text = string.format("Parar (0/%d)", total)
	plantAll.setSummary(string.format("Plantando 0/%d...", total), Color3.fromRGB(162, 224, 188), 30)

	task.spawn(function()
		local petArea = plot.PetArea
		local centerPoint = plot.CenterPoint
		local topOffset = petArea.Size.Y * 0.5

		for idx, item in ipairs(queue) do
			if not plantAll.running or plantAll.token ~= myToken or cleaned then
				break
			end
			if spotIdx > #spots then
				stopReason = "sem espaco na base"
				break
			end

			local placedThis = false
			local triedWear = false
			for attempt = 1, 3 do
				if not plantAll.running or plantAll.token ~= myToken or cleaned or spotIdx > #spots then
					break
				end
				local sp = spots[spotIdx]
				spotIdx += 1
				local worldPos = (petArea.CFrame * CFrame.new(sp.x, topOffset, sp.z)).Position
				local localCF = centerPoint.CFrame:ToObjectSpace(CFrame.new(worldPos))
				local okCall, okPlant, errMsg = pcall(eggState.PlantEgg, item.uid, localCF, 0)
				if okCall and okPlant == true then
					placedThis = true
					break
				end
				local lowErr = type(errMsg) == "string" and errMsg:lower() or ""
				if lowErr:find("full", 1, true) or lowErr:find("limit", 1, true) or lowErr:find("max", 1, true) or lowErr:find("cap", 1, true) then
					stopReason = "limite da base atingido"
					break
				end
				if not triedWear and type(eggState.WearEggTool) == "function" then
					triedWear = true
					wornAny = true
					pcall(eggState.WearEggTool, item.uid)
					task.wait(0.08)
					local ok2, okP2, err2 = pcall(eggState.PlantEgg, item.uid, localCF, 0)
					if ok2 and okP2 == true then
						placedThis = true
						break
					end
					local low2 = type(err2) == "string" and err2:lower() or ""
					if low2:find("full", 1, true) or low2:find("limit", 1, true) or low2:find("max", 1, true) or low2:find("cap", 1, true) then
						stopReason = "limite da base atingido"
						break
					end
				end
				if attempt < 3 then
					task.wait(0.05)
				end
			end

			if stopReason then
				break
			end
			if placedThis then
				plantedCount += 1
				if plantAll.rendererMod and type(plantAll.rendererMod.Refresh) == "function" then
					pcall(plantAll.rendererMod.Refresh)
				end
			end
			if plantAll.running and plantAll.token == myToken and not cleaned then
				plantAllBtn.Text = string.format("Parar (%d/%d)", idx, total)
				plantAll.setSummary(string.format("Plantando %d/%d...", plantedCount, total), Color3.fromRGB(162, 224, 188), 30)
				task.wait(0.12)
			end
		end

		if wornAny and type(eggState.DoffEggTool) == "function" then
			pcall(eggState.DoffEggTool)
		end
		if plantAll.rendererMod and type(plantAll.rendererMod.Refresh) == "function" then
			pcall(plantAll.rendererMod.Refresh)
		end
		if plantAll.token == myToken then
			plantAll.running = false
			if stopReason then
				plantAll.setSummary(string.format("Plantados: %d (%s)", plantedCount, stopReason), Color3.fromRGB(245, 220, 145), 4.5)
			else
				plantAll.setSummary(string.format("Plantados: %d/%d", plantedCount, total), Color3.fromRGB(162, 224, 188), 4.0)
			end
			plantAll.refreshButton()
		end
	end)
end

table.insert(connections, plantAllBtn.Activated:Connect(function()
	plantAll.start()
end))

function autoFarm.isAlive(generation)
	return autoFarm.active and autoFarm.generation == generation and flag("AutoFarmEnabled") and not cleaned
end

function autoFarm.sleep(seconds, generation)
	local deadline = os.clock() + seconds
	while os.clock() < deadline do
		if not autoFarm.isAlive(generation) then return false end
		task.wait(math.min(0.05, math.max(0.01, deadline - os.clock())))
	end
	return autoFarm.isAlive(generation)
end

function autoFarm.setStatus(message)
	autoFarm.status = tostring(message)
	if autoFarm.statusLabel and autoFarm.statusLabel.Parent then
		autoFarm.statusLabel.Text = autoFarm.status
	end
	if autoFarm.countLabel and autoFarm.countLabel.Parent then
		autoFarm.countLabel.Text = string.format("Entregues: %d  |  No lote: %d",
			autoFarm.delivered or 0, autoFarm.remaining or 0)
	end
end

function autoFarm.loadModules()
	local modules = autoFarm.modules
	local function obtain(key, parent, name)
		if modules[key] then return end
		local source = parent and parent:FindFirstChild(name)
		if source then
			local ok, value = pcall(require, source)
			if ok and type(value) == "table" then modules[key] = value end
		end
	end
	local client = ReplicatedStorage:FindFirstChild("Client")
	local shared = ReplicatedStorage:FindFirstChild("Shared")
	local data = ReplicatedStorage:FindFirstChild("Data")
	obtain("plot", client, "PlotState")
	obtain("remotes", shared, "Remotes")
	obtain("rarity", data, "Rarity")
	return modules.plot ~= nil and modules.remotes ~= nil and modules.remotes.Treadmill ~= nil
end

function autoFarm.setRarityMenuOpen(value)
    local open = value == true and not cleaned and autoFarm.page.Visible and gui:GetAttribute("FarmSelectionMode") ~= "Value"
    autoFarm.rarityMenu.Visible,autoFarm.rarityDismiss.Visible = open,open
    autoFarm.rarityArrow.Text = open and "^" or "v"
    if open then autoFarm.refreshCatalog() end
end

function autoFarm.refreshSelection()
	local count = 0
	for key, value in pairs(autoFarm.selected) do
		if type(key) == "string" and value == true then count += 1 end
	end
	gui:SetAttribute("FarmRarityCount", count)
    local names = {}
	for _, item in ipairs(autoFarm.options) do
		local selected = autoFarm.selected[item.id] == true
        if selected then table.insert(names,item.name) end
		item.button.Text = (selected and "[x] " or "[ ] ") .. item.name
		item.button.BackgroundColor3 = selected and Color3.fromRGB(48, 86, 82) or Color3.fromRGB(28, 36, 48)
		item.button.BackgroundTransparency = selected and 0.22 or 0.55
		item.button.TextColor3 = selected and Color3.fromRGB(224, 246, 234) or item.color
	end
    if autoFarm.rarityValue then
        local caption = "Selecione raridades"
        if #autoFarm.options > 0 and #names == #autoFarm.options then caption = "Todas"
        elseif count == 1 then caption = names[1] or "1 selecionada"
        elseif count > 1 then caption = string.format("%d selecionadas",count) end
        autoFarm.rarityValue.Text = caption
    end
end

function autoFarm.selectAll(selected)
	table.clear(autoFarm.selected)
	if selected then
		for _, item in ipairs(autoFarm.options) do autoFarm.selected[item.id] = true end
	end
	autoFarm.refreshSelection()
end

function autoFarm.refreshCatalog()
	autoFarm.loadModules()
	local catalog = autoFarm.modules.rarity
	local tiers = catalog and catalog.Rarities
	if type(tiers) ~= "table" then return end
	local sorted, seen = {}, {}
	for key, rarity in pairs(tiers) do
		if type(rarity) == "table" then
			local id = rarity._id or key
			if type(id) == "string" and not seen[id] then
				seen[id] = true
				table.insert(sorted, {id=id, name=rarity.DisplayName or id, rank=rarity.Rank or 0,
					color=typeof(rarity.Color) == "Color3" and readableRarityColor(rarity.Color) or Color3.fromRGB(215,224,236)})
			end
		end
	end
	table.sort(sorted, function(a,b)
		if a.rank ~= b.rank then return a.rank > b.rank end
		return a.id < b.id
	end)
	local existing = {}
	for _, item in ipairs(autoFarm.options) do existing[item.id] = item end
	local options = {}
	for index, item in ipairs(sorted) do
		local entry = existing[item.id]
		if not entry then
			local control = button(autoFarm.rarityScroll, "FarmRarity_" .. item.id, "", 6, 0, 386, 28)
			control.TextSize = 12
            control.ZIndex = 44
			control.TextXAlignment = Enum.TextXAlignment.Left
			control.TextTruncate = Enum.TextTruncate.AtEnd
			corner(control, 6)
			create("UIPadding", {PaddingLeft=UDim.new(0,10),PaddingRight=UDim.new(0,8)}, control)
			entry = {id=item.id, button=control}
			local id = item.id
			table.insert(connections, control.Activated:Connect(function()
				autoFarm.selected[id] = not autoFarm.selected[id] or nil
				autoFarm.refreshSelection()
			end))
		end
		entry.name, entry.rank, entry.color = item.name, item.rank, item.color
		entry.button.Position = UDim2.fromOffset(6, (index-1)*32+5)
		entry.button.Visible = true
		table.insert(options, entry)
	end
	for id, entry in pairs(existing) do
		if not seen[id] then entry.button.Visible = false end
	end
	autoFarm.options = options
	autoFarm.rarityScroll.CanvasSize = UDim2.fromOffset(0, #options*32+10)
	autoFarm.refreshSelection()
end

function autoFarm.matches(record)
	if type(record) ~= "table" or type(record.Uid) ~= "string"
		or (record.State ~= "Slot" and record.State ~= "Dropped")
		or not eggs.isMainCorridorEgg(record) or autoSteal.leftDropped[record.Uid] then return false end
	local directory = eggs.assetsMod and eggs.assetsMod.Directory
	local asset = directory and directory[record.AssetCategory]
	if type(asset) ~= "table" then return false end
	if gui:GetAttribute("FarmSelectionMode") == "Value" then
		local minimum = numAttr("FarmMinIncome",0)
		local income = eggs.getIncome(record)
		return type(income) == "number" and income > minimum and income < math.huge
	end
	local rarity = asset.Rarity
	if type(rarity) ~= "table" then return false end
	return autoFarm.selected[rarity._id or rarity.DisplayName] == true
		or autoFarm.selected[rarity.DisplayName] == true
end

function autoFarm.scanTargets()
	local now, targets = os.clock(), {}
	for uid, deadline in pairs(autoFarm.skipUntil) do
		if deadline <= now then autoFarm.skipUntil[uid] = nil end
	end
	for uid, record in pairs(eggs.byUid) do
		if not autoFarm.skipUntil[uid] and autoFarm.matches(record) then
			local rank = eggs.getMeta(record.AssetCategory)
			table.insert(targets, {uid=uid, rank=rank, x=record.BottomCFrame.Position.X})
		end
	end
	table.sort(targets, function(a,b)
		if a.rank ~= b.rank then return a.rank > b.rank end
		if a.x ~= b.x then return a.x < b.x end
		return a.uid < b.uid
	end)
	local list = {}
	for _, target in ipairs(targets) do table.insert(list, target.uid) end
	return list
end

function autoFarm.bindTraining(generation)
	if not autoFarm.isAlive(generation) then return false end
	if autoFarm.bound then return true end
	if not autoFarm.loadModules() or not autoFarm.isAlive(generation) then return false end
	local treadmill = autoFarm.modules.remotes.Treadmill
	if not treadmill.AssignedBeltShifted then return false end
	local ok, link = pcall(function()
		return treadmill.AssignedBeltShifted.OnClientEvent:Connect(function(id)
			if not autoFarm.isAlive(generation) then return end
			autoFarm.beltId = type(id) == "string" and id or nil
			autoFarm.assumedBelt = nil
		end)
	end)
	if not ok then return false end
	if not autoFarm.isAlive(generation) then
		pcall(function() link:Disconnect() end)
		return false
	end
	table.insert(autoFarm.links, link)
	autoFarm.bound = true
	autoFarm.beltId = nil
	local okTags, tagged = pcall(function() return CollectionService:GetTagged("ActiveTreadmill") end)
	if okTags then
		for _, model in ipairs(tagged) do
			local id = model:GetAttribute("ActiveTreadmillId")
			if model.Parent and type(id) == "string" then
				autoFarm.beltId, autoFarm.assumedBelt = id, model
				break
			end
		end
	end
	return true
end

function autoFarm.isTraining()
	local assumed = autoFarm.assumedBelt
	if assumed and (not assumed.Parent or assumed:GetAttribute("ActiveTreadmillId") ~= autoFarm.beltId) then
		autoFarm.beltId, autoFarm.assumedBelt = nil, nil
	end
	return autoFarm.beltId ~= nil
end

function autoFarm.invoke(remote, generation)
	if not autoFarm.isAlive(generation) then return false, "cancelado" end
	if not remote then return false, "acao da esteira indisponivel" end
	if autoFarm.pending and not autoFarm.pending.done then return false, "aguardando servidor" end
	local pending = {done=false}
	autoFarm.pending = pending
	task.spawn(function()
		if not autoFarm.isAlive(generation) then
			pending.result,pending.done = {true,false,"cancelado"},true
			return
		end
		pending.result = table.pack(pcall(function() return remote:InvokeServer() end))
		pending.done = true
	end)
	local deadline = os.clock()+4
	while autoFarm.isAlive(generation) and not pending.done and os.clock()<deadline do task.wait(0.05) end
	if not autoFarm.isAlive(generation) then return false, "cancelado" end
	if not pending.done then return false, "aguardando servidor" end
	if autoFarm.pending == pending then autoFarm.pending = nil end
	if not pending.result[1] then return false, tostring(pending.result[2]) end
	return pending.result[2] == true, pending.result[3]
end

function autoFarm.leaveTraining(generation)
	if not autoFarm.isAlive(generation) then return false end
	if not autoFarm.isTraining() then return true end
	autoFarm.setStatus("Saindo da esteira")
	local accepted = autoFarm.invoke(autoFarm.modules.remotes.Treadmill.AskDoff, generation)
	if not accepted then return false end
	local deadline = os.clock()+1.5
	while autoFarm.isAlive(generation) and autoFarm.isTraining() and os.clock()<deadline do
		autoFarm.sleep(0.05,generation)
	end
	if not autoFarm.isAlive(generation) or autoFarm.isTraining() then return false end
	autoFarm.ownsTraining = false
	return true
end

function autoFarm.resolveHome()
	local plot = autoFarm.modules.plot
	if not plot or type(plot.ResolveLocalSlot) ~= "function" then return nil end
	local ok, slot = pcall(plot.ResolveLocalSlot)
	if not ok or slot == nil then return nil end
	local plots = Workspace:FindFirstChild("Plots")
	local ownPlot = plots and plots:FindFirstChild(tostring(slot))
	local bottom = ownPlot and ownPlot:FindFirstChild("TreadmillBottom")
	if not bottom or not bottom:IsA("BasePart") then return nil end
	local _, hum, root = getCharacterParts()
	if not hum or not root then return nil end
	local height = math.clamp(bottom.Size.Y*0.5 + hum.HipHeight + root.Size.Y*0.5, 3.25, 6)
	return bottom.CFrame * CFrame.new(0,height,0)
end

function autoFarm.releaseMovement(generation)
	if autoFarm.movingGeneration ~= generation then return end
	autoFarm.moving,autoFarm.movingGeneration = false,nil
	if autoFarm.validationLocked then
		autoFarm.validationLocked = false
		pcall(setAcValidationLock,false)
	end
	if syncAntiCheatBypass then pcall(syncAntiCheatBypass) end
end

function autoFarm.moveHome(destination,generation)
	if not autoFarm.isAlive(generation) then return false end
	local _, hum, root = getCharacterParts()
	if not hum or not root then return false end
	autoFarm.moving,autoFarm.movingGeneration,autoFarm.validationLocked = true,generation,true
	local moved, problem = pcall(function()
		setAcValidationLock(true)
		if root.Anchored then root.Anchored = false end
		hum.PlatformStand, hum.Sit = false, false
		hum:Move(Vector3.zero,false)
		root.AssemblyLinearVelocity, root.AssemblyAngularVelocity = Vector3.zero,Vector3.zero
		root.CFrame = destination
	end)
	if not moved then
		autoFarm.lastError = tostring(problem)
		autoFarm.releaseMovement(generation)
	end
	return moved and autoFarm.isAlive(generation)
end

function autoFarm.enterTraining(generation)
	if not autoFarm.isAlive(generation) then return false end
	if autoFarm.isTraining() then
		autoFarm.ownsTraining = true
		autoFarm.setStatus(os.clock()<autoFarm.blockedUntil and "Mochila cheia; treinando na esteira" or "Treinando na esteira")
		return true
	end
	local state = autoSteal.safeReadCarry(eggs.eggStateMod)
	if not state or state.IsCarrying then return false end
	local destination = autoFarm.resolveHome()
	if not destination then autoFarm.setStatus("Aguardando a esteira da sua base") return false end
	autoFarm.setStatus("Voltando para a esteira")
	if not autoFarm.moveHome(destination,generation) then return false end
	local ok, trained, reason = xpcall(function()
		-- Allow the game's normal raycast entry before requesting it ourselves.
		local deadline = os.clock()+1.5
		while autoFarm.isAlive(generation) and not autoFarm.isTraining() and os.clock()<deadline do
			autoFarm.sleep(0.10,generation)
		end
		if not autoFarm.isAlive(generation) then return false,"cancelado" end
		if not autoFarm.isTraining() then
			local accepted, detail = autoFarm.invoke(autoFarm.modules.remotes.Treadmill.AskWearStill,generation)
			if not accepted then return false,detail or "aguardando liberacao" end
			deadline = os.clock()+2
			while autoFarm.isAlive(generation) and not autoFarm.isTraining() and os.clock()<deadline do
				autoFarm.sleep(0.05,generation)
			end
		end
		if not autoFarm.isAlive(generation) then return false,"cancelado" end
		if not autoFarm.isTraining() then return false,"aguardando confirmacao" end
		return true
	end,tostring)
	autoFarm.releaseMovement(generation)
	if not ok then error(trained,0) end
	if not trained then
		if autoFarm.isAlive(generation) then autoFarm.setStatus("Esteira: " .. tostring(reason)) end
		return false
	end
	if not autoFarm.isAlive(generation) then return false end
	autoFarm.ownsTraining = true
	autoFarm.setStatus("Treinando na esteira")
	return true
end

function autoFarm.collect(uid,generation)
	if not autoFarm.isAlive(generation) then return false,"cancelado" end
	if autoSteal.active or autoSteal.manualUid then return false,"ocupado" end
	local startedAt = os.clock()
	local ok, started, reason = pcall(autoSteal.requestTest, uid, generation)
	if not ok or not started then return false, tostring(ok and reason or started) end
	if not autoFarm.isAlive(generation) then
		local run = autoSteal.testRun
		if run and run.ownerFarmGeneration == generation then autoSteal.stop(true) end
		return false,"cancelado"
	end
	local ownedToken = autoSteal.token
	autoFarm.ownedStealToken, autoFarm.currentUid = ownedToken,uid
	local function releaseOwnership()
		if autoFarm.ownedStealToken == ownedToken and autoFarm.currentUid == uid then
			autoFarm.ownedStealToken,autoFarm.currentUid = nil,nil
		end
	end
	local deadline, missingSince = os.clock()+30,nil
	while autoFarm.isAlive(generation) do
		local outcome = autoSteal.lastTestResult
		if outcome and outcome.uid == uid and outcome.at >= startedAt then
			releaseOwnership()
			if outcome.success then return true end
			return false,outcome.cancelled and "cancelado" or outcome.message
		end
		if autoSteal.token ~= ownedToken or not autoSteal.active then break end
		local run = autoSteal.testRun
		autoFarm.setStatus("Coletando ovo: " .. tostring(run and run.stage or "aguardando"))
		if run and run.stage == "mochila cheia" then reason="mochila cheia" break end
		local state = autoSteal.safeReadCarry(eggs.eggStateMod)
		local live = autoSteal.readTestEgg(eggs.eggStateMod,uid)
		local _, hum = getCharacterParts()
		local unavailable = hum ~= nil and state ~= nil and not state.IsCarrying
			and (not live or (live.State ~= "Slot" and live.State ~= "Dropped"))
		if unavailable then missingSince=missingSince or os.clock() else missingSince=nil end
		if missingSince and os.clock()-missingSince>=3 then reason="ovo indisponivel" break end
		if os.clock()>=deadline then reason="nova tentativa depois" break end
		if not autoFarm.sleep(0.1,generation) then break end
	end
	if autoSteal.token == ownedToken and autoSteal.manualUid == uid then autoSteal.stop(true) end
	releaseOwnership()
	return false, autoFarm.isAlive(generation) and (reason or "coleta interrompida") or "cancelado"
end

function autoFarm.stop(message)
	local running = autoFarm.active or autoFarm.moving or autoFarm.ownedStealToken ~= nil or autoFarm.bound
	if not running then
		if message then autoFarm.setStatus(message) end
		return
	end
	local previousGeneration = autoFarm.generation
	autoFarm.active = false
	autoFarm.generation += 1
	local ownedToken,uid = autoFarm.ownedStealToken,autoFarm.currentUid
	autoFarm.ownedStealToken,autoFarm.currentUid = nil,nil
	local run = autoSteal.testRun
	if (ownedToken and autoSteal.token == ownedToken and autoSteal.manualUid == uid)
		or (run and run.ownerFarmGeneration == previousGeneration) then autoSteal.stop(true) end
	local exit = autoFarm.ownsTraining and autoFarm.beltId ~= nil
	local remote = autoFarm.modules.remotes and autoFarm.modules.remotes.Treadmill
	remote = remote and remote.AskDoff
	for _, link in ipairs(autoFarm.links) do pcall(function() link:Disconnect() end) end
	table.clear(autoFarm.links)
	autoFarm.bound,autoFarm.beltId,autoFarm.assumedBelt,autoFarm.ownsTraining = false,nil,nil,false
	autoFarm.remaining = 0
	autoFarm.releaseMovement(previousGeneration)
	if syncAntiCheatBypass then pcall(syncAntiCheatBypass) end
	autoFarm.setStatus(message or "Farm desativado")
	if exit and remote then
		local stoppedGeneration = autoFarm.generation
		task.spawn(function()
			if not autoFarm.active and autoFarm.generation == stoppedGeneration then
				pcall(function() remote:InvokeServer() end)
			end
		end)
	end
end

function autoFarm.disable(message)
	autoFarm.stop(message)
	if gui.Parent and gui:GetAttribute("AutoFarmEnabled") == true then gui:SetAttribute("AutoFarmEnabled",false) end
end

function autoFarm.start()
    if missions.current then missions.stop("Missao interrompida por outra automacao") end
    if missions.retiring then gui:SetAttribute("AutoFarmEnabled",false) return end
	if autoFarm.active or cleaned then return end
	for _, attribute in ipairs({"AutoStealEnabled","AutoEventsEnabled","AutoFishingEnabled","SpeedEnabled"}) do
		if flag(attribute) then gui:SetAttribute(attribute,false) end
	end
	if autoSteal.active or autoSteal.manualUid then autoSteal.stop(true) end
	autoFarm.generation += 1
	local generation = autoFarm.generation
	autoFarm.active,autoFarm.moving = true,false
	autoFarm.delivered,autoFarm.remaining,autoFarm.blockedUntil = 0,0,0
	autoFarm.lastError = nil
	table.clear(autoFarm.skipUntil)
	autoFarm.setStatus("Iniciando Farm")
	task.spawn(function()
		local ok, problem = xpcall(function()
			while autoFarm.isAlive(generation) do
				if not eggs.eggStateMod or not eggs.assetsMod then loadEggModules() end
				if not autoFarm.bindTraining(generation) or not eggs.eggStateMod then
					autoFarm.setStatus("Aguardando os sistemas do jogo")
					autoFarm.sleep(1,generation)
					continue
				end
				local _, hum = getCharacterParts()
				if not hum then autoFarm.setStatus("Aguardando personagem") autoFarm.sleep(0.4,generation) continue end
				local state = autoSteal.safeReadCarry(eggs.eggStateMod)
				if not state then autoFarm.setStatus("Aguardando estado dos ovos") autoFarm.sleep(0.4,generation) continue end
                if state.IsCarrying and type(state.Uid) ~= "string" then
                    autoFarm.setStatus("Aguardando identificacao do ovo")
                    autoFarm.sleep(0.3,generation)
                    continue
                end
				local batch = state.IsCarrying and {state.Uid}
					or (os.clock()>=autoFarm.blockedUntil and autoFarm.scanTargets() or {})
				if #batch>0 then
					if not autoFarm.leaveTraining(generation) then
						autoFarm.setStatus("Aguardando saida da esteira")
						autoFarm.sleep(1,generation)
						continue
					end
					autoFarm.remaining = #batch
					for _, uid in ipairs(batch) do
						if not autoFarm.isAlive(generation) then break end
						local live = autoSteal.readTestEgg(eggs.eggStateMod,uid)
						local carried = autoSteal.safeReadCarry(eggs.eggStateMod)
						if (carried and carried.IsCarrying and carried.Uid == uid) or autoFarm.matches(live) then
							local delivered, reason = autoFarm.collect(uid,generation)
							if not autoFarm.isAlive(generation) then break end
							if delivered then
								autoFarm.delivered += 1
								autoFarm.skipUntil[uid] = os.clock()+2
							elseif reason == "cancelado" then
								autoFarm.disable("Farm cancelado")
								return
							else
								autoFarm.skipUntil[uid] = os.clock()+8
								if reason == "mochila cheia" then
									autoFarm.blockedUntil = os.clock()+10
									break
								end
							end
						end
						autoFarm.remaining = math.max(0,autoFarm.remaining-1)
					end
					autoFarm.remaining = 0
					if not autoFarm.isAlive(generation) then break end
				end
				autoFarm.enterTraining(generation)
				autoFarm.sleep(0.5,generation)
			end
		end,function(err)
			return debug and type(debug.traceback)=="function" and debug.traceback(tostring(err),2) or tostring(err)
		end)
		if autoFarm.generation ~= generation then return end
		if not ok then
			autoFarm.lastError = tostring(problem)
			autoFarm.disable("Farm: erro; ative novamente")
		else
			autoFarm.disable("Farm desativado")
		end
	end)
end


function missions.requireModule(path)
    if missions.modules[path] then return missions.modules[path] end
    local instance = ReplicatedStorage
    for name in path:gmatch("[^.]+") do
        instance = instance and instance:FindFirstChild(name)
    end
    if not instance or not instance:IsA("ModuleScript") then return nil end
    local ok, result = pcall(require,instance)
    if ok and type(result) == "table" then
        missions.modules[path] = result
        return result
    end
    return nil
end

function missions.profile()
    local save = eggs.saveMod
    if save and type(save.Peek) == "function" then
        local ok, result = pcall(save.Peek)
        if ok and type(result) == "table" then return result end
    end
    return nil
end

function missions.isAlive(context)
    return context ~= nil and missions.current == context
        and missions.generation == context.generation and not context.cancelled and not cleaned
end

function missions.sleep(context,seconds)
    local deadline = os.clock()+seconds
    while missions.isAlive(context) and os.clock() < deadline do
        task.wait(math.min(0.1,deadline-os.clock()))
    end
    return missions.isAlive(context)
end

function missions.setStatus(context,message)
    if not missions.isAlive(context) then return end
    context.status = message
    missions.rows[context.id].status.Text = message
end

function missions.flagValue(module,key,fallback)
    local value = module and module[key]
    if type(value) == "table" and type(value.Get) == "function" then
        local ok, result = pcall(value.Get,value)
        if ok then return result end
    end
    return fallback
end

function missions.completed(id,profile)
    if not profile then return false end
    if id == "bounty" then return false end
    if id == "lab" then return profile.AbandonedLaboratory and profile.AbandonedLaboratory.Corebreaker == true end
    if id == "echo" then return profile.GhostDogQuest and profile.GhostDogQuest.Ticket == true end
    if id == "wisp" then return profile.WispCompanion and profile.WispCompanion.Unlocked == true end
    local config = missions.modules["Data.OnboardingQuestline"]
    local state = profile[config and config.ProfileKey or "OnboardingQuestline"]
    return state and state.RewardGranted == true
end

function missions.availability(id,profile)
    if not missions.loaded or not profile then return false,"Aguardando os sistemas do jogo" end
    if missions.completed(id,profile) then return false,"Missao concluida" end
    if id == "bounty" then
        local event = missions.modules["Shared.BountyHunt.Event"]
        local storm = missions.modules["Shared.BountyHunt.Storm"]
        if not event or not storm or not event.HuntOn() or not event.BunkerOn() then
            return false,"Cacadas indisponiveis neste servidor"
        end
        if not storm.FastEnough(tonumber(profile.SpeedPower) or 0) then
            return false,"Speed insuficiente para iniciar cacadas"
        end
    elseif id == "lab" then
        local config = missions.modules["Data.AbandonedLaboratory"]
        if not config or not config.Live() then return false,"Laboratorio indisponivel neste servidor" end
    elseif id == "echo" then
        local flags = missions.modules["Shared.Flags.HalloweenDimensionFlags"]
        local questFlags = missions.modules["Shared.Flags.GhostDogQuestFlags"]
        local dimension = missions.modules["Shared.Util.HalloweenDimension"]
        local inside = dimension and localPlayer:GetAttribute(dimension.PlayerAttributes.Inside) == true
        if not missions.flagValue(questFlags,"Enabled",false)
            or (not inside and not missions.flagValue(flags,"ContentEnabled",false)) then
            return false,"Evento do cachorro desativado neste servidor"
        end
        local eligibility = missions.modules["Shared.Util.HalloweenDimensionEligibility"]
        if not eligibility or not eligibility.IsEligible(tonumber(profile.SpeedPower) or 0) then
            return false,"Speed insuficiente para o evento do cachorro"
        end
        if not (profile.GuardTutorialProgress and profile.GuardTutorialProgress.Completed) then
            return false,"Conclua o tutorial do guarda primeiro"
        end
    elseif id == "wisp" then
        local config = missions.modules["Data.WispQuests"]
        if not config then return false,"Wisp indisponivel neste servidor" end
        local state = profile.WispCompanion or {}
        if not state.Accepted and (tonumber(profile.SpeedPower) or 0) < config.RequiredSpeedPower then
            return false,"Requer 50 bilhoes de speed"
        end
        local world = Workspace:FindFirstChild("World")
        local build = world and world:FindFirstChild("Build")
        if not build or build:GetAttribute("EnchantedForestZoneRevealed") ~= true then
            return false,"Floresta encantada ainda bloqueada"
        end
    elseif id == "dragon" then
        local config = missions.modules["Data.OnboardingQuestline"]
        if not config or (type(config.IsFeatureEnabled) == "function" and not config.IsFeatureEnabled()) then
            return false,"Missao do dragao indisponivel neste servidor"
        end
    end
    return true,"Pronta para iniciar"
end

function missions.refresh(now,force)
    if not force and now < missions.nextRefresh then return end
    missions.nextRefresh = now+0.4
    local profile = missions.profile()
    for _, definition in ipairs(missions.definitions) do
        local row = missions.rows[definition.id]
        local ready, reason = missions.availability(definition.id,profile)
        local active = missions.current and missions.current.id == definition.id
        local complete = missions.completed(definition.id,profile)
        row.control.Text = active and "Parar" or (complete and "Concluida" or (ready and "Iniciar" or "Indisponivel"))
        row.control.Active = active or (ready and missions.current == nil and missions.retiring == nil)
        row.control.AutoButtonColor = row.control.Active
        row.control.BackgroundColor3 = active and Color3.fromRGB(82,38,42) or Color3.fromRGB(24,40,52)
        row.control.TextColor3 = row.control.Active and Color3.fromRGB(227,236,244) or Color3.fromRGB(120,136,151)
        if active then
            row.status.Text = missions.current.status or "Iniciando missao"
        elseif complete then
            row.status.Text = "Missao concluida"
        elseif not ready then
            row.status.Text = reason
        elseif missions.retiring then
            row.status.Text = "Finalizando a acao anterior"
        else
            row.status.Text = row.lastStatus or reason
        end
        row.status.TextColor3 = complete and Color3.fromRGB(162,224,188) or Color3.fromRGB(175,190,208)
    end
end

function missions.releaseFusion(context)
    local remotes = missions.modules["Shared.Remotes"]
    local fuse = remotes and remotes.Fusery
    if not fuse then return end
    local profile = missions.profile()
    if not profile or profile.FusionLocked or profile.FusionEggReward ~= false then return end
    for uid in pairs(context.loadedPets) do
        profile = missions.profile()
        if not profile or profile.FusionLocked or profile.FusionEggReward ~= false then break end
        if table.find(profile.FusionSlots or {},uid) then
            context.pendingCalls += 1
            pcall(function() fuse.EjectPet:InvokeServer(uid) end)
            context.pendingCalls -= 1
        end
    end
    table.clear(context.loadedPets)
end

function missions.releaseMovement(context)
    if not context.validationLocked then return end
    context.validationLocked = false
    missions.moving = false
    if not autoSteal.lockedAc and not autoFarm.validationLocked then pcall(setAcValidationLock,false) end
    if syncAntiCheatBypass then pcall(syncAntiCheatBypass) end
end

function missions.stop(message)
    local context = missions.current
    if not context then return end
    context.cancelled = true
    if context.id == "bounty" and missions.bountyCleanup then missions.bountyCleanup(context) end
    missions.current = nil
    missions.generation += 1
    missions.rows[context.id].lastStatus = message or "Missao interrompida"
    if context.steering then context.steering() context.steering = nil end
    if context.ownsMovement then
        local _, humanoid, root = getCharacterParts()
        if humanoid and root then
            humanoid:Move(Vector3.zero,false)
            humanoid:MoveTo(root.Position)
        end
    end
    missions.releaseMovement(context)
    missions.moving = false
    local run = autoSteal.testRun
    if run and run.ownerMissionGeneration == context.generation then autoSteal.stop(true) end
    if context.pendingCalls == 0 and not context.castRunning and next(context.loadedPets) == nil then
        if not cleaned then missions.refresh(os.clock(),true) end
        return
    end
    missions.retiring = context
    task.spawn(function()
        local abortedSlot
        while context.pendingCalls > 0 or context.castRunning do
            if context.castRunning then
                local config = missions.modules["Data.GhostDogQuest"]
                local slot = config and localPlayer:GetAttribute(config.ChaseAttribute)
                local remotes = missions.modules["Shared.Remotes"]
                if slot ~= nil and slot ~= abortedSlot and remotes and remotes.GhostDogQuest then
                    abortedSlot = slot
                    pcall(function() remotes.GhostDogQuest.Abort:InvokeServer() end)
                end
            end
            task.wait(0.1)
        end
        missions.releaseFusion(context)
        if missions.retiring == context then missions.retiring = nil end
        if not cleaned then missions.refresh(os.clock(),true) end
    end)
    if not cleaned then missions.refresh(os.clock(),true) end
end

function missions.call(context,callback,...)
    if not missions.isAlive(context) then return false end
    local arguments = table.pack(...)
    local result
    context.pendingCalls += 1
    task.spawn(function()
        result = table.pack(pcall(callback,table.unpack(arguments,1,arguments.n)))
        context.pendingCalls -= 1
    end)
    local deadline = os.clock()+12
    while missions.isAlive(context) and not result and os.clock() < deadline do task.wait(0.05) end
    if not missions.isAlive(context) then return false end
    if not result then
        missions.stop("Servidor demorou para responder. Tente novamente.")
        return false
    end
    if not result[1] then
        context.lastError = tostring(result[2])
        context.failures += 1
        missions.setStatus(context,"Falha na acao. Tentando novamente.")
        return false
    end
    return table.unpack(result,2,result.n)
end

function missions.invoke(context,remote,...)
    if not remote then
        missions.setStatus(context,"Aguardando os sistemas do jogo")
        return false
    end
    local arguments = table.pack(...)
    local result, reason, value = missions.call(context,function()
        return remote:InvokeServer(table.unpack(arguments,1,arguments.n))
    end)
    if not missions.isAlive(context) then return false end
    if result == false or result == nil then
        context.failures += 1
        context.lastError = tostring(reason)
        missions.setStatus(context,"Servidor recusou a etapa. Tentando novamente.")
    else
        context.failures = 0
    end
    missions.sleep(context,0.4)
    return result,reason,value
end

function missions.near(a,b,radius)
    local difference = a-b
    return Vector3.new(difference.X,0,difference.Z).Magnitude <= radius and math.abs(difference.Y) < 14
end

function missions.go(context,destination,radius)
    if not missions.isAlive(context) or typeof(destination) ~= "Vector3" then return false end
    local character, humanoid, root = getCharacterParts()
    if not root or not humanoid then missions.setStatus(context,"Aguardando personagem") return false end
    radius = radius or 6
    if context.id == "bounty" and missions.bountyDangerous
        and (not missions.bountyDodgeMoveValid(context) or missions.bountyDangerous(context,destination)) then return false end
    if missions.near(root.Position,destination,radius) then return true end
    context.ownsMovement, missions.moving = true,true
    context.validationLocked = true
    for _=1,3 do
        if not missions.isAlive(context) or localPlayer.Character ~= character or not root.Parent or humanoid.Health <= 0 then return false end
        if context.id == "bounty" and missions.bountyDangerous
        and (not missions.bountyDodgeMoveValid(context) or missions.bountyDangerous(context,destination)) then return false end
        local moved, problem = pcall(function()
            setAcValidationLock(true)
            if syncAntiCheatBypass then syncAntiCheatBypass() end
            root.Anchored = false
            humanoid.PlatformStand,humanoid.Sit = false,false
            humanoid:Move(Vector3.zero,false)
            root.AssemblyLinearVelocity,root.AssemblyAngularVelocity = Vector3.zero,Vector3.zero
            root.CFrame = CFrame.new(destination+Vector3.new(0,3.2,0))
        end)
        if not moved then context.lastError = tostring(problem) return false end
        if not missions.sleep(context,0.4) then return false end
        if context.id == "bounty" and missions.bountyDangerous
        and (not missions.bountyDodgeMoveValid(context) or missions.bountyDangerous(context,destination)) then return false end
        if localPlayer.Character ~= character or not root.Parent then return false end
        if missions.near(root.Position,destination,radius) then return true end
        missions.setStatus(context,"Repetindo teleporte apos correcao de posicao")
    end
    return false
end

function missions.position(instance)
    if not instance then return nil end
    if instance:IsA("Attachment") then return instance.WorldPosition end
    if instance:IsA("BasePart") then return instance.Position end
    if instance:IsA("Model") then return instance:GetPivot().Position end
    return nil
end

function missions.prompt(context,prompt)
    if not prompt or not prompt.Enabled or prompt.MaxActivationDistance <= 0 then return false end
    local position = missions.position(prompt.Parent)
    if not position or not missions.go(context,position,math.max(1,math.min(prompt.MaxActivationDistance-1,6))) then return false end
    if not missions.sleep(context,0.35) or not prompt.Parent or not prompt.Enabled then return false end
    if type(fireproximityprompt) == "function" then
        local ok = pcall(fireproximityprompt,prompt,prompt.HoldDuration)
        return ok and missions.sleep(context,prompt.HoldDuration+0.3)
    end
    prompt:InputHoldBegin()
    local alive = missions.sleep(context,prompt.HoldDuration+0.1)
    prompt:InputHoldEnd()
    return alive
end

function missions.labStep(context,profile)
    local config = missions.modules["Data.AbandonedLaboratory"]
    local remotes = missions.modules["Shared.Remotes"]
    local lab = Workspace.World.Build:FindFirstChild("AbandonedLaboratory")
    if not lab then missions.setStatus(context,"Aguardando o mapa da missao") return end
    local state = profile.AbandonedLaboratory or {}
    if localPlayer:GetAttribute(config.InsideAttribute) ~= true then
        missions.setStatus(context,"Entrando no laboratorio")
        local entry = lab:FindFirstChild("TeleportFrom")
        missions.prompt(context,entry and entry:FindFirstChildWhichIsA("ProximityPrompt",true))
        return
    end
    local quest = lab:FindFirstChild("Quest")
    if not quest then return end
    local remote = remotes and remotes.AbandonedLaboratory and remotes.AbandonedLaboratory.Ask
    if not state.CoreTaken then
        missions.setStatus(context,"Investigando o robo")
        if missions.go(context,missions.position(quest:FindFirstChild("Robot")),7) then
            missions.invoke(context,remote,"Robot")
        end
    elseif not state.CodeCracked then
        missions.setStatus(context,"Resolvendo o codigo do computador")
        local code = config.ServerCode()
        if type(code) ~= "string" or #code ~= config.CodeLength then
            missions.setStatus(context,"Aguardando o codigo do laboratorio")
            return
        end
        if missions.go(context,missions.position(quest:FindFirstChild("Computer")),7) then
            missions.invoke(context,remote,"Code",code)
        end
    elseif not state.RecordingWatched then
        missions.setStatus(context,"Assistindo a gravacao do laboratorio")
        local tape = missions.requireModule("Controllers.Game.AbandonedLaboratoryController.Tape")
        local nativeGui = playerGui:FindFirstChild("AbandonedLaboratoryUI")
        if not tape or not nativeGui or tape.IsPlaying() or context.tapePending then return end
        if not missions.go(context,missions.position(quest:FindFirstChild("Computer")),7) then return end
        if not missions.invoke(context,remote,"Replay") then return end
        context.tapePending = true
        tape.Play(nativeGui,function()
            if missions.isAlive(context) then missions.invoke(context,remote,"Recording") end
            context.tapePending = false
        end)
    elseif not state.ShelfOpened then
        missions.setStatus(context,"Abrindo a passagem da estante")
        if missions.go(context,missions.position(quest:FindFirstChild("Bookshelf")),8) then
            if missions.invoke(context,remote,"Shelf") then missions.sleep(context,config.ShelfSlideSeconds or 2) end
        end
    else
        missions.setStatus(context,"Pegando a Cryo Drill")
        local compartment = quest:FindFirstChild("Compartment")
        local pedestal = compartment and compartment:FindFirstChild("Pedestal")
        if missions.go(context,missions.position(pedestal),6) then missions.invoke(context,remote,"Drill") end
    end
end

function missions.chooseEgg(context,match)
    local chosen, closest
    local _, _, root = getCharacterParts()
    if not root then return nil end
    for uid, record in pairs(eggs.byUid) do
        if (record.State == "Slot" or record.State == "Dropped") and eggs.isMainCorridorEgg(record)
            and not autoSteal.leftDropped[uid] and (context.skipEggs[uid] or 0) <= os.clock() then
            local asset = eggs.assetsMod and eggs.assetsMod.Directory[record.AssetCategory]
            local rarity = asset and asset.Rarity
            local matches = (not match.AreaId or record.AreaId == match.AreaId)
                and (not match.Rarity or (rarity and (rarity._id == match.Rarity or rarity.DisplayName == match.Rarity)))
                and (not match.AssetCategory or record.AssetCategory == match.AssetCategory)
            local position = record.BottomCFrame and record.BottomCFrame.Position
            local distance = position and (position-root.Position).Magnitude or math.huge
            if matches and (not closest or distance < closest) then chosen,closest = uid,distance end
        end
    end
    return chosen
end

function missions.collectEgg(context,match)
    local uid = missions.chooseEgg(context,match)
    if not uid then missions.setStatus(context,"Aguardando ovos da etapa no mapa") return false end
    missions.setStatus(context,"Coletando e entregando ovo da missao")
    missions.releaseMovement(context)
    local startedAt = os.clock()
    local started = autoSteal.requestTest(uid,nil,context.generation)
    if not started or not missions.isAlive(context) then return false end
    local token = autoSteal.token
    local deadline = os.clock()+120
    while missions.isAlive(context) and autoSteal.token == token and os.clock() < deadline do
        local result = autoSteal.lastTestResult
        if result and result.uid == uid and result.at >= startedAt then
            context.skipEggs[uid] = os.clock()+(result.success and 2 or 8)
            return result.success == true
        end
        if not autoSteal.active then break end
        missions.sleep(context,0.15)
    end
    local run = autoSteal.testRun
    if run and run.ownerMissionGeneration == context.generation and autoSteal.token == token then autoSteal.stop(true) end
    context.skipEggs[uid] = os.clock()+8
    return false
end

function missions.forestCategories()
    local categories = {}
    local directory = eggs.areasMod and eggs.areasMod.Directory
    local area = directory and directory["Enchanted Forest"]
    for _, entry in ipairs(area and area.DropTable or {}) do categories[entry[1]] = true end
    return categories
end

function missions.fusionPlan(profile,requiredCount)
    local categories = missions.forestCategories()
    local equipped, groups = {},{}
    for _, uid in ipairs(profile.EquippedAssets or {}) do equipped[uid] = true end
    for uid, record in pairs(profile.Inventory or {}) do
        local asset = eggs.assetsMod and eggs.assetsMod.Directory[record.Category]
        if categories[record.Category] and asset and not asset.CannotFuse and not equipped[uid]
            and not record.IsFavorite and not record.InFuse and not record.CreatorTemporary
            and #(record.Mutations or {}) == 0 then
            local group = groups[record.Category] or {category=record.Category,pets={},eggs={},value=tonumber(asset.EarningRate) or math.huge}
            groups[record.Category] = group
            table.insert(group.pets,{uid=uid,scale=tonumber(record.Scale) or 1})
        end
    end
    for uid, record in pairs(profile.EggInventory or {}) do
        local asset = eggs.assetsMod and eggs.assetsMod.Directory[record.AssetCategory]
        if categories[record.AssetCategory] and asset and not asset.CannotFuse and not record.IsFavorite
            and not record.CreatorTemporary and #(record.Mutations or {}) == 0 then
            local group = groups[record.AssetCategory] or {category=record.AssetCategory,pets={},eggs={},value=tonumber(asset.EarningRate) or math.huge}
            groups[record.AssetCategory] = group
            table.insert(group.eggs,uid)
        end
    end
    local best
    for _, group in pairs(groups) do
        if #group.pets+#group.eggs >= requiredCount
            and (not best or group.value < best.value or (group.value == best.value and group.category < best.category)) then best = group end
    end
    if best then
        table.sort(best.pets,function(a,b) return a.scale == b.scale and a.uid < b.uid or a.scale < b.scale end)
        table.sort(best.eggs)
    end
    return best
end

function missions.prepareFusionEgg(context,plan)
    plantAll.loadMods()
    local eggState, plotState = eggs.eggStateMod,plantAll.plotStateMod
    if not eggState or not plotState then missions.setStatus(context,"Aguardando os sistemas do jogo") return end
    local ok, plot = pcall(plotState.ResolvePlot)
    if not ok or not plot or not plot.PetArea or not plot.CenterPoint then
        missions.setStatus(context,"Aguardando a base do jogador")
        return
    end
    if not missions.go(context,plot.CenterPoint.Position,12) then return end
    local profile = missions.profile()
    if not profile then return end
    local requiredCount = eggs.balanceMod and eggs.balanceMod.Fusion.INPUT_COUNT or 3
    for index, uid in ipairs(plan.eggs) do
        if index > requiredCount-#plan.pets then break end
        local record = profile.EggInventory and profile.EggInventory[uid]
        if record then
            if not record.Placement then
                missions.setStatus(context,"Plantando ovos para preparar a fusao")
                local spots = plantAll.buildSpots(plot.PetArea,plot.CenterPoint)
                local spot = spots[1]
                if not spot then missions.setStatus(context,"Abra espaco na base para os ovos") return end
                local position = (plot.PetArea.CFrame*CFrame.new(spot.x,plot.PetArea.Size.Y*0.5,spot.z)).Position
                local localFrame = plot.CenterPoint.CFrame:ToObjectSpace(CFrame.new(position))
                missions.call(context,eggState.WearEggTool,uid)
                if missions.sleep(context,0.15) then missions.call(context,eggState.PlantEgg,uid,localFrame,0) end
                return
            end
            if eggState.IsReadyToHatch(uid) then
                missions.setStatus(context,"Chocando ovos para preparar a fusao")
                local placement = record.Placement.LocalCFrame
                if type(placement) == "table" and type(placement[1]) == "number" then
                    local position = plot.CenterPoint.CFrame:PointToWorldSpace(Vector3.new(placement[1],placement[2],placement[3]))
                    if not missions.go(context,position,8) then return end
                end
                local started = missions.call(context,eggState.BeginHatch,uid)
                if missions.sleep(context,started and 3 or 0.5) then
                    local finished = missions.call(context,eggState.FinishHatch,uid)
                    if not finished then context.pendingHatch = uid end
                end
                return
            end
        end
    end
    missions.setStatus(context,"Aguardando crescimento natural dos ovos para a fusao")
end

function missions.fusionStep(context,profile)
    local remotes = missions.modules["Shared.Remotes"]
    local fuse = remotes and remotes.Fusery
    local balance = eggs.balanceMod and eggs.balanceMod.Fusion
    local requiredCount = balance and balance.INPUT_COUNT or 3
    if not fuse then return end
    if context.pendingHatch then
        local uid = context.pendingHatch
        if not (profile.EggInventory and profile.EggInventory[uid]) then
            context.pendingHatch = nil
        else
            missions.setStatus(context,"Concluindo o nascimento do mascote")
            if missions.call(context,eggs.eggStateMod.FinishHatch,uid) then context.pendingHatch = nil end
            return
        end
    end
    if profile.FusionLocked then missions.setStatus(context,"Aguardando a fusao em andamento") return end
    if profile.FusionEggReward ~= false then
        missions.setStatus(context,"Recebendo o ovo da fusao")
        missions.invoke(context,fuse.FinishReveal)
        return
    end
    if context.fusionStarted then
        local state = profile.WispCompanion or {}
        if (tonumber(state.Progress and state.Progress.forest_fusion) or 0) > 0 then
            context.fusionStarted = nil
            table.clear(context.loadedPets)
        else
            missions.setStatus(context,"Aguardando confirmacao da fusao")
        end
        return
    end
    local slots = profile.FusionSlots or {}
    for _, uid in ipairs(slots) do
        if not context.loadedPets[uid] then missions.setStatus(context,"Esvazie a maquina de fusao antes de iniciar") return end
    end
    local plan = context.fusionPlan or missions.fusionPlan(profile,requiredCount)
    if not plan then
        missions.setStatus(context,"Buscando tres mascotes compativeis da floresta")
        missions.collectEgg(context,{AreaId="Enchanted Forest"})
        return
    end
    if #plan.pets < requiredCount then missions.prepareFusionEgg(context,plan) return end
    local kernel = missions.requireModule("Shared.Util.FuseKernel")
    local items = missions.requireModule("Shared.Util.AssetItems")
    if not kernel or not items then return end
    local pets = {}
    local equipped = {}
    for _, uid in ipairs(profile.EquippedAssets or {}) do equipped[uid] = true end
    for index=1,requiredCount do
        local uid = plan.pets[index].uid
        local pet = profile.Inventory and profile.Inventory[uid]
        if not pet or equipped[uid] or pet.IsFavorite or pet.CreatorTemporary or #(pet.Mutations or {}) > 0
            or not kernel.MayEnterFuse(uid,pet,plan.category,context.loadedPets[uid] == true,false) then
            missions.releaseFusion(context)
            context.fusionPlan = nil
            return
        end
        table.insert(pets,items.Decode(pet))
    end
    local price = kernel.PriceFor(pets)
    if (tonumber(profile.Money) or 0) < price then missions.setStatus(context,"Aguardando moedas para a fusao") return end
    if type(profile.EggInventory) == "table" then
        local count = 0
        for _ in pairs(profile.EggInventory) do count += 1 end
        local types = missions.requireModule("Shared.Types.Eggs")
        if types and count >= types.MAX_INVENTORY then missions.setStatus(context,"Abra espaco no inventario de ovos") return end
    end
    local machine = Workspace.World.Machines:FindFirstChild("FuseMachine")
    if not machine or not missions.go(context,missions.position(machine:FindFirstChild("Machine")),8) then return end
    if not profile.FusionInfoAcknowledged then missions.invoke(context,fuse.ConfirmBriefing) return end
    context.fusionPlan = plan
    missions.setStatus(context,"Fundindo tres mascotes da floresta")
    for index=1,requiredCount do
        local uid = plan.pets[index].uid
        if not table.find(slots,uid) then
            context.loadedPets[uid] = true
            missions.invoke(context,fuse.LoadPet,uid,false)
            return
        end
    end
    local result = missions.invoke(context,fuse.BeginFuse)
    if result then context.fusionStarted = true context.fusionPlan = nil end
end

function missions.wispStep(context,profile)
    local config = missions.modules["Data.WispQuests"]
    local remotes = missions.modules["Shared.Remotes"]
    local request = remotes and remotes.WispCompanion and remotes.WispCompanion.Request
    local forest = Workspace.World.Build:FindFirstChild("EnchantedForestZone")
    local state = profile.WispCompanion or {}
    if not forest then missions.setStatus(context,"Aguardando o mapa da missao") return end
    if context.fusionStarted then missions.fusionStep(context,profile) return end
    if not state.Accepted then
        missions.setStatus(context,"Encontrando e aceitando a missao do Wisp")
        if missions.go(context,missions.position(forest:FindFirstChild("WispSpawn")),6) then missions.invoke(context,request,"Accept") end
        return
    end
    local quest = config.List[state.Stage or 1]
    if quest then
        local progress = tonumber(state.Progress and state.Progress[quest.Id]) or 0
        missions.setStatus(context,string.format("Etapa %d/3 - progresso %d/%d",state.Stage,math.min(progress,quest.Target),quest.Target))
        if progress >= quest.Target then
            missions.invoke(context,request,"Claim",quest.Id)
        elseif quest.Event == "EggSecured" then
            missions.collectEgg(context,quest.Match or {})
        elseif quest.Event == "PetFused" then
            missions.fusionStep(context,profile)
        else
            missions.setStatus(context,"Aguardando uma etapa reconhecida pelo jogo")
        end
        return
    end
    if not state.Returning then missions.invoke(context,request,"BeginReturn") return end
    missions.setStatus(context,"Levando o Wisp ate a arvore encantada")
    local props = forest:FindFirstChild("Zone13Props")
    local tree = props and props:FindFirstChild("EnchantedTree")
    local anchor = tree and tree:FindFirstChild("WispAnchor")
    if missions.go(context,missions.position(anchor),6) then missions.invoke(context,request,"Return") end
end

function missions.steerGhost(context)
    local config = missions.modules["Data.GhostDogQuest"]
    local name = "CpioaMissionSteering"..tostring(context.generation)
    local stopped = false
    context.steering = function()
        if stopped then return end
        stopped = true
        RunService:UnbindFromRenderStep(name)
        local _, humanoid = getCharacterParts()
        if humanoid then humanoid:Move(Vector3.zero,false) end
    end
    RunService:BindToRenderStep(name,Enum.RenderPriority.Camera.Value,function()
        if not missions.isAlive(context) then return end
        if not context.chaseScene or not context.chaseScene.Parent then
            if os.clock() < (context.nextSceneSearch or 0) then return end
            context.nextSceneSearch = os.clock()+0.3
            context.chaseScene = Workspace:FindFirstChild("GhostDogChaseScene",true)
        end
        local scene = context.chaseScene
        local slot = localPlayer:GetAttribute(config.ChaseAttribute)
        local _, humanoid, root = getCharacterParts()
        if not scene or type(slot) ~= "number" or not root or not humanoid then return end
        local track = config.Chase
        local radial = root.Position-track.Center
        if math.abs(Vector3.new(radial.X,0,radial.Z).Magnitude-track.Radius) > 40 then return end
        local angle = math.atan2(radial.Z,radial.X)
        local progress = ((angle-track.StartAngle)%(2*math.pi))*track.Radius
        local frame = config.ChaseFrame(slot,progress)
        local offset = frame:PointToObjectSpace(root.Position).X
        local mines, nearest = {},math.huge
        for _, mine in ipairs(scene:GetChildren()) do
            if mine.Name == "SeaMine" and mine:IsA("Model") then
                local position = mine:GetPivot().Position
                local relative = position-track.Center
                local ahead = ((math.atan2(relative.Z,relative.X)-angle+math.pi)%(2*math.pi)-math.pi)*track.Radius
                if ahead > -5 and ahead < 125 and math.abs(position.Y-root.Position.Y) < 30 then
                    table.insert(mines,{ahead=ahead,offset=frame:PointToObjectSpace(position).X})
                    nearest = math.min(nearest,ahead)
                end
            end
        end
        local best, score = offset,math.huge
        for candidate=-12,12,3 do
            local cost = math.abs(candidate-offset)*0.3
            for _, mine in ipairs(mines) do
                if mine.ahead <= nearest+24 then
                    local clearance = math.abs(candidate-mine.offset)
                    cost += math.max(0,7-clearance)^2*12
                end
            end
            if cost < score then best,score = candidate,cost end
        end
        local direction = math.abs(best-offset) < 0.7 and 0 or math.clamp((best-offset)*0.09,-0.75,0.75)
        humanoid:Move(frame.RightVector*direction,false)
    end)
end

function missions.ghostCast(context)
    local controller = missions.requireModule("Controllers.Game.GhostDogQuestController")
    if not controller or type(controller.Hooked) ~= "function" then return end
    missions.setStatus(context,"Pescando e desviando das minas")
    missions.steerGhost(context)
    context.castRunning = true
    context.pendingCalls += 1
    task.spawn(function()
        local ok, result = pcall(controller.Hooked,nil)
        context.castRunning = false
        context.pendingCalls -= 1
        if not ok then context.lastError = tostring(result) end
    end)
    local deadline = os.clock()+300
    while missions.isAlive(context) and context.castRunning and os.clock() < deadline do missions.sleep(context,0.15) end
    if context.steering then context.steering() context.steering = nil end
    if context.castRunning and missions.isAlive(context) then missions.stop("Perseguicao interrompida. Tente novamente.") end
end

function missions.echoStep(context,profile)
    local config = missions.modules["Data.GhostDogQuest"]
    local dimension = missions.modules["Shared.Util.HalloweenDimension"]
    local remotes = missions.modules["Shared.Remotes"]
    if not config or not dimension or not remotes then return end
    if localPlayer:GetAttribute(dimension.PlayerAttributes.Inside) ~= true then
        missions.setStatus(context,"Entrando no evento do cachorro")
        local portal = Workspace.World:FindFirstChild(dimension.PortalName)
        if not portal then missions.setStatus(context,"Aguardando o portal do evento") return end
        local prompt = portal:FindFirstChildWhichIsA("ProximityPrompt",true)
        if prompt then missions.prompt(context,prompt) else missions.go(context,missions.position(portal),1) end
        return
    end
    local map = Workspace:FindFirstChild(dimension.MapName)
    local folder = map and map:FindFirstChild(config.FolderName)
    local markers = folder and folder:FindFirstChild(config.MarkersName)
    if not markers then missions.setStatus(context,"Aguardando o mapa da missao") return end
    local npcs = missions.requireModule("Controllers.Game.GhostDogQuestController.Npcs")
    local speech = missions.requireModule("Controllers.Game.GhostDogQuestController.Speech")
    if not npcs or not speech then return end
    if speech.IsTalking() then missions.setStatus(context,"Aguardando o dialogo da missao") return end
    local state = profile.GhostDogQuest or {Stage=0,Artifacts={}}
    local dog = npcs.Dog()
    if state.Stage == config.Stage.NotMet then
        missions.setStatus(context,"Conversando com Echo")
        missions.prompt(context,dog and dog.Prompt)
    elseif state.Stage == config.Stage.Collecting then
        for _, artifact in ipairs(config.Artifacts) do
            if not (state.Artifacts and state.Artifacts[artifact.Id]) then
                missions.setStatus(context,"Procurando os objetos perdidos de Echo")
                if missions.go(context,missions.position(markers:FindFirstChild(artifact.Marker)),6) then
                    missions.invoke(context,remotes.GhostDogQuest.Collect,artifact.Id)
                end
                return
            end
        end
        missions.setStatus(context,"Devolvendo os objetos para Echo")
        missions.prompt(context,dog and dog.Prompt)
    elseif state.Stage == config.Stage.Reunion then
        missions.setStatus(context,"Acompanhando Echo ate o pescador")
        local fisherman = npcs.Fisherman()
        local home = markers:FindFirstChild("DogHome")
        local dogPosition = dog and dog.Rig and dog.Rig.Root.Position
        if dogPosition and home and not missions.near(dogPosition,home.Position,10) then
            missions.go(context,dogPosition,8)
        else
            missions.prompt(context,fisherman and fisherman.Prompt)
        end
    elseif state.Stage == config.Stage.HasRod then
        if missions.go(context,missions.position(markers:FindFirstChild("CastSpot")),5) then missions.ghostCast(context) end
    else
        missions.setStatus(context,"Aguardando confirmacao do Train Pass")
    end
end

function missions.dragonStep(context,profile)
    local config = missions.modules["Data.OnboardingQuestline"]
    if not config then missions.stop("Missao do dragao indisponivel neste servidor") return end
    local state = profile[config.ProfileKey] or {}
    local quests = config.GetActiveQuests(state) or {}
    local rows = config.BuildQuestRows(state)
    local remotes = missions.modules["Shared.Remotes"]
    for index, quest in ipairs(quests) do
        local row = rows[index]
        if row and row.State == "Claimable" then
            missions.setStatus(context,"Resgatando recompensa da etapa do dragao")
            missions.invoke(context,remotes.OnboardingQuestline.AskClaim,quest.Id)
            return
        end
        if not (state.Claimed and state.Claimed[quest.Id]) then
            if quest.Event == "EggSecured" then missions.collectEgg(context,quest.Match or {}) return end
            missions.setStatus(context,"Aguardando uma etapa reconhecida pelo jogo")
            return
        end
    end
    missions.setStatus(context,"Abrindo o painel de resgate do dragao")
    local cage = Workspace:FindFirstChild(config.CageModelName)
    missions.prompt(context,cage and cage:FindFirstChild("RescueDragonPrompt",true))
end

function missions.bountyModules(context)
    if not missions.isAlive(context) then return nil end
    if context.bounty and context.bounty.modules then return context.bounty.modules end
    local modules = {}
    for key,path in pairs({
        state="Controllers.Game.BountyHuntController.State",
        contract="Shared.Types.BountyContract", storm="Shared.BountyHunt.Storm",
        hatch="Controllers.Game.BountyHuntController.Hatch",
        detector="Controllers.Game.BountyHuntController.Detector",
        dial="Controllers.Game.BountyHuntController.Dial",
        entry="Controllers.Game.BountyHuntController.Entry",
        contents="Controllers.Game.BountyBunkerController.Contents",
        huntFlags="Shared.Flags.BountyHuntFlags",
    }) do
        modules[key] = missions.requireModule(path)
        if not missions.isAlive(context) or not modules[key] then return nil end
    end
    modules.batBalance = missions.requireModule("Shared.Flags.GameplayBalance")
    modules.attacks = missions.requireModule("Shared.BountyHunt.Attacks")
    modules.bunkerFlags = missions.requireModule("Shared.Flags.BountyBunkerFlags")
    modules.codeGate = missions.requireModule("Controllers.Game.BountyBunkerController.CodeGate")
    modules.tabs = missions.requireModule("Client.Tabs")
    context.bounty = context.bounty or {skipLoot=setmetatable({},{__mode="k"}),nextAction=0}
    context.bounty.modules = modules
    return modules
end

function missions.bountyCleanup(context)
    local bounty = context.bounty
    if not bounty then return end
    local modules = bounty.modules
    if bounty.fightLink then pcall(function() bounty.fightLink:Disconnect() end) bounty.fightLink=nil end
    missions.bountyStopWeaponSwaps(context)
    bounty.dodge,bounty.rotation=nil,nil
    if bounty.bonusLink then pcall(function() bounty.bonusLink:Disconnect() end) bounty.bonusLink = nil end
    if modules then missions.bountyCloseBonus(context,modules) end
    if bounty.ownsDial and modules and modules.dial.IsOpen() then
        local current = modules.state.Raw()
        if current and current.Id == bounty.dialContractId then pcall(modules.dial.Cancel) end
    end
    bounty.ownsDial = false
    local character,humanoid = getCharacterParts()
    local tool = bounty.ownedTool
    if humanoid and tool and tool.Parent == character then
        pcall(function() tool:Deactivate() humanoid:UnequipTools() end)
    end
    bounty.ownedTool = nil
end

function missions.bountyEquip(context,kind)
    if not missions.isAlive(context) then return nil end
    local character,humanoid = getCharacterParts()
    local backpack = localPlayer:FindFirstChildOfClass("Backpack")
    if not character or not humanoid or humanoid.Health <= 0 or not backpack then return nil end
    local selected,rank
    for _,container in ipairs({character,backpack}) do
        for _,tool in ipairs(container:GetChildren()) do
            if tool:IsA("Tool") then
                local matches = kind == "Bat" and tool:GetAttribute("IsBat") == true
                    or tool:GetAttribute("BountyItem") == kind
                    or kind == "AdminKeycard" and tool:GetAttribute("ItemId") == "AdminKeycard"
                if matches then
                    local score = tool:GetAttribute("ItemId") == "IceDrill" and 3 or (tool.Parent == character and 2 or 1)
                    if not rank or score > rank then selected,rank = tool,score end
                end
            end
        end
    end
    if not selected then
        missions.setStatus(context,kind == "Bat" and "Equipe uma arma para enfrentar a cacada" or "Aguardando as ferramentas da cacada")
        return nil
    end
    if selected.Parent ~= character then
        if not missions.isAlive(context) then return nil end
        context.bounty.ownedTool = selected
        humanoid:EquipTool(selected)
        if not missions.sleep(context,0.15) then return nil end
    end
    if selected.Parent == character then return selected end
    return nil
end

function missions.bountyAct(context,action)
    if not missions.isAlive(context) then return false end
    local bounty = context.bounty
    if os.clock() < bounty.nextAction then return false end
    bounty.nextAction = os.clock()+0.9
    local remotes = missions.modules["Shared.Remotes"]
    local remote = remotes and remotes.BountyHunt and remotes.BountyHunt.Act
    if not remote then return false end
    local ok,problem = pcall(function() remote:FireServer(action) end)
    if not ok then context.lastError = tostring(problem) end
    return ok
end

function missions.bountyGunner(context)
    local gunner = Workspace:FindFirstChild("BountyGunner")
    if not gunner then missions.setStatus(context,"Aguardando o Gunner aparecer") return false end
    local point = gunner:FindFirstChild("PromptPoint",true) or gunner.PrimaryPart
    return missions.go(context,missions.position(point or gunner),6)
end

function missions.bountyUnlock(context,contract,modules)
    local bounty = context.bounty
    local anchor = modules.hatch.Anchor()
    if not anchor or not anchor.Parent then missions.setStatus(context,"Aguardando a entrada do bunker") return end
    if not missions.go(context,missions.position(anchor),5) then return end
    missions.setStatus(context,"Destravando a fechadura do bunker")
    bounty.nextUnlock = bounty.nextUnlock or 0
    if not modules.dial.IsOpen() then
        if os.clock() < (bounty.nextUnlock or 0) then return end
        local prompt = anchor:FindFirstChildWhichIsA("ProximityPrompt")
        if not prompt or not prompt.Enabled then return end
        bounty.nextUnlock = os.clock()+3
        bounty.ownsDial,bounty.dialContractId = true,contract.Id
        if not missions.prompt(context,prompt) then return end
    end
    local deadline = os.clock()+18
    local lastPress = 0
    while missions.isAlive(context) and os.clock() < deadline do
        local current = modules.state.Get()
        if not current or current.Id ~= contract.Id or current.Stage ~= "Dug" then break end
        if modules.dial.IsOpen() then
            local gui = playerGui:FindFirstChild("BountyUnlock")
            local panel = gui and gui:FindFirstChild("Panel")
            local dial = panel and panel:FindFirstChild("Dial")
            local needle = dial and dial:FindFirstChild("Needle")
            local notch = dial and dial:FindFirstChild("Notch")
            local tap = gui and gui:FindFirstChild("Tap")
            if gui and gui.Enabled and needle and notch and tap then
                local difference = math.abs((needle.Rotation-notch.Rotation+180)%360-180)
                local half = missions.flagValue(modules.huntFlags,"UnlockZoneDegrees",62)*0.5
                local interval = missions.flagValue(modules.huntFlags,"UnlockMinHitSeconds",0.35)+0.08
                if difference < math.max(2,half-6) and os.clock()-lastPress >= interval then
                    if not missions.isAlive(context) then break end
                    if type(firesignal) == "function" then
                        pcall(firesignal,tap.Activated)
                    else
                        local input = getService("VirtualInputManager")
                        pcall(function()
                            input:SendKeyEvent(true,Enum.KeyCode.E,false,game)
                            input:SendKeyEvent(false,Enum.KeyCode.E,false,game)
                        end)
                    end
                    lastPress = os.clock()
                end
            end
        elseif os.clock() > bounty.nextUnlock then
            break
        end
        if not missions.sleep(context,0.02) then break end
    end
    if missions.isAlive(context) then
        local current = modules.state.Raw()
        if current and current.Id == contract.Id and current.Stage == "Dug" and modules.dial.IsOpen() then
            if bounty.ownsDial then pcall(modules.dial.Cancel) end
        end
    end
    bounty.ownsDial = false
end

function missions.bountyTarget(context,room,name)
    local center = missions.position(room)
    local _,_,root = getCharacterParts()
    if not center or not root then return nil end
    local best,distance
    for _,part in ipairs(CollectionService:GetTagged("BatAutoSwing")) do
        if part:IsA("BasePart") and part.Parent and part.Name == name
            and (tonumber(part:GetAttribute("Health")) or 0) > 0
            and (part.Position-center).Magnitude < 600
            and (context.bounty.skipLoot[part] or 0) <= os.clock() then
            local length = (part.Position-root.Position).Magnitude
            if not distance or length < distance then best,distance = part,length end
        end
    end
    return best
end

function missions.bountyDodgeState(context,modules)
    local bounty = context.bounty
    local room = modules.state.Room()
    if not room or not modules.state.Inside() then bounty.dodge=nil return nil end
    if not bounty.dodge or bounty.dodge.room ~= room then
        bounty.dodge={room=room,threats={},moves=0,telegraphs=0,hits=0,avoided=0}
    end
    return bounty.dodge
end

function missions.bountyDodgePrune(context)
    local bounty = context.bounty
    local dodge = bounty and bounty.dodge
    if not dodge then return nil end
    local modules = bounty.modules
    if not modules or not modules.state.Inside() or modules.state.Room() ~= dodge.room then return nil end
    local now = Workspace:GetServerTimeNow()
    for i=#dodge.threats,1,-1 do
        if dodge.threats[i].untilAt <= now then table.remove(dodge.threats,i) end
    end
    return dodge
end

function missions.bountyDodgeMoveValid(context)
    local bounty = context.bounty
    local movement = bounty and bounty.dodgeMove
    if not movement then return true end
    return bounty.modules.state.Inside() and bounty.modules.state.Room() == movement.room
end

function missions.bountyDangerous(context,position)
    if context.id ~= "bounty" or not missions.isAlive(context) then return false end
    local dodge = missions.bountyDodgePrune(context)
    if not dodge or typeof(position) ~= "Vector3" then return false end
    local attacks = context.bounty.modules.attacks
    if not attacks or type(attacks.Hits) ~= "function" then return false end
    for _,threat in ipairs(dodge.threats) do
        local strike = threat.strike
        local ok,hit = pcall(attacks.Hits,strike,position,4)
        if not ok or hit then return true end
        if strike.Kind == "Charge" and typeof(strike.From) == "Vector3" then
            local delta = strike.Center-strike.From
            local line = Vector3.new(delta.X,0,delta.Z)
            if line.Magnitude > 0.1 then
                local offset = position-strike.From
                local flat = Vector3.new(offset.X,0,offset.Z)
                local along = math.clamp(flat:Dot(line.Unit),0,line.Magnitude)
                if (flat-line.Unit*along).Magnitude <= (tonumber(strike.Width) or 0)*0.5+4 then return true end
            end
        end
    end
    return false
end

function missions.bountyDodgeFloor(context,position,root)
    local dodge = context.bounty.dodge
    local center = missions.position(dodge.room)
    if not center or (Vector3.new(position.X,center.Y,position.Z)-center).Magnitude > 400 then return nil end
    if not dodge.ray then
        local params = RaycastParams.new()
        params.FilterType = Enum.RaycastFilterType.Include
        params.FilterDescendantsInstances = {dodge.room}
        params.RespectCanCollide = true
        dodge.ray = params
    end
    local hit = Workspace:Raycast(Vector3.new(position.X,root.Position.Y+24,position.Z),Vector3.new(0,-80,0),dodge.ray)
    if not hit or hit.Normal.Y < 0.6 or math.abs(hit.Position.Y-(root.Position.Y-3.2)) > 20 then return nil end
    if missions.bountyDangerous(context,hit.Position) then return nil end
    return hit.Position
end

function missions.bountyDodgePoint(context,root)
    local dodge = missions.bountyDodgePrune(context)
    if not dodge then return nil end
    local origin = root.Position
    local best,bestDistance
    local function consider(position)
        if missions.bountyDangerous(context,position) then return end
        local delta = position-origin
        local distance = Vector3.new(delta.X,0,delta.Z).Magnitude
        if bestDistance and distance >= bestDistance then return end
        local floor = missions.bountyDodgeFloor(context,position,root)
        if floor then best,bestDistance = floor,distance end
    end
    for _,threat in ipairs(dodge.threats) do
        if threat.strike.Kind == "Ring" and (tonumber(threat.strike.Inner) or 0) > 6 then consider(threat.strike.Center) end
    end
    local first = dodge.threats[1]
    local away = first and origin-first.strike.Center or Vector3.new(1,0,0)
    local angle = math.atan2(away.Z,away.X)
    for _,distance in ipairs({12,20,32,48,72,104,152,208}) do
        for i=0,15 do
            local heading = angle+i*math.pi/8
            consider(origin+Vector3.new(math.cos(heading)*distance,0,math.sin(heading)*distance))
        end
        if best and bestDistance <= distance then break end
    end
    return best
end

function missions.bountyDodgeStep(context,target)
    if not missions.isAlive(context) then return false end
    local dodge = missions.bountyDodgePrune(context)
    if not dodge then return false end
    if dodge.busy then return true end
    local _,_,root = getCharacterParts()
    if not root then return true end
    local currentDanger = missions.bountyDangerous(context,root.Position)
    local destinationDanger = false
    if target and target.Parent then
        local ground = target.Position-Vector3.new(0,target.Size.Y*0.5,0)
        destinationDanger = missions.bountyDangerous(context,ground-target.CFrame.LookVector*math.clamp(target.Size.X*0.45,5,10))
    end
    if not currentDanger and not destinationDanger then
        if dodge.evading then dodge.evading=false missions.setStatus(context,"Retomando o ataque") end
        return false
    end
    dodge.evading = true
    missions.setStatus(context,"Desviando do golpe do alvo")
    if not currentDanger then return true end
    local point = missions.bountyDodgePoint(context,root)
    if not point then missions.setStatus(context,"Aguardando area segura para desviar") return true end
    dodge.busy = true
    local movement = {room=dodge.room}
    context.bounty.dodgeMove = movement
    local ok,moved = pcall(missions.go,context,point,2)
    if context.bounty.dodgeMove == movement then context.bounty.dodgeMove=nil end
    dodge.busy = false
    if ok and moved and missions.isAlive(context) and context.bounty.dodge == dodge then
        dodge.moves += 1
        dodge.lastMoveAt = Workspace:GetServerTimeNow()
        for _,threat in ipairs(dodge.threats) do threat.evaded = true end
    elseif not ok then context.lastError = tostring(moved) end
    return true
end

function missions.bountyWatchFight(context,modules)
    if context.bounty.fightLink or not modules.attacks then return end
    local remotes = missions.modules["Shared.Remotes"]
    local remote = remotes and remotes.BountyBunker and remotes.BountyBunker.Fight
    if not remote or not remote.OnClientEvent then return end
    context.bounty.fightLink = remote.OnClientEvent:Connect(function(action,value)
        if not missions.isAlive(context) or type(value) ~= "table" or (action ~= "Tele" and action ~= "Strike") then return end
        local dodge = missions.bountyDodgeState(context,modules)
        if not dodge or type(value.Strike) ~= "table" then return end
        local strike = value.Strike
        local center = missions.position(dodge.room)
        if typeof(strike.Center) ~= "Vector3" or not center or (strike.Center-center).Magnitude > 600 then return end
        local ok,definition = pcall(modules.attacks.Get,value.Attack)
        if not ok or type(definition) ~= "table" or strike.Kind ~= definition.Kind then return end
        if (strike.Kind == "Sweep" or strike.Kind == "Cone") and typeof(strike.Direction) ~= "Vector3" then return end
        local now = Workspace:GetServerTimeNow()
        local at = tonumber(value.At)
        if action == "Tele" and (not at or at ~= at or at < now-0.4 or at > now+15) then return end
        missions.bountyDodgePrune(context)
        local threat
        for _,entry in ipairs(dodge.threats) do
            if entry.id == value.Id and entry.attack == value.Attack and (action == "Strike" or math.abs(entry.at-at) < 0.01) then threat=entry break end
        end
        local linger = math.clamp(math.max(tonumber(definition.Linger) or 0,
            strike.Kind == "Charge" and (tonumber(definition.Grace) or 0) or 0),0,10)
        if not threat then
            if #dodge.threats >= 24 then table.remove(dodge.threats,1) end
            threat={id=value.Id,attack=value.Attack,strike=table.clone(strike),at=at or now}
            table.insert(dodge.threats,threat)
            if action == "Tele" then dodge.telegraphs += 1 end
        end
        threat.untilAt = math.max(threat.untilAt or 0,(action == "Tele" and at or now)+linger+0.25)
        if action == "Strike" then
            if table.find(value.Hits or {},localPlayer.UserId) then dodge.hits+=1
            elseif threat.evaded then dodge.avoided+=1 end
        end
        if action == "Tele" and not dodge.busy then
            task.spawn(function()
                if missions.isAlive(context) and context.bounty.dodge == dodge then missions.bountyDodgeStep(context) end
            end)
        end
    end)
end

function missions.bountyCombatWeapons(context,character,backpack)
    local rotation = context.bounty.rotation
    local tools = {}
    for _,container in ipairs({character,backpack}) do
        for _,tool in ipairs(container:GetChildren()) do
            if tool:IsA("Tool") and tool:GetAttribute("IsBat") == true then
                if not rotation.order[tool] then rotation.sequence+=1 rotation.order[tool]=rotation.sequence end
                table.insert(tools,tool)
            end
        end
    end
    table.sort(tools,function(a,b)
        local priorities = {IceDrill=1,ClassifiedSword=2}
        local ar,br = priorities[a:GetAttribute("ItemId")] or 3,priorities[b:GetAttribute("ItemId")] or 3
        if ar ~= br then return ar < br end
        local an,bn = tostring(a:GetAttribute("GearName") or a.Name),tostring(b:GetAttribute("GearName") or b.Name)
        if an ~= bn then return an < bn end
        return rotation.order[a] < rotation.order[b]
    end)
    return tools
end

function missions.bountyCombatValid(context,part,room,character,contractId)
    if not missions.isAlive(context) or localPlayer.Character ~= character or not part or not part.Parent
        or (tonumber(part:GetAttribute("Health")) or 0) <= 0 then return false end
    local _,humanoid,root = getCharacterParts()
    if not humanoid or humanoid.Health <= 0 or not root or not root.Parent then return false end
    local state = context.bounty.modules.state
    local contract = state.Get()
    return state.Inside() and state.Room() == room and contract and contract.Id == contractId and contract.Stage ~= "Defeated"
end

function missions.bountyWeaponCooling(rotation,tool)
    return os.clock() < (rotation.readyAt[tool] or 0)
        or Workspace:GetServerTimeNow() < (tonumber(tool:GetAttribute("CooldownEndTime")) or 0)
end

function missions.bountyStopWeaponSwaps(context,rotation)
    rotation = rotation or (context.bounty and context.bounty.rotation)
    if not rotation then return end
    if rotation.swapLink then
        rotation.swapLink:Disconnect()
        rotation.swapLink = nil
    end
    rotation.keepSwapping = false
end

function missions.bountyKeepWeaponSwaps(context,part,room,character,contractId)
    local bounty = context.bounty
    local rotation = bounty.rotation
    rotation.swapTarget,rotation.swapRoom,rotation.swapContractId = part,room,contractId
    if rotation.swapLink then return end
    rotation.swapLink = RunService.Heartbeat:Connect(function()
        local target = rotation.swapTarget
        if context.bounty ~= bounty or bounty.rotation ~= rotation
            or not missions.bountyCombatValid(context,target,rotation.swapRoom,character,rotation.swapContractId) then
            missions.bountyStopWeaponSwaps(context,rotation)
            return
        end
        local now = os.clock()
        if rotation.busy or now < (rotation.nextSwapAt or 0)
            or (bounty.dodge and (bounty.dodge.evading or bounty.dodge.busy)) then return end
        rotation.nextSwapAt = now+0.08
        local currentCharacter,humanoid,root = getCharacterParts()
        local backpack = localPlayer:FindFirstChildOfClass("Backpack")
        if currentCharacter ~= character or not humanoid or not root or not backpack
            or missions.bountyDangerous(context,root.Position) then return end
        local relative = root.Position-target.Position
        local reach = math.max(target.Size.X,target.Size.Z)*0.5+15
        if Vector3.new(relative.X,0,relative.Z).Magnitude > reach then return end
        local tools = missions.bountyCombatWeapons(context,character,backpack)
        rotation.keepSwapping = #tools > 1
        if not rotation.keepSwapping then return end
        local current
        for index,tool in ipairs(tools) do
            if tool.Parent == character then current=index break end
        end
        current = current or table.find(tools,rotation.swapLastTool) or 0
        local selected = tools[current%#tools+1]
        local ok,problem = pcall(function() humanoid:EquipTool(selected) end)
        if ok and selected.Parent == character then
            bounty.ownedTool,rotation.swapLastTool = selected,selected
            rotation.swaps += 1
            rotation.idleSwaps = (rotation.idleSwaps or 0)+1
            rotation.lastSwapAt = Workspace:GetServerTimeNow()
            missions.setStatus(context,"Alternando armas contra o alvo")
        elseif not ok then
            context.lastError = tostring(problem)
        end
    end)
end

function missions.bountyRotateWeapons(context,part)
    if not missions.isAlive(context) then return end
    local character,humanoid,root = getCharacterParts()
    local backpack = localPlayer:FindFirstChildOfClass("Backpack")
    if not character or not humanoid or not root or not backpack then return end
    local bounty = context.bounty
    local room = bounty.modules.state.Room()
    local contract = bounty.modules.state.Get()
    if not contract or not missions.bountyCombatValid(context,part,room,character,contract.Id) then return end
    local contractId = contract.Id
    if not bounty.rotation or bounty.rotation.character ~= character then
        missions.bountyStopWeaponSwaps(context)
        bounty.rotation={character=character,readyAt=setmetatable({},{__mode="k"}),order=setmetatable({},{__mode="k"}),sequence=0,swings=0,swaps=0,recent={}}
    end
    local rotation = bounty.rotation
    if rotation.busy then return end
    local tools = missions.bountyCombatWeapons(context,character,backpack)
    if #tools == 0 then missions.setStatus(context,"Equipe uma arma para enfrentar a cacada") return end
    missions.bountyKeepWeaponSwaps(context,part,room,character,contractId)
    local balance = bounty.modules.batBalance or {}
    local server,client = balance.BatServer or {},balance.BatClient or {}
    local cooldown = math.max(tonumber(server.PLAYER_COOLDOWN) or 0.7,tonumber(client.CLIENT_COOLDOWN) or 0.6)+0.04
    local cap = math.max(0,math.floor(tonumber(server.MAX_BATS_ON_COOLDOWN) or 4))
    local start = (table.find(tools,rotation.lastTool) or 0)%#tools+1
    rotation.busy = true
    local used = false
    local ok,problem = pcall(function()
        for offset=0,#tools-1 do
            if not missions.bountyCombatValid(context,part,room,character,contractId) then return end
            if missions.bountyDodgeStep(context,part) then return end
            local tool = tools[(start+offset-1)%#tools+1]
            if (tool.Parent ~= character and tool.Parent ~= backpack) or missions.bountyWeaponCooling(rotation,tool) then continue end
            local cooling = 0
            for _,other in ipairs(tools) do
                if other ~= tool and (other.Parent == character or other.Parent == backpack) and missions.bountyWeaponCooling(rotation,other) then cooling+=1 end
            end
            if cooling >= cap then continue end
            if tool.Parent ~= character then
                bounty.ownedTool = tool
                local equipped = pcall(function() humanoid:EquipTool(tool) end)
                if not equipped then continue end
                rotation.swaps += 1
                if not missions.sleep(context,0.08) then return end
            end
            if not missions.bountyCombatValid(context,part,room,character,contractId) then return end
            if tool.Parent ~= character or missions.bountyDodgeStep(context,part) then return end
            local _,_,currentRoot = getCharacterParts()
            if not currentRoot then return end
            local relative = currentRoot.Position-part.Position
            local reach = math.max(part.Size.X,part.Size.Z)*0.5+15
            if Vector3.new(relative.X,0,relative.Z).Magnitude > reach then return end
            local ready = Workspace:GetServerTimeNow() >= (tonumber(tool:GetAttribute("CooldownEndTime")) or 0)
            rotation.readyAt[tool] = os.clock()+cooldown
            local activated = not ready or pcall(function() tool:Activate() end)
            if not missions.isAlive(context) then return end
            if activated then
                used = true
                rotation.lastTool = tool
                rotation.swings += 1
                table.insert(rotation.recent,{name=tostring(tool:GetAttribute("GearName") or tool.Name),at=Workspace:GetServerTimeNow(),nativeAutoSwing=not ready})
                if #rotation.recent > 12 then table.remove(rotation.recent,1) end
                missions.setStatus(context,"Alternando armas contra o alvo")
                if not missions.sleep(context,0.025) then return end
            end
        end
    end)
    rotation.busy = false
    if not ok then context.lastError=tostring(problem) end
    if missions.isAlive(context) and not used and not (bounty.dodge and bounty.dodge.evading) then
        missions.setStatus(context,rotation.keepSwapping and "Alternando armas contra o alvo" or "Aguardando as armas recarregarem")
    end
end

function missions.bountyStrike(context,part,combat)
    if not missions.isAlive(context) or not part or not part.Parent then return end
    if combat and missions.bountyDodgeStep(context,part) then return end
    local tool
    if not combat then
        tool = missions.bountyEquip(context,"Bat")
        if not tool or not missions.isAlive(context) or not part.Parent then return end
    end
    local ground = part.Position-Vector3.new(0,part.Size.Y*0.5,0)
    local offset = combat and math.clamp(part.Size.X*0.45,5,10) or math.clamp(part.Size.X*0.5+2,4,8)
    local destination = ground-part.CFrame.LookVector*offset
    if not missions.go(context,destination,3.5) then return end
    if not missions.isAlive(context) or not part.Parent or (not combat and tool.Parent ~= localPlayer.Character) then return end
    if combat and missions.bountyDodgeStep(context,part) then return end
    local _,_,root = getCharacterParts()
    if root then
        local target = Vector3.new(part.Position.X,root.Position.Y,part.Position.Z)
        if (target-root.Position).Magnitude > 0.1 then root.CFrame = CFrame.lookAt(root.Position,target) end
    end
    if combat then missions.bountyRotateWeapons(context,part) return end
    local cooldown = tonumber(tool:GetAttribute("CooldownEndTime")) or 0
    if Workspace:GetServerTimeNow() >= cooldown then pcall(function() tool:Activate() end) end
end

function missions.bountyRoomData(context,modules)
    if not missions.isAlive(context) or type(getupvalues) ~= "function" then return nil end
    local room = modules.state.Room()
    if not room or not modules.state.Inside() then return nil end
    local ok,values = pcall(getupvalues,modules.contents.Remaining)
    if not ok or type(values) ~= "table" then return nil end
    for _,value in pairs(values) do
        if type(value) == "table" and value.Root == room and type(value.Prompts) == "table"
            and type(value.State) == "table" and type(value.Items) == "table" then return value end
    end
    return nil
end

function missions.bountyCloseBonus(context,modules)
    local extras = context.bounty and context.bounty.extras
    if not extras then return end
    if modules.state.Room() == extras.room then
        if extras.ownsSafe and modules.dial.IsOpen() then pcall(modules.dial.Cancel) end
        if extras.ownsCode and modules.codeGate then pcall(modules.codeGate.Close) end
    end
    extras.ownsSafe,extras.ownsCode = false,false
end

function missions.bountyBonusState(context,room,modules)
    local bounty = context.bounty
    if not bounty.extras or bounty.extras.room ~= room then
        missions.bountyCloseBonus(context,modules)
        bounty.extras = {room=room,events={},attempts={},retryAt={},done={},quietUntil=0}
    end
    if not bounty.bonusLink then
        local remotes = missions.modules["Shared.Remotes"]
        local remote = remotes and remotes.BountyBunker and remotes.BountyBunker.Run
        if remote and remote.OnClientEvent then
            bounty.bonusLink = remote.OnClientEvent:Connect(function(action,value)
                if not missions.isAlive(context) then return end
                local extras = bounty.extras
                if not extras or not modules.state.Inside() or modules.state.Room() ~= extras.room then return end
                if action == "Mystery" and type(value) == "table" and type(value.Kind) == "string" then
                    extras.events[value.Kind] = value.State
                    if value.Kind == "Safe" and value.State == "Dial" then extras.safeOpenedAt = os.clock() end
                    extras.quietUntil = os.clock()+1.2
                elseif action == "Contents" then
                    extras.quietUntil = os.clock()+1.2
                end
            end)
        end
    end
    return bounty.extras
end

function missions.bountyHasKeycard()
    local character = localPlayer.Character
    local backpack = localPlayer:FindFirstChildOfClass("Backpack")
    for _,container in pairs({character,backpack}) do
        for _,tool in ipairs(container:GetChildren()) do
            if tool:IsA("Tool") and tool:GetAttribute("ItemId") == "AdminKeycard" then return true end
        end
    end
    return false
end

function missions.bountyBonusPlan(data,extras,hasKeycard)
    local prompts,state = data.Prompts,data.State
    local battery = state.Battery or {}
    local carrying = battery.Carrying or extras.events.Battery == "Carrying"
        or (data.Carry ~= nil and not battery.Done)
    local candidates = {
        {"BatteryLoot",true}, {"Treasure",true}, {"VaultGrab",true},
        {"Battery",true}, {"Socket",carrying == true}, {"Code",true},
        {"Vault",hasKeycard}, {"Safe",true},
    }
    for _,candidate in ipairs(candidates) do
        local key = candidate[1]
        local prompt = prompts[key]
        if candidate[2] and not extras.done[key] and (extras.attempts[key] or 0) < 3
            and prompt and prompt.Parent and prompt.Enabled then return key,prompt end
    end
    return nil
end

function missions.bountyBonusConfirmed(key,data,extras)
    local state,events = data.State,extras.events
    if key == "Battery" then
        return events.Battery == "Carrying" or events.Battery == "Powered" or events.Battery == "Looted"
            or (state.Battery and (state.Battery.Carrying or state.Battery.Done)) == true
    elseif key == "Socket" then
        return events.Battery == "Powered" or events.Battery == "Looted" or (state.Battery and state.Battery.Done) == true
    elseif key == "BatteryLoot" then
        return events.Battery == "Looted" or (state.Battery and state.Battery.Looted) == true
    elseif key == "Code" then
        return events.Alien == "Open" or events.Alien == "Looted" or (state.Alien and state.Alien.Open) == true
    elseif key == "Treasure" then
        return events.Alien == "Looted" or (state.Alien and state.Alien.Looted) == true
    elseif key == "Vault" then
        return events.Vault == "Open" or events.Vault == "Claimed" or (state.Vault and state.Vault.Open) == true
    elseif key == "VaultGrab" then
        return events.Vault == "Claimed" or (state.Vault and state.Vault.Claimed) == true
    elseif key == "Safe" then
        return events.Safe == "Open" or (state.Safe and state.Safe.Done) == true
    end
    return false
end

function missions.bountyGuiPress(context,control,keyCode)
    if not missions.isAlive(context) then return false end
    if control and type(firesignal) == "function" then return pcall(firesignal,control.Activated) end
    if not keyCode then return false end
    local input = getService("VirtualInputManager")
    return pcall(function()
        input:SendKeyEvent(true,keyCode,false,game)
        input:SendKeyEvent(false,keyCode,false,game)
    end)
end

function missions.bountySafeInput(context,modules,extras,pending)
    if not modules.dial.IsOpen() then return end
    local minimum = missions.flagValue(modules.bunkerFlags,"SafeMinSeconds",0.6)
    if os.clock()-(extras.safeOpenedAt or pending.startedAt) < minimum+0.15 then return end
    local gui = playerGui:FindFirstChild("BountyUnlock")
    local panel = gui and gui:FindFirstChild("Panel")
    local dial = panel and panel:FindFirstChild("Dial")
    local needle = dial and dial:FindFirstChild("Needle")
    local notch = dial and dial:FindFirstChild("Notch")
    local tap = gui and gui:FindFirstChild("Tap")
    if not gui or not gui.Enabled or not needle or not notch then return end
    local difference = math.abs((needle.Rotation-notch.Rotation+180)%360-180)
    local half = missions.flagValue(modules.huntFlags,"UnlockZoneDegrees",62)*0.5
    local interval = missions.flagValue(modules.huntFlags,"UnlockMinHitSeconds",0.35)+0.08
    if difference < math.max(2,half-6) and os.clock()-(pending.lastPress or 0) >= interval then
        if missions.bountyGuiPress(context,tap,Enum.KeyCode.E) then pending.lastPress = os.clock() end
    end
end

function missions.bountyCodeInput(context,modules,extras,pending,data)
    if not modules.tabs or not modules.tabs.IsActive("OssuaryCodeGate") or pending.submitted then return end
    local gui = playerGui:FindFirstChild("OssuaryCodeGate")
    local frame = gui and gui:FindFirstChild("Frame")
    local collection = frame and frame:FindFirstChild("Collection")
    local keys = collection and collection:FindFirstChild("Keys")
    if not keys then return end
    local order = missions.flagValue(modules.bunkerFlags,"OssuaryCode",nil)
    local layout = data.State.Alien and data.State.Alien.Layout
    if type(order) ~= "table" or #order ~= 3 or type(layout) ~= "table" then return end
    local index = pending.codeIndex or 1
    if os.clock() < (pending.nextKeyAt or 0) then return end
    local symbol = order[index]
    if type(symbol) ~= "number" or symbol%1 ~= 0 or symbol < 1 or symbol > 3 then return end
    local keyboardIndex = table.find(layout,symbol)
    local keyCode = keyboardIndex and ({Enum.KeyCode.One,Enum.KeyCode.Two,Enum.KeyCode.Three})[keyboardIndex]
    if missions.bountyGuiPress(context,keys:FindFirstChild("Key"..symbol),keyCode) then
        pending.codeIndex,pending.nextKeyAt = index+1,os.clock()+0.2
        if index == 3 then pending.submitted = true end
    end
end

function missions.bountyBonuses(context,room,modules)
    if not missions.isAlive(context) then return false end
    local data = missions.bountyRoomData(context,modules)
    if not data then return false end
    local extras = missions.bountyBonusState(context,room,modules)
    local pending = extras.pending
    if pending then
        if missions.bountyBonusConfirmed(pending.key,data,extras) then
            extras.done[pending.key] = true
            missions.bountyCloseBonus(context,modules)
            extras.pending,extras.quietUntil = nil,os.clock()+1.2
            return true
        end
        if os.clock()-pending.startedAt > 12 then
            missions.bountyCloseBonus(context,modules)
            extras.retryAt[pending.key],extras.pending = os.clock()+1.5,nil
            context.lastError = "Bonus sem confirmacao: "..pending.key
            return true
        end
        if pending.key == "Safe" then
            missions.setStatus(context,"Resolvendo o cofre do bunker")
            missions.bountySafeInput(context,modules,extras,pending)
        elseif pending.key == "Code" then
            missions.setStatus(context,"Resolvendo os simbolos da porta")
            missions.bountyCodeInput(context,modules,extras,pending,data)
        else
            missions.setStatus(context,"Aguardando confirmacao do bonus do bunker")
        end
        return true
    end
    local key,prompt = missions.bountyBonusPlan(data,extras,missions.bountyHasKeycard())
    if not key then return os.clock() < extras.quietUntil end
    if os.clock() < (extras.retryAt[key] or 0) then return true end
    if key == "Safe" and modules.dial.IsOpen() then return false end
    if key == "Code" and modules.tabs and modules.tabs.IsActive("OssuaryCodeGate") then return false end
    if key == "Vault" and not missions.bountyEquip(context,"AdminKeycard") then return false end
    local messages = {
        Battery="Pegando a bateria da sala extra",Socket="Instalando a bateria no receptor",
        BatteryLoot="Coletando o bau de bonus",Safe="Resolvendo o cofre do bunker",
        Code="Resolvendo os simbolos da porta",Treasure="Coletando o tesouro alienigena",
        Vault="Abrindo o cofre com o cartao",VaultGrab="Coletando a recompensa do cofre",
    }
    missions.setStatus(context,messages[key])
    extras.attempts[key] = (extras.attempts[key] or 0)+1
    extras.pending = {key=key,startedAt=os.clock()}
    extras.ownsSafe,extras.ownsCode = key == "Safe",key == "Code"
    local ok,result = pcall(missions.prompt,context,prompt)
    if not ok or not result then
        missions.bountyCloseBonus(context,modules)
        extras.pending,extras.retryAt[key] = nil,os.clock()+1.5
    end
    return true
end

function missions.bountyInside(context,contract,modules,storm)
    if not missions.isAlive(context) then return end
    local bounty = context.bounty
    local room = modules.state.Room()
    if not room or not room.Parent then missions.setStatus(context,"Aguardando o interior do bunker") return end
    if missions.bountyDodgeStep(context) then return end
    if contract.Stage ~= "Defeated" then
        bounty.lootStartedAt = nil
        missions.setStatus(context,"Enfrentando o alvo da cacada")
        local target = missions.bountyTarget(context,room,"BountyTargetSwing")
        if target then
            missions.bountyStrike(context,target,true)
        else
            missions.setStatus(context,"Aguardando o alvo ou a confirmacao da captura")
        end
        return
    end
    bounty.lootStartedAt = bounty.lootStartedAt or os.clock()
    local untilClosing = (tonumber(storm.DiscoveryEndsAt) or 0)-Workspace:GetServerTimeNow()
    local timeForLoot = contract.Shared or untilClosing > 14 or not storm.DiscoveryOpen
    local withinBudget = os.clock()-bounty.lootStartedAt < 120
    if timeForLoot and withinBudget and missions.bountyBonuses(context,room,modules) then return end
    local remaining = modules.contents.Remaining()
    if remaining > 0 and timeForLoot and withinBudget then
        local target = missions.bountyTarget(context,room,"BountySmashSwing")
        if target then
            missions.setStatus(context,"Coletando circuitos e nucleos do bunker")
            local health = target:GetAttribute("Health")
            if bounty.lootTarget ~= target or bounty.lootHealth ~= health then
                bounty.lootTarget,bounty.lootHealth,bounty.lootProgressAt = target,health,os.clock()
            elseif os.clock()-(bounty.lootProgressAt or 0) > 8 then
                bounty.skipLoot[target] = os.clock()+30
                bounty.lootTarget = nil
                return
            end
            missions.bountyStrike(context,target,false)
            return
        end
        if os.clock()-bounty.lootStartedAt < 5 then return end
    end
    if os.clock() < (bounty.nextExit or 0) then return end
    missions.bountyCloseBonus(context,modules)
    missions.setStatus(context,"Saindo do bunker para entregar a cacada")
    missions.releaseMovement(context)
    local tool = bounty.ownedTool
    if tool and tool.Parent == localPlayer.Character then
        local _,humanoid = getCharacterParts()
        if humanoid then humanoid:UnequipTools() end
    end
    bounty.nextExit = os.clock()+9
    if missions.isAlive(context) then modules.entry.RequestExit() end
end

function missions.bountyStep(context,profile)
    local modules = missions.bountyModules(context)
    if not modules then missions.setStatus(context,"Aguardando os sistemas das cacadas") return end
    local bounty = context.bounty
    missions.bountyWatchFight(context,modules)
    local character,humanoid = getCharacterParts()
    if not character or not humanoid or humanoid.Health <= 0 then
        missions.releaseMovement(context)
        missions.setStatus(context,"Aguardando personagem para retomar a cacada")
        return
    end
    if bounty.character ~= character then
        bounty.character,bounty.readyAt = character,os.clock()+2
        bounty.ownedTool = nil
    end
    if os.clock() < bounty.readyAt then return end
    local storm = modules.storm.Read()
    local contract = modules.state.Get()
    if modules.state.Paused() and not modules.state.Inside() then
        missions.releaseMovement(context)
        missions.setStatus(context,"Cacada pausada durante a invasao do evento")
        return
    end
    if not contract then missions.setStatus(context,"Aguardando o contrato da cacada") return end
    if bounty.contractId ~= contract.Id then
        missions.bountyCloseBonus(context,modules)
        missions.bountyStopWeaponSwaps(context)
        bounty.extras,bounty.dodge,bounty.rotation = nil,nil,nil
        bounty.contractId = contract.Id
        bounty.lootStartedAt,bounty.lootTarget,bounty.nextExit,bounty.nextEnter = nil,nil,nil,nil
        table.clear(bounty.skipLoot)
    end
    if modules.state.Inside() then
        missions.bountyInside(context,contract,modules,storm)
        return
    end
    if contract.Stage == "Defeated" then
        if modules.state.TurnInDue() then
            missions.setStatus(context,"Entregando a cacada ao Gunner")
            if missions.bountyGunner(context) then missions.bountyAct(context,"TurnIn") end
        else
            missions.releaseMovement(context)
            missions.setStatus(context,"Aguardando a proxima janela de cacadas")
        end
        return
    end
    if contract.Stage == "Inside" then
        missions.releaseMovement(context)
        missions.setStatus(context,"Aguardando entrada ou retorno ao bunker")
        return
    end
    if not contract.GunnerMet then
        missions.setStatus(context,"Encontrando o Gunner para iniciar as cacadas")
        if missions.bountyGunner(context) then missions.bountyAct(context,"GunnerMet") end
        return
    end
    if not storm.DiscoveryOpen then
        missions.releaseMovement(context)
        local remaining = math.max(0,(tonumber(storm.NextAt) or 0)-Workspace:GetServerTimeNow())
        missions.setStatus(context,string.format("Proxima tempestade em %d:%02d",math.ceil(remaining)//60,math.ceil(remaining)%60))
        return
    end
    if contract.Stage == "None" then
        missions.setStatus(context,"Aguardando o Gunner liberar o proximo contrato")
        return
    end
    if not modules.contract.KitHeld(contract) then
        missions.setStatus(context,"Pegando o detector e a pa com o Gunner")
        if missions.bountyGunner(context) then missions.bountyAct(context,"ClaimKit") end
        return
    end
    local position = modules.contract.SpotOf(contract)
    if not position then missions.setStatus(context,"Aguardando a localizacao do bunker") return end
    if contract.Stage == "Tracking" then
        if not modules.detector.IsRevealed() then
            missions.setStatus(context,"Localizando o bunker com o detector")
            if missions.bountyEquip(context,"Detector") and missions.go(context,position,4) then missions.sleep(context,0.3) end
            return
        end
        missions.setStatus(context,"Escavando a entrada do bunker")
        local shovel = missions.bountyEquip(context,"Shovel")
        if shovel and missions.go(context,position,4) and missions.isAlive(context) then
            local interval = missions.flagValue(modules.huntFlags,"DigMinIntervalSeconds",0.55)+0.1
            if os.clock() >= (bounty.nextDig or 0) then
                bounty.nextDig = os.clock()+interval
                pcall(function() shovel:Activate() end)
            end
        end
    elseif contract.Stage == "Dug" then
        missions.bountyUnlock(context,contract,modules)
    elseif contract.Stage == "Unlocked" then
        local anchor = modules.hatch.Anchor()
        if not anchor or os.clock() < (bounty.nextEnter or 0) then return end
        missions.setStatus(context,"Entrando no bunker da cacada")
        if missions.go(context,missions.position(anchor),5) then
            if not missions.isAlive(context) then return end
            bounty.nextEnter = os.clock()+10
            missions.releaseMovement(context)
            modules.entry.Request(anchor)
            missions.sleep(context,1)
        end
    end
end


function missions.start(id)
    if missions.current then
        if missions.current.id == id then missions.stop("Missao interrompida") end
        return
    end
    if missions.retiring or cleaned then return end
    local ready, reason = missions.availability(id,missions.profile())
    if not ready then missions.rows[id].lastStatus = reason missions.refresh(os.clock(),true) return end
    if troll.active then troll.disable("Troll interrompido por outra automacao") end
    if autoFarm.active or autoSteal.active or grabDropControl.autoActive or plantAll.running or flag("AutoEventsEnabled") or flag("AutoFishingEnabled") then
        missions.rows[id].lastStatus = "Desative as outras automacoes para iniciar a missao"
        missions.refresh(os.clock(),true)
        return
    end
    if flag("SpeedEnabled") then gui:SetAttribute("SpeedEnabled",false) end
    missions.generation += 1
    local context = {
        id=id, generation=missions.generation, status="Iniciando missao", pendingCalls=0,
        failures=0, skipEggs={}, loadedPets={},
    }
    missions.current = context
    missions.rows[id].lastStatus = nil
    missions.refresh(os.clock(),true)
    task.spawn(function()
        local ok, problem = xpcall(function()
            while missions.isAlive(context) do
                local profile = missions.profile()
                if missions.completed(id,profile) then missions.stop("Missao concluida") return end
                local available, blocked = missions.availability(id,profile)
                if not available then missions.setStatus(context,blocked)
                elseif id == "bounty" then missions.bountyStep(context,profile)
                elseif id == "lab" then missions.labStep(context,profile)
                elseif id == "echo" then missions.echoStep(context,profile)
                elseif id == "wisp" then missions.wispStep(context,profile)
                else missions.dragonStep(context,profile) end
                if context.failures >= 5 then
                    missions.stop("Etapa recusada varias vezes. Tente novamente.")
                    return
                end
                missions.sleep(context,id == "bounty" and 0.15 or 0.7)
            end
        end,function(err) return tostring(err) end)
        if not ok then
            context.lastError = tostring(problem)
            warn("[Cpioa Missions] "..tostring(problem))
            if missions.isAlive(context) then missions.stop("Erro na missao. Tente novamente.") end
        end
    end)
end

do
    task.spawn(function()
        for _, path in ipairs({
            "Shared.Remotes", "Data.AbandonedLaboratory", "Data.GhostDogQuest", "Data.WispQuests",
            "Shared.Flags.HalloweenDimensionFlags", "Shared.Flags.GhostDogQuestFlags",
            "Shared.Util.HalloweenDimension", "Shared.Util.HalloweenDimensionEligibility", "Data.OnboardingQuestline",
            "Shared.BountyHunt.Event", "Shared.BountyHunt.Storm",
        }) do
            if cleaned then return end
            missions.requireModule(path)
        end
        if not cleaned then missions.loaded = true missions.refresh(os.clock(),true) end
    end)
    for _, attribute in ipairs({"AutoFarmEnabled","AutoStealEnabled","AutoEventsEnabled","AutoFishingEnabled","SpeedEnabled"}) do
        table.insert(connections,gui:GetAttributeChangedSignal(attribute):Connect(function()
            if missions.current and flag(attribute) then missions.stop("Missao interrompida por outra automacao") end
        end))
    end
end


function troll.setStatus(message)
    if cleaned or not troll.statusLabel or not troll.statusLabel.Parent then return end
    if troll.status ~= message then troll.status=message troll.statusLabel.Text=message end
end

function troll.isAlive(generation)
    return not cleaned and gui.Parent ~= nil and troll.active and troll.generation == generation and flag("TrollEnabled")
end

function troll.sleep(seconds,generation)
    local deadline = os.clock()+seconds
    while troll.isAlive(generation) and os.clock() < deadline do task.wait(math.min(0.05,deadline-os.clock())) end
    return troll.isAlive(generation)
end

function troll.releaseMovement(generation)
    if troll.movingGeneration ~= generation then return end
    troll.moving,troll.movingGeneration = false,nil
    if not autoSteal.lockedAc and not autoFarm.validationLocked and not missions.moving then pcall(setAcValidationLock,false) end
    if syncAntiCheatBypass then pcall(syncAntiCheatBypass) end
end

function troll.stop(message)
    local generation = troll.generation
    troll.active,troll.generation = false,generation+1
    for _,link in ipairs(troll.links) do pcall(function() link:Disconnect() end) end
    table.clear(troll.links)
    troll.target,troll.rotation,troll.snapshot = nil,nil,nil
    troll.releaseMovement(generation)
    local tool,character = troll.ownedTool,troll.ownedCharacter
    troll.ownedTool,troll.ownedCharacter = nil,nil
    if tool and character == localPlayer.Character and tool.Parent == character then
        local _,humanoid = getCharacterParts()
        if humanoid then pcall(function() tool:Deactivate() humanoid:UnequipTools() end) end
    end
    troll.setStatus(message or "Troll desativado")
end

function troll.disable(message)
    troll.stop(message)
    if gui.Parent and flag("TrollEnabled") then troll.stopReason=message gui:SetAttribute("TrollEnabled",false) end
end

function troll.load()
    if troll.modules then return troll.modules end
    local modules = {}
    for key,path in pairs({state="Client.EggState",guard="Client.ToolGameplayGuard",ragdoll="Shared.Modules.Ragdoll",
        gears="Data.Gears",config="Shared.Modules.BatController.Config",balance="Shared.Flags.GameplayBalance"}) do
        modules[key] = missions.requireModule(path)
        if not modules[key] then return nil end
    end
    troll.modules = modules
    return modules
end

function troll.playerParts(player)
    local character = player and player.Character
    local root = character and character:FindFirstChild("HumanoidRootPart")
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    if not character or not root or not root:IsA("BasePart") or not humanoid or humanoid.Health <= 0 then return nil end
    return character,humanoid,root
end

function troll.blocked(player)
    if not player or not player.Parent or not player:IsDescendantOf(Players) or Workspace:GetAttribute("PvPDisabled") == true then return true end
    local character = player.Character
    for _,name in ipairs({"PvPDisabled","InBossArena","InScrambleArena","InPumpkinArena","InBountyBunker","InBountyBreach","InRareUFO"}) do
        if player:GetAttribute(name) == true or (character and character:GetAttribute(name) == true) then return true end
    end
    return false
end

function troll.eligible(player)
    if not player or player.UserId == localPlayer.UserId or troll.blocked(player) then return false end
    local character,_,root = troll.playerParts(player)
    if not character then return false end
    local modules = troll.modules
    local ok,valid = pcall(function()
        return modules.guard.IsInsideArena(player) and not modules.guard.IsInsideSafeZone(player)
            and not modules.ragdoll.IsRagdolled(character)
    end)
    if not ok or not valid then return false end
    return true,root
end

function troll.carriedRecord(uid,userId)
    local ok,record = pcall(troll.modules.state.ReadFieldEgg,uid)
    if not ok or type(record) ~= "table" or record.Uid ~= uid or record.State ~= "Carried" or record.CarrierUserId ~= userId then return nil end
    return record
end

function troll.ownsTarget(target,generation)
    if not troll.isAlive(generation) or not target or target.player.Character ~= target.character then return false end
    if not target.player.Parent or not target.player:IsDescendantOf(Players) then return false end
    return troll.carriedRecord(target.uid,target.player.UserId) ~= nil
end

function troll.targetValid(target,generation)
    if not troll.ownsTarget(target,generation) then return false end
    return troll.eligible(target.player)
end

function troll.chooseTarget(generation)
    if not troll.isAlive(generation) then return nil end
    local _,_,root = getCharacterParts()
    if not root then return nil end
    if troll.target and troll.ownsTarget(troll.target,generation) then return troll.target end
    if troll.dirty or not troll.snapshot or os.clock() >= (troll.nextSnapshot or 0) then
        local ok,snapshot = pcall(troll.modules.state.ReadFieldEggs)
        if not ok or type(snapshot) ~= "table" or type(snapshot.Records) ~= "table" then return nil end
        troll.snapshot,troll.nextSnapshot,troll.dirty = snapshot,os.clock()+0.3,false
    end
    local best,bestDistance
    for _,record in pairs(troll.snapshot.Records) do
        if record.State == "Carried" and type(record.Uid) == "string" and type(record.CarrierUserId) == "number"
            and record.CarrierUserId ~= localPlayer.UserId then
            local player = Players:GetPlayerByUserId(record.CarrierUserId)
            local eligible,targetRoot = troll.eligible(player)
            if eligible then
                local distance = (targetRoot.Position-root.Position).Magnitude
                if not bestDistance or distance < bestDistance then
                    best,bestDistance = {player=player,uid=record.Uid,character=player.Character,startedAt=os.clock()},distance
                end
            end
        end
    end
    return best
end

function troll.follow(target,generation)
    if not troll.ownsTarget(target,generation) then
        if troll.isAlive(generation) and troll.target == target then troll.target=nil troll.releaseMovement(generation) end
        return false
    end
    local valid,targetRoot = troll.targetValid(target,generation)
    local character,humanoid,root = getCharacterParts()
    local ownCarry = autoSteal.safeReadCarry(troll.modules.state)
    if not valid or not root or not humanoid or troll.blocked(localPlayer) or not ownCarry or ownCarry.IsCarrying then
        troll.releaseMovement(generation)
        return false
    end
    local facing = targetRoot.CFrame.LookVector
    local direction = Vector3.new(facing.X,0,facing.Z)
    direction = direction.Magnitude > 0.1 and direction.Unit or Vector3.new(1,0,0)
    local position = targetRoot.Position-direction*2.5
    if (position-root.Position).Magnitude <= 0.45 then return true end
    if not troll.targetValid(target,generation) or localPlayer.Character ~= character then return false end
    local beginMovement = troll.movingGeneration ~= generation
    troll.moving,troll.movingGeneration = true,generation
    local ok,problem = pcall(function()
        if beginMovement then
            setAcValidationLock(true)
            if syncAntiCheatBypass then syncAntiCheatBypass() end
        end
        root.Anchored = false
        humanoid.Sit,humanoid.PlatformStand = false,false
        humanoid:Move(Vector3.zero,false)
        root.AssemblyLinearVelocity,root.AssemblyAngularVelocity = Vector3.zero,Vector3.zero
        root.CFrame = CFrame.lookAt(position,Vector3.new(targetRoot.Position.X,position.Y,targetRoot.Position.Z))
    end)
    if not ok then troll.lastError=tostring(problem) return false end
    if not troll.isAlive(generation) then return false end
    troll.followUpdates = (troll.followUpdates or 0)+1
    return true
end

function troll.approach(target,generation)
    local character,_,root = getCharacterParts()
    if not troll.follow(target,generation) or not troll.sleep(0.03,generation) then return false end
    if localPlayer.Character ~= character or not troll.targetValid(target,generation) then return false end
    local valid,targetRoot = troll.targetValid(target,generation)
    return valid and root and (targetRoot.Position-root.Position).Magnitude <= 6
end

function troll.weapons(character,backpack)
    local rotation = troll.rotation
    local list = {}
    for _,container in ipairs({character,backpack}) do
        for _,tool in ipairs(container:GetChildren()) do
            if tool:IsA("Tool") and tool:GetAttribute("IsBat") == true then
                if not rotation.order[tool] then rotation.sequence+=1 rotation.order[tool]=rotation.sequence end
                table.insert(list,tool)
            end
        end
    end
    table.sort(list,function(a,b) return rotation.order[a] < rotation.order[b] end)
    return list
end

function troll.canSwing(target,tool,generation)
    local valid,targetRoot = troll.targetValid(target,generation)
    local character,_,root = getCharacterParts()
    if not valid or not root or tool.Parent ~= character or troll.blocked(localPlayer) then return false end
    local modules = troll.modules
    local carrying = autoSteal.safeReadCarry(modules.state)
    if not carrying or carrying.IsCarrying then return false end
    local ok,allowed = pcall(function()
        return modules.guard.IsInsideArena(localPlayer) and not modules.guard.IsInsideSafeZone(localPlayer)
            and not modules.ragdoll.IsRagdolled(character)
    end)
    if not ok or not allowed then return false end
    local gear = modules.gears.Directory[tool:GetAttribute("GearName")]
    local data = gear and gear.BatControllerData
    if not data then return false end
    local range = (tonumber(modules.config.Range) or 15)+(tonumber(data.RangeBonus) or 0)
    local distance = (targetRoot.Position-root.Position).Magnitude
    if distance > range then return false end
    for _,player in ipairs(Players:GetPlayers()) do
        if player ~= target.player then
            local eligible,other = troll.eligible(player)
            if eligible and (other.Position-root.Position).Magnitude < distance+0.05 then return false end
        end
    end
    return true
end

function troll.attack(target,generation)
    if not troll.approach(target,generation) then return end
    local character,humanoid = getCharacterParts()
    local backpack = localPlayer:FindFirstChildOfClass("Backpack")
    if not character or not humanoid or not backpack then return end
    if not troll.rotation or troll.rotation.character ~= character then
        troll.rotation={character=character,order=setmetatable({},{__mode="k"}),readyAt=setmetatable({},{__mode="k"}),sequence=0}
    end
    local rotation = troll.rotation
    local tools = troll.weapons(character,backpack)
    if #tools == 0 then troll.setStatus("Equipe uma arma de combate") return end
    local balance = troll.modules.balance
    local interval = math.max(tonumber(balance.BatServer.PLAYER_COOLDOWN) or 0.7,tonumber(balance.BatClient.CLIENT_COOLDOWN) or 0.6)+0.04
    local cap = math.max(0,tonumber(balance.BatServer.MAX_BATS_ON_COOLDOWN) or 4)
    local start = (table.find(tools,rotation.lastTool) or 0)%#tools+1
    local function cooling(tool)
        return os.clock() < (rotation.readyAt[tool] or 0) or Workspace:GetServerTimeNow() < (tonumber(tool:GetAttribute("CooldownEndTime")) or 0)
    end
    for offset=0,#tools-1 do
        if not troll.targetValid(target,generation) or localPlayer.Character ~= character then return end
        local tool = tools[(start+offset-1)%#tools+1]
        if (tool.Parent ~= character and tool.Parent ~= backpack) or cooling(tool) then continue end
        local count = 0
        for _,other in ipairs(tools) do if other ~= tool and cooling(other) then count+=1 end end
        if count >= cap then continue end
        if tool.Parent ~= character then
            troll.ownedTool,troll.ownedCharacter = tool,character
            local ok = pcall(function() humanoid:EquipTool(tool) end)
            if not ok then continue end
            if not troll.sleep(0.08,generation) then return end
        end
        if not troll.follow(target,generation) or not troll.canSwing(target,tool,generation) or localPlayer.Character ~= character then return end
        if cooling(tool) then continue end
        rotation.readyAt[tool],rotation.lastTool = os.clock()+interval,tool
        local ok = pcall(function() tool:Activate() end)
        if not troll.isAlive(generation) then return end
        if ok then troll.swings+=1 end
        if not troll.sleep(0.05,generation) then return end
    end
end

function troll.start()
    if cleaned or troll.active or not flag("TrollEnabled") then return end
    local requestedGeneration = troll.generation
    local modules = troll.load()
    if cleaned or not flag("TrollEnabled") or troll.generation ~= requestedGeneration then return end
    if not modules then troll.disable("Aguardando os sistemas do Troll") return end
    if missions.current then missions.stop("Missao interrompida por outra automacao") end
    if missions.retiring then troll.disable("Finalizando a acao anterior") return end
    if autoFarm.active then autoFarm.disable("Farm interrompido por outra opcao") end
    if grabDropControl.autoActive then grabDropControl.stopAuto("Auto interrompido por outra automacao") end
    for _,name in ipairs({"AutoFarmEnabled","AutoStealEnabled","AutoEventsEnabled","AutoFishingEnabled","SpeedEnabled"}) do
        if flag(name) then gui:SetAttribute(name,false) end
    end
    if autoSteal.active or autoSteal.manualUid then autoSteal.stop(true) end
    troll.generation+=1
    local generation = troll.generation
    troll.active,troll.target,troll.rotation,troll.snapshot,troll.dirty = true,nil,nil,nil,true
    troll.skipUntil,troll.swings,troll.followUpdates = {},0,0
    troll.setStatus("Aguardando jogadores carregarem ovos")
    local function dirty() if troll.isAlive(generation) then troll.dirty=true end end
    for _,signal in ipairs({troll.modules.state.FieldShifted,troll.modules.state.FieldRefreshed,troll.modules.state.FieldGone}) do
        if signal then table.insert(troll.links,signal:Connect(dirty)) end
    end
    table.insert(troll.links,Players.PlayerRemoving:Connect(dirty))
    table.insert(troll.links,RunService.Heartbeat:Connect(function()
        if not troll.isAlive(generation) or not troll.target then return end
        local ok,problem = pcall(troll.follow,troll.target,generation)
        if not ok and troll.isAlive(generation) then troll.lastError=tostring(problem) troll.disable("Troll: erro. Ative novamente.") end
    end))
    task.spawn(function()
        local ok,problem = xpcall(function()
            while troll.isAlive(generation) do
                local _,humanoid = getCharacterParts()
                local ownCarry = autoSteal.safeReadCarry(troll.modules.state)
                if not humanoid then troll.releaseMovement(generation) troll.setStatus("Aguardando personagem")
                elseif troll.blocked(localPlayer) then troll.releaseMovement(generation) troll.setStatus("Aguardando area com combate liberado")
                elseif not ownCarry then troll.releaseMovement(generation) troll.setStatus("Aguardando estado dos ovos")
                elseif ownCarry.IsCarrying then troll.releaseMovement(generation) troll.setStatus("Solte ou entregue o ovo atual primeiro")
                else
                    local previous = troll.target
                    local target = troll.chooseTarget(generation)
                    if previous and not troll.carriedRecord(previous.uid,previous.player.UserId) then troll.setStatus("Ovo solto; aguardando outro alvo") end
                    troll.target = target
                    if target then
                        troll.setStatus(string.format("Alvo com ovo: %s",target.player.DisplayName or target.player.Name))
                        troll.attack(target,generation)
                    else
                        troll.releaseMovement(generation)
                        troll.setStatus("Aguardando jogadores carregarem ovos")
                    end
                end
                if not troll.sleep(0.08,generation) then return end
            end
        end,tostring)
        if not ok and troll.isAlive(generation) then troll.lastError=tostring(problem) troll.disable("Troll: erro. Ative novamente.") end
    end)
end

table.insert(connections,gui:GetAttributeChangedSignal("TrollEnabled"):Connect(function()
    if flag("TrollEnabled") then troll.start() else troll.stop(troll.stopReason) troll.stopReason=nil end
end))
for _,name in ipairs({"AutoFarmEnabled","AutoStealEnabled","AutoEventsEnabled","AutoFishingEnabled","SpeedEnabled"}) do
    table.insert(connections,gui:GetAttributeChangedSignal(name):Connect(function()
        if troll.active and flag(name) then troll.disable("Troll interrompido por outra automacao") end
    end))
end

local stealPetsPanel = {
    icons = {}, links = {}, rows = {}, items = {}, dirty = true,
    open = false, nextRefresh = 0, nextLayout = 0, rateEpoch = 0,
    effects = {}, billionOnly = false,
}
do
    local ui = stealPetsPanel
    local function connect(signal, callback)
        local link = signal:Connect(callback)
        table.insert(ui.links, link)
        return link
    end
    local function caption(root, value)
        if root:IsA("TextLabel") or root:IsA("TextButton") then
            root.Text, root.AutoLocalize = value, false
        end
        for _, object in ipairs(root:GetDescendants()) do
            if object:IsA("TextLabel") or object:IsA("TextButton") then
                object.Text, object.AutoLocalize = value, false
            end
        end
    end
    local function stripScripts(root)
        for _, object in ipairs(root:GetDescendants()) do
            if object:IsA("LuaSourceContainer") then object:Destroy() end
        end
    end
    local function animateButton(button)
        if ui.buttonFX and not ui.effects[button] then
            ui.effects[button] = ui.buttonFX(button, 1.08)
        end
    end
    local function releaseButton(button)
        local release = ui.effects[button]
        if release then release() ui.effects[button] = nil end
    end
    local function closeDockInstant()
        if not ui.dock then return end
        -- SetOpen(false) returns early during an exit. Balance a synchronous
        -- reopen to cancel that tween without consuming another dock's escort.
        if not ui.dock:IsOpen() then ui.dock:SetOpen(true, true) end
        ui.dock:SetOpen(false, true)
    end
    function ui.invalidate()
        ui.dirty, ui.nextRefresh = true, 0
    end
    function ui.message(message)
        ui.lastMessage = tostring(message)
    end
    function ui.setBillionFilter(value)
        ui.billionOnly = value == true
        if ui.filterGradient then
            ui.filterGradient.Color = ui.billionOnly
                and ColorSequence.new(Color3.fromRGB(35,150,62), Color3.fromRGB(73,218,100))
                or ui.filterDefaultGradient
        elseif ui.filterButton then
            ui.filterButton.BackgroundColor3 = ui.billionOnly
                and Color3.fromRGB(43,180,75) or ui.filterDefaultColor
        end
        if ui.scroll then ui.scroll.CanvasPosition = Vector2.zero end
        ui.invalidate()
        ui.refresh(os.clock())
    end
    function ui.setOpen(value, instant)
        value = value == true and flag("StealPetsPanelEnabled")
        ui.open = value
        if value then
            ui.invalidate()
            ui.refresh(os.clock())
        end
        if ui.dock then
            if not value and instant then closeDockInstant()
            else ui.dock:SetOpen(value, instant) end
        elseif ui.screen then
            ui.screen.Enabled = value
        end
    end
    function ui.cancel()
        if autoSteal.manualUid and not autoSteal.testRun then
            autoSteal.stop(true)
            ui.message("Coleta cancelada")
        end
    end
    function ui.select(uid)
        if not uid or autoSteal.manualUid then return false, "Aguarde a coleta atual" end
        local ok, reason = autoSteal.requestSingle(uid)
        ui.message(ok and "Coletando o ovo selecionado..." or reason)
        ui.nextRefresh = 0
        ui.refresh(os.clock())
        return ok, reason
    end
    local function shortNumber(value)
        if ui.numbers then return ui.numbers.FormatCompact(value, ".#") end
        return formatCompactNumber(value)
    end
    local function estimate(record)
        local save = eggs.saveMod and eggs.saveMod.Peek()
        local mutations = eggs.getMutations(record)
        if ui.mutations then mutations = ui.mutations.Sanitize(record.Mutations, record.BaseMutation) end
        local item = {Category=record.AssetCategory, Scale=math.max(record.AssetScale or 1, 0.002), Mutations=mutations}
        if ui.earnings then
            local ok, rate = pcall(ui.earnings.LiveRatePerSecond, item,
                save and save.Gamepasses, save and save.Products, localPlayer)
            if ok and type(rate) == "number" and rate == rate and rate >= 0 and rate < math.huge then
                return rate, mutations
            end
        end
        return eggs.getIncome(record, item.Scale, mutations), mutations
    end
    function ui.buildItems()
        local list = {}
        local directory = eggs.assetsMod and eggs.assetsMod.Directory or {}
        for uid, record in pairs(eggs.byUid) do
            if (record.State == "Slot" or record.State == "Dropped") and type(record.AssetCategory) == "string" then
                local catalog = directory[record.AssetCategory]
                local rank = eggs.getMeta(record.AssetCategory)
                local income, mutations = estimate(record)
                local rarity = catalog and catalog.Rarity
                if not ui.billionOnly or income >= 1000000000 then
                    table.insert(list, {uid=uid, record=record, rank=rank, rate=income, mutations=mutations,
                        gradient=rarity and rarity.RarityGradient,
                        color=rarity and rarity.Color or Color3.new(1,1,1),
                        name=catalog and catalog.DisplayName or record.AssetCategory,
                        icon=catalog and catalog.Icon or ""})
                end
            end
        end
        table.sort(list, function(a,b)
            if a.rank ~= b.rank then return a.rank > b.rank end
            if a.rate ~= b.rate then return a.rate > b.rate end
            return a.uid < b.uid
        end)
        ui.items = list
        ui.rateEpoch += 1
        ui.dirty = false
        if ui.title then caption(ui.title, string.format("%d Pets", #list)) end
        if ui.empty then
            ui.empty.Text = ui.billionOnly and "Nenhum pet com $1B/s ou mais" or "Nenhum ovo disponivel"
            ui.empty.Visible = #list == 0
        end
        if ui.scroll then
            ui.scroll.CanvasSize = UDim2.fromOffset(0, #list * ui.rowHeight + 8)
            local maximum = math.max(0, #list * ui.rowHeight + 8 - ui.scroll.AbsoluteSize.Y)
            if ui.scroll.CanvasPosition.Y > maximum then
                ui.scroll.CanvasPosition = Vector2.new(0, maximum)
            end
        end
    end
    local function bindRow(row, item, index)
        row.uid = item.uid
        row.root.Name = "StealPet_" .. item.uid
        row.root.Position = UDim2.fromOffset(4, (index - 1) * ui.rowHeight + 4)
        row.root.Size = UDim2.new(1, -12, 0, ui.rowHeight - 6)
        row.root.Visible = true
        local key = item.uid .. ":" .. ui.rateEpoch
        if row.key ~= key then
            local income, mutations = item.rate, item.mutations
            local label = tostring(item.name)
            if type(label) ~= "string" or label == "" then label = item.record.AssetCategory end
            if #mutations > 0 then
                local names = {}
                for _, mutation in ipairs(mutations) do
                    names[#names+1] = ui.mutations and ui.mutations.LabelOf(mutation) or tostring(mutation)
                end
                label = table.concat(names, " + ") .. " " .. label
            end
            caption(row.label, label .. "\n($" .. shortNumber(income) .. "/s)")
            row.icon.Image = item.icon
            row.key = key
        end
        if not row.paletteLoaded or row.gradient ~= item.gradient or row.color ~= item.color then
            local color = typeof(item.color) == "Color3" and item.color or Color3.new(1,1,1)
            local labels = {row.label}
            for _, label in ipairs(row.label:GetDescendants()) do
                if label:IsA("TextLabel") then labels[#labels+1] = label end
            end
            for _, label in ipairs(labels) do
                if ui.swapGradient then ui.swapGradient(label, item.gradient) end
                label.TextColor3 = item.gradient and Color3.new(1,1,1) or color
            end
            row.paletteLoaded, row.gradient, row.color = true, item.gradient, item.color
        end
        local busy = autoSteal.manualUid ~= nil
        local ignored = autoSteal.leftDropped and autoSteal.leftDropped[item.uid]
        row.action.Active = not busy and not ignored
        row.action.AutoButtonColor = not busy and not ignored
        local state = busy and (autoSteal.manualUid == item.uid and (autoSteal.dropOnlyUid and "Dropando" or "Coletando") or "Aguarde")
            or (ignored and "Ignorado" or "Steal")
        if row.actionState ~= state then caption(row.action, state) row.actionState = state end

    end
    function ui.renderRows()
        if not ui.open or not ui.scroll then return end
        local top = math.max(0, ui.scroll.CanvasPosition.Y)
        local first = math.max(1, math.floor(top / ui.rowHeight))
        local needed = math.min(#ui.rows, math.ceil(ui.scroll.AbsoluteSize.Y / ui.rowHeight) + 2)
        for slot, row in ipairs(ui.rows) do
            local index = first + slot - 1
            local item = slot <= needed and ui.items[index] or nil
            if item then bindRow(row, item, index)
            else row.uid = nil row.root.Visible = false end
        end
    end
    function ui.refresh(now)
        if not ui.open or now < ui.nextRefresh then return end
        ui.nextRefresh = now + 0.20
        if ui.dirty or now >= (ui.nextRate or 0) then
            ui.buildItems()
            ui.nextRate = now + 1
        end
        if ui.cancelButton then ui.cancelButton.Visible = autoSteal.manualUid ~= nil and autoSteal.testRun == nil end
        local outcome = autoSteal.lastSingleResult
        if outcome and outcome ~= ui.outcome then ui.outcome = outcome ui.message(outcome.message) end
        if ui.title then caption(ui.title, string.format("%d Pets", #ui.items)) end
        ui.renderRows()
    end
    function ui.addIcon(variant)
        local hud = playerGui:FindFirstChild("HUD")
        local frame = hud and hud:FindFirstChild(variant)
        local buttons = frame and frame:FindFirstChild("RightButtons")
        local eggsButton = buttons and buttons:FindFirstChild("EggsButton")
        local petsButton = buttons and buttons:FindFirstChild("PetsButton")
        if not eggsButton or not petsButton then return end
        local current = ui.icons[variant]
        if current and current.Parent == buttons then
            current.LayoutOrder = eggsButton.LayoutOrder - 1
            current.Visible = flag("StealPetsPanelEnabled")
            return
        end
        if current then releaseButton(current) current:Destroy() end
        local icon = petsButton:Clone()
        stripScripts(icon)
        icon.Name = "CpioaStealPetsButton"
        icon.LayoutOrder = eggsButton.LayoutOrder - 1
        icon.Visible = flag("StealPetsPanelEnabled")
        icon.Active, icon.Selectable = true, true
        for _, child in ipairs(icon:GetDescendants()) do
            if child:IsA("UIScale") and child.Name == "PressScale" then child.Scale = 1 end
        end
        connect(icon.Activated, function() ui.setOpen(not ui.open) end)
        icon.Parent = buttons
        i18n.watchRoot(icon)
        animateButton(icon)
        ui.icons[variant] = icon
    end
    function ui.bindDock()
        if not ui.slideDock then return end
        local icons = {}
        for _, variant in ipairs({"GameHUD", "TradmilHud"}) do
            local icon = ui.icons[variant]
            if icon and icon.Parent then icons[#icons+1] = icon end
        end
        local parents = ui.slideDock.EscortFramesOf(icons)
        local unchanged = ui.escortParents and #ui.escortParents == #parents
        if unchanged then
            for i, parent in ipairs(parents) do
                if ui.escortParents[i] ~= parent then unchanged = false break end
            end
        end
        if unchanged and ui.dock then return end
        closeDockInstant()
        ui.frame.Position = ui.home
        ui.escortParents = parents
        ui.dock = ui.slideDock.new(ui.screen, ui.frame, parents)
        -- The native dock's initial false transition decrements escort counts.
        -- Pair initial transitions so existing open panels retain ownership.
        ui.dock:SetOpen(true, true)
        if not ui.open then ui.dock:SetOpen(false, true) end
    end
    function ui.initialize()
        local native = playerGui:FindFirstChild("ActivePets")
        local nativeFrame = native and native:FindFirstChild("Frame")
        local nativeScroll = nativeFrame and nativeFrame:FindFirstChild("ScrollingFrame")
        local template = nativeScroll and nativeScroll:FindFirstChild("Template")
        if not nativeFrame or not template then return false end
        local modules = {
            earnings=ReplicatedStorage.Shared.Util:FindFirstChild("AssetEarnings"),
            mutations=ReplicatedStorage.Shared.Modules:FindFirstChild("Mutations"),
            numbers=ReplicatedStorage.Packages.FormatNumber:FindFirstChild("Simple"),
            swapGradient=ReplicatedStorage.Shared.Utils:FindFirstChild("SwapGradient"),
            buttonFX=ReplicatedStorage.Client.UI.VFX:FindFirstChild("ButtonFX"),
            slideDock=ReplicatedStorage.Client.UI:FindFirstChild("SlideDock"),
        }
        for key, module in pairs(modules) do
            if module then local ok, value = pcall(require, module) if ok then ui[key] = value end end
        end
        local root = Instance.new("ScreenGui")
        root.Name, root.ResetOnSpawn = "CpioaStealPets", false
        root.IgnoreGuiInset, root.DisplayOrder = native.IgnoreGuiInset, native.DisplayOrder + 1
        root.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
        root.Enabled = false
        local frame = nativeFrame:Clone()
        stripScripts(frame)
        frame.Name = "Frame"
        frame.Visible = true
        frame.AnchorPoint = Vector2.new(1,0.5)
        frame.Position = UDim2.new(1,-20,0.52,0)
        ui.home = frame.Position
        frame.Parent = root
        local equipBest = frame:FindFirstChild("EquipBest")
        if equipBest then equipBest:Destroy() end
        local scroll = frame.ScrollingFrame
        for _, child in ipairs(scroll:GetChildren()) do
            if child:IsA("GuiObject") or child:IsA("UIListLayout") or child:IsA("UIGridLayout") then child:Destroy() end
        end
        scroll.AutomaticCanvasSize = Enum.AutomaticSize.None
        scroll.ElasticBehavior = Enum.ElasticBehavior.Never
        scroll.ScrollBarThickness = 5
        ui.screen, ui.frame, ui.scroll = root, frame, scroll
        ui.title, ui.cancelButton = frame.Header.Title, frame.Header.PlusEquip
        local filterButton = ui.cancelButton:Clone()
        stripScripts(filterButton)
        filterButton.Name = "BillionFilter"
        filterButton.AnchorPoint = Vector2.new(0.5,0.5)
        filterButton.Position = UDim2.fromScale(0.875,0.5)
        filterButton.Size = UDim2.fromScale(0.20,0.68)
        filterButton.Visible, filterButton.Active, filterButton.Selectable = true, true, true
        caption(filterButton,"B/s")
        filterButton.Parent = frame.Header
        ui.filterButton = filterButton
        ui.filterGradient = filterButton:FindFirstChildOfClass("UIGradient")
        ui.filterDefaultGradient = ui.filterGradient and ui.filterGradient.Color
        ui.filterDefaultColor = filterButton.BackgroundColor3
        connect(filterButton.Activated,function() ui.setBillionFilter(not ui.billionOnly) end)
        ui.cancelButton.AnchorPoint = Vector2.new(0.5,0.5)
        ui.cancelButton.Position = UDim2.fromScale(0.61,0.5)
        ui.cancelButton.Size = UDim2.fromScale(0.28,0.68)
        caption(ui.cancelButton, "Cancelar")
        ui.cancelButton.Visible = false
        connect(ui.cancelButton.Activated, ui.cancel)
        connect(frame.Close.Activated, function() ui.setOpen(false) end)
        ui.rowHeight = math.max(58, math.floor(template.AbsoluteSize.Y + 6))
        local empty = Instance.new("TextLabel")
        empty.Name, empty.BackgroundTransparency = "Empty", 1
        empty.Size, empty.Text = UDim2.new(1,-10,1,0), "Nenhum ovo disponivel"
        empty.TextColor3, empty.TextSize = Color3.new(1,1,1), 13
        empty.Font, empty.Parent = Enum.Font.GothamBold, scroll
        ui.empty = empty
        for i=1,14 do
            local row = template:Clone()
            stripScripts(row)
            row.Visible = false
            row:SetAttribute("PetListRowClone",nil)
            row.AutomaticSize = Enum.AutomaticSize.None
            local spacer = row.Spacer
            local holder = spacer.ButtonsHolder
            local action = holder.Unequip
            holder.Ride:Destroy()
            local layout = holder:FindFirstChildOfClass("UIListLayout")
            if layout then
                layout.FillDirection = Enum.FillDirection.Horizontal
                layout.SortOrder = Enum.SortOrder.LayoutOrder
                layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
                layout.VerticalAlignment = Enum.VerticalAlignment.Center
                layout.Padding = UDim.new(0.04,0)
            end
            action.Size = UDim2.new(0.9,0,0.8,0)
            action.LayoutOrder = 1
            action.Name, action.AutoLocalize = "Steal", false
            action.AnchorPoint = Vector2.new(0.5,0.5)
            action.Position = UDim2.fromScale(0.5,0.5)
            caption(action,"Steal")
            local data = {root=row, label=spacer.TextLabel, icon=spacer.Icon, action=action}
            connect(action.Activated,function()
                ui.select(data.uid)
            end)
            row.Parent = scroll
            animateButton(action)
            ui.rows[i] = data
        end
        connect(scroll:GetPropertyChangedSignal("CanvasPosition"),ui.renderRows)
        connect(scroll:GetPropertyChangedSignal("AbsoluteSize"),ui.renderRows)
        connect(gui:GetAttributeChangedSignal("StealPetsPanelEnabled"),function()
            ui.sync()
            if not flag("StealPetsPanelEnabled") then ui.cancel() end
        end)
        local save = eggs.saveMod
        if save and save.Changed then
            connect(save.Changed,function(field)
                if field=="Gamepasses" or field=="Products" then ui.rateEpoch+=1 end
            end)
        end
        root.Parent = playerGui
        i18n.watchRoot(root)
        ui.setBillionFilter(ui.billionOnly)
        animateButton(filterButton)
        animateButton(ui.cancelButton)
        animateButton(frame.Close)
        return true
    end
    function ui.sync()
        if cleaned then return end
        if not ui.screen and not ui.initialize() then return end
        ui.addIcon("GameHUD")
        ui.addIcon("TradmilHud")
        ui.bindDock()
        if not flag("StealPetsPanelEnabled") and (ui.open or ui.screen.Enabled) then ui.setOpen(false, true) end
    end
    function ui.tick(now)
        if now >= ui.nextLayout then ui.nextLayout = now + 0.5 ui.sync() end
        ui.refresh(now)
    end
    function ui.cleanup()
        closeDockInstant()
        for _, connection in ipairs(ui.links) do connection:Disconnect() end
        table.clear(ui.links)
        for button, release in pairs(ui.effects) do release() ui.effects[button] = nil end
        for _, icon in pairs(ui.icons) do icon:Destroy() end
        table.clear(ui.icons)
        if ui.screen then ui.screen:Destroy() end
        table.clear(ui.rows)
        table.clear(ui.items)
        ui.screen, ui.dock, ui.open = nil, nil, false
    end
    connect(gui:GetAttributeChangedSignal("StealPetsRevision"),ui.invalidate)
    ui.sync()
end


for _, attrName in ipairs({ "SpeedEnabled", "ObbyBypassEnabled", "AntiTrapEnabled", "InstantStealEnabled", "EggEspEnabled", "EggEspMissingIndex", "AutoStealEnabled", "FpsBoosterEnabled", "AntiAfkEnabled", "AutoEventsEnabled", "AutoFishingEnabled", "HideSkipGrowthEnabled", "AutoFarmEnabled" }) do
	table.insert(connections, gui:GetAttributeChangedSignal(attrName):Connect(function()
        if autoFarm.active and flag(attrName) and
            (attrName == "AutoStealEnabled" or attrName == "AutoEventsEnabled"
            or attrName == "AutoFishingEnabled" or attrName == "SpeedEnabled") then
            autoFarm.disable("Farm interrompido por outra opcao")
        end
		if attrName == "AntiTrapEnabled" then
			local _, humNow = getCharacterParts()
			applyHumanoidStunLock(humNow, flag("AntiTrapEnabled"))
			if flag("AntiTrapEnabled") then
				sweepTraps()
			else
				antiStun.lockUntil = 0
				antiStun.lockPos = nil
			end
		elseif attrName == "InstantStealEnabled" then
			eggs.sweepPrompts()
		elseif attrName == "EggEspEnabled" then
            eggs.invalidateEsp(true, true)
            if not flag("EggEspEnabled") then eggs.hideEspPool() end
		elseif attrName == "EggEspMissingIndex" then
            eggs.invalidateEsp(false, true)
            if flag("EggEspMissingIndex") and not flag("EggEspEnabled") then
                gui:SetAttribute("EggEspEnabled", true)
            end
        elseif attrName == "AutoFarmEnabled" then
            if flag("AutoFarmEnabled") then autoFarm.start() else autoFarm.stop("Farm desativado") end
		elseif attrName == "AutoStealEnabled" then
			if flag("AutoStealEnabled") then
				autoSteal.start()
			elseif not autoSteal.manualUid then
				autoSteal.stop(false)
			end
		elseif attrName == "FpsBoosterEnabled" then
			fpsBooster.sync()
		elseif attrName == "AntiAfkEnabled" then
			antiAfk.sync()
		elseif attrName == "AutoEventsEnabled" then
			autoEvents.sync()
		elseif attrName == "AutoFishingEnabled" then
			autoFish.sync()
		elseif attrName == "HideSkipGrowthEnabled" then
			hideSkipGrowth.sync()
		end
		syncAntiCheatBypass()
	end))
end

table.insert(connections, Workspace.ChildAdded:Connect(function(child)
	if child.Name == "SmartPromptPart" and flag("InstantStealEnabled") then
		local p = child:FindFirstChild("CarryAreaEgg")
		if p then
			eggs.patchPrompt(p)
		end
		task.defer(function()
			local p2 = child.Parent and child:FindFirstChild("CarryAreaEgg")
			if p2 then
				eggs.patchPrompt(p2)
			end
		end)
	end
end))

for _, tag in ipairs({ "PlacedTrap", "PlacedGravityDisruptor" }) do
	table.insert(connections, CollectionService:GetInstanceAddedSignal(tag):Connect(neutralizeTrap))
end
local transientFolder = Workspace:FindFirstChild("Transient")
if transientFolder then
	table.insert(connections, transientFolder.ChildAdded:Connect(function(child)
		if child.Name == "PlayerTrap" or child.Name == "MineTrap" then
			neutralizeTrap(child)
			task.defer(neutralizeTrap, child)
		end
	end))
end

table.insert(connections, UserInputService.InputBegan:Connect(function(inputObj, gameProcessed)
	if cleaned or UserInputService:GetFocusedTextBox() then
		return
	end
	if inputObj.KeyCode == Enum.KeyCode.RightShift then
		dragging = false
		panel.Visible = not panel.Visible
		return
	end
	if gameProcessed then
		return
	end
	if inputObj.KeyCode == Enum.KeyCode.V then
		gui:SetAttribute("SpeedEnabled", not flag("SpeedEnabled"))
	elseif inputObj.KeyCode == Enum.KeyCode.H then
		gui:SetAttribute("AutoStealEnabled", not flag("AutoStealEnabled"))
	end
end))

if localPlayer.Character then
	bindCharacter(localPlayer.Character)
end
table.insert(connections, localPlayer.CharacterAdded:Connect(function(char)
	wasSpeedMoving = false
	carry.isCarrying = false
	carry.areaId = nil
	carry.uid = nil
	carry.known = false
	bindCharacter(char)
	syncAntiCheatBypass()
end))

eggs.buildEspPool()
sweepTraps()
eggs.sweepPrompts()
hookEggCarry()
autoFarm.refreshCatalog()
eggs.bindEspSave()
refreshStealCount()
setStealStatus("Steal: pronto", Color3.fromRGB(175, 190, 208))
configFpsLabel.Text = "FPS: --"
fpsBooster.sync()
antiAfk.sync()
autoEvents.sync()
autoFish.sync()
hideSkipGrowth.sync()
syncAntiCheatBypass()

table.insert(connections, UserInputService.JumpRequest:Connect(function()
	antiStun.lastJumpAt = os.clock()
end))
table.insert(connections, localPlayer:GetAttributeChangedSignal("RagdollEndTime"):Connect(function()
	if not flag("AntiTrapEnabled") or autoSteal.active or autoFarm.moving or troll.active or cleaned then
		return
	end
	local endTime = tonumber(localPlayer:GetAttribute("RagdollEndTime"))
	if endTime and endTime > Workspace:GetServerTimeNow() then
		triggerAntiKnockback(0.75)
	end
end))
if RunService.PreSimulation then
	table.insert(connections, RunService.PreSimulation:Connect(function()
		enforceAntiKnockback(false)
	end))
else
	table.insert(connections, RunService.Stepped:Connect(function()
		enforceAntiKnockback(false)
	end))
end
if RunService.PostSimulation then
	table.insert(connections, RunService.PostSimulation:Connect(function()
		enforceAntiKnockback(true)
	end))
end

table.insert(connections, RunService.RenderStepped:Connect(function()
	if cleaned then
		return
	end
	fpsBooster.fpsFrames += 1
	local nowFps = os.clock()
	local dtFps = nowFps - fpsBooster.fpsClock
	if dtFps >= 0.5 then
		fpsBooster.fpsValue = math.floor((fpsBooster.fpsFrames / dtFps) + 0.5)
		fpsBooster.fpsFrames = 0
		fpsBooster.fpsClock = nowFps
		if configFpsLabel and configFpsLabel.Parent then
			configFpsLabel.Text = string.format("FPS: %d", fpsBooster.fpsValue)
		end
	end
	eggs.renderEsp()
end))

table.insert(connections, RunService.Heartbeat:Connect(function()
	if cleaned then
		return
	end

	local now = os.clock()
    eggs.updateEsp(now)
    stealPetsPanel.tick(now)
    missions.refresh(now)
	if flag("AntiTrapEnabled") and now - lastTrapSweep >= 0.1 then
		lastTrapSweep = now
		sweepTraps()
	end
	if flag("InstantStealEnabled") and now - eggs.lastPromptSweep >= 0.25 then
		eggs.lastPromptSweep = now
		eggs.sweepPrompts()
	end

	local char, hum, hrp = getCharacterParts()
	miscTrapLabel.Text = string.format("Traps neutras: %d", disarmedTraps)

	local needBypass = isSpeedBoostActive() or autoSteal.active or (autoEvents ~= nil and autoEvents.moving) or autoFarm.moving or missions.moving or troll.moving
	if acSuspendTable ~= nil then
		local desired = needBypass and true or nil
		if acSuspendTable[SUSPEND_TOKEN] ~= desired then
			acSuspendTable[SUSPEND_TOKEN] = desired
		end
		mainAcLabel.Text = needBypass and "Bypass AC: ativo" or "Bypass AC: pronto"
		mainAcLabel.TextColor3 = Color3.fromRGB(162, 224, 188)
	else
		mainAcLabel.Text = "Bypass AC: indisponivel"
		mainAcLabel.TextColor3 = Color3.fromRGB(230, 145, 130)
	end

	if now - eggs.lastUiRefresh >= 0.2 then
		eggs.lastUiRefresh = now
		plantAll.refreshButton()
		local missingOnly = flag("EggEspMissingIndex")
		local hasFilter = espSelectedCount > 0
		local idxTbl = missingOnly and eggs.getIndexTable() or nil
		local plantedSet = missingOnly and eggs.getPlantedSet() or nil
		local totalAvail, matchedAvail = 0, 0
		local bestMatched, bestMatchedScore = nil, -1
		for _, rec in pairs(eggs.byUid) do
			if rec and (rec.State == "Slot" or rec.State == "Dropped") then
				totalAvail += 1
				if (hasFilter or missingOnly) and eggs.matchesFilter(rec) and ((not missingOnly) or eggs.isMissingFromIndex(rec, idxTbl, plantedSet)) then
					matchedAvail += 1
					local s = eggs.scoreRecord(rec)
					if s > bestMatchedScore then
						bestMatchedScore = s
						bestMatched = rec
					end
				end
			end
		end
		if hasFilter then
			eggsCountLabel.Text = string.format("Alvos no mapa: %d/%d", matchedAvail, totalAvail)
			if bestMatched then
				local r = eggs.getMeta(bestMatched.AssetCategory)
				eggsBestLabel.Text = string.format("Achado: %s (R%d)", tostring(bestMatched.AssetCategory), r)
				eggsBestLabel.TextColor3 = Color3.fromRGB(162, 224, 188)
			else
				eggsBestLabel.Text = "Alvo: nenhum aqui"
				eggsBestLabel.TextColor3 = Color3.fromRGB(245, 220, 145)
			end
		elseif missingOnly then
			eggsCountLabel.Text = string.format("Faltam Indice: %d/%d", matchedAvail, totalAvail)
			if bestMatched then
				local r = eggs.getMeta(bestMatched.AssetCategory)
				eggsBestLabel.Text = string.format("Falta: %s (R%d)", tostring(bestMatched.AssetCategory), r)
				eggsBestLabel.TextColor3 = Color3.fromRGB(162, 224, 188)
			else
				eggsBestLabel.Text = "Indice: completo aqui"
				eggsBestLabel.TextColor3 = Color3.fromRGB(162, 224, 188)
			end
		else
			eggsCountLabel.Text = string.format("Ovos livres: %d", totalAvail)
			local best = eggs.getBestEgg()
			if best then
				local r = eggs.getMeta(best.AssetCategory)
				eggsBestLabel.Text = string.format("Melhor: %s (R%d)", tostring(best.AssetCategory), r)
				eggsBestLabel.TextColor3 = Color3.fromRGB(175, 190, 208)
			else
				eggsBestLabel.Text = "Melhor: --"
				eggsBestLabel.TextColor3 = Color3.fromRGB(175, 190, 208)
			end
		end
	end

	if not char or not hum or not hrp then
		miscWsLabel.Text = "WalkSpeed: --"
		return
	end
	miscWsLabel.Text = string.format("WalkSpeed: %.1f", hum.WalkSpeed)

	if carry.isCarrying then
		if autoSteal.active then
			mainCarryLabel.Text = string.format("Auto Steal: entregando (%.0f)", hum.WalkSpeed)
			mainCarryLabel.TextColor3 = Color3.fromRGB(162, 224, 188)
		else
			mainCarryLabel.Text = string.format("Ovo: %s", tostring(carry.areaId or "carregando"))
			mainCarryLabel.TextColor3 = Color3.fromRGB(162, 224, 188)
		end
	else
		mainCarryLabel.Text = "Ovo: livre"
		mainCarryLabel.TextColor3 = Color3.fromRGB(175, 190, 208)
	end

	if flag("AntiTrapEnabled") and not missions.current then
		clearTrapDebuffs(char, hum, hrp)
	end

	if autoSteal.active or missions.current ~= nil or troll.active then
		wasSpeedMoving = false
		return
	end

	if isSpeedBoostActive() and not hum.Sit then
		local moveDir = hum.MoveDirection
		local currentVel = hrp.AssemblyLinearVelocity
		if moveDir.Magnitude > 0.01 then
			local flat = Vector3.new(moveDir.X, 0, moveDir.Z)
			if flat.Magnitude > 0.001 then
				flat = flat.Unit
				local spd = numAttr("SpeedValue", 160)
				hrp.AssemblyLinearVelocity = Vector3.new(
					flat.X * spd,
					currentVel.Y,
					flat.Z * spd
				)
				wasSpeedMoving = true
			end
		elseif wasSpeedMoving then
			wasSpeedMoving = false
			hrp.AssemblyLinearVelocity = Vector3.new(0, currentVel.Y, 0)
		end
	else
		wasSpeedMoving = false
	end
end))

local function cleanup()
	if cleaned then
		return
	end
	cleaned = true
    troll.stop()
    grabDropControl.stopAuto()
    missions.stop("Missao interrompida")
	autoFarm.stop("Farm encerrado")
	autoSteal.stop(true)
	fpsBooster.disable(true)
	antiAfk.disable(true)
	autoEvents.disable(true)
	autoFish.disable(true)
	hideSkipGrowth.disable()
	plantAll.stop(true)
    serverBrowser.cleanup()
	eggs.restorePrompts()
    stealPetsPanel.cleanup()
    eggs.cleanupEsp()
	if acSuspendTable ~= nil then
		acSuspendTable[SUSPEND_TOKEN] = nil
	end
	if autoSteal.lockedAc then
		autoSteal.lockedAc = false
		setAcValidationLock(false)
	end
	clearCharConns()
	local _, humEnd = getCharacterParts()
	applyHumanoidStunLock(humEnd, false)
	antiStun.lockUntil = 0
	antiStun.lockPos = nil
	antiStun.lastSafePos = nil
	Workspace:SetAttribute("ClientObbyAntiTp", hadObbyAttr)
	for _, c in ipairs(eggSignalConns) do
		if c and c.Disconnect then
			pcall(function()
				c:Disconnect()
			end)
		end
	end
	table.clear(eggSignalConns)
	for _, connection in ipairs(connections) do
		pcall(function()
			connection:Disconnect()
		end)
	end
	table.clear(connections)
	if cameraConnection then
		pcall(function()
			cameraConnection:Disconnect()
		end)
		cameraConnection = nil
	end
    i18n.cleanup()
	if gui.Parent then
		gui:Destroy()
	end
	if env.CpioaCleanup == cleanup then
		env.CpioaCleanup = nil
	end
end

env.CpioaCleanup = cleanup
table.insert(connections, close.Activated:Connect(cleanup))
gui.Destroying:Connect(cleanup)


serverBrowser.replayTemplate = [==[-- made by Cpioa
if not game:IsLoaded() then
	game.Loaded:Wait()
end

local function getService(name)
	local svc = game:GetService(name)
	return cloneref and cloneref(svc) or svc
end

local Players = getService("Players")
local RunService = getService("RunService")
local UserInputService = getService("UserInputService")
local TweenService = getService("TweenService")
local CollectionService = getService("CollectionService")
local ReplicatedStorage = getService("ReplicatedStorage")
local HttpService = getService("HttpService")
local Lighting = getService("Lighting")
local Workspace = getService("Workspace")

local localPlayer = Players.LocalPlayer
while not localPlayer do
	task.wait(0.1)
	localPlayer = Players.LocalPlayer
end

local playerGui = localPlayer:WaitForChild("PlayerGui", 30)
if not playerGui then
	return
end

local env = type(getgenv) == "function" and getgenv() or _G
if type(env.CpioaCleanup) == "function" then
	pcall(env.CpioaCleanup)
end
if type(env.MilkMovementCleanup) == "function" then
	pcall(env.MilkMovementCleanup)
end

local previous = playerGui:FindFirstChild("CPIOA")
if previous then
	previous:Destroy()
end

local i18n = {
    language = env.CpioaLanguage == "EN" and "EN" or "PT",
    bindings = setmetatable({}, {__mode="k"}), roots = setmetatable({}, {__mode="k"}),
    aliases = {}, templates = {}, cache = {PT={},EN={}}, cacheCount = {PT=0,EN=0}, closed = false,
}

do
    local entries = {
        {"Troll", "Troll", "Troll"},
        {"INTERCEPTAR OVOS", "INTERCEPTAR OVOS", "INTERCEPT EGGS"},
        {"Derrubar quem carrega ovos", "Derrubar quem carrega ovos", "Knock eggs out of players’ hands"},
        {"Segue o mesmo jogador de perto, alternando armas ate ele soltar o ovo. Desative a opcao para interromper.", "Segue o mesmo jogador de perto, alternando armas até ele soltar o ovo. Desative a opção para interromper.", "Stays close to the same player, cycling weapons until they drop the egg. Disable this option to stop."},
        {"Troll desativado", "Troll desativado", "Troll disabled"},
        {"Aguardando os sistemas do Troll", "Aguardando os sistemas do Troll", "Waiting for Troll systems"},
        {"Aguardando jogadores carregarem ovos", "Aguardando jogadores carregarem ovos", "Waiting for players to pick up eggs"},
        {"Aguardando area com combate liberado", "Aguardando área com combate liberado", "Waiting for an area where combat is allowed"},
        {"Ovo solto; aguardando outro alvo", "Ovo solto; aguardando outro alvo", "Egg dropped; waiting for another target"},
        {"Alvo com ovo: %s", "Alvo com ovo: %s", "Egg carrier: %s"},
        {"Equipe uma arma de combate", "Equipe uma arma de combate", "Equip a combat weapon"},
        {"Troll: erro. Ative novamente.", "Troll: erro. Ative novamente.", "Troll: error. Enable it again."},
        {"Troll interrompido por outra automacao", "Troll interrompido por outra automação", "Troll interrupted by another automation"},
        {"Desative o Troll para coletar manualmente", "Desative o Troll para coletar manualmente", "Disable Troll before collecting manually"},
        {"Alternando armas contra o alvo", "Alternando armas contra o alvo", "Cycling weapons against the target"},
        {"Aguardando as armas recarregarem", "Aguardando as armas recarregarem", "Waiting for weapon cooldowns"},
        {"Desviando do golpe do alvo", "Desviando do golpe do alvo", "Dodging the target attack"},
        {"Retomando o ataque", "Retomando o ataque", "Resuming the attack"},
        {"Aguardando area segura para desviar", "Aguardando área segura para desviar", "Waiting for a safe place to dodge"},
        {"Auto", "Auto", "Auto"},
        {"Parar auto", "Parar auto", "Stop auto"},
        {"Pegar e Dropar (auto)", "Pegar e soltar (auto)", "Pick up and drop (auto)"},
        {"Auto: aguardando ovos", "Auto: aguardando ovos", "Auto: waiting for eggs"},
        {"Auto desativado", "Auto desativado", "Auto disabled"},
        {"Auto interrompido", "Auto interrompido", "Auto interrupted"},
        {"Auto interrompido por outra automacao", "Auto interrompido por outra automação", "Auto interrupted by another automation"},
        {"Auto: coleta demorou. Ative novamente.", "Auto: coleta demorou. Ative novamente.", "Auto: collection timed out. Enable it again."},
        {"Auto: erro. Ative novamente.", "Auto: erro. Ative novamente.", "Auto: error. Enable it again."},
        {"Desative as outras automacoes para iniciar", "Desative as outras automações para iniciar", "Disable other automations before starting"},
        {"Desative o Auto para coletar manualmente", "Desative o Auto para coletar manualmente", "Disable Auto before collecting manually"},
        {"Pegando a bateria da sala extra", "Pegando a bateria da sala extra", "Picking up the bonus room battery"},
        {"Instalando a bateria no receptor", "Instalando a bateria no receptor", "Inserting the battery into the receiver"},
        {"Coletando o bau de bonus", "Coletando o baú de bônus", "Collecting the bonus chest"},
        {"Resolvendo o cofre do bunker", "Resolvendo o cofre do bunker", "Cracking the bunker safe"},
        {"Resolvendo os simbolos da porta", "Resolvendo os símbolos da porta", "Solving the door symbols"},
        {"Coletando o tesouro alienigena", "Coletando o tesouro alienígena", "Collecting the alien cache"},
        {"Abrindo o cofre com o cartao", "Abrindo o cofre com o cartão", "Unlocking the vault with the keycard"},
        {"Coletando a recompensa do cofre", "Coletando a recompensa do cofre", "Collecting the vault reward"},
        {"Aguardando confirmacao do bonus do bunker", "Aguardando confirmação do bônus do bunker", "Waiting for bunker bonus confirmation"},
        {"Auto Cacadas Completo", "Auto Caçadas Completo", "Complete Auto Bounties"},
        {"Recompensas: circuitos, nucleos e cacadas", "Recompensas: circuitos, núcleos e caçadas", "Rewards: circuits, cores and bounties"},
        {"Localiza, escava, enfrenta o alvo, resolve desafios extras, coleta premios e entrega. Usa o cartao disponivel nos cofres.", "Localiza, escava, enfrenta o alvo, resolve desafios extras, coleta prêmios e entrega. Usa o cartão disponível nos cofres.", "Locates, digs, fights the target, solves bonus puzzles, collects rewards and turns in. Uses an available keycard for vaults."},
        {"Cacadas indisponiveis neste servidor", "Caçadas indisponíveis neste servidor", "Bounties unavailable on this server"},
        {"Speed insuficiente para iniciar cacadas", "Speed insuficiente para iniciar caçadas", "Not enough speed to start bounties"},
        {"Equipe uma arma para enfrentar a cacada", "Equipe uma arma para enfrentar a caçada", "Equip a weapon for the bounty"},
        {"Aguardando as ferramentas da cacada", "Aguardando as ferramentas da caçada", "Waiting for bounty tools"},
        {"Aguardando o Gunner aparecer", "Aguardando o Gunner aparecer", "Waiting for Gunner to appear"},
        {"Aguardando a entrada do bunker", "Aguardando a entrada do bunker", "Waiting for the bunker entrance"},
        {"Destravando a fechadura do bunker", "Destravando a fechadura do bunker", "Unlocking the bunker hatch"},
        {"Aguardando o interior do bunker", "Aguardando o interior do bunker", "Waiting for the bunker interior"},
        {"Enfrentando o alvo da cacada", "Enfrentando o alvo da caçada", "Fighting the bounty target"},
        {"Aguardando o alvo ou a confirmacao da captura", "Aguardando o alvo ou a confirmação da captura", "Waiting for the target or capture confirmation"},
        {"Coletando circuitos e nucleos do bunker", "Coletando circuitos e núcleos do bunker", "Collecting bunker circuits and cores"},
        {"Saindo do bunker para entregar a cacada", "Saindo do bunker para entregar a caçada", "Leaving the bunker to turn in the bounty"},
        {"Aguardando os sistemas das cacadas", "Aguardando os sistemas das caçadas", "Waiting for the bounty systems"},
        {"Aguardando personagem para retomar a cacada", "Aguardando personagem para retomar a caçada", "Waiting for character to resume the bounty"},
        {"Cacada pausada durante a invasao do evento", "Caçada pausada durante a invasão do evento", "Bounty paused during the event invasion"},
        {"Aguardando o contrato da cacada", "Aguardando o contrato da caçada", "Waiting for the bounty contract"},
        {"Entregando a cacada ao Gunner", "Entregando a caçada ao Gunner", "Turning in the bounty to Gunner"},
        {"Aguardando a proxima janela de cacadas", "Aguardando a próxima janela de caçadas", "Waiting for the next bounty window"},
        {"Aguardando entrada ou retorno ao bunker", "Aguardando entrada ou retorno ao bunker", "Waiting to enter or return to the bunker"},
        {"Proxima tempestade em %d:%02d", "Próxima tempestade em %d:%02d", "Next snowstorm in %d:%02d"},
        {"Encontrando o Gunner para iniciar as cacadas", "Encontrando o Gunner para iniciar as caçadas", "Meeting Gunner to start bounties"},
        {"Aguardando o Gunner liberar o proximo contrato", "Aguardando o Gunner liberar o próximo contrato", "Waiting for Gunner to issue the next contract"},
        {"Pegando o detector e a pa com o Gunner", "Pegando o detector e a pá com o Gunner", "Collecting the detector and shovel from Gunner"},
        {"Aguardando a localizacao do bunker", "Aguardando a localização do bunker", "Waiting for the bunker location"},
        {"Localizando o bunker com o detector", "Localizando o bunker com o detector", "Locating the bunker with the detector"},
        {"Escavando a entrada do bunker", "Escavando a entrada do bunker", "Digging out the bunker entrance"},
        {"Entrando no bunker da cacada", "Entrando no bunker da caçada", "Entering the bounty bunker"},
        {"Missoes", "Missões", "Quests"},
        {"MISSOES AUTOMATICAS", "MISSÕES AUTOMÁTICAS", "AUTOMATIC QUESTS"},
        {"Ative uma missao por vez. O progresso e salvo pelo jogo.", "Ative uma missão por vez. O progresso é salvo pelo jogo.", "Run one quest at a time. The game saves your progress."},
        {"Laboratorio abandonado", "Laboratório abandonado", "Abandoned laboratory"},
        {"Cachorro Echo", "Cachorro Echo", "Echo the dog"},
        {"Companheiro Wisp", "Companheiro Wisp", "Wisp companion"},
        {"Resgatar dragao", "Resgatar dragão", "Rescue the dragon"},
        {"Recompensa: Cryo Drill", "Recompensa: Cryo Drill", "Reward: Cryo Drill"},
        {"Recompensas: Haunted Rod + Train Pass", "Recompensas: Haunted Rod + Train Pass", "Rewards: Haunted Rod + Train Pass"},
        {"Recompensa: acesso a arvore encantada", "Recompensa: acesso à árvore encantada", "Reward: access to the enchanted tree"},
        {"Recompensa: dragao da missao inicial", "Recompensa: dragão da missão inicial", "Reward: starter quest dragon"},
        {"Entra no laboratorio, investiga o robo, resolve o codigo e pega a broca.", "Entra no laboratório, investiga o robô, resolve o código e pega a broca.", "Enters the laboratory, investigates the robot, solves the code and collects the drill."},
        {"Encontra os quatro objetos, acompanha Echo e completa a perseguicao.", "Encontra os quatro objetos, acompanha Echo e completa a perseguição.", "Finds the four items, follows Echo and completes the chase."},
        {"Coleta ovos, prepara a fusao e devolve o Wisp. A fusao consome 3 mascotes iguais, sem favorito e fora de uso.", "Coleta ovos, prepara a fusão e devolve o Wisp. A fusão consome 3 mascotes iguais, sem favorito e fora de uso.", "Collects eggs, prepares a fusion and returns the Wisp. Fusion consumes 3 matching pets that are unequipped and not favorites."},
        {"Executa as etapas e resgata as recompensas quando a missao estiver disponivel.", "Executa as etapas e resgata as recompensas quando a missão estiver disponível.", "Completes the steps and claims rewards when the quest is available."},
        {"Iniciar", "Iniciar", "Start"},
        {"Concluida", "Concluída", "Completed"},
        {"Indisponivel", "Indisponível", "Unavailable"},
        {"Missao concluida", "Missão concluída", "Quest completed"},
        {"Laboratorio indisponivel neste servidor", "Laboratório indisponível neste servidor", "Laboratory unavailable on this server"},
        {"Evento do cachorro desativado neste servidor", "Evento do cachorro desativado neste servidor", "Dog event disabled on this server"},
        {"Speed insuficiente para o evento do cachorro", "Speed insuficiente para o evento do cachorro", "Not enough speed for the dog event"},
        {"Conclua o tutorial do guarda primeiro", "Conclua o tutorial do guarda primeiro", "Complete the guard tutorial first"},
        {"Wisp indisponivel neste servidor", "Wisp indisponível neste servidor", "Wisp unavailable on this server"},
        {"Requer 50 bilhoes de speed", "Requer 50 bilhões de speed", "Requires 50 billion speed"},
        {"Floresta encantada ainda bloqueada", "Floresta encantada ainda bloqueada", "Enchanted forest still locked"},
        {"Missao do dragao indisponivel neste servidor", "Missão do dragão indisponível neste servidor", "Dragon quest unavailable on this server"},
        {"Pronta para iniciar", "Pronta para iniciar", "Ready to start"},
        {"Iniciando missao", "Iniciando missão", "Starting quest"},
        {"Finalizando a acao anterior", "Finalizando a ação anterior", "Finishing the previous action"},
        {"Missao interrompida", "Missão interrompida", "Quest stopped"},
        {"Servidor demorou para responder. Tente novamente.", "Servidor demorou para responder. Tente novamente.", "Server response timed out. Try again."},
        {"Falha na acao. Tentando novamente.", "Falha na ação. Tentando novamente.", "Action failed. Retrying."},
        {"Servidor recusou a etapa. Tentando novamente.", "Servidor recusou a etapa. Tentando novamente.", "Server rejected the step. Retrying."},
        {"Repetindo teleporte apos correcao de posicao", "Repetindo teleporte após correção de posição", "Retrying teleport after position correction"},
        {"Aguardando o mapa da missao", "Aguardando o mapa da missão", "Waiting for the quest map"},
        {"Entrando no laboratorio", "Entrando no laboratório", "Entering the laboratory"},
        {"Investigando o robo", "Investigando o robô", "Investigating the robot"},
        {"Resolvendo o codigo do computador", "Resolvendo o código do computador", "Solving the computer code"},
        {"Aguardando o codigo do laboratorio", "Aguardando o código do laboratório", "Waiting for the laboratory code"},
        {"Assistindo a gravacao do laboratorio", "Assistindo à gravação do laboratório", "Watching the laboratory recording"},
        {"Abrindo a passagem da estante", "Abrindo a passagem da estante", "Opening the bookshelf passage"},
        {"Pegando a Cryo Drill", "Pegando a Cryo Drill", "Collecting the Cryo Drill"},
        {"Aguardando ovos da etapa no mapa", "Aguardando ovos da etapa no mapa", "Waiting for quest eggs to spawn"},
        {"Coletando e entregando ovo da missao", "Coletando e entregando ovo da missão", "Collecting and delivering a quest egg"},
        {"Aguardando a base do jogador", "Aguardando a base do jogador", "Waiting for the player plot"},
        {"Plantando ovos para preparar a fusao", "Plantando ovos para preparar a fusão", "Planting eggs for fusion"},
        {"Abra espaco na base para os ovos", "Abra espaço na base para os ovos", "Make room for eggs in your plot"},
        {"Chocando ovos para preparar a fusao", "Chocando ovos para preparar a fusão", "Hatching eggs for fusion"},
        {"Aguardando crescimento natural dos ovos para a fusao", "Aguardando crescimento natural dos ovos para a fusão", "Waiting for fusion eggs to grow naturally"},
        {"Concluindo o nascimento do mascote", "Concluindo o nascimento do mascote", "Finishing the pet hatch"},
        {"Aguardando a fusao em andamento", "Aguardando a fusão em andamento", "Waiting for the current fusion"},
        {"Recebendo o ovo da fusao", "Recebendo o ovo da fusão", "Collecting the fusion egg"},
        {"Aguardando confirmacao da fusao", "Aguardando confirmação da fusão", "Waiting for fusion confirmation"},
        {"Esvazie a maquina de fusao antes de iniciar", "Esvazie a máquina de fusão antes de iniciar", "Empty the fusion machine before starting"},
        {"Buscando tres mascotes compativeis da floresta", "Buscando três mascotes compatíveis da floresta", "Finding three matching forest pets"},
        {"Aguardando moedas para a fusao", "Aguardando moedas para a fusão", "Waiting for coins for fusion"},
        {"Abra espaco no inventario de ovos", "Abra espaço no inventário de ovos", "Make room in your egg inventory"},
        {"Fundindo tres mascotes da floresta", "Fundindo três mascotes da floresta", "Fusing three forest pets"},
        {"Encontrando e aceitando a missao do Wisp", "Encontrando e aceitando a missão do Wisp", "Finding and accepting the Wisp quest"},
        {"Etapa %d/3 - progresso %d/%d", "Etapa %d/3 - progresso %d/%d", "Step %d/3 - progress %d/%d"},
        {"Aguardando uma etapa reconhecida pelo jogo", "Aguardando uma etapa reconhecida pelo jogo", "Waiting for a supported quest objective"},
        {"Levando o Wisp ate a arvore encantada", "Levando o Wisp até a árvore encantada", "Taking the Wisp to the enchanted tree"},
        {"Pescando e desviando das minas", "Pescando e desviando das minas", "Fishing and dodging sea mines"},
        {"Perseguicao interrompida. Tente novamente.", "Perseguição interrompida. Tente novamente.", "Chase stopped. Try again."},
        {"Entrando no evento do cachorro", "Entrando no evento do cachorro", "Entering the dog event"},
        {"Aguardando o portal do evento", "Aguardando o portal do evento", "Waiting for the event portal"},
        {"Aguardando o dialogo da missao", "Aguardando o diálogo da missão", "Waiting for the quest dialogue"},
        {"Conversando com Echo", "Conversando com Echo", "Talking to Echo"},
        {"Procurando os objetos perdidos de Echo", "Procurando os objetos perdidos de Echo", "Finding Echo's lost items"},
        {"Devolvendo os objetos para Echo", "Devolvendo os objetos para Echo", "Returning Echo's items"},
        {"Acompanhando Echo ate o pescador", "Acompanhando Echo até o pescador", "Following Echo to the fisherman"},
        {"Aguardando confirmacao do Train Pass", "Aguardando confirmação do Train Pass", "Waiting for Train Pass confirmation"},
        {"Resgatando recompensa da etapa do dragao", "Resgatando recompensa da etapa do dragão", "Claiming a dragon quest reward"},
        {"Abrindo o painel de resgate do dragao", "Abrindo o painel de resgate do dragão", "Opening the dragon rescue panel"},
        {"Desative as outras automacoes para iniciar a missao", "Desative as outras automações para iniciar a missão", "Stop other automations to start the quest"},
        {"Etapa recusada varias vezes. Tente novamente.", "Etapa recusada várias vezes. Tente novamente.", "Step rejected repeatedly. Try again."},
        {"Erro na missao. Tente novamente.", "Erro na missão. Tente novamente.", "Quest error. Try again."},
        {"Missao interrompida por outra automacao", "Missão interrompida por outra automação", "Quest stopped by another automation"},
        {"Main", "Principal", "Main"},
        {"Ovos", "Ovos", "Eggs"},
        {"Farm", "Automação", "Farm"},
        {"Misc", "Extras", "Misc"},
        {"Serve", "Servidores", "Servers"},
        {"Config", "Configurações", "Settings"},
        {"COLETA", "COLETA", "COLLECTION"},
        {"MOVIMENTO E PROTECAO", "MOVIMENTO E PROTEÇÃO", "MOVEMENT AND PROTECTION"},
        {"COLETA E INVENTARIO", "COLETA E INVENTÁRIO", "COLLECTION AND INVENTORY"},
        {"ESP E FILTROS", "ESP E FILTROS", "ESP AND FILTERS"},
        {"FARM E EVENTOS", "AUTOMAÇÃO E EVENTOS", "FARM AND EVENTS"},
        {"PROTECAO NOS EVENTOS", "PROTEÇÃO NOS EVENTOS", "EVENT PROTECTION"},
        {"DESEMPENHO", "DESEMPENHO", "PERFORMANCE"},
        {"SESSAO", "SESSÃO", "SESSION"},
        {"INTERFACE", "INTERFACE", "INTERFACE"},
        {"SERVIDORES PUBLICOS", "SERVIDORES PÚBLICOS", "PUBLIC SERVERS"},
        {"Esse Steal é para aqueles que tem o speed baixo e o autoSteal não esteja funcionando", "Use este roubo se sua velocidade for baixa e o roubo automático não estiver funcionando.", "Use this Steal if your speed is low and Auto Steal is not working."},
        {"Selecionar ovo", "Selecionar ovo", "Select egg"},
        {"Selecione um ovo", "Selecione um ovo", "Select an egg"},
        {"Selecione um ovo para iniciar", "Selecione um ovo para iniciar", "Select an egg to start"},
        {"Iniciar coleta", "Iniciar coleta", "Start collection"},
        {"Cancelar", "Cancelar", "Cancel"},
        {"Parar", "Parar", "Stop"},
        {"Executar", "Executar", "Run"},
        {"Todas", "Todas", "All"},
        {"Limpar", "Limpar", "Clear"},
        {"Buscar", "Buscar", "Search"},
        {"Atualizar", "Atualizar", "Refresh"},
        {"Entrar", "Entrar", "Join"},
        {"Entrando...", "Entrando...", "Joining..."},
        {"Resultados", "Resultados", "Results"},
        {"Mais resultados", "Mais resultados", "More results"},
        {"Maximo de jogadores", "Máximo de jogadores", "Maximum players"},
        {"0 = vazio | 1 = uma pessoa antes de voce entrar", "0 = vazio | 1 = uma pessoa antes de você entrar", "0 = empty | 1 = one player before you join"},
        {"Auto Steal [H]", "Roubo automático [H]", "Auto Steal [H]"},
        {"Target Priority", "Prioridade", "Target priority"},
        {"Prioridade", "Prioridade", "Priority"},
        {"Best Value", "Melhor valor", "Best value"},
        {"Minimum Income", "Renda mínima", "Minimum income"},
        {"Heaviest Weight", "Maior peso", "Heaviest weight"},
        {"Largest Size", "Maior tamanho", "Largest size"},
        {"Highest Rarity", "Maior raridade", "Highest rarity"},
        {"Indice", "Índice", "Index"},
        {"Mutations", "Mutações", "Mutations"},
        {"Highest Area", "Área mais alta", "Highest area"},
        {"Nearest", "Mais próximo", "Nearest"},
        {"Furthest", "Mais distante", "Furthest"},
        {"Min $/s", "Mín. $/s", "Min $/s"},
        {"Search values...", "Buscar opções...", "Search options..."},
        {"Speed (Velocity) [V]", "Velocidade [V]", "Speed [V]"},
        {"Velocidade [V]", "Velocidade [V]", "Speed [V]"},
        {"Anti-Trap / Stun / Ragdoll", "Proteção contra armadilhas e atordoamento", "Anti-trap / stun / ragdoll"},
        {"Instant Steal (Hold = 0)", "Roubo instantâneo (sem espera)", "Instant Steal (no hold)"},
        {"Instant Steal (sem espera)", "Roubo instantâneo (sem espera)", "Instant Steal (no hold)"},
        {"ESP de Ovos (nome / mut / dist)", "ESP de ovos (nome / mutações / distância)", "Egg ESP (name / mutations / distance)"},
        {"ESP de Ovos", "ESP de ovos", "Egg ESP"},
        {"ESP Categoria", "Categoria do ESP", "ESP category"},
        {"Categorias do ESP", "Categorias do ESP", "ESP categories"},
        {"Todas categorias", "Todas as categorias", "All categories"},
        {"Buscar categoria...", "Buscar categoria...", "Search categories..."},
        {"ESP So Faltando no Indice", "ESP: somente faltando no índice", "ESP: only missing from index"},
        {"Somente faltando no indice", "Somente faltando no índice", "Only missing from index"},
        {"Plantar Ovos do Inventario", "Plantar ovos do inventário", "Plant inventory eggs"},
        {"Painel Steal Pets", "Painel de roubo de mascotes", "Steal Pets panel"},
        {"Auto Farm Esteira + Ovo", "Automação: esteira + ovos", "Auto Farm: treadmill + eggs"},
        {"Valor minimo ($/s)", "Valor mínimo ($/s)", "Minimum value ($/s)"},
        {"Selecionar por", "Selecionar por", "Collect by"},
        {"Raridade", "Raridade", "Rarity"},
        {"Valor", "Valor", "Value"},
        {"Qualquer raridade, acima do valor informado.", "Qualquer raridade, acima do valor informado.", "Any rarity, above the entered value."},
        {"Coleta somente as raridades selecionadas.", "Coleta somente as raridades selecionadas.", "Collects only the selected rarities."},
        {"Escolha o modo e ative o Farm", "Escolha o modo e ative a automação", "Choose a mode and enable Auto Farm"},
        {"Ex.: 1k, 1m, 1b", "Ex.: 1k, 1m, 1b", "E.g. 1k, 1m, 1b"},
        {"Raridades", "Raridades", "Rarities"},
        {"Selecione raridades", "Selecione raridades", "Select rarities"},
        {"Selecione uma ou mais", "Selecione uma ou mais", "Select one or more"},
        {"Selecione raridades e ative o Farm", "Selecione raridades e ative a automação", "Select rarities and enable Auto Farm"},
        {"Desarmar Obby Anti-TP (eventos)", "Proteção contra teleporte nos eventos", "Event anti-teleport protection"},
        {"Auto Farm Eventos (estrelas / drops)", "Coleta de eventos (estrelas / itens)", "Event farming (stars / drops)"},
        {"Auto Farm de Eventos", "Coleta automática de eventos", "Auto event farming"},
        {"Auto Pescaria (cast perfeito)", "Pesca automática (arremesso perfeito)", "Auto fishing (perfect cast)"},
        {"Auto Pescaria", "Pesca automática", "Auto fishing"},
        {"Protecao nos eventos (anti-TP)", "Proteção nos eventos (anti-TP)", "Event protection (anti-TP)"},
        {"FPS Booster (graficos leves)", "Otimizar FPS (gráficos leves)", "FPS boost (low graphics)"},
        {"FPS Booster", "Otimizar FPS", "FPS boost"},
        {"Anti-AFK (sem kick / sem idle)", "Anti-inatividade (sem expulsão por inatividade)", "Anti-AFK (no idle kick)"},
        {"Anti-AFK", "Anti-inatividade", "Anti-AFK"},
        {"Ocultar Pular Crescimento", "Ocultar pular crescimento", "Hide skip growth"},
        {"Pegar e Dropar (1 ovo)", "Pegar e soltar (1 ovo)", "Pick up and drop (1 egg)"},
        {"Steal", "Roubar", "Steal"},
        {"Coletando", "Coletando", "Collecting"},
        {"Dropando", "Soltando", "Dropping"},
        {"Aguarde", "Aguarde", "Wait"},
        {"Ignorado", "Ignorado", "Ignored"},
        {"B/s", "B/s", "B/s"},
        {"Common", "Comum", "Common"},
        {"Uncommon", "Incomum", "Uncommon"},
        {"SuperRare", "Super-raro", "Super rare"},
        {"Rare", "Raro", "Rare"},
        {"Epic", "Épico", "Epic"},
        {"Legendary", "Lendário", "Legendary"},
        {"Mythic", "Mítico", "Mythic"},
        {"Squishy God", "Deus Squishy", "Squishy God"},
        {"BrainrotGod", "Deus Squishy", "Squishy God"},
        {"Rainbow", "Arco-íris", "Rainbow"},
        {"Prismatic", "Arco-íris", "Rainbow"},
        {"Cosmic", "Cósmico", "Cosmic"},
        {"Secret", "Secreto", "Secret"},
        {"Eternal", "Eterno", "Eternal"},
        {"Limited", "Limitado", "Limited"},
        {"Divine", "Divino", "Divine"},
        {"Transcendent", "Transcendente", "Transcendent"},
        {"Titan", "Titã", "Titan"},
        {"Light & Dark", "Luz e Escuridão", "Light & Dark"},
        {"LightDark", "Luz e Escuridão", "Light & Dark"},
        {"OK", "OK", "OK"},
        {"PT/EN", "PT/EN", "PT/EN"},
        {"CPIOA", "CPIOA", "CPIOA"},
        {"I", "I", "I"},
        {"F", "F", "F"},
        {"Falha na consulta. Tente atualizar.", "Falha na consulta. Tente atualizar.", "Query failed. Try refreshing."},
        {"Consultas limitadas. Aguarde e tente novamente.", "Consultas limitadas. Aguarde e tente novamente.", "Too many requests. Wait and try again."},
        {"Consulta recusada (HTTP %s).", "Consulta recusada (HTTP %s).", "Request rejected (HTTP %s)."},
        {"Consulta recusada pelo servidor.", "Consulta recusada pelo servidor.", "The server rejected the request."},
        {"Consulta HTTP indisponivel neste executor.", "Consulta HTTP indisponível neste executor.", "HTTP requests are unavailable in this executor."},
        {"Resposta de servidores invalida.", "Resposta de servidores inválida.", "Invalid server response."},
        {"%d/%d jogadores", "%d/%d jogadores", "%d/%d players"},
        {"%s | com voce: %d", "%s | com você: %d", "%s | with you: %d"},
        {"Busca interrompida. Clique em Atualizar.", "Busca interrompida. Clique em Atualizar.", "Search stopped. Click Refresh."},
        {"Resultados: %d | busca interrompida", "Resultados: %d | busca interrompida", "Results: %d | search stopped"},
        {"Clique em Buscar para consultar este limite.", "Clique em Buscar para consultar este limite.", "Click Search to query this player limit."},
        {"Aguarde 2 segundos entre consultas.", "Aguarde 2 segundos entre consultas.", "Wait 2 seconds between requests."},
        {"Buscando servidores...", "Buscando servidores...", "Searching for servers..."},
        {"Consultando servidores publicos...", "Consultando servidores públicos...", "Querying public servers..."},
        {"A consulta demorou demais. Tente novamente.", "A consulta demorou demais. Tente novamente.", "The request took too long. Try again."},
        {"Tempo de consulta esgotado.", "Tempo de consulta esgotado.", "Request timed out."},
        {"Nenhum servidor vazio encontrado.", "Nenhum servidor vazio encontrado.", "No empty servers found."},
        {"Nenhum servidor com ate 1 jogador encontrado.", "Nenhum servidor com até 1 jogador encontrado.", "No servers with up to 1 player found."},
        {"Resultados: %d", "Resultados: %d", "Results: %d"},
        {"Destino invalido para reexecucao.", "Destino inválido para reexecução.", "Invalid destination for script reload."},
        {"Reexecucao apos troca indisponivel neste executor.", "Reexecução após troca indisponível neste executor.", "This executor cannot reload scripts after switching servers."},
        {"Script ainda carregando. Tente novamente.", "O script ainda está carregando. Tente novamente.", "The script is still loading. Try again."},
        {"Copia de reexecucao invalida. Execute a versao atualizada.", "Cópia de reexecução inválida. Execute a versão atualizada.", "Invalid reload copy. Run the updated version."},
        {"Falha ao preparar reexecucao. Tente novamente.", "Falha ao preparar reexecução. Tente novamente.", "Could not prepare script reload. Try again."},
        {"Conferindo a lotacao do servidor...", "Conferindo a lotação do servidor...", "Checking server capacity..."},
        {"Entrada demorou demais. Atualize a lista.", "A entrada demorou demais. Atualize a lista.", "Joining took too long. Refresh the list."},
        {"Servidor mudou ou saiu da lista. Atualize.", "O servidor mudou ou saiu da lista. Atualize.", "The server changed or left the list. Refresh."},
        {"Entrando... reexecucao do script preparada.", "Entrando... reexecução do script preparada.", "Joining... script reload is ready."},
        {"Falha ao iniciar a entrada. Tente novamente.", "Falha ao iniciar a entrada. Tente novamente.", "Could not start joining. Try again."},
        {"Clique em Buscar para procurar servidores.", "Clique em Buscar para procurar servidores.", "Click Search to find servers."},
        {"Entrada recusada. Atualize e escolha outro servidor.", "Entrada recusada. Atualize e escolha outro servidor.", "Join rejected. Refresh and choose another server."},
        {"Steal: pronto", "Roubo: pronto", "Steal: ready"},
        {"Entregues: %d", "Entregues: %d", "Delivered: %d"},
        {"Steal: voltando rapido...", "Roubo: voltando rápido...", "Steal: returning quickly..."},
        {"Steal: relay na entrada...", "Roubo: transferência na entrada...", "Steal: entrance relay..."},
        {"Steal: resetando base...", "Roubo: retornando à base...", "Steal: resetting to base..."},
        {"Steal: %s (%s)", "Roubo: %s (%s)", "Steal: %s (%s)"},
        {"Steal: void reset (%s)", "Roubo: reiniciando posição (%s)", "Steal: void reset (%s)"},
        {"Steal: reset sem resposta; recuperando", "Roubo: reinício sem resposta; recuperando", "Steal: reset did not respond; recovering"},
        {"Steal: inventario cheio", "Roubo: inventário cheio", "Steal: inventory full"},
        {"Teste cancelado", "Teste cancelado", "Test cancelled"},
        {"Farm interrompido para Auto Steal", "Automação interrompida para o roubo automático", "Farm stopped for Auto Steal"},
        {"Steal: aguardando char", "Roubo: aguardando personagem", "Steal: waiting for character"},
        {"Steal: sem EggState", "Roubo: estado dos ovos indisponível", "Steal: egg state unavailable"},
        {"Steal: recuperando posicao", "Roubo: recuperando posição", "Steal: recovering position"},
        {"Steal: sem ovo >= %s/s", "Roubo: nenhum ovo com renda >= %s/s", "Steal: no egg earning >= %s/s"},
        {"Steal: sem ovo faltando", "Roubo: nenhum ovo faltando no índice", "Steal: no missing egg found"},
        {"Steal: sem ovos no corredor", "Roubo: nenhum ovo no corredor", "Steal: no eggs in the corridor"},
        {"Steal: erro - %s", "Roubo: erro - %s", "Steal: error - %s"},
        {"Desative o Farm para coletar manualmente", "Desative a automação para coletar manualmente", "Disable Auto Farm to collect manually"},
        {"Alvo invalido", "Alvo inválido", "Invalid target"},
        {"Aguarde ou cancele a coleta atual", "Aguarde ou cancele a coleta atual", "Wait for or cancel the current collection"},
        {"Ovo marcado para ficar no chao", "Ovo marcado para ficar no chão", "Egg marked to stay on the ground"},
        {"Esse ovo nao esta mais disponivel", "Esse ovo não está mais disponível", "This egg is no longer available"},
        {"Ovo fora do corredor suportado", "Ovo fora do corredor suportado", "Egg outside the supported corridor"},
        {"Aguardando personagem", "Aguardando personagem", "Waiting for character"},
        {"EggState indisponivel", "Estado dos ovos indisponível", "Egg state unavailable"},
        {"Entregue o ovo atual primeiro", "Entregue o ovo atual primeiro", "Deliver the current egg first"},
        {"Steal: alvo selecionado", "Roubo: alvo selecionado", "Steal: target selected"},
        {"Ovo entregue", "Ovo entregue", "Egg delivered"},
        {"Coleta nao concluida", "Coleta não concluída", "Collection incomplete"},
        {"Erro: %s", "Erro: %s", "Error: %s"},
        {"Steal: %s", "Roubo: %s", "Steal: %s"},
        {"Teste: %s", "Teste: %s", "Test: %s"},
        {"Ovo indisponivel ou fora do corredor", "Ovo indisponível ou fora do corredor", "Egg unavailable or outside the corridor"},
        {"Aguardando estado do ovo", "Aguardando estado do ovo", "Waiting for egg state"},
        {"Entregue o outro ovo primeiro", "Entregue o outro ovo primeiro", "Deliver the other egg first"},
        {"Confirmacao de entrega indisponivel", "Confirmação de entrega indisponível", "Delivery confirmation unavailable"},
        {"Farm ativo", "Automação ativa", "Auto Farm is active"},
        {"Falha ao iniciar teste", "Falha ao iniciar teste", "Could not start the test"},
        {"Falha ao iniciar confirmacao de entrega", "Falha ao iniciar confirmação de entrega", "Could not start delivery confirmation"},
        {"Teste: coleta persistente iniciada", "Teste: coleta persistente iniciada", "Test: persistent collection started"},
        {"iniciando", "iniciando", "starting"},
        {"personagem", "personagem", "character"},
        {"aguardando estado", "aguardando estado", "waiting for state"},
        {"entregando", "entregando", "delivering"},
        {"recuperando", "recuperando", "recovering"},
        {"pegando", "pegando", "picking up"},
        {"mochila cheia", "mochila cheia", "backpack full"},
        {"aguardando ovo", "aguardando ovo", "waiting for egg"},
        {"aguardando", "aguardando", "waiting"},
        {"Ovo carregado mudou", "O ovo carregado mudou", "The carried egg changed"},
        {"Teste encerrado", "Teste encerrado", "Test ended"},
        {"Erro durante teste", "Erro durante o teste", "Error during the test"},
        {"Acao cancelada", "Ação cancelada", "Action cancelled"},
        {"Ovo carregado nao confirmado", "Ovo carregado não confirmado", "Carried egg not confirmed"},
        {"Personagem indisponivel", "Personagem indisponível", "Character unavailable"},
        {"Ponto de drop indisponivel", "Ponto para soltar indisponível", "Drop point unavailable"},
        {"Retorno para o drop interrompido", "Retorno para soltar interrompido", "Return to drop point interrupted"},
        {"Ponto de drop inacessivel", "Ponto para soltar inacessível", "Drop point unreachable"},
        {"Ovo nao esta mais sendo carregado", "O ovo não está mais sendo carregado", "The egg is no longer being carried"},
        {"Servidor nao confirmou o pedido de drop", "O servidor não confirmou o pedido para soltar", "The server did not confirm the drop request"},
        {"Ovo foi recolhido antes da confirmacao", "O ovo foi recolhido antes da confirmação", "The egg was collected before confirmation"},
        {"Ovo deixado no chao", "Ovo deixado no chão", "Egg left on the ground"},
        {"Drop sem confirmacao; ovo continua ignorado", "Sem confirmação ao soltar; ovo continua ignorado", "Drop not confirmed; egg remains ignored"},
        {"Script encerrado", "Script encerrado", "Script unloaded"},
        {"Aguarde ou cancele a acao atual", "Aguarde ou cancele a ação atual", "Wait for or cancel the current action"},
        {"Funcao de drop indisponivel", "Função de soltar indisponível", "Drop function unavailable"},
        {"Estado do ovo indisponivel", "Estado do ovo indisponível", "Egg state unavailable"},
        {"Solte ou entregue o ovo atual primeiro", "Solte ou entregue o ovo atual primeiro", "Drop or deliver the current egg first"},
        {"Nenhum ovo disponivel para esta prioridade", "Nenhum ovo disponível para esta prioridade", "No egg available for this priority"},
        {"Ovo ja marcado para ficar no chao", "Ovo já marcado para ficar no chão", "Egg already marked to stay on the ground"},
        {"Pegando e levando ao ponto de drop", "Pegando e levando ao ponto para soltar", "Picking up and taking to the drop point"},
        {"Ovo nao esta mais disponivel", "O ovo não está mais disponível", "The egg is no longer available"},
        {"Nao foi possivel pegar o ovo", "Não foi possível pegar o ovo", "Could not pick up the egg"},
        {"Acao nao concluida", "Ação não concluída", "Action incomplete"},
        {"Erro ao pegar e dropar", "Erro ao pegar e soltar", "Error picking up and dropping"},
        {"%d categorias", "%d categorias", "%d categories"},
        {"%s  (R%d | %d ovos)", "%s  (R%d | %d ovos)", "%s  (R%d | %d eggs)"},
        {"%s  (R%d)", "%s  (R%d)", "%s  (R%d)"},
        {"[NOVO]", "[NOVO]", "[NEW]"},
        {"[ALVO]", "[ALVO]", "[TARGET]"},
        {"Boost: ativo (%d)", "Otimização: ativa (%d)", "Boost: active (%d)"},
        {"Boost: desligado", "Otimização: desligada", "Boost: off"},
        {"Anti-AFK: ativo", "Anti-inatividade: ativo", "Anti-AFK: active"},
        {"Anti-AFK: desligado", "Anti-inatividade: desligado", "Anti-AFK: off"},
        {"Pulsos: %d | Bloq: %d", "Pulsos: %d | Bloqueios: %d", "Pulses: %d | Blocked: %d"},
        {"Eventos: pena (%d)", "Eventos: penas (%d)", "Events: feathers (%d)"},
        {"Eventos: drops (%d)", "Eventos: itens (%d)", "Events: drops (%d)"},
        {"Eventos: estrela caindo", "Eventos: estrela caindo", "Events: star falling"},
        {"Eventos: pegando estrela", "Eventos: pegando estrela", "Events: collecting star"},
        {"Eventos: borboleta (%d)", "Eventos: borboletas (%d)", "Events: butterflies (%d)"},
        {"Eventos: ativo (%d)", "Eventos: ativo (%d)", "Events: active (%d)"},
        {"Eventos: desligado", "Eventos: desligado", "Events: off"},
        {"Eventos: estrela (%d)", "Eventos: estrelas (%d)", "Events: stars (%d)"},
        {"Pesca: desligado", "Pesca: desligada", "Fishing: off"},
        {"Pesca: iniciando (%d)", "Pesca: iniciando (%d)", "Fishing: starting (%d)"},
        {"Pesca: pausa (steal)", "Pesca: pausada durante o roubo", "Fishing: paused for Steal"},
        {"Pesca: remotes indisponiveis", "Pesca: comunicação indisponível", "Fishing: communication unavailable"},
        {"Pesca: fechada no servidor", "Pesca: fechada no servidor", "Fishing: closed on this server"},
        {"Pesca: va a dimensao", "Pesca: vá à dimensão", "Fishing: go to the dimension"},
        {"Pesca: velocidade baixa", "Pesca: velocidade baixa", "Fishing: speed too low"},
        {"Pesca: aguardando boneco", "Pesca: aguardando personagem", "Fishing: waiting for character"},
        {"Pesca: sem vara na mochila", "Pesca: nenhuma vara na mochila", "Fishing: no rod in backpack"},
        {"Pesca: aproxime da agua", "Pesca: aproxime-se da água", "Fishing: move closer to the water"},
        {"Pesca: carregando (%d)", "Pesca: carregando (%d)", "Fishing: charging (%d)"},
        {"Pesca: %s", "Pesca: %s", "Fishing: %s"},
        {"Pesca: nada (%d)", "Pesca: nenhuma captura (%d)", "Fishing: no catch (%d)"},
        {"Pesca: esperando (%d)", "Pesca: esperando (%d)", "Fishing: waiting (%d)"},
        {"Pesca: puxando (%d)", "Pesca: recolhendo (%d)", "Fishing: reeling (%d)"},
        {"Pesca: %d | %s", "Pesca: %d | %s", "Fishing: %d | %s"},
        {"Pesca: mochila cheia", "Pesca: mochila cheia", "Fishing: backpack full"},
        {"Pesca: escapou (%d)", "Pesca: escapou (%d)", "Fishing: escaped (%d)"},
        {"falhou", "falhou", "failed"},
        {"ok", "ok", "ok"},
        {"delivery failed", "a entrega falhou", "delivery failed"},
        {"inventory is full", "inventário cheio", "inventory is full"},
        {"skip growth", "pular crescimento", "skip growth"},
        {"pular crescimento", "pular crescimento", "skip growth"},
        {"Plantar (%d)", "Plantar (%d)", "Plant (%d)"},
        {"Plantio cancelado", "Plantio cancelado", "Planting cancelled"},
        {"Modulos de plantio indisponiveis", "Módulos de plantio indisponíveis", "Planting modules unavailable"},
        {"Base nao encontrada", "Base não encontrada", "Base not found"},
        {"Nenhum ovo no inventario", "Nenhum ovo no inventário", "No eggs in inventory"},
        {"Parar (%d/%d)", "Parar (%d/%d)", "Stop (%d/%d)"},
        {"Plantando %d/%d...", "Plantando %d/%d...", "Planting %d/%d..."},
        {"sem espaco na base", "sem espaço na base", "no space at the base"},
        {"limite da base atingido", "limite da base atingido", "base limit reached"},
        {"Plantados: %d (%s)", "Plantados: %d (%s)", "Planted: %d (%s)"},
        {"Plantados: %d/%d", "Plantados: %d/%d", "Planted: %d/%d"},
        {"Entregues: %d  |  No lote: %d", "Entregues: %d  |  No lote: %d", "Delivered: %d  |  In batch: %d"},
        {"1 selecionada", "1 selecionada", "1 selected"},
        {"%d selecionadas", "%d selecionadas", "%d selected"},
        {"acao da esteira indisponivel", "ação da esteira indisponível", "treadmill action unavailable"},
        {"aguardando servidor", "aguardando servidor", "waiting for server"},
        {"Saindo da esteira", "Saindo da esteira", "Leaving the treadmill"},
        {"Mochila cheia; treinando na esteira", "Mochila cheia; treinando na esteira", "Backpack full; training on the treadmill"},
        {"Treinando na esteira", "Treinando na esteira", "Training on the treadmill"},
        {"Aguardando a esteira da sua base", "Aguardando a esteira da sua base", "Waiting for your base treadmill"},
        {"Voltando para a esteira", "Voltando para a esteira", "Returning to the treadmill"},
        {"aguardando liberacao", "aguardando liberação", "waiting for access"},
        {"aguardando confirmacao", "aguardando confirmação", "waiting for confirmation"},
        {"Esteira: %s", "Esteira: %s", "Treadmill: %s"},
        {"Coletando ovo: %s", "Coletando ovo: %s", "Collecting egg: %s"},
        {"ovo indisponivel", "ovo indisponível", "egg unavailable"},
        {"nova tentativa depois", "tentar novamente depois", "retry later"},
        {"coleta interrompida", "coleta interrompida", "collection interrupted"},
        {"cancelado", "cancelado", "cancelled"},
        {"ocupado", "ocupado", "busy"},
        {"Farm desativado", "Automação desativada", "Auto Farm disabled"},
        {"Iniciando Farm", "Iniciando automação", "Starting Auto Farm"},
        {"Aguardando os sistemas do jogo", "Aguardando os sistemas do jogo", "Waiting for game systems"},
        {"Aguardando estado dos ovos", "Aguardando estado dos ovos", "Waiting for egg state"},
        {"Aguardando identificacao do ovo", "Aguardando identificação do ovo", "Waiting for egg identification"},
        {"Aguardando saida da esteira", "Aguardando saída da esteira", "Waiting to leave the treadmill"},
        {"Farm cancelado", "Automação cancelada", "Auto Farm cancelled"},
        {"Farm: erro; ative novamente", "Automação: erro; ative novamente", "Auto Farm: error; enable it again"},
        {"Coletando: %s", "Coletando: %s", "Collecting: %s"},
        {"Coleta interrompida por outra opcao", "Coleta interrompida por outra opção", "Collection interrupted by another option"},
        {"%s (indisponivel)", "%s (indisponível)", "%s (unavailable)"},
        {"Coleta em andamento", "Coleta em andamento", "Collection in progress"},
        {"Iniciando...", "Iniciando...", "Starting..."},
        {"%s  |  %.0f studs", "%s  |  %.0f unidades", "%s  |  %.0f studs"},
        {"Aguarde a coleta atual", "Aguarde a coleta atual", "Wait for the current collection"},
        {"Ovo indisponivel", "Ovo indisponível", "Egg unavailable"},
        {"Ovo selecionado; pressione iniciar coleta", "Ovo selecionado; pressione iniciar coleta", "Egg selected; press Start collection"},
        {"Acao indisponivel", "Ação indisponível", "Action unavailable"},
        {"Selecione um ovo primeiro", "Selecione um ovo primeiro", "Select an egg first"},
        {"Desative o Farm para iniciar", "Desative a automação para iniciar", "Disable Auto Farm to start"},
        {"Tentando ate confirmar a entrega", "Tentando até confirmar a entrega", "Retrying until delivery is confirmed"},
        {"Coleta encerrada", "Coleta encerrada", "Collection ended"},
        {"Coleta cancelada", "Coleta cancelada", "Collection cancelled"},
        {"Coletando o ovo selecionado...", "Coletando o ovo selecionado...", "Collecting the selected egg..."},
        {"%d Pets", "%d Mascotes", "%d Pets"},
        {"Nenhum pet com $1B/s ou mais", "Nenhum mascote com $1B/s ou mais", "No pet earning $1B/s or more"},
        {"Nenhum ovo disponivel", "Nenhum ovo disponível", "No egg available"},
        {"Farm interrompido por outra opcao", "Automação interrompida por outra opção", "Auto Farm interrupted by another option"},
        {"FPS: --", "FPS: --", "FPS: --"},
        {"FPS: %d", "FPS: %d", "FPS: %d"},
        {"Traps neutras: %d", "Armadilhas neutralizadas: %d", "Traps neutralized: %d"},
        {"Bypass AC: ativo", "Proteção de movimento: ativa", "Movement protection: active"},
        {"Bypass AC: pronto", "Proteção de movimento: pronta", "Movement protection: ready"},
        {"Bypass AC: indisponivel", "Proteção de movimento: indisponível", "Movement protection: unavailable"},
        {"Alvos no mapa: %d/%d", "Alvos no mapa: %d/%d", "Targets on map: %d/%d"},
        {"Achado: %s (R%d)", "Encontrado: %s (R%d)", "Found: %s (R%d)"},
        {"Alvo: nenhum aqui", "Alvo: nenhum aqui", "Target: none here"},
        {"Faltam Indice: %d/%d", "Faltam no índice: %d/%d", "Missing from index: %d/%d"},
        {"Falta: %s (R%d)", "Falta: %s (R%d)", "Missing: %s (R%d)"},
        {"Indice: completo aqui", "Índice: completo aqui", "Index: complete here"},
        {"Ovos livres: %d", "Ovos livres: %d", "Available eggs: %d"},
        {"Melhor: %s (R%d)", "Melhor: %s (R%d)", "Best: %s (R%d)"},
        {"Melhor: --", "Melhor: --", "Best: --"},
        {"WalkSpeed: --", "Velocidade: --", "Walk speed: --"},
        {"WalkSpeed: %.1f", "Velocidade: %.1f", "Walk speed: %.1f"},
        {"Auto Steal: entregando (%.0f)", "Roubo automático: entregando (%.0f)", "Auto Steal: delivering (%.0f)"},
        {"Ovo: %s", "Ovo: %s", "Egg: %s"},
        {"Ovo: livre", "Ovo: livre", "Egg: none"},
        {"carregando", "carregando", "carrying"},
        {"Farm encerrado", "Automação encerrada", "Auto Farm ended"},
        {"Erro na acao. Tente novamente.", "Erro na ação. Tente novamente.", "Action failed. Try again."},
        {"Pets", "Mascotes", "Pets"},
        {"PETS", "MASCOTES", "PETS"},
        {"Steal Pets", "Roubar mascotes", "Steal Pets"},
        {"ativo", "ativo", "active"},
        {"desligado", "desligado", "off"},
        {"pronto", "pronto", "ready"},
        {"indisponivel", "indisponível", "unavailable"},
    }
    local function escapePattern(value)
        return (value:gsub("([%^%$%(%)%%%.%[%]%*%+%-%?])","%%%1"))
    end
    local function compileTemplate(value)
        local pattern,offset,kinds,prefix = {},1,{},nil
        while true do
            local first,last,kind = value:find("%%[%d%.%-%+]*([sdf])",offset)
            if not first then table.insert(pattern,escapePattern(value:sub(offset))) break end
            local literal = value:sub(offset,first-1)
            if prefix == nil then prefix = literal end
            table.insert(pattern,escapePattern(literal))
            table.insert(pattern,kind == "s" and "(.-)" or "([%d%+%-%.,]+)")
            table.insert(kinds,kind)
            offset = last+1
        end
        if #kinds == 0 then return nil end
        return "^"..table.concat(pattern).."$",kinds,prefix or ""
    end
    local seenTemplates = {}
    for _,entry in ipairs(entries) do i18n.aliases[entry[1]] = entry end
    for _,entry in ipairs(entries) do
        for index=1,3 do
            local alias = entry[index]
            if not i18n.aliases[alias] then i18n.aliases[alias] = entry end
            local pattern,kinds,prefix = compileTemplate(alias)
            if pattern and not seenTemplates[alias] then
                seenTemplates[alias] = true
                table.insert(i18n.templates,{pattern=pattern,kinds=kinds,prefix=prefix,entry=entry,
                    score=#alias:gsub("%%[%d%.%-%+]*[sdf]","")})
            end
        end
    end
    table.sort(i18n.templates,function(a,b) return a.score > b.score end)

    local function renderTemplate(format,captures,kinds,language,depth)
        local offset,index,parts = 1,0,{}
        while true do
            local first,last = format:find("%%[%d%.%-%+]*[sdf]",offset)
            if not first then table.insert(parts,format:sub(offset)) break end
            index += 1
            table.insert(parts,format:sub(offset,first-1))
            local value = captures[index] or ""
            table.insert(parts,kinds[index] == "s" and i18n.translate(value,language,depth+1) or value)
            offset = last+1
        end
        return table.concat(parts)
    end
    local function translateUncached(value,language,depth)
        local entry = i18n.aliases[value]
        if entry then return entry[language == "EN" and 3 or 2] end
        if value:find("stack traceback",1,true) or value:find("attempt to ",1,true) or value:match(":%d+:") then
            return i18n.translate("Erro na acao. Tente novamente.",language,depth+1)
        end
        for _,template in ipairs(i18n.templates) do
            if template.prefix == "" or value:sub(1,#template.prefix) == template.prefix then
                local captures = table.pack(value:match(template.pattern))
                if captures[1] ~= nil then
                    return renderTemplate(template.entry[language == "EN" and 3 or 2],captures,template.kinds,language,depth)
                end
            end
        end
        local leading,center,trailing = value:match("^(%s*)(.-)(%s*)$")
        if center and center ~= value then return leading..i18n.translate(center,language,depth+1)..trailing end
        local label,arrow = value:match("^(.-)(  [v%^])$")
        if label then return i18n.translate(label,language,depth+1)..arrow end
        local checkbox,rest = value:match("^(%[[ x]%] )(.+)$")
        if checkbox then return checkbox..i18n.translate(rest,language,depth+1) end
        local tag,remainder = value:match("^%[(.-)%](.*)$")
        if tag and (i18n.aliases[tag] or i18n.aliases["["..tag.."]"]) then
            local translatedTag = i18n.aliases[tag] and ("["..i18n.translate(tag,language,depth+1).."]")
                or i18n.translate("["..tag.."]",language,depth+1)
            return translatedTag..i18n.translate(remainder,language,depth+1)
        end
        if value:find("\n",1,true) then
            local lines = {}
            for line in (value.."\n"):gmatch("(.-)\n") do table.insert(lines,i18n.translate(line,language,depth+1)) end
            return table.concat(lines,"\n")
        end
        for _,separator in ipairs({" | ",", "}) do
            local first,last = value:find(separator,1,true)
            if first then
                local parts,offset = {},1
                while first do
                    table.insert(parts,i18n.translate(value:sub(offset,first-1),language,depth+1))
                    offset = last+1
                    first,last = value:find(separator,offset,true)
                end
                table.insert(parts,i18n.translate(value:sub(offset),language,depth+1))
                return table.concat(parts,separator)
            end
        end
        return value
    end
    function i18n.translate(value,language,depth)
        value = tostring(value or "")
        language = language == "EN" and "EN" or (language == "PT" and "PT" or i18n.language)
        depth = depth or 0
        if depth > 10 or value == "" then return value end
        local cache = i18n.cache[language]
        if cache[value] ~= nil then return cache[value] end
        local translated = translateUncached(value,language,depth)
        if i18n.cacheCount[language] >= 1024 then table.clear(cache) i18n.cacheCount[language] = 0 end
        if cache[value] == nil then i18n.cacheCount[language] += 1 end
        cache[value] = translated
        return translated
    end
    local accents = {
        ["á"]="a",["à"]="a",["â"]="a",["ã"]="a",["ä"]="a",["Á"]="a",["À"]="a",["Â"]="a",["Ã"]="a",["Ä"]="a",
        ["é"]="e",["ê"]="e",["è"]="e",["ë"]="e",["É"]="e",["Ê"]="e",["È"]="e",["Ë"]="e",
        ["í"]="i",["ì"]="i",["î"]="i",["Í"]="i",["Ì"]="i",["Î"]="i",
        ["ó"]="o",["ô"]="o",["õ"]="o",["ö"]="o",["Ó"]="o",["Ô"]="o",["Õ"]="o",["Ö"]="o",
        ["ú"]="u",["ü"]="u",["Ú"]="u",["Ü"]="u",["ç"]="c",["Ç"]="c",
    }
    local function normalize(value)
        value = tostring(value or ""):lower()
        for character,replacement in pairs(accents) do value = value:gsub(character,replacement) end
        return value
    end
    function i18n.matches(value,query)
        query = normalize(query)
        return query == "" or normalize(value):find(query,1,true) ~= nil
            or normalize(i18n.translate(value,"PT")):find(query,1,true) ~= nil
            or normalize(i18n.translate(value,"EN")):find(query,1,true) ~= nil
    end
    local function paint(object,property,record)
        record.rendered = i18n.translate(record.source)
        if object[property] ~= record.rendered then object[property] = record.rendered end
    end
    function i18n.unbind(object)
        local properties = i18n.bindings[object]
        if not properties then return end
        i18n.bindings[object] = nil
        for _,record in pairs(properties) do
            if record.link then pcall(function() record.link:Disconnect() end) end
        end
    end
    function i18n.watchNode(object)
        if i18n.closed or i18n.bindings[object] then return end
        local property
        if object:IsA("TextLabel") or object:IsA("TextButton") then property = "Text"
        elseif object:IsA("TextBox") then property = "PlaceholderText"
        else return end
        local record = {source=object[property]}
        local properties = {[property]=record}
        i18n.bindings[object] = properties
        object.AutoLocalize = false
        record.link = object:GetPropertyChangedSignal(property):Connect(function()
            if i18n.closed or i18n.bindings[object] ~= properties then return end
            local value = object[property]
            if value == record.rendered then return end
            record.source = value
            paint(object,property,record)
        end)
        properties.destroy = {link=object.Destroying:Connect(function() i18n.unbind(object) end)}
        paint(object,property,record)
    end
    function i18n.unwatchRoot(root)
        local links = i18n.roots[root]
        if not links then return end
        i18n.roots[root] = nil
        for _,link in ipairs(links) do pcall(function() link:Disconnect() end) end
    end
    function i18n.watchRoot(root)
        if i18n.closed or i18n.roots[root] then return end
        i18n.watchNode(root)
        local links = {}
        i18n.roots[root] = links
        table.insert(links,root.DescendantAdded:Connect(i18n.watchNode))
        table.insert(links,root.Destroying:Connect(function() i18n.unwatchRoot(root) end))
        for _,object in ipairs(root:GetDescendants()) do i18n.watchNode(object) end
    end
    function i18n.setLanguage(language)
        if i18n.closed or (language ~= "PT" and language ~= "EN") then return false end
        i18n.language,env.CpioaLanguage = language,language
        for object,properties in pairs(i18n.bindings) do
            for property,record in pairs(properties) do
                if property ~= "destroy" then
                    pcall(function()
                        local current = object[property]
                        if current ~= record.rendered then record.source = current end
                        paint(object,property,record)
                    end)
                end
            end
        end
        if i18n.control then i18n.control:SetAttribute("CurrentLanguage",language) end
        if i18n.gui then i18n.gui:SetAttribute("Language",language) end
        return true
    end
    function i18n.cleanup()
        if i18n.closed then return end
        i18n.closed = true
        local roots = {}
        for root in pairs(i18n.roots) do table.insert(roots,root) end
        for _,root in ipairs(roots) do i18n.unwatchRoot(root) end
        local objects = {}
        for object in pairs(i18n.bindings) do table.insert(objects,object) end
        for _,object in ipairs(objects) do i18n.unbind(object) end
        i18n.control,i18n.gui = nil,nil
    end
    env.CpioaLanguage = i18n.language
end

local function create(className, properties, parent)
	local instance = Instance.new(className)
	for property, value in pairs(properties) do
		instance[property] = value
	end
	instance.Parent = parent
    i18n.watchNode(instance)
	return instance
end

local function corner(parent, radius)
	create("UICorner", { CornerRadius = UDim.new(0, radius) }, parent)
end

local function stroke(parent, transparency)
	return create("UIStroke", {
		Color = Color3.fromRGB(225, 235, 255),
		Transparency = transparency,
		Thickness = 1,
		ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
	}, parent)
end

local function gradient(parent, first, last)
	create("UIGradient", {
		Color = ColorSequence.new(first, last),
		Rotation = 120,
	}, parent)
end

local function text(parent, name, content, x, y, width, height, size, color)
	return create("TextLabel", {
		Name = name,
		Text = content,
		Position = UDim2.fromOffset(x, y),
		Size = UDim2.fromOffset(width, height),
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		Font = Enum.Font.GothamBold,
		TextSize = size,
		TextColor3 = color or Color3.fromRGB(231, 234, 240),
		TextXAlignment = Enum.TextXAlignment.Left,
	}, parent)
end

local function button(parent, name, content, x, y, width, height)
	return create("TextButton", {
		Name = name,
		Text = content,
		Position = UDim2.fromOffset(x, y),
		Size = UDim2.fromOffset(width, height),
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		Font = Enum.Font.GothamBold,
		TextSize = 16,
		TextColor3 = Color3.fromRGB(190, 202, 217),
		AutoButtonColor = false,
		Selectable = true,
	}, parent)
end

local gui = create("ScreenGui", {
	Name = "CPIOA",
	ResetOnSpawn = false,
	IgnoreGuiInset = true,
	ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
	DisplayOrder = 20,
}, playerGui)
pcall(function()
	gui.ScreenInsets = Enum.ScreenInsets.None
end)
i18n.gui = gui
gui:SetAttribute("Language",i18n.language)
i18n.watchRoot(gui)

local panel = create("Frame", {
	Name = "Panel",
	AnchorPoint = Vector2.new(0.5, 0.5),
	Position = UDim2.fromScale(0.5, 0.5),
	Size = UDim2.fromOffset(640, 427),
	BackgroundColor3 = Color3.fromRGB(41, 48, 60),
	BackgroundTransparency = 0.16,
	BorderSizePixel = 0,
	ClipsDescendants = true,
	Active = true,
	ZIndex = 10,
}, gui)
corner(panel, 12)
stroke(panel, 0.72)
gradient(panel, Color3.fromRGB(61, 69, 83), Color3.fromRGB(12, 17, 24))
local scale = create("UIScale", { Scale = 1 }, panel)

create("Frame", {
	Name = "TopReflection",
	Position = UDim2.new(0, 12, 0, 1),
	Size = UDim2.new(1, -24, 0, 1),
	BorderSizePixel = 0,
	BackgroundColor3 = Color3.new(1, 1, 1),
	BackgroundTransparency = 0.87,
}, panel)
create("Frame", {
	Name = "SidebarDivider",
	Position = UDim2.fromOffset(178, 0),
	Size = UDim2.new(0, 1, 1, 0),
	BorderSizePixel = 0,
	BackgroundColor3 = Color3.fromRGB(225, 235, 255),
	BackgroundTransparency = 0.9,
}, panel)

local brandBar = create("Frame", {
	Name = "BrandBar",
	Position = UDim2.fromOffset(0, 0),
	Size = UDim2.fromOffset(178, 56),
	BackgroundTransparency = 1,
	Active = true,
}, panel)
local brand = text(panel, "Brand", "CPIOA", 19, 19, 150, 21, 15)
brand.Font = Enum.Font.GothamBlack

local main = button(panel, "Main", "", 9, 57, 160, 40)
main.TextSize = 12
main.TextXAlignment = Enum.TextXAlignment.Left
main.BackgroundTransparency = 0.88
main.BackgroundColor3 = Color3.fromRGB(219, 234, 255)
local mainLabel = text(main, "Label", "Main", 42, 0, 110, 40, 12)
corner(main, 6)
local mainStroke = stroke(main, 0.92)
local indicator = create("Frame", {
	Position = UDim2.fromOffset(0, 9),
	Size = UDim2.fromOffset(2, 22),
	BackgroundColor3 = Color3.fromRGB(203, 221, 235),
	BorderSizePixel = 0,
}, main)
corner(indicator, 2)
local mainIconParts = {}
local points = {
	Vector2.new(22, 11),
	Vector2.new(15, 21),
	Vector2.new(21, 21),
	Vector2.new(20, 30),
	Vector2.new(29, 17),
	Vector2.new(22, 17),
	Vector2.new(22, 11),
}
for index = 1, #points - 1 do
	local a, b = points[index], points[index + 1]
	local delta = b - a
	table.insert(mainIconParts, create("Frame", {
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromOffset((a.X + b.X) / 2, (a.Y + b.Y) / 2),
		Size = UDim2.fromOffset(delta.Magnitude, 1.5),
		Rotation = math.deg(math.atan2(delta.Y, delta.X)),
		BorderSizePixel = 0,
		BackgroundColor3 = Color3.fromRGB(220, 232, 245),
	}, main))
end

local eggsTab = button(panel, "Ovos", "", 9, 105, 160, 40)
eggsTab.TextSize = 12
eggsTab.TextXAlignment = Enum.TextXAlignment.Left
eggsTab.BackgroundTransparency = 1
eggsTab.BackgroundColor3 = Color3.fromRGB(219, 234, 255)
local eggsLabel = text(eggsTab, "Label", "Ovos", 42, 0, 110, 40, 12, Color3.fromRGB(161, 170, 184))
corner(eggsTab, 6)
local eggsStroke = stroke(eggsTab, 1)
local eggsIndicator = create("Frame", {
	Position = UDim2.fromOffset(0, 9),
	Size = UDim2.fromOffset(2, 22),
	BackgroundColor3 = Color3.fromRGB(203, 221, 235),
	BorderSizePixel = 0,
	Visible = false,
}, eggsTab)
corner(eggsIndicator, 2)
local eggsIconOuter = create("Frame", {
	Position = UDim2.fromOffset(16, 12),
	Size = UDim2.fromOffset(12, 16),
	BackgroundTransparency = 1,
	BorderSizePixel = 0,
}, eggsTab)
corner(eggsIconOuter, 8)
local eggsIconStroke = create("UIStroke", {
	Color = Color3.fromRGB(161, 170, 184),
	Thickness = 1.6,
	ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
}, eggsIconOuter)
local eggsIconDot = create("Frame", {
	Position = UDim2.fromOffset(20, 21),
	Size = UDim2.fromOffset(4, 4),
	BackgroundColor3 = Color3.fromRGB(161, 170, 184),
	BorderSizePixel = 0,
}, eggsTab)
corner(eggsIconDot, 4)

local misc = button(panel, "Misc", "", 9, 153, 160, 40)
misc.TextSize = 12
misc.TextXAlignment = Enum.TextXAlignment.Left
misc.BackgroundTransparency = 1
misc.BackgroundColor3 = Color3.fromRGB(219, 234, 255)
local miscLabel = text(misc, "Label", "Misc", 42, 0, 110, 40, 12, Color3.fromRGB(161, 170, 184))
corner(misc, 6)
local miscStroke = stroke(misc, 1)
local miscIndicator = create("Frame", {
	Position = UDim2.fromOffset(0, 9),
	Size = UDim2.fromOffset(2, 22),
	BackgroundColor3 = Color3.fromRGB(203, 221, 235),
	BorderSizePixel = 0,
	Visible = false,
}, misc)
corner(miscIndicator, 2)
local miscIconParts = {}
for _, pos in ipairs({ Vector2.new(15, 13), Vector2.new(23, 13), Vector2.new(15, 21), Vector2.new(23, 21) }) do
	local cell = create("Frame", {
		Position = UDim2.fromOffset(pos.X, pos.Y),
		Size = UDim2.fromOffset(6, 6),
		BorderSizePixel = 0,
		BackgroundColor3 = Color3.fromRGB(161, 170, 184),
	}, misc)
	corner(cell, 2)
	table.insert(miscIconParts, cell)
end

local configTab = button(panel, "Config", "", 9, 201, 160, 40)
configTab.TextSize = 12
configTab.TextXAlignment = Enum.TextXAlignment.Left
configTab.BackgroundTransparency = 1
configTab.BackgroundColor3 = Color3.fromRGB(219, 234, 255)
local configLabel = text(configTab, "Label", "Config", 42, 0, 110, 40, 12, Color3.fromRGB(161, 170, 184))
corner(configTab, 6)
local configStroke = stroke(configTab, 1)
local configIndicator = create("Frame", {
	Position = UDim2.fromOffset(0, 9),
	Size = UDim2.fromOffset(2, 22),
	BackgroundColor3 = Color3.fromRGB(203, 221, 235),
	BorderSizePixel = 0,
	Visible = false,
}, configTab)
corner(configIndicator, 2)
local configIconParts = {}
for _, bar in ipairs({
	{ y = 14, knobX = 18 },
	{ y = 20, knobX = 24 },
	{ y = 26, knobX = 16 },
}) do
	local line = create("Frame", {
		Position = UDim2.fromOffset(14, bar.y),
		Size = UDim2.fromOffset(16, 2),
		BorderSizePixel = 0,
		BackgroundColor3 = Color3.fromRGB(161, 170, 184),
	}, configTab)
	corner(line, 1)
	table.insert(configIconParts, line)
	local dot = create("Frame", {
		Position = UDim2.fromOffset(bar.knobX, bar.y - 2),
		Size = UDim2.fromOffset(4, 6),
		BorderSizePixel = 0,
		BackgroundColor3 = Color3.fromRGB(161, 170, 184),
	}, configTab)
	corner(dot, 2)
	table.insert(configIconParts, dot)
end

local header = create("Frame", {
	Name = "Header",
	Position = UDim2.fromOffset(179, 0),
	Size = UDim2.fromOffset(461, 56),
	BackgroundTransparency = 1,
	Active = true,
}, panel)
local heading = text(header, "Title", "Main", 21, 0, 250, 56, 13)
heading.Font = Enum.Font.GothamBlack
create("Frame", {
	Position = UDim2.new(0, 0, 1, -1),
	Size = UDim2.new(1, 0, 0, 1),
	BackgroundColor3 = Color3.fromRGB(225, 235, 255),
	BackgroundTransparency = 0.92,
	BorderSizePixel = 0,
}, header)
local minimize = button(header, "Minimize", "-", 375, 14, 24, 28)
local close = button(header, "Close", "×", 409, 14, 24, 28)
i18n.control = button(header,"LanguageToggle","PT/EN",298,14,66,28)
i18n.control.TextSize = 11
i18n.control.BackgroundColor3 = Color3.fromRGB(22,30,42)
i18n.control.BackgroundTransparency = 0.28
i18n.control.TextColor3 = Color3.fromRGB(222,234,246)
i18n.control:SetAttribute("CurrentLanguage",i18n.language)
corner(i18n.control,7)
stroke(i18n.control,0.82)

local content = create("Frame", {
	Name = "Settings",
	Position = UDim2.fromOffset(200, 68),
	Size = UDim2.fromOffset(418, 348),
	BackgroundTransparency = 1,
}, panel)

local eggsContent = create("Frame", {
	Name = "EggsSettings",
	Position = UDim2.fromOffset(200, 68),
	Size = UDim2.fromOffset(418, 348),
	BackgroundTransparency = 1,
	Visible = false,
}, panel)

local miscContent = create("Frame", {
	Name = "MiscSettings",
	Position = UDim2.fromOffset(200, 68),
	Size = UDim2.fromOffset(418, 348),
	BackgroundTransparency = 1,
	Visible = false,
}, panel)

local configContent = create("Frame", {
	Name = "ConfigSettings",
	Position = UDim2.fromOffset(200, 68),
	Size = UDim2.fromOffset(418, 348),
	BackgroundTransparency = 1,
	Visible = false,
}, panel)

local connections = {}
table.insert(connections,i18n.control.Activated:Connect(function()
    i18n.setLanguage(i18n.language == "PT" and "EN" or "PT")
end))

local troll = {active=false,generation=0,moving=false,links={},skipUntil={}}

local missions = {
    modules = {}, rows = {}, generation = 0, nextRefresh = 0,
    definitions = {
        {id="bounty", title="Auto Cacadas Completo", reward="Recompensas: circuitos, nucleos e cacadas", description="Localiza, escava, enfrenta o alvo, resolve desafios extras, coleta premios e entrega. Usa o cartao disponivel nos cofres."},
        {id="lab", title="Laboratorio abandonado", reward="Recompensa: Cryo Drill", description="Entra no laboratorio, investiga o robo, resolve o codigo e pega a broca."},
        {id="echo", title="Cachorro Echo", reward="Recompensas: Haunted Rod + Train Pass", description="Encontra os quatro objetos, acompanha Echo e completa a perseguicao."},
        {id="wisp", title="Companheiro Wisp", reward="Recompensa: acesso a arvore encantada", description="Coleta ovos, prepara a fusao e devolve o Wisp. A fusao consome 3 mascotes iguais, sem favorito e fora de uso."},
        {id="dragon", title="Resgatar dragao", reward="Recompensa: dragao da missao inicial", description="Executa as etapas e resgata as recompensas quando a missao estiver disponivel."},
    },
}

do
    missions.tab = button(panel,"Missions","",9,201,160,40)
    missions.tab.BackgroundTransparency = 1
    missions.tab.BackgroundColor3 = Color3.fromRGB(219,234,255)
    corner(missions.tab,6)
    missions.tabStroke = stroke(missions.tab,1)
    missions.tabLabel = text(missions.tab,"Label","Missoes",42,0,110,40,12,Color3.fromRGB(161,170,184))
    missions.tabIcon = text(missions.tab,"Icon","M",15,0,22,40,15,Color3.fromRGB(161,170,184))
    missions.tabIcon.TextXAlignment = Enum.TextXAlignment.Center
    missions.indicator = create("Frame",{
        Position=UDim2.fromOffset(0,9), Size=UDim2.fromOffset(2,22),
        BackgroundColor3=Color3.fromRGB(203,221,235), BorderSizePixel=0, Visible=false,
    },missions.tab)
    corner(missions.indicator,2)
    missions.page = create("Frame",{
        Name="MissionsSettings", Position=UDim2.fromOffset(200,68),
        Size=UDim2.fromOffset(418,348), BackgroundTransparency=1, Visible=false,
    },panel)
    text(missions.page,"Title","MISSOES AUTOMATICAS",0,0,418,22,12)
    local note = text(missions.page,"Note","Ative uma missao por vez. O progresso e salvo pelo jogo.",0,25,418,32,11,Color3.fromRGB(161,170,184))
    note.TextWrapped = true
    missions.list = create("ScrollingFrame",{
        Name="MissionList", Position=UDim2.fromOffset(0,63), Size=UDim2.fromOffset(418,285),
        BackgroundTransparency=1, BorderSizePixel=0, ScrollBarThickness=3,
        ScrollBarImageColor3=Color3.fromRGB(128,151,170),
        CanvasSize=UDim2.fromOffset(0,0), AutomaticCanvasSize=Enum.AutomaticSize.Y,
        ScrollingDirection=Enum.ScrollingDirection.Y,
    },missions.page)
    create("UIListLayout",{Padding=UDim.new(0,8),SortOrder=Enum.SortOrder.LayoutOrder},missions.list)
    create("UIPadding",{PaddingBottom=UDim.new(0,4),PaddingRight=UDim.new(0,6)},missions.list)
    for index, definition in ipairs(missions.definitions) do
        local card = create("Frame",{
            Name=definition.id, Size=UDim2.new(1,0,0,145), LayoutOrder=index,
            BackgroundColor3=Color3.fromRGB(22,32,43), BackgroundTransparency=0.14, BorderSizePixel=0,
        },missions.list)
        corner(card,8)
        stroke(card,1).Transparency = 0.88
        text(card,"Title",definition.title,12,7,384,22,12,Color3.fromRGB(231,234,240))
        text(card,"Reward",definition.reward,12,31,384,18,10,Color3.fromRGB(162,224,188))
        local description = text(card,"Description",definition.description,12,53,384,42,11,Color3.fromRGB(175,190,208))
        description.TextWrapped = true
        description.TextYAlignment = Enum.TextYAlignment.Top
        local status = text(card,"Status","Aguardando os sistemas do jogo",12,103,284,34,10,Color3.fromRGB(245,220,145))
        status.TextWrapped = true
        local control = button(card,"Run","Iniciar",304,108,90,27)
        control.TextSize = 11
        corner(control,6)
        missions.rows[definition.id] = {card=card,status=status,control=control}
        table.insert(connections,control.Activated:Connect(function()
            if missions.start then missions.start(definition.id) end
        end))
    end
end


local autoFarm = {
	active=false, generation=0, moving=false, selected={}, options={},
	modules={}, links={}, skipUntil={}, delivered=0, remaining=0,
	blockedUntil=0, bound=false, ownsTraining=false,
}
if type(env.CpioaFarmRarities) == "table" then
	for key,value in pairs(env.CpioaFarmRarities) do
		if type(key) == "string" and value == true then autoFarm.selected[key] = true end
	end
end
env.CpioaFarmRarities = autoFarm.selected

do
	autoFarm.tab = button(panel,"Farm","",9,153,160,40)
	autoFarm.tab.TextSize = 12
	autoFarm.tab.BackgroundTransparency = 1
	autoFarm.tab.BackgroundColor3 = Color3.fromRGB(219,234,255)
	corner(autoFarm.tab,6)
	autoFarm.tabStroke = stroke(autoFarm.tab,1)
	autoFarm.tabLabel = text(autoFarm.tab,"Label","Farm",42,0,110,40,12,Color3.fromRGB(161,170,184))
	autoFarm.tabIcon = text(autoFarm.tab,"Icon","F",15,0,22,40,15,Color3.fromRGB(161,170,184))
	autoFarm.tabIcon.TextXAlignment = Enum.TextXAlignment.Center
	autoFarm.indicator = create("Frame",{
		Position=UDim2.fromOffset(0,9),Size=UDim2.fromOffset(2,22),
		BackgroundColor3=Color3.fromRGB(203,221,235),BorderSizePixel=0,Visible=false,
	},autoFarm.tab)
	corner(autoFarm.indicator,2)
	autoFarm.page = create("Frame",{
		Name="FarmSettings",Position=UDim2.fromOffset(200,68),Size=UDim2.fromOffset(418,348),
		BackgroundTransparency=1,Visible=false,
	},panel)
	misc.Position = UDim2.fromOffset(9,249)
end


local function toggle(name, label, y, container, defaultValue)
	if gui:GetAttribute(name) == nil then
		gui:SetAttribute(name, defaultValue == true)
	end
	local row = create("Frame", {
		Name = name,
		Position = UDim2.fromOffset(0, y),
		Size = UDim2.fromOffset(418, 42),
		BackgroundColor3 = Color3.fromRGB(220, 231, 250),
		BackgroundTransparency = 0.95,
		BorderSizePixel = 0,
	}, container or content)
	corner(row, 10)
	stroke(row, 0.9)
	text(row, "Label", label, 16, 0, 310, 42, 12)
	local control = button(row, "Toggle", "", 365, 11, 37, 20)
	control.BackgroundTransparency = 0.32
	control.BackgroundColor3 = Color3.fromRGB(12, 19, 28)
	corner(control, 20)
	local outline = stroke(control, 0.9)
	local knob = create("Frame", {
		Name = "Knob",
		Position = UDim2.fromOffset(2, 2),
		Size = UDim2.fromOffset(16, 16),
		BackgroundColor3 = Color3.fromRGB(155, 170, 188),
		BorderSizePixel = 0,
	}, control)
	corner(knob, 16)
	table.insert(connections, control.Activated:Connect(function()
		gui:SetAttribute(name, not (gui:GetAttribute(name) == true))
	end))
	local function updateToggle()
		local enabled = gui:GetAttribute(name) == true
		outline.Transparency = enabled and 0.65 or 0.9
		control.BackgroundColor3 = enabled and Color3.fromRGB(87, 124, 112)
			or Color3.fromRGB(12, 19, 28)
		TweenService:Create(knob, TweenInfo.new(0.18), {
			Position = UDim2.fromOffset(enabled and 19 or 2, 2),
			BackgroundColor3 = enabled and Color3.fromRGB(213, 237, 224)
				or Color3.fromRGB(155, 170, 188),
		}):Play()
	end
	table.insert(connections, gui:GetAttributeChangedSignal(name):Connect(updateToggle))
	updateToggle()
	return row
end

local function toggleWithValue(name, valueAttr, label, y, container, defaultEnabled, defaultVal, minVal, maxVal)
	local row = toggle(name, label, y, container, defaultEnabled)
	local lbl = row:FindFirstChild("Label")
	if lbl and lbl:IsA("TextLabel") then
		lbl.Size = UDim2.fromOffset(252, 42)
	end
	if gui:GetAttribute(valueAttr) == nil then
		gui:SetAttribute(valueAttr, defaultVal)
	end
	local box = create("TextBox", {
		Name = "ValueBox",
		Position = UDim2.fromOffset(280, 9),
		Size = UDim2.fromOffset(72, 24),
		BackgroundColor3 = Color3.fromRGB(12, 19, 28),
		BackgroundTransparency = 0.32,
		BorderSizePixel = 0,
		Font = Enum.Font.GothamBold,
		Text = tostring(gui:GetAttribute(valueAttr)),
		TextSize = 12,
		TextColor3 = Color3.fromRGB(220, 232, 245),
		ClearTextOnFocus = false,
	}, row)
	corner(box, 7)
	stroke(box, 0.88)
	table.insert(connections, box.FocusLost:Connect(function()
		local parsed = tonumber(box.Text)
		if parsed then
			local clamped = math.clamp(math.floor(parsed), minVal, maxVal)
			gui:SetAttribute(valueAttr, clamped)
			box.Text = tostring(clamped)
		else
			box.Text = tostring(gui:GetAttribute(valueAttr) or defaultVal)
		end
	end))
	return row, box
end

local function statusCard(name, y, container, visible)
	local card = create("Frame", {
		Name = name,
		Visible = visible ~= false,
		Position = UDim2.fromOffset(0, y),
		Size = UDim2.fromOffset(418, 42),
		BackgroundColor3 = Color3.fromRGB(220, 231, 250),
		BackgroundTransparency = 0.96,
		BorderSizePixel = 0,
	}, container)
	corner(card, 10)
	stroke(card, 0.92)
	local leftLbl = text(card, "Left", "", 16, 0, 185, 42, 11, Color3.fromRGB(175, 190, 208))
	local rightLbl = text(card, "Right", "", 206, 0, 196, 42, 11, Color3.fromRGB(175, 190, 208))
	rightLbl.TextXAlignment = Enum.TextXAlignment.Right
	return card, leftLbl, rightLbl
end

local STEAL_PRIORITIES = {
	"Best Value",
	"Minimum Income",
	"Heaviest Weight",
	"Largest Size",
	"Highest Rarity",
	"Indice",
	"Mutations",
	"Highest Area",
	"Nearest",
	"Furthest",
}

local function parseCompactNumber(raw)
	local s = tostring(raw or ""):lower():gsub("%s+", ""):gsub(",", ".")
	local numStr, suffix = s:match("^([%d%.]+)([kmbt]?)$")
	local n = tonumber(numStr)
	if not n then
		return nil
	end
	if suffix == "k" then
		n *= 1e3
	elseif suffix == "m" then
		n *= 1e6
	elseif suffix == "b" then
		n *= 1e9
	elseif suffix == "t" then
		n *= 1e12
	end
	return math.max(0, math.floor(n))
end

local function formatCompactNumber(n)
	n = tonumber(n) or 0
	if n >= 1e12 then
		return string.format("%.2ft", n / 1e12):gsub("%.?0+t$", "t")
	elseif n >= 1e9 then
		return string.format("%.2fb", n / 1e9):gsub("%.?0+b$", "b")
	elseif n >= 1e6 then
		return string.format("%.2fm", n / 1e6):gsub("%.?0+m$", "m")
	elseif n >= 1e3 then
		return string.format("%.1fk", n / 1e3):gsub("%.0k$", "k")
	end
	return tostring(math.floor(n))
end

if gui:GetAttribute("StealPriority") == nil then
	gui:SetAttribute("StealPriority", "Highest Rarity")
end
if gui:GetAttribute("StealMinIncome") == nil then
	gui:SetAttribute("StealMinIncome", 0)
end

-- Main controls
toggle("AutoStealEnabled", "Auto Steal [H]", 0, content, false)

local priorityRow = create("Frame", {
	Name = "StealPriorityRow",
	Position = UDim2.fromOffset(0, 50),
	Size = UDim2.fromOffset(418, 42),
	BackgroundColor3 = Color3.fromRGB(220, 231, 250),
	BackgroundTransparency = 0.95,
	BorderSizePixel = 0,
}, content)
corner(priorityRow, 10)
stroke(priorityRow, 0.9)
text(priorityRow, "Label", "Target Priority", 16, 0, 120, 42, 12)

local minIncomeBox = create("TextBox", {
	Name = "MinIncomeBox",
	Position = UDim2.fromOffset(124, 9),
	Size = UDim2.fromOffset(102, 24),
	BackgroundColor3 = Color3.fromRGB(16, 22, 32),
	BackgroundTransparency = 0.25,
	BorderSizePixel = 0,
	Font = Enum.Font.GothamSemibold,
	TextSize = 11,
	TextColor3 = Color3.fromRGB(215, 228, 240),
	PlaceholderText = "Min $/s",
	PlaceholderColor3 = Color3.fromRGB(120, 134, 152),
	Text = formatCompactNumber(gui:GetAttribute("StealMinIncome")),
	ClearTextOnFocus = false,
	Visible = gui:GetAttribute("StealPriority") == "Minimum Income",
}, priorityRow)
corner(minIncomeBox, 6)
stroke(minIncomeBox, 0.85)

local priorityBtn = button(priorityRow, "PrioritySelect", tostring(gui:GetAttribute("StealPriority")) .. "  v", 232, 7, 174, 28)
priorityBtn.TextSize = 11
priorityBtn.BackgroundTransparency = 0.28
priorityBtn.BackgroundColor3 = Color3.fromRGB(22, 30, 42)
priorityBtn.TextColor3 = Color3.fromRGB(222, 234, 246)
corner(priorityBtn, 7)
stroke(priorityBtn, 0.82)

local priorityMenu = create("Frame", {
	Name = "StealPriorityMenu",
	Position = UDim2.fromOffset(200, 162),
	Size = UDim2.fromOffset(418, 252),
	BackgroundColor3 = Color3.fromRGB(19, 25, 35),
	BackgroundTransparency = 0.04,
	BorderSizePixel = 0,
	Visible = false,
	ZIndex = 40,
}, panel)
corner(priorityMenu, 10)
stroke(priorityMenu, 0.72)

local prioritySearch = create("TextBox", {
	Name = "SearchBox",
	Position = UDim2.fromOffset(10, 8),
	Size = UDim2.fromOffset(398, 28),
	BackgroundColor3 = Color3.fromRGB(12, 17, 25),
	BackgroundTransparency = 0.15,
	BorderSizePixel = 0,
	Font = Enum.Font.GothamMedium,
	TextSize = 12,
	TextXAlignment = Enum.TextXAlignment.Left,
	TextColor3 = Color3.fromRGB(228, 235, 244),
	PlaceholderText = "Search values...",
	PlaceholderColor3 = Color3.fromRGB(128, 140, 156),
	Text = "",
	ClearTextOnFocus = false,
	ZIndex = 42,
}, priorityMenu)
corner(prioritySearch, 7)
stroke(prioritySearch, 0.85)
create("UIPadding", { PaddingLeft = UDim.new(0, 10), PaddingRight = UDim.new(0, 10) }, prioritySearch)

local priorityScroll = create("ScrollingFrame", {
	Name = "Options",
	Position = UDim2.fromOffset(10, 42),
	Size = UDim2.fromOffset(398, 202),
	CanvasSize = UDim2.fromOffset(0, #STEAL_PRIORITIES * 32),
	BackgroundTransparency = 1,
	BorderSizePixel = 0,
	ScrollBarThickness = 3,
	ScrollBarImageColor3 = Color3.fromRGB(161, 170, 184),
	ScrollBarImageTransparency = 0.4,
	ElasticBehavior = Enum.ElasticBehavior.Never,
	ZIndex = 42,
}, priorityMenu)

local priorityOptionBtns = {}
local function refreshPriorityUi()
	local current = tostring(gui:GetAttribute("StealPriority") or "Highest Rarity")
	priorityBtn.Text = current .. "  v"
	minIncomeBox.Visible = (current == "Minimum Income")
	local query = prioritySearch.Text:lower():gsub("^%s+", ""):gsub("%s+$", "")
	local visIdx = 0
	for _, entry in ipairs(priorityOptionBtns) do
		local match = i18n.matches(entry.name,query)
		entry.btn.Visible = match
		if match then
			entry.btn.Position = UDim2.fromOffset(0, visIdx * 32)
			visIdx += 1
		end
		local selected = (entry.name == current)
		entry.btn.BackgroundColor3 = selected and Color3.fromRGB(48, 86, 82) or Color3.fromRGB(28, 36, 48)
		entry.btn.BackgroundTransparency = selected and 0.25 or 0.55
		entry.btn.TextColor3 = selected and Color3.fromRGB(224, 246, 234) or Color3.fromRGB(205, 214, 228)
	end
	priorityScroll.CanvasSize = UDim2.fromOffset(0, math.max(visIdx * 32, 32))
end

for _, optName in ipairs(STEAL_PRIORITIES) do
	local optBtn = button(priorityScroll, "Opt_" .. optName:gsub("%s+", ""), optName, 0, 0, 390, 28)
	optBtn.TextSize = 12
	optBtn.TextXAlignment = Enum.TextXAlignment.Left
	optBtn.ZIndex = 44
	corner(optBtn, 6)
	create("UIPadding", { PaddingLeft = UDim.new(0, 12) }, optBtn)
	table.insert(priorityOptionBtns, { name = optName, lower = optName:lower(), btn = optBtn })
	table.insert(connections, optBtn.Activated:Connect(function()
		gui:SetAttribute("StealPriority", optName)
		priorityMenu.Visible = false
		prioritySearch.Text = ""
		refreshPriorityUi()
	end))
end

table.insert(connections, priorityBtn.Activated:Connect(function()
	priorityMenu.Visible = not priorityMenu.Visible
	if priorityMenu.Visible then
		prioritySearch.Text = ""
		refreshPriorityUi()
	end
end))
table.insert(connections, prioritySearch:GetPropertyChangedSignal("Text"):Connect(refreshPriorityUi))
table.insert(connections, gui:GetAttributeChangedSignal("StealPriority"):Connect(refreshPriorityUi))
table.insert(connections, minIncomeBox.FocusLost:Connect(function()
	local parsed = parseCompactNumber(minIncomeBox.Text)
	if parsed ~= nil then
		gui:SetAttribute("StealMinIncome", parsed)
		minIncomeBox.Text = formatCompactNumber(parsed)
	else
		minIncomeBox.Text = formatCompactNumber(gui:GetAttribute("StealMinIncome"))
	end
end))
refreshPriorityUi()

toggleWithValue("SpeedEnabled", "SpeedValue", "Speed (Velocity) [V]", 100, content, false, 160, 16, 400)
toggle("AntiTrapEnabled", "Anti-Trap / Stun / Ragdoll", 200, content, true)
local _, stealStatusLabel, stealCountLabel = statusCard("StealStatus", 250, content, false)
local _, mainAcLabel, mainCarryLabel = statusCard("MainStatus", 300, content, false)

-- Ovos controls
toggle("InstantStealEnabled", "Instant Steal (Hold = 0)", 0, eggsContent, true)
toggle("EggEspEnabled", "ESP de Ovos (nome / mut / dist)", 50, eggsContent, false)

local espSelectedEggs = {}
local espSelectedCount = 0
gui:SetAttribute("EggEspFilterCount", 0)

local espFilterRow = create("Frame", {
	Name = "EggEspFilterRow",
	Position = UDim2.fromOffset(0, 100),
	Size = UDim2.fromOffset(418, 42),
	BackgroundColor3 = Color3.fromRGB(25, 31, 41),
	BackgroundTransparency = 0.25,
	BorderSizePixel = 0,
}, eggsContent)
corner(espFilterRow, 10)
stroke(espFilterRow, 0.9)
text(espFilterRow, "Label", "ESP Categoria", 16, 0, 175, 42, 12)

local espFilterBtn = button(espFilterRow, "EggFilterSelect", "Todas categorias  v", 198, 7, 208, 28)
espFilterBtn.TextSize = 11
espFilterBtn.BackgroundTransparency = 0.28
espFilterBtn.BackgroundColor3 = Color3.fromRGB(22, 30, 42)
espFilterBtn.TextColor3 = Color3.fromRGB(222, 234, 246)
corner(espFilterBtn, 7)
stroke(espFilterBtn, 0.82)

local espFilterMenu = create("Frame", {
	Name = "EggEspFilterMenu",
	Position = UDim2.fromOffset(200, 152),
	Size = UDim2.fromOffset(418, 262),
	BackgroundColor3 = Color3.fromRGB(19, 25, 35),
	BackgroundTransparency = 0.04,
	BorderSizePixel = 0,
	Visible = false,
	ZIndex = 40,
}, panel)
corner(espFilterMenu, 10)
stroke(espFilterMenu, 0.72)

local espFilterSearch = create("TextBox", {
	Name = "SearchBox",
	Position = UDim2.fromOffset(10, 8),
	Size = UDim2.fromOffset(266, 28),
	BackgroundColor3 = Color3.fromRGB(12, 17, 25),
	BackgroundTransparency = 0.15,
	BorderSizePixel = 0,
	Font = Enum.Font.GothamMedium,
	TextSize = 12,
	TextXAlignment = Enum.TextXAlignment.Left,
	TextColor3 = Color3.fromRGB(228, 235, 244),
	PlaceholderText = "Buscar categoria...",
	PlaceholderColor3 = Color3.fromRGB(128, 140, 156),
	Text = "",
	ClearTextOnFocus = false,
	ZIndex = 42,
}, espFilterMenu)
corner(espFilterSearch, 7)
stroke(espFilterSearch, 0.85)
create("UIPadding", { PaddingLeft = UDim.new(0, 10), PaddingRight = UDim.new(0, 10) }, espFilterSearch)

local espFilterClearBtn = button(espFilterMenu, "ClearFilter", "Limpar", 282, 8, 62, 28)
espFilterClearBtn.TextSize = 11
espFilterClearBtn.BackgroundTransparency = 0.28
espFilterClearBtn.BackgroundColor3 = Color3.fromRGB(58, 34, 38)
espFilterClearBtn.TextColor3 = Color3.fromRGB(242, 200, 200)
espFilterClearBtn.ZIndex = 42
corner(espFilterClearBtn, 7)
stroke(espFilterClearBtn, 0.82)

local espFilterDoneBtn = button(espFilterMenu, "DoneFilter", "OK", 350, 8, 58, 28)
espFilterDoneBtn.TextSize = 11
espFilterDoneBtn.BackgroundTransparency = 0.28
espFilterDoneBtn.BackgroundColor3 = Color3.fromRGB(34, 62, 58)
espFilterDoneBtn.TextColor3 = Color3.fromRGB(215, 244, 230)
espFilterDoneBtn.ZIndex = 42
corner(espFilterDoneBtn, 7)
stroke(espFilterDoneBtn, 0.82)

local espFilterScroll = create("ScrollingFrame", {
	Name = "Options",
	Position = UDim2.fromOffset(10, 42),
	Size = UDim2.fromOffset(398, 212),
	CanvasSize = UDim2.fromOffset(0, 32),
	BackgroundTransparency = 1,
	BorderSizePixel = 0,
	ScrollBarThickness = 3,
	ScrollBarImageColor3 = Color3.fromRGB(161, 170, 184),
	ScrollBarImageTransparency = 0.4,
	ElasticBehavior = Enum.ElasticBehavior.Never,
	ZIndex = 42,
}, espFilterMenu)

local espFilterEntries = {}
local espFilterBuilt = false
local refreshEspFilterUi

toggle("EggEspMissingIndex", "ESP So Faltando no Indice", 150, eggsContent, false)

local plantAllRow = create("Frame", {
	Name = "PlantAllEggsRow",
	Position = UDim2.fromOffset(0, 200),
	Size = UDim2.fromOffset(418, 42),
	BackgroundColor3 = Color3.fromRGB(25, 31, 41),
	BackgroundTransparency = 0.25,
	BorderSizePixel = 0,
}, eggsContent)
corner(plantAllRow, 10)
stroke(plantAllRow, 0.9)
local plantAllLabel = text(plantAllRow, "Label", "Plantar Ovos do Inventario", 16, 0, 248, 42, 12)
local plantAllBtn = button(plantAllRow, "PlantAllButton", "Plantar (0)", 276, 7, 130, 28)
plantAllBtn.TextSize = 11
plantAllBtn.BackgroundTransparency = 0.25
plantAllBtn.BackgroundColor3 = Color3.fromRGB(34, 62, 58)
plantAllBtn.TextColor3 = Color3.fromRGB(215, 244, 230)
corner(plantAllBtn, 7)
stroke(plantAllBtn, 0.82)

local _, eggsCountLabel, eggsBestLabel = statusCard("EggsStatus", 250, eggsContent, false)
toggle("StealPetsPanelEnabled", "Painel Steal Pets", 250, eggsContent, false)


-- Farm controls
toggle("AutoFarmEnabled", "Auto Farm Esteira + Ovo", 0, autoFarm.page, false)
do
    local mode = env.CpioaFarmSelectionMode
    if mode ~= "Value" and mode ~= "Rarity" then
        mode = type(env.CpioaFarmMinIncome) == "number" and env.CpioaFarmMinIncome > 0 and "Value" or "Rarity"
    end
    gui:SetAttribute("FarmSelectionMode",mode)
end
autoFarm.modeRow = create("Frame",{
    Name="FarmSelectionModeRow",Position=UDim2.fromOffset(0,50),Size=UDim2.fromOffset(418,42),
    BackgroundColor3=Color3.fromRGB(220,231,250),BackgroundTransparency=0.95,BorderSizePixel=0,ZIndex=40,
},autoFarm.page)
corner(autoFarm.modeRow,10)
stroke(autoFarm.modeRow,0.9)
text(autoFarm.modeRow,"Label","Selecionar por",16,0,180,42,12).ZIndex = 42
autoFarm.rarityModeButton = button(autoFarm.modeRow,"RarityMode","Raridade",206,7,94,28)
autoFarm.valueModeButton = button(autoFarm.modeRow,"ValueMode","Valor",306,7,100,28)
for _,control in ipairs({autoFarm.rarityModeButton,autoFarm.valueModeButton}) do
    control.TextSize = 11
    control.ZIndex = 42
    corner(control,7)
    stroke(control,0.85)
end
table.insert(connections,autoFarm.rarityModeButton.Activated:Connect(function()
    gui:SetAttribute("FarmSelectionMode","Rarity")
end))
table.insert(connections,autoFarm.valueModeButton.Activated:Connect(function()
    gui:SetAttribute("FarmSelectionMode","Value")
end))
autoFarm.rarityRow = create("Frame",{
    Name="FarmRaritySelectRow",Position=UDim2.fromOffset(0,100),Size=UDim2.fromOffset(418,42),
    BackgroundColor3=Color3.fromRGB(220,231,250),BackgroundTransparency=0.95,BorderSizePixel=0,ZIndex=40,
},autoFarm.page)
corner(autoFarm.rarityRow,10)
stroke(autoFarm.rarityRow,0.9)
autoFarm.rarityLabel = text(autoFarm.rarityRow,"Label","Raridades",16,0,200,42,12)
autoFarm.rarityLabel.ZIndex = 42
autoFarm.raritySelect = button(autoFarm.rarityRow,"SelectRarities","",232,7,174,28)
autoFarm.raritySelect.BackgroundTransparency = 0.28
autoFarm.raritySelect.BackgroundColor3 = Color3.fromRGB(22,30,42)
autoFarm.raritySelect.ZIndex = 42
corner(autoFarm.raritySelect,7)
stroke(autoFarm.raritySelect,0.82)
autoFarm.rarityValue = text(autoFarm.raritySelect,"SelectedRarities","Selecione raridades",8,0,146,28,11,Color3.fromRGB(222,234,246))
autoFarm.rarityValue.TextXAlignment = Enum.TextXAlignment.Center
autoFarm.rarityValue.TextTruncate = Enum.TextTruncate.AtEnd
autoFarm.rarityValue.ZIndex = 44
autoFarm.rarityArrow = text(autoFarm.raritySelect,"Arrow","v",154,0,14,28,11,Color3.fromRGB(222,234,246))
autoFarm.rarityArrow.TextXAlignment = Enum.TextXAlignment.Center
autoFarm.rarityArrow.ZIndex = 44
autoFarm.rarityDismiss = button(autoFarm.page,"CloseRarityMenu","",0,0,418,348)
autoFarm.rarityDismiss.ZIndex,autoFarm.rarityDismiss.Visible,autoFarm.rarityDismiss.Selectable = 30,false,false
autoFarm.rarityMenu = create("Frame",{
    Name="FarmRarityMenu",Position=UDim2.fromOffset(0,148),Size=UDim2.fromOffset(418,196),
    BackgroundColor3=Color3.fromRGB(19,25,35),BackgroundTransparency=0.04,
    BorderSizePixel=0,Visible=false,ZIndex=40,
},autoFarm.page)
corner(autoFarm.rarityMenu,10)
stroke(autoFarm.rarityMenu,0.72)
text(autoFarm.rarityMenu,"Hint","Selecione uma ou mais",12,8,250,26,11,Color3.fromRGB(165,184,204)).ZIndex = 44
autoFarm.allButton = button(autoFarm.rarityMenu,"SelectAllRarities","Todas",278,8,61,26)
autoFarm.clearButton = button(autoFarm.rarityMenu,"ClearRarities","Limpar",345,8,61,26)
for _,control in ipairs({autoFarm.allButton,autoFarm.clearButton}) do
    control.TextSize = 11
    control.BackgroundColor3 = Color3.fromRGB(34,47,59)
    control.BackgroundTransparency = 0.25
    control.ZIndex = 44
    corner(control,6)
    stroke(control,0.86)
end
autoFarm.rarityScroll = create("ScrollingFrame",{
    Name="FarmRarities",Position=UDim2.fromOffset(10,42),Size=UDim2.fromOffset(398,146),
    CanvasSize=UDim2.fromOffset(0,0),BackgroundTransparency=1,ClipsDescendants=true,
    BorderSizePixel=0,ScrollBarThickness=3,ScrollBarImageTransparency=0.4,
    ScrollBarImageColor3=Color3.fromRGB(161,170,184),ElasticBehavior=Enum.ElasticBehavior.Never,ZIndex=42,
},autoFarm.rarityMenu)
do
    local saved = env.CpioaFarmMinIncome
    if type(saved) ~= "number" or saved ~= saved or saved < 0 or saved >= math.huge then saved = 0 end
    gui:SetAttribute("FarmMinIncome",math.floor(saved))
    autoFarm.minIncomeRow = create("Frame",{
        Name="FarmMinIncomeRow",Position=UDim2.fromOffset(0,100),Size=UDim2.fromOffset(418,42),
        BackgroundColor3=Color3.fromRGB(220,231,250),BackgroundTransparency=0.95,BorderSizePixel=0,
    },autoFarm.page)
    corner(autoFarm.minIncomeRow,10)
    stroke(autoFarm.minIncomeRow,0.9)
    text(autoFarm.minIncomeRow,"Label","Valor minimo ($/s)",16,0,200,42,12)
    autoFarm.minIncomeBox = create("TextBox",{
        Name="FarmMinIncomeBox",Position=UDim2.fromOffset(232,7),Size=UDim2.fromOffset(174,28),
        BackgroundColor3=Color3.fromRGB(16,22,32),BackgroundTransparency=0.25,BorderSizePixel=0,
        Font=Enum.Font.GothamSemibold,TextSize=11,TextColor3=Color3.fromRGB(215,228,240),
        PlaceholderText="Ex.: 1k, 1m, 1b",PlaceholderColor3=Color3.fromRGB(120,134,152),
        Text="0",ClearTextOnFocus=false,
    },autoFarm.minIncomeRow)
    corner(autoFarm.minIncomeBox,7)
    stroke(autoFarm.minIncomeBox,0.85)
    local function refresh()
        local current = gui:GetAttribute("FarmMinIncome")
        local value = current
        if type(value) ~= "number" or value ~= value or value < 0 or value >= math.huge then value = 0 end
        value = math.floor(value)
        if current ~= value then gui:SetAttribute("FarmMinIncome",value) end
        env.CpioaFarmMinIncome = value
        if not autoFarm.minIncomeBox:IsFocused() then autoFarm.minIncomeBox.Text = formatCompactNumber(value) end
    end
    table.insert(connections,autoFarm.minIncomeBox.FocusLost:Connect(function()
        local parsed = parseCompactNumber(autoFarm.minIncomeBox.Text)
        if parsed ~= nil and parsed < math.huge then gui:SetAttribute("FarmMinIncome",parsed) end
        refresh()
    end))
    table.insert(connections,gui:GetAttributeChangedSignal("FarmMinIncome"):Connect(refresh))
    refresh()
end
autoFarm.filterHint = text(autoFarm.page,"FarmFilterHint","Coleta somente as raridades selecionadas.",8,148,402,30,11,Color3.fromRGB(151,172,190))
autoFarm.filterHint.TextWrapped = true
function autoFarm.refreshMode()
    local byValue = gui:GetAttribute("FarmSelectionMode") == "Value"
    env.CpioaFarmSelectionMode = byValue and "Value" or "Rarity"
    autoFarm.rarityRow.Visible,autoFarm.minIncomeRow.Visible = not byValue,byValue
    autoFarm.rarityModeButton.BackgroundColor3 = byValue and Color3.fromRGB(22,30,42) or Color3.fromRGB(48,86,82)
    autoFarm.valueModeButton.BackgroundColor3 = byValue and Color3.fromRGB(48,86,82) or Color3.fromRGB(22,30,42)
    autoFarm.rarityModeButton.BackgroundTransparency = byValue and 0.55 or 0.22
    autoFarm.valueModeButton.BackgroundTransparency = byValue and 0.22 or 0.55
    autoFarm.filterHint.Text = byValue and "Qualquer raridade, acima do valor informado." or "Coleta somente as raridades selecionadas."
    if byValue then
        autoFarm.rarityMenu.Visible,autoFarm.rarityDismiss.Visible = false,false
        autoFarm.rarityArrow.Text = "v"
    end
end
table.insert(connections,gui:GetAttributeChangedSignal("FarmSelectionMode"):Connect(autoFarm.refreshMode))
autoFarm.refreshMode()
autoFarm.statusLabel = text(autoFarm.page,"FarmStatus","Escolha o modo e ative o Farm",8,190,402,22,11,Color3.fromRGB(181,202,218))
autoFarm.statusLabel.TextTruncate = Enum.TextTruncate.AtEnd
autoFarm.countLabel = text(autoFarm.page,"FarmCount","Entregues: 0  |  No lote: 0",8,216,402,20,11,Color3.fromRGB(151,172,190))
table.insert(connections,autoFarm.allButton.Activated:Connect(function()
    if autoFarm.selectAll then autoFarm.selectAll(true) end
end))
table.insert(connections,autoFarm.clearButton.Activated:Connect(function()
    if autoFarm.selectAll then autoFarm.selectAll(false) end
end))
table.insert(connections,autoFarm.raritySelect.Activated:Connect(function()
    if autoFarm.setRarityMenuOpen then autoFarm.setRarityMenuOpen(not autoFarm.rarityMenu.Visible) end
end))
table.insert(connections,autoFarm.rarityDismiss.Activated:Connect(function()
    if autoFarm.setRarityMenuOpen then autoFarm.setRarityMenuOpen(false) end
end))

-- Misc controls
toggle("ObbyBypassEnabled", "Desarmar Obby Anti-TP (eventos)", 0, miscContent, true)
toggle("AutoEventsEnabled", "Auto Farm Eventos (estrelas / drops)", 50, miscContent, false)
toggle("AutoFishingEnabled", "Auto Pescaria (cast perfeito)", 100, miscContent, false)
local _, eventStatusLabel, fishStatusLabel = statusCard("EventFishStatus", 150, miscContent, false)
local _, miscWsLabel, miscTrapLabel = statusCard("MiscStatus", 200, miscContent, false)

-- Config controls
toggle("FpsBoosterEnabled", "FPS Booster (graficos leves)", 0, configContent, false)
toggle("AntiAfkEnabled", "Anti-AFK (sem kick / sem idle)", 50, configContent, false)
toggle("HideSkipGrowthEnabled", "Ocultar Pular Crescimento", 100, configContent, false)
local _, configFpsLabel, configBoostLabel = statusCard("ConfigStatus", 150, configContent)
local _, configAfkLabel, configAfkPulseLabel = statusCard("ConfigAfkStatus", 200, configContent, false)

local grabDropControl = {autoActive=false,autoGeneration=0}
do
    local control = grabDropControl
    local row = create("Frame", {
        Name="GrabDropRow", Position=UDim2.fromOffset(0,100), Size=UDim2.fromOffset(418,42),
        BackgroundColor3=Color3.fromRGB(220,231,250), BackgroundTransparency=0.95, BorderSizePixel=0,
    },content)
    corner(row,10)
    stroke(row,0.9)
    control.label = text(row,"Label","Pegar e Dropar (1 ovo)",16,0,208,42,12)
    control.label.TextTruncate = Enum.TextTruncate.AtEnd
    control.button = button(row,"RunGrabDrop","Executar",232,7,82,28)
    control.button.TextSize, control.button.BackgroundTransparency = 11,0.25
    corner(control.button,7)
    stroke(control.button,0.82)
    control.autoButton = button(row,"AutoGrabDrop","Auto",322,7,84,28)
    control.autoButton.TextSize,control.autoButton.BackgroundTransparency = 11,0.25
    corner(control.autoButton,7)
    stroke(control.autoButton,0.82)
    control.revision = 0
    function control.render(active,message)
        if not row.Parent then return end
        control.revision += 1
        local revision = control.revision
        local automatic = control.autoActive == true
        control.button.Active,control.button.AutoButtonColor = not automatic,not automatic
        control.button.TextTransparency = automatic and 0.55 or 0
        control.button.Text = active and not automatic and "Parar" or "Executar"
        control.autoButton.Text = automatic and "Parar auto" or "Auto"
        control.autoButton.BackgroundColor3 = automatic and Color3.fromRGB(39,91,65) or Color3.fromRGB(34,62,58)
        control.autoButton.TextColor3 = automatic and Color3.fromRGB(220,255,231) or Color3.fromRGB(215,244,230)
        control.button.BackgroundColor3 = active and not automatic and Color3.fromRGB(82,38,42) or Color3.fromRGB(34,62,58)
        control.button.TextColor3 = active and not automatic and Color3.fromRGB(246,210,210) or Color3.fromRGB(215,244,230)
        control.label.Text = message or (automatic and "Pegar e Dropar (auto)" or "Pegar e Dropar (1 ovo)")
        if message and not active and not automatic then
            task.delay(4,function()
                if row.Parent and control.revision==revision then control.render(false) end
            end)
        end
    end
    control.render(false)
end


do
    troll.tab = button(panel,"Troll","",9,229,160,40)
    troll.tab.BackgroundTransparency = 1
    troll.tab.BackgroundColor3 = Color3.fromRGB(219,234,255)
    corner(troll.tab,6)
    troll.tabStroke = stroke(troll.tab,1)
    troll.tabLabel = text(troll.tab,"Label","Troll",42,0,110,40,12,Color3.fromRGB(161,170,184))
    troll.tabIcon = text(troll.tab,"Icon","T",15,0,22,40,15,Color3.fromRGB(161,170,184))
    troll.tabIcon.TextXAlignment = Enum.TextXAlignment.Center
    troll.indicator = create("Frame",{
        Position=UDim2.fromOffset(0,9),Size=UDim2.fromOffset(2,22),
        BackgroundColor3=Color3.fromRGB(203,221,235),BorderSizePixel=0,Visible=false,
    },troll.tab)
    corner(troll.indicator,2)
    troll.page = create("Frame",{
        Name="TrollSettings",Position=UDim2.fromOffset(200,68),Size=UDim2.fromOffset(418,348),
        BackgroundTransparency=1,Visible=false,
    },panel)
    text(troll.page,"Title","INTERCEPTAR OVOS",0,0,418,24,12)
    toggle("TrollEnabled","Derrubar quem carrega ovos",40,troll.page,false)
    local description = text(troll.page,"Description","Segue o mesmo jogador de perto, alternando armas ate ele soltar o ovo. Desative a opcao para interromper.",8,96,402,66,11,Color3.fromRGB(175,190,208))
    description.TextWrapped = true
    description.TextYAlignment = Enum.TextYAlignment.Top
    troll.statusLabel = text(troll.page,"Status","Troll desativado",8,177,402,48,11,Color3.fromRGB(162,224,188))
    troll.statusLabel.TextWrapped = true
    troll.statusLabel.TextYAlignment = Enum.TextYAlignment.Top
end


do
    local function organizePage(container, sections)
        local y = 0
        for index, section in ipairs(sections) do
            text(container, "SectionTitle" .. index, section.title,
                4, y, 410, 18, 10, Color3.fromRGB(149, 169, 187))
            y += 22
            for _, name in ipairs(section.rows) do
                local row = container:FindFirstChild(name)
                if row then
                    row.Position = UDim2.fromOffset(0, y)
                    y += 48
                end
            end
            y += 8
        end
    end
    local function renameOption(container, name, value)
        local row = container:FindFirstChild(name)
        local label = row and row:FindFirstChild("Label")
        if label then label.Text = value end
    end
    local function positionMenu(menu, row)
        local parent = row.Parent
        local minimum = parent.Position.Y.Offset
        local maximum = math.max(minimum, panel.Size.Y.Offset - menu.Size.Y.Offset - 12)
        local below = minimum + row.Position.Y.Offset + row.Size.Y.Offset + 6
        menu.Position = UDim2.fromOffset(parent.Position.X.Offset, math.clamp(below, minimum, maximum))
    end

    organizePage(content, {
        {title="COLETA", rows={"AutoStealEnabled", "StealPriorityRow", "GrabDropRow"}},
        {title="MOVIMENTO E PROTECAO", rows={"SpeedEnabled", "AntiTrapEnabled"}},
    })
    organizePage(eggsContent, {
        {title="COLETA E INVENTARIO", rows={"StealPetsPanelEnabled", "InstantStealEnabled", "PlantAllEggsRow"}},
        {title="ESP E FILTROS", rows={"EggEspEnabled", "EggEspFilterRow", "EggEspMissingIndex"}},
    })
    organizePage(miscContent, {
        {title="FARM E EVENTOS", rows={"AutoEventsEnabled", "AutoFishingEnabled"}},
        {title="PROTECAO NOS EVENTOS", rows={"ObbyBypassEnabled"}},
    })
    organizePage(configContent, {
        {title="DESEMPENHO", rows={"FpsBoosterEnabled", "ConfigStatus"}},
        {title="SESSAO", rows={"AntiAfkEnabled"}},
        {title="INTERFACE", rows={"HideSkipGrowthEnabled"}},
    })

    renameOption(content, "AutoStealEnabled", "Auto Steal [H]")
    renameOption(content, "SpeedEnabled", "Velocidade [V]")
    renameOption(content, "StealPriorityRow", "Prioridade")
    renameOption(eggsContent, "InstantStealEnabled", "Instant Steal (sem espera)")
    renameOption(eggsContent, "EggEspEnabled", "ESP de Ovos")
    renameOption(eggsContent, "EggEspMissingIndex", "Somente faltando no indice")
    renameOption(eggsContent, "EggEspFilterRow", "Categorias do ESP")
    renameOption(miscContent, "AutoEventsEnabled", "Auto Farm de Eventos")
    renameOption(miscContent, "AutoFishingEnabled", "Auto Pescaria")
    renameOption(miscContent, "ObbyBypassEnabled", "Protecao nos eventos (anti-TP)")
    renameOption(configContent, "FpsBoosterEnabled", "FPS Booster")
    renameOption(configContent, "AntiAfkEnabled", "Anti-AFK")

    positionMenu(priorityMenu, priorityRow)
    positionMenu(espFilterMenu, espFilterRow)
end


local serverBrowser = {
    items = {}, byId = {}, rows = {}, links = {}, seenCursors = {},
    limit = 1, generation = 0, joining = false, searching = false,
    closed = false, nextRequestAt = 0, rowHeight = 54, queuedJobs = {},
}

do
    local ui = serverBrowser
    local teleportService = getService("TeleportService")
    local requestFunction = type(request) == "function" and request
        or type(http_request) == "function" and http_request
        or (type(http) == "table" and type(http.request) == "function" and http.request)
        or (type(syn) == "table" and type(syn.request) == "function" and syn.request)

    local function connect(signal, callback)
        local connection = signal:Connect(callback)
        ui.links[#ui.links+1] = connection
        return connection
    end
    local function alive(token)
        return not ui.closed and gui.Parent ~= nil and ui.generation == token
    end
    local function paintButton(control, enabled)
        control.Active, control.Selectable = enabled, enabled
        control.TextColor3 = enabled and Color3.fromRGB(215,244,230) or Color3.fromRGB(133,147,163)
        control.BackgroundColor3 = enabled and Color3.fromRGB(34,62,58) or Color3.fromRGB(26,33,44)
    end
    local function notice(message)
        if not ui.closed then ui.resultsLabel.Text = message end
    end
    local function normalize(record)
        if type(record) ~= "table" or type(record.id) ~= "string" or record.id == "" or record.id == game.JobId then return end
        local playing, maximum = tonumber(record.playing), tonumber(record.maxPlayers)
        if not playing or not maximum or playing ~= playing or maximum ~= maximum then return end
        if playing < 0 or playing % 1 ~= 0 or maximum < 1 or maximum % 1 ~= 0 or maximum == math.huge then return end
        if playing >= maximum then return end
        return {id=record.id, playing=playing, maximum=maximum}
    end

    function ui.readPage(cursor)
        local url = string.format("https://games.roblox.com/v1/games/%d/servers/Public?sortOrder=Asc&limit=100&excludeFullGames=true", game.PlaceId)
        if cursor then url ..= "&cursor=" .. HttpService:UrlEncode(cursor) end
        local body
        if requestFunction then
            local ok, response = pcall(requestFunction, {
                Url=url, Method="GET", Headers={Accept="application/json"}, Timeout=12,
            })
            if not ok or type(response) ~= "table" then return nil, "Falha na consulta. Tente atualizar." end
            local code = tonumber(response.StatusCode or response.Status)
            if code == 429 then return nil, "Consultas limitadas. Aguarde e tente novamente." end
            if response.Success == false or (code and (code < 200 or code >= 300)) then
                return nil, code and ("Consulta recusada (HTTP " .. code .. ").") or "Consulta recusada pelo servidor."
            end
            body = response.Body
        else
            local ok, value = pcall(function() return game:HttpGet(url) end)
            if not ok then return nil, "Consulta HTTP indisponivel neste executor." end
            body = value
        end
        if type(body) ~= "string" then return nil, "Resposta de servidores invalida." end
        local ok, page = pcall(HttpService.JSONDecode, HttpService, body)
        if not ok or type(page) ~= "table" or type(page.data) ~= "table" then
            return nil, "Resposta de servidores invalida."
        end
        return page
    end

    function ui.render()
        if ui.closed then return end
        local busy = ui.searching or ui.joining
        ui.searchButton.Text = ui.searching and "Parar" or (ui.hasSearched and "Atualizar" or "Buscar")
        paintButton(ui.searchButton, not ui.joining)
        paintButton(ui.moreButton, not busy)
        ui.limitBox.TextEditable = not busy
        ui.moreButton.Visible = ui.nextCursor ~= nil and not ui.searching
        ui.empty.Visible = #ui.items == 0
        local first = math.max(1, math.floor(ui.scroll.CanvasPosition.Y / ui.rowHeight))
        for slot, row in ipairs(ui.rows) do
            local index = first + slot - 1
            local item = ui.items[index]
            row.root.Visible = item ~= nil
            row.id = item and item.id or nil
            if item then
                row.root.Position = UDim2.fromOffset(0, (index-1)*ui.rowHeight)
                row.title.Text = string.format("%d/%d jogadores", item.playing, item.maximum)
                row.detail.Text = string.format("%s | com voce: %d", item.id:sub(1,8), item.playing+1)
                row.enter.Text = ui.joining == item.id and "Entrando..." or "Entrar"
                paintButton(row.enter, not busy)
            end
        end
    end
    local function updateCanvas()
        ui.scroll.CanvasSize = UDim2.fromOffset(0, #ui.items*ui.rowHeight)
        local maximum = math.max(0, #ui.items*ui.rowHeight-ui.scroll.AbsoluteSize.Y)
        if ui.scroll.CanvasPosition.Y > maximum then ui.scroll.CanvasPosition = Vector2.new(0,maximum) end
    end
    function ui.cancelSearch()
        if not ui.searching then return end
        ui.generation += 1
        ui.searching = false
        ui.empty.Text = "Busca interrompida. Clique em Atualizar."
        notice(string.format("Resultados: %d | busca interrompida", #ui.items))
        ui.render()
    end
    function ui.setLimit(value)
        if ui.closed or ui.joining then return end
        local limit = tonumber(value)
        if not limit or limit ~= limit or math.abs(limit) == math.huge then limit = ui.limit end
        limit = math.clamp(math.floor(limit),0,1)
        ui.limitBox.Text = tostring(limit)
        if limit == ui.limit then return end
        ui.cancelSearch()
        ui.limit, ui.nextCursor = limit, nil
        ui.items, ui.byId, ui.seenCursors = {}, {}, {}
        ui.scroll.CanvasPosition = Vector2.zero
        updateCanvas()
        ui.empty.Text = "Clique em Buscar para consultar este limite."
        notice("Resultados")
        ui.render()
    end
    function ui.search(more)
        if ui.closed or ui.joining then return end
        if ui.searching then ui.cancelSearch() return end
        ui.setLimit(ui.limitBox.Text)
        if os.clock() < ui.nextRequestAt then notice("Aguarde 2 segundos entre consultas.") return end
        local cursor = more and ui.nextCursor or nil
        if more and not cursor then return end
        if not more then
            ui.items, ui.byId, ui.seenCursors = {}, {}, {}
            ui.nextCursor = nil
            ui.scroll.CanvasPosition = Vector2.zero
            updateCanvas()
        end
        ui.generation += 1
        local token = ui.generation
        ui.hasSearched, ui.searching = true, true
        ui.nextRequestAt = os.clock()+2
        ui.empty.Text = "Buscando servidores..."
        notice("Consultando servidores publicos...")
        ui.render()
        task.delay(20,function()
            if alive(token) and ui.searching then
                ui.cancelSearch()
                ui.empty.Text = "A consulta demorou demais. Tente novamente."
                notice("Tempo de consulta esgotado.")
            end
        end)
        task.spawn(function()
            local page, problem = ui.readPage(cursor)
            if not alive(token) then return end
            ui.searching = false
            if not page then
                ui.empty.Text = problem
                notice(problem)
                ui.render()
                return
            end
            local cursorKey = cursor or ""
            ui.seenCursors[cursorKey] = true
            local count, allAboveLimit = 0, #page.data > 0
            for _, record in ipairs(page.data) do
                local playing = type(record) == "table" and tonumber(record.playing)
                if not playing or playing <= ui.limit then allAboveLimit = false end
                local item = normalize(record)
                if item and item.playing <= ui.limit and not ui.byId[item.id] then
                    item.cursor = cursor
                    ui.byId[item.id] = item
                    ui.items[#ui.items+1] = item
                    count += 1
                end
            end
            table.sort(ui.items,function(a,b)
                if a.playing ~= b.playing then return a.playing < b.playing end
                return a.id < b.id
            end)
            local nextCursor = page.nextPageCursor
            ui.nextCursor = type(nextCursor) == "string" and nextCursor ~= ""
                and not ui.seenCursors[nextCursor] and not allAboveLimit and nextCursor or nil
            updateCanvas()
            ui.empty.Text = ui.limit == 0 and "Nenhum servidor vazio encontrado."
                or "Nenhum servidor com ate 1 jogador encontrado."
            notice(string.format("Resultados: %d",#ui.items))
            ui.render()
        end)
    end
    function ui.finishJoin(message)
        if ui.closed then return end
        ui.generation += 1
        ui.joining = false
        notice(message)
        ui.render()
    end
    function ui.prepareAutoExecute(id)
        if ui.closed or type(id) ~= "string" or id == "" or id == game.JobId then
            return false, "Destino invalido para reexecucao."
        end
        if ui.queuedJobs[id] then return true end
        local queueFunction = type(queue_on_teleport) == "function" and queue_on_teleport
            or type(queueonteleport) == "function" and queueonteleport
            or (type(syn) == "table" and type(syn.queue_on_teleport) == "function" and syn.queue_on_teleport)
        if not queueFunction then return false, "Reexecucao apos troca indisponivel neste executor." end
        if not ui.replaySource then
            local template = ui.replayTemplate
            if type(template) ~= "string" then return false, "Script ainda carregando. Tente novamente." end
            local equals = "="
            while template:find("]" .. equals .. "]",1,true) do equals ..= "=" end
            local quoted = "[" .. equals .. "[" .. template .. "]" .. equals .. "]"
            local source, count = template:gsub("__CPIOA_REPLAY_" .. "TEMPLATE__",function() return quoted end,1)
            if count ~= 1 then return false, "Copia de reexecucao invalida. Execute a versao atualizada." end
            ui.replaySource = source
        end
        local prefix = string.format([=[
if not game:IsLoaded() then game.Loaded:Wait() end
if game.PlaceId ~= %d or game.JobId ~= %q then return end
do
    local replayEnvironment = type(getgenv) == "function" and getgenv() or _G
    if replayEnvironment.CpioaAutoReloadJob == game.JobId then return end
    replayEnvironment.CpioaAutoReloadJob = game.JobId
    replayEnvironment.CpioaLanguage = %q
end
]=],game.PlaceId,id,i18n.language)
        local ok, result = pcall(queueFunction,prefix .. ui.replaySource)
        if not ok or result == false then return false, "Falha ao preparar reexecucao. Tente novamente." end
        ui.queuedJobs[id] = true
        return true
    end
    function ui.join(id)
        if ui.closed or ui.searching or ui.joining then return false end
        local item = ui.byId[id]
        if not item then return false end
        ui.generation += 1
        local token = ui.generation
        ui.joining = id
        notice("Conferindo a lotacao do servidor...")
        ui.render()
        task.delay(20,function()
            if alive(token) and ui.joining then ui.finishJoin("Entrada demorou demais. Atualize a lista.") end
        end)
        task.spawn(function()
            local page, problem = ui.readPage(item.cursor)
            if not alive(token) then return end
            if not page then ui.finishJoin(problem) return end
            local fresh
            for _, record in ipairs(page.data) do
                if type(record) == "table" and record.id == id then fresh = normalize(record) break end
            end
            if not fresh or fresh.playing > ui.limit then
                ui.finishJoin("Servidor mudou ou saiu da lista. Atualize.")
                return
            end
            item.playing, item.maximum = fresh.playing, fresh.maximum
            local prepared, reason = ui.prepareAutoExecute(id)
            if not prepared then ui.finishJoin(reason) return end
            notice("Entrando... reexecucao do script preparada.")
            ui.render()
            local ok = pcall(function() teleportService:TeleportToPlaceInstance(game.PlaceId,id,localPlayer) end)
            if not ok and alive(token) then ui.finishJoin("Falha ao iniciar a entrada. Tente novamente.") end
        end)
        return true
    end
    function ui.cleanup()
        if ui.closed then return end
        ui.closed = true
        ui.generation += 1
        ui.searching, ui.joining = false, false
        for _, connection in ipairs(ui.links) do connection:Disconnect() end
        table.clear(ui.links)
        table.clear(ui.items)
        table.clear(ui.byId)
    end

    ui.tab = button(panel,"Serve","",9,297,160,40)
    configTab.Position = UDim2.fromOffset(9,345)
    ui.tab.TextSize, ui.tab.BackgroundTransparency = 12, 1
    ui.tab.BackgroundColor3 = Color3.fromRGB(219,234,255)
    corner(ui.tab,6)
    ui.outline = stroke(ui.tab,1)
    ui.label = text(ui.tab,"Label","Serve",42,0,110,40,12,Color3.fromRGB(161,170,184))
    ui.indicator = create("Frame",{Position=UDim2.fromOffset(0,9),Size=UDim2.fromOffset(2,22),
        BackgroundColor3=Color3.fromRGB(203,221,235),BorderSizePixel=0,Visible=false},ui.tab)
    corner(ui.indicator,2)
    ui.iconParts = {}
    for i=1,3 do
        local rack = create("Frame",{Position=UDim2.fromOffset(15,10+i*6),Size=UDim2.fromOffset(16,4),
            BackgroundColor3=Color3.fromRGB(161,170,184),BorderSizePixel=0},ui.tab)
        corner(rack,1)
        ui.iconParts[i] = rack
    end
    ui.content = create("Frame",{Name="ServeSettings",Position=UDim2.fromOffset(200,68),
        Size=UDim2.fromOffset(418,348),BackgroundTransparency=1,Visible=false},panel)
    text(ui.content,"SectionTitle","SERVIDORES PUBLICOS",4,0,410,18,10,Color3.fromRGB(149,169,187))
    local filters = create("Frame",{Name="ServerFilters",Position=UDim2.fromOffset(0,22),
        Size=UDim2.fromOffset(418,42),BackgroundColor3=Color3.fromRGB(220,231,250),
        BackgroundTransparency=0.95,BorderSizePixel=0},ui.content)
    corner(filters,10)
    stroke(filters,0.9)
    text(filters,"Label","Maximo de jogadores",16,0,174,42,12)
    ui.limitBox = create("TextBox",{Name="PlayerLimit",Position=UDim2.fromOffset(192,9),
        Size=UDim2.fromOffset(44,24),Text="1",ClearTextOnFocus=false,Font=Enum.Font.GothamBold,
        TextSize=12,TextColor3=Color3.fromRGB(220,232,245),BackgroundColor3=Color3.fromRGB(12,19,28),
        BackgroundTransparency=0.32,BorderSizePixel=0},filters)
    corner(ui.limitBox,7)
    stroke(ui.limitBox,0.88)
    ui.searchButton = button(filters,"SearchServers","Buscar",250,7,156,28)
    ui.searchButton.TextSize, ui.searchButton.BackgroundTransparency = 12,0.25
    corner(ui.searchButton,7)
    stroke(ui.searchButton,0.85)
    text(ui.content,"LimitHint","0 = vazio | 1 = uma pessoa antes de voce entrar",4,69,410,16,10,Color3.fromRGB(149,169,187))
    ui.resultsLabel = text(ui.content,"ResultsTitle","Resultados",4,89,410,18,11,Color3.fromRGB(190,206,222))
    ui.resultsLabel.TextTruncate = Enum.TextTruncate.AtEnd
    ui.scroll = create("ScrollingFrame",{Name="ServerList",Position=UDim2.fromOffset(0,112),
        Size=UDim2.fromOffset(418,186),CanvasSize=UDim2.fromOffset(0,0),BackgroundTransparency=1,
        BorderSizePixel=0,ScrollBarThickness=4,ScrollBarImageColor3=Color3.fromRGB(149,169,187),
        ElasticBehavior=Enum.ElasticBehavior.Never,ScrollingDirection=Enum.ScrollingDirection.Y},ui.content)
    ui.empty = text(ui.scroll,"Empty","Clique em Buscar para procurar servidores.",8,0,398,136,12,Color3.fromRGB(161,176,193))
    ui.empty.TextWrapped, ui.empty.TextXAlignment = true,Enum.TextXAlignment.Center
    ui.moreButton = button(ui.content,"MoreServers","Mais resultados",0,308,418,30)
    ui.moreButton.TextSize, ui.moreButton.BackgroundTransparency = 12,0.25
    corner(ui.moreButton,7)
    stroke(ui.moreButton,0.85)
    for i=1,6 do
        local root = create("Frame",{Name="ServerRow"..i,Size=UDim2.new(1,-10,0,48),
            BackgroundColor3=Color3.fromRGB(220,231,250),BackgroundTransparency=0.95,
            BorderSizePixel=0,Visible=false},ui.scroll)
        corner(root,8)
        stroke(root,0.92)
        local row = {root=root}
        row.title = text(root,"Players","",12,4,270,20,12)
        row.detail = text(root,"Details","",12,25,270,16,10,Color3.fromRGB(149,169,187))
        row.enter = button(root,"JoinServer","Entrar",302,9,94,30)
        row.enter.TextSize, row.enter.BackgroundTransparency = 12,0.25
        corner(row.enter,7)
        stroke(row.enter,0.85)
        connect(row.enter.Activated,function() ui.join(row.id) end)
        ui.rows[i] = row
    end
    function ui.setTab(active, visible)
        ui.tab.BackgroundTransparency = active and 0.88 or 1
        ui.outline.Transparency = active and 0.92 or 1
        ui.indicator.Visible = active
        ui.label.TextColor3 = active and Color3.fromRGB(231,234,240) or Color3.fromRGB(161,170,184)
        for _, part in ipairs(ui.iconParts) do
            part.BackgroundColor3 = active and Color3.fromRGB(220,232,245) or Color3.fromRGB(161,170,184)
        end
        ui.content.Visible = active and visible
    end
    connect(ui.searchButton.Activated,function() ui.search(false) end)
    connect(ui.moreButton.Activated,function() ui.search(true) end)
    connect(ui.limitBox.FocusLost,function() ui.setLimit(ui.limitBox.Text) end)
    connect(ui.scroll:GetPropertyChangedSignal("CanvasPosition"),ui.render)
    connect(teleportService.TeleportInitFailed,function(player,_,_,placeId)
        if player == localPlayer and ui.joining and (placeId == nil or placeId == game.PlaceId) then
            ui.finishJoin("Entrada recusada. Atualize e escolha outro servidor.")
        end
    end)
    connect(gui.Destroying,ui.cleanup)
    ui.render()
end


do
    for i,tab in ipairs({main,eggsTab,autoFarm.tab,missions.tab,troll.tab,misc,serverBrowser.tab,configTab}) do
        tab.Position = UDim2.fromOffset(9,57+(i-1)*43)
    end
end

local fitScreen
local dragging, dragStart, startPosition = false, nil, nil
local minimized = false
local activeTab = "Main"
local minimizedPosition = env.CpioaMinimizedPosition or UDim2.fromScale(0.5, 0.5)

local function applyTabVisuals()
	local isMain = activeTab == "Main"
	local isOvos = activeTab == "Ovos"
	local isMisc = activeTab == "Misc"
	local isConfig = activeTab == "Config"
    local isServe = activeTab == "Serve"
    local isFarm = activeTab == "Farm"
	local activeText = Color3.fromRGB(231, 234, 240)
	local inactiveText = Color3.fromRGB(161, 170, 184)
	local activeIcon = Color3.fromRGB(220, 232, 245)
	heading.Text = activeTab
    local isMissions = activeTab == "Missoes"
    missions.tab.BackgroundTransparency = isMissions and 0.88 or 1
    missions.tabStroke.Transparency = isMissions and 0.92 or 1
    missions.indicator.Visible = isMissions
    missions.tabLabel.TextColor3 = isMissions and activeText or inactiveText
    missions.tabIcon.TextColor3 = isMissions and activeIcon or inactiveText
    missions.page.Visible = (not minimized) and isMissions
    local isTroll = activeTab == "Troll"
    troll.tab.BackgroundTransparency = isTroll and 0.88 or 1
    troll.tabStroke.Transparency = isTroll and 0.92 or 1
    troll.indicator.Visible = isTroll
    troll.tabLabel.TextColor3 = isTroll and activeText or inactiveText
    troll.tabIcon.TextColor3 = isTroll and activeIcon or inactiveText
    troll.page.Visible = (not minimized) and isTroll
	autoFarm.tab.BackgroundTransparency = isFarm and 0.88 or 1
	autoFarm.tabStroke.Transparency = isFarm and 0.92 or 1
	autoFarm.indicator.Visible = isFarm
	autoFarm.tabLabel.TextColor3 = isFarm and activeText or inactiveText
	autoFarm.tabIcon.TextColor3 = isFarm and activeIcon or inactiveText
	autoFarm.page.Visible = (not minimized) and isFarm

	main.BackgroundTransparency = isMain and 0.88 or 1
	mainStroke.Transparency = isMain and 0.92 or 1
	indicator.Visible = isMain
	mainLabel.TextColor3 = isMain and activeText or inactiveText
	for _, part in ipairs(mainIconParts) do
		part.BackgroundColor3 = isMain and activeIcon or inactiveText
	end

	eggsTab.BackgroundTransparency = isOvos and 0.88 or 1
	eggsStroke.Transparency = isOvos and 0.92 or 1
	eggsIndicator.Visible = isOvos
	eggsLabel.TextColor3 = isOvos and activeText or inactiveText
	eggsIconStroke.Color = isOvos and activeIcon or inactiveText
	eggsIconDot.BackgroundColor3 = isOvos and activeIcon or inactiveText

	misc.BackgroundTransparency = isMisc and 0.88 or 1
	miscStroke.Transparency = isMisc and 0.92 or 1
	miscIndicator.Visible = isMisc
	miscLabel.TextColor3 = isMisc and activeText or inactiveText
	for _, part in ipairs(miscIconParts) do
		part.BackgroundColor3 = isMisc and activeIcon or inactiveText
	end

	configTab.BackgroundTransparency = isConfig and 0.88 or 1
	configStroke.Transparency = isConfig and 0.92 or 1
	configIndicator.Visible = isConfig
	configLabel.TextColor3 = isConfig and activeText or inactiveText
	for _, part in ipairs(configIconParts) do
		part.BackgroundColor3 = isConfig and activeIcon or inactiveText
	end

	content.Visible = (not minimized) and isMain
	eggsContent.Visible = (not minimized) and isOvos
	miscContent.Visible = (not minimized) and isMisc
	configContent.Visible = (not minimized) and isConfig
    serverBrowser.setTab(isServe, not minimized)
    if minimized or not isFarm then
        autoFarm.rarityMenu.Visible = false
        autoFarm.rarityDismiss.Visible = false
        autoFarm.rarityArrow.Text = "v"
    end
	if minimized or not isMain then
		priorityMenu.Visible = false
	end
	if minimized or not isOvos then
		espFilterMenu.Visible = false
	end
end

local function selectTab(tabName)
    if tabName == "Troll" then
        activeTab = "Troll"
	elseif tabName == "Missoes" then
        activeTab = "Missoes"
    elseif tabName == "Farm" then
		activeTab = "Farm"
	elseif tabName == "Ovos" then
		activeTab = "Ovos"
	elseif tabName == "Misc" then
		activeTab = "Misc"
	elseif tabName == "Serve" then
        activeTab = "Serve"
	elseif tabName == "Config" then
		activeTab = "Config"
	else
		activeTab = "Main"
	end
	applyTabVisuals()
end

local function setMinimized(value)
	dragging = false
	if minimized then
		minimizedPosition = panel.Position
		env.CpioaMinimizedPosition = minimizedPosition
	end
	minimized = value
	panel.Size = UDim2.fromOffset(640, minimized and 57 or 427)
	main.Visible = not minimized
	autoFarm.tab.Visible = not minimized
    missions.tab.Visible = not minimized
    troll.tab.Visible = not minimized
	eggsTab.Visible = not minimized
	misc.Visible = not minimized
	configTab.Visible = not minimized
    serverBrowser.tab.Visible = not minimized
	applyTabVisuals()
	brand.Position = UDim2.fromOffset(19, minimized and 18 or 19)
	brand.TextXAlignment = minimized and Enum.TextXAlignment.Center or Enum.TextXAlignment.Left
	brand.Size = UDim2.fromOffset(minimized and 140 or 150, 21)
	if fitScreen then
		fitScreen()
	end
	panel.Position = minimized and minimizedPosition or UDim2.fromScale(0.5, 0.5)
end

table.insert(connections, minimize.Activated:Connect(function()
	setMinimized(not minimized)
end))
table.insert(connections, main.Activated:Connect(function()
	selectTab("Main")
	if minimized then
		setMinimized(false)
	end
end))
table.insert(connections, eggsTab.Activated:Connect(function()
	selectTab("Ovos")
	if minimized then
		setMinimized(false)
	end
end))
table.insert(connections, misc.Activated:Connect(function()
	selectTab("Misc")
	if minimized then
		setMinimized(false)
	end
end))
table.insert(connections, configTab.Activated:Connect(function()
	selectTab("Config")
	if minimized then
		setMinimized(false)
	end
end))

table.insert(connections,troll.tab.Activated:Connect(function()
    selectTab("Troll")
    if minimized then setMinimized(false) end
end))
table.insert(connections, missions.tab.Activated:Connect(function()
    selectTab("Missoes")
    if minimized then setMinimized(false) end
    if missions.refresh then missions.refresh(os.clock(),true) end
end))
table.insert(connections, autoFarm.tab.Activated:Connect(function()
    selectTab("Farm")
    if autoFarm.refreshCatalog then autoFarm.refreshCatalog() end
    if minimized then setMinimized(false) end
end))
table.insert(connections, serverBrowser.tab.Activated:Connect(function()
    selectTab("Serve")
    if minimized then setMinimized(false) end
end))
applyTabVisuals()

local function beginDrag(inputObj)
	if inputObj.UserInputType == Enum.UserInputType.MouseButton1
		or inputObj.UserInputType == Enum.UserInputType.Touch then
		dragging = true
		dragStart = inputObj.Position
		startPosition = panel.Position
	end
end

table.insert(connections, header.InputBegan:Connect(beginDrag))
table.insert(connections, brandBar.InputBegan:Connect(beginDrag))
table.insert(connections, UserInputService.InputEnded:Connect(function(inputObj)
	if inputObj.UserInputType == Enum.UserInputType.MouseButton1
		or inputObj.UserInputType == Enum.UserInputType.Touch then
		dragging = false
	end
end))
table.insert(connections, UserInputService.InputChanged:Connect(function(inputObj)
	if dragging and (inputObj.UserInputType == Enum.UserInputType.MouseMovement
		or inputObj.UserInputType == Enum.UserInputType.Touch) then
		local delta = inputObj.Position - dragStart
		panel.Position = UDim2.new(
			startPosition.X.Scale,
			startPosition.X.Offset + delta.X,
			startPosition.Y.Scale,
			startPosition.Y.Offset + delta.Y
		)
		if minimized then
			minimizedPosition = panel.Position
			env.CpioaMinimizedPosition = minimizedPosition
		end
	end
end))

local cameraConnection
fitScreen = function()
	local camera = Workspace.CurrentCamera
	if camera then
		local viewport = camera.ViewportSize
		scale.Scale = math.min(
			1,
			math.max(0.1, (viewport.X - 32) / 640),
			math.max(0.1, (viewport.Y - 80) / 427)
		)
		panel.Position = minimized and minimizedPosition or UDim2.fromScale(0.5, 0.5)
	end
end

local function watchCamera()
	if cameraConnection then
		cameraConnection:Disconnect()
		cameraConnection = nil
	end
	if Workspace.CurrentCamera then
		cameraConnection = Workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(fitScreen)
	end
	fitScreen()
end

table.insert(connections, Workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(watchCamera))
watchCamera()

-- Movement, Anti-Trap, ContentCatalog Bypass & Safe Carry
local charConnections = {}
local eggSignalConns = {}
local wasSpeedMoving = false
local lastTrapSweep = 0
local disarmedTraps = 0
local hadObbyAttr = Workspace:GetAttribute("ClientObbyAntiTp")

local SUSPEND_TOKEN = {}
local acSuspendTable = nil
local acRecord = nil

local carry = {
	isCarrying = false,
	areaId = nil,
	uid = nil,
	known = false,
}

local function flag(name)
	return gui:GetAttribute(name) == true
end

local function numAttr(name, fallback)
	local v = gui:GetAttribute(name)
	return type(v) == "number" and v or fallback
end

local function clearCharConns()
	for _, conn in ipairs(charConnections) do
		if conn and conn.Disconnect then
			pcall(function()
				conn:Disconnect()
			end)
		end
	end
	table.clear(charConnections)
end

local function getCharacterParts()
	local char = localPlayer.Character
	if not char then
		return nil, nil, nil
	end
	local hum = char:FindFirstChildOfClass("Humanoid")
	local hrp = char:FindFirstChild("HumanoidRootPart")
	if not hum or not hrp or not hrp:IsA("BasePart") or hum.Health <= 0 then
		return nil, nil, nil
	end
	return char, hum, hrp
end

local function getSeparationLine()
	local world = Workspace:FindFirstChild("World")
	local areas = world and world:FindFirstChild("Areas")
	local line = areas and areas:FindFirstChild("SeparationLine")
	return (line and line:IsA("BasePart")) and line or nil
end

-- localiza tabela interna de suspensao e record do ContentCatalog mantendo heartbeat ProbeSatchel ativo
local function findAcSuspendTable()
	if not getconnections or not getupvalues or not getconstants then
		return nil, nil
	end
	for _, conn in ipairs(getconnections(RunService.PostSimulation)) do
		local fn = conn.Function
		if type(fn) == "function" then
			local src = debug.info and debug.info(fn, "s") or ""
			if src:find("ContentCatalog", 1, true) and not src:find("ContentCatalog.", 1, true) then
				local ok, ups = pcall(getupvalues, fn)
				if ok and type(ups) == "table" then
					local foundSuspend, foundRecord = nil, nil
					for _, upVal in pairs(ups) do
						if
							type(upVal) == "table"
							and not table.isfrozen(upVal)
							and rawget(upVal, "ValidationLocked") ~= nil
							and rawget(upVal, "MovementMode") ~= nil
						then
							foundRecord = upVal
						elseif type(upVal) == "function" and not foundSuspend then
							local okC, consts = pcall(getconstants, upVal)
							if okC and type(consts) == "table" then
								local hasNext, hasAttr = false, false
								for _, cv in pairs(consts) do
									if cv == "next" then
										hasNext = true
									elseif cv == "GetAttribute" then
										hasAttr = true
									end
								end
								if hasNext and hasAttr then
									local okU2, subUps = pcall(getupvalues, upVal)
									if okU2 and type(subUps) == "table" then
										local confirmed = false
										for _, sv in pairs(subUps) do
											if type(sv) == "table" and table.find(sv, "InBossArena") then
												confirmed = true
												break
											end
										end
										if confirmed then
											for _, sv in pairs(subUps) do
												if
													type(sv) == "table"
													and not table.isfrozen(sv)
													and not table.find(sv, "InBossArena")
													and not (type(sv[1]) == "number" and type(sv[2]) == "table")
												then
													foundSuspend = sv
													break
												end
											end
										end
									end
								end
							end
						end
					end
					if foundSuspend or foundRecord then
						return foundSuspend, foundRecord
					end
				end
			end
		end
	end
	return nil, nil
end

acSuspendTable, acRecord = findAcSuspendTable()

local function setAcValidationLock(locked)
	if acRecord == nil then
		local sTbl, rTbl = findAcSuspendTable()
		acSuspendTable = acSuspendTable or sTbl
		acRecord = acRecord or rTbl
	end
	if type(acRecord) == "table" then
		pcall(function()
			if locked then
				acRecord.ValidationLocked = true
				acRecord.MovementMode = "Initializing"
			else
				acRecord.ValidationLocked = false
			end
		end)
	end
end

local eggs = {
	byUid = {},
	promptOriginals = {},
	hadFastPickupAttr = Workspace:GetAttribute("FastEggPickupTime"),
	lastPromptSweep = 0,
	lastUiRefresh = 0,
	eggStateMod = nil,
	assetsMod = nil,
	areasMod = nil,
	mutationsMod = nil,
	balanceMod = nil,
	slotIdentityMod = nil,
	saveMod = nil,
	espPool = {},
	espLayer = nil,
}

local cleaned = false
local syncAntiCheatBypass
local loadEggModules
local autoEvents

local STEAL_CORRIDOR_Z = -363.92
local STEAL_VOID_POS = Vector3.new(5954.285, 17002.164, 15683.981)
local STEAL_LIFT_Y = 42.6
local STEAL_OUT_STEP = 1500
local STEAL_OUT_PAUSE = 0.02
local STEAL_HOLD_EGG = 0.60
local STEAL_VOID_TIMEOUT = 1.5
local STEAL_RET_STEP = 320
local STEAL_RET_PAUSE = 0.074
local STEAL_DROP_HOLD = 0.20
local STEAL_REGRAB_HOLD = 0.22
local STEAL_DROP_WAITS = { 0.20, 0.42, 0.68 }
local STEAL_DROP_POINTS = {
	Vector3.new(590.43, 71.02, -416.29),
	Vector3.new(596.67, 71.02, -323.25),
	Vector3.new(583.50, 71.02, -371.58),
}

local autoSteal = {
	active = false,
	token = 0,
	claimed = 0,
	dropIdx = 0,
	lockedAc = false,
	lastClaimedAt = 0,
	lastRelocateAt = 0,
	lastRelocatePos = nil,
	lastDeliveryFailedAt = 0,
	lastInvFullAt = 0,
	lastError = nil,
	skipUntil = {},
    leftDropped = {},
	status = "Steal: pronto",
	statusColor = Color3.fromRGB(175, 190, 208),
}

local function setStealStatus(txt, col)
	autoSteal.status = txt
	autoSteal.statusColor = col or Color3.fromRGB(175, 190, 208)
	if stealStatusLabel and stealStatusLabel.Parent then
		stealStatusLabel.Text = txt
		stealStatusLabel.TextColor3 = autoSteal.statusColor
	end
end

local function refreshStealCount()
	if stealCountLabel and stealCountLabel.Parent then
		stealCountLabel.Text = string.format("Entregues: %d", autoSteal.claimed)
	end
end

function autoSteal.isAlive(myToken)
	return autoSteal.token == myToken and (flag("AutoStealEnabled") or autoSteal.manualUid ~= nil) and not cleaned
end

function autoSteal.sleep(seconds, myToken)
	local deadline = os.clock() + seconds
	while os.clock() < deadline do
		if not autoSteal.isAlive(myToken) then
			return false
		end
		task.wait(math.min(0.05, math.max(0.01, deadline - os.clock())))
	end
	return autoSteal.isAlive(myToken)
end

function autoSteal.getSepX()
	local line = getSeparationLine()
	return line and line.Position.X or 552.2
end

function autoSteal.getStartPos()
	return Vector3.new(autoSteal.getSepX() - 23.86, 70.57, STEAL_CORRIDOR_Z)
end

function autoSteal.safeReadCarry(eggState)
	if eggState and type(eggState.ReadCarryState) == "function" then
		local okS, st = pcall(eggState.ReadCarryState)
		if okS and type(st) == "table" and type(st.IsCarrying) == "boolean" then
			return st
		end
	end
	return nil
end

function autoSteal.readLiveEgg(eggState, uid)
	if eggState and type(eggState.ReadFieldEgg) == "function" then
		local okR, rec = pcall(eggState.ReadFieldEgg, uid)
		if okR and type(rec) == "table" then
			return rec
		end
	end
	return eggs.byUid[uid]
end

function autoSteal.tpTo(pos, myToken)
	if not autoSteal.isAlive(myToken) then
		return false
	end
	local char, hum, hrp = getCharacterParts()
	if not char or not hum or not hrp then
		return false
	end
	autoSteal.lockedAc = true
	setAcValidationLock(true)
	if hrp.Anchored then
		hrp.Anchored = false
	end
	if hum.PlatformStand then
		hum.PlatformStand = false
	end
	if hum.Sit then
		hum.Sit = false
	end
	hrp.AssemblyLinearVelocity = Vector3.zero
	hrp.AssemblyAngularVelocity = Vector3.zero
	hrp.CFrame = CFrame.new(pos)
	return true
end

function autoSteal.hopCorridorX(targetX, cruiseY, stepSize, pauseSec, myToken, checkFn)
	local _, _, hrp = getCharacterParts()
	if not hrp then
		return false
	end
	local curX = hrp.Position.X
	local dir = targetX >= curX and 1 or -1
	while (targetX - curX) * dir > stepSize + 24 do
		if not autoSteal.isAlive(myToken) then
			return false
		end
		if checkFn and not checkFn() then
			return false
		end
		curX += dir * stepSize
		if not autoSteal.tpTo(Vector3.new(curX, cruiseY, STEAL_CORRIDOR_Z), myToken) then
			return false
		end
		if not autoSteal.sleep(pauseSec, myToken) then
			return false
		end
	end
	return autoSteal.isAlive(myToken)
end


function autoSteal.returnSafe(myToken)
	if not autoSteal.isAlive(myToken) then return false end
	if autoSteal.dropOnlyUid and autoSteal.dropPickupSent then return false end
	local _, _, hrp = getCharacterParts()
	if not hrp then return false end
	local startPos = autoSteal.getStartPos()
	if hrp.Position.X > 640 then
		local returned = autoSteal.hopCorridorX(startPos.X, math.max(hrp.Position.Y, startPos.Y + STEAL_LIFT_Y), STEAL_RET_STEP, STEAL_RET_PAUSE, myToken)
		if not returned then return false end
	end
	if not autoSteal.isAlive(myToken) then return false end
	return autoSteal.tpTo(startPos, myToken)
end

function autoSteal.markSkip(uid, seconds)
	autoSteal.skipUntil[uid] = os.clock() + (seconds or 8)
end

local function isBetterStealCandidate(a, b, mode)
	if not b then
		return true
	end
	if mode == "Best Value" or mode == "Minimum Income" then
		if a.income ~= b.income then
			return a.income > b.income
		end
		if a.rank ~= b.rank then
			return a.rank > b.rank
		end
		return a.dist < b.dist
	elseif mode == "Heaviest Weight" then
		if a.weight ~= b.weight then
			return a.weight > b.weight
		end
		if a.scale ~= b.scale then
			return a.scale > b.scale
		end
		return a.income > b.income
	elseif mode == "Largest Size" then
		if a.scale ~= b.scale then
			return a.scale > b.scale
		end
		if a.weight ~= b.weight then
			return a.weight > b.weight
		end
		return a.income > b.income
	elseif mode == "Mutations" then
		if a.hasMut ~= b.hasMut then
			return a.hasMut > b.hasMut
		end
		if a.mutMult ~= b.mutMult then
			return a.mutMult > b.mutMult
		end
		if a.mutCount ~= b.mutCount then
			return a.mutCount > b.mutCount
		end
		return a.income > b.income
	elseif mode == "Highest Area" then
		if a.areaOrder ~= b.areaOrder then
			return a.areaOrder > b.areaOrder
		end
		if a.rank ~= b.rank then
			return a.rank > b.rank
		end
		return a.income > b.income
	elseif mode == "Nearest" then
		if a.dist ~= b.dist then
			return a.dist < b.dist
		end
		if a.income ~= b.income then
			return a.income > b.income
		end
		return a.rank > b.rank
	elseif mode == "Furthest" then
		if a.posX ~= b.posX then
			return a.posX > b.posX
		end
		if a.income ~= b.income then
			return a.income > b.income
		end
		return a.rank > b.rank
	else
		-- Highest Rarity (default)
		if a.rank ~= b.rank then
			return a.rank > b.rank
		end
		if a.mutMult ~= b.mutMult then
			return a.mutMult > b.mutMult
		end
		if a.income ~= b.income then
			return a.income > b.income
		end
		return a.dist < b.dist
	end
end

function autoSteal.pickTarget(originPos)
	local now = os.clock()
	local mode = tostring(gui:GetAttribute("StealPriority") or "Highest Rarity")
	local minIncome = numAttr("StealMinIncome", 0)
	local isIndexMode = (mode == "Indice")
	local idxTbl = isIndexMode and eggs.getIndexTable() or nil
	local ownedEggs = isIndexMode and eggs.getOwnedEggSet() or nil
	local refPos = originPos or autoSteal.getStartPos()
	local bestCand = nil
	for uid, rec in pairs(eggs.byUid) do
		local skipAt = autoSteal.skipUntil[uid]
		if skipAt and now >= skipAt then
			autoSteal.skipUntil[uid] = nil
			skipAt = nil
		end
		if not autoSteal.leftDropped[uid] and not skipAt and rec and (rec.State == "Slot" or rec.State == "Dropped") and eggs.isMainCorridorEgg(rec) and eggs.isReachableEgg(rec, originPos) then
			if isIndexMode and not eggs.isMissingFromIndex(rec, idxTbl, ownedEggs) then
				continue
			end
			local p = rec.BottomCFrame.Position
			local rank = eggs.getMeta(rec.AssetCategory)
			local muts = eggs.getMutations(rec)
			local mutCount = #muts + (rec.HasParasite == true and 1 or 0)
			local mutMult = eggs.getMutationMult(rec, muts)
			local scale = type(rec.AssetScale) == "number" and rec.AssetScale or 1
			local income = eggs.getIncome(rec, scale, muts, mutMult)
			if mode == "Minimum Income" and minIncome > 0 and income < minIncome then
				continue
			end
			local cand = {
				rec = rec,
				rank = rank,
				mutCount = mutCount,
				hasMut = mutCount > 0 and 1 or 0,
				mutMult = mutMult,
				scale = scale,
				income = income,
				weight = eggs.getWeightKg(rec, scale),
				areaOrder = eggs.getAreaOrder(rec.AreaId),
				posX = p.X,
				dist = (p - refPos).Magnitude,
			}
			if isBetterStealCandidate(cand, bestCand, mode) then
				bestCand = cand
			end
		end
	end
	return bestCand and bestCand.rec or nil
end

function autoSteal.slotKeyFor(rec)
	if rec and eggs.slotIdentityMod and type(eggs.slotIdentityMod.LooksLikeFirstAreaUid) == "function" then
		local okF, isFirst = pcall(eggs.slotIdentityMod.LooksLikeFirstAreaUid, rec.Uid)
		if okF and isFirst and type(eggs.slotIdentityMod.SlotKey) == "function" then
			local okK, k = pcall(eggs.slotIdentityMod.SlotKey, rec.AreaId, rec.NestId)
			if okK then
				return k
			end
		end
	end
	return nil
end


function autoSteal.waitCarryState(eggState, targetCarrying, timeoutSec, myToken, expectedUid)
	local deadline = os.clock() + timeoutSec
	while os.clock() < deadline do
		if not autoSteal.isAlive(myToken) then return false end
		local st = autoSteal.safeReadCarry(eggState)
		local carryingNow, currentUid
		if st then
			carryingNow = st.IsCarrying
			currentUid = st.Uid
		elseif carry.known then
			carryingNow = carry.isCarrying
			currentUid = carry.uid
		end
		if carryingNow == targetCarrying and (not targetCarrying or expectedUid == nil or currentUid == expectedUid) then
			return true
		end
		task.wait(0.03)
	end
	return false
end


function autoSteal.tryGrabEgg(eggState, uid, slotKey, myToken)
	if type(uid) ~= "string" or type(eggState) ~= "table" or type(eggState.CarryFieldEgg) ~= "function" then
		return false
	end
	local invMark = autoSteal.lastInvFullAt
	for attempt = 1, 2 do
		if not autoSteal.isAlive(myToken) then return false end
		local current = autoSteal.safeReadCarry(eggState)
		if current and current.IsCarrying then
			return current.Uid == uid
		end
		if autoSteal.dropOnlyUid == uid then autoSteal.dropPickupSent = true end
		local ok, accepted, reason = pcall(eggState.CarryFieldEgg, uid, slotKey)
		if not autoSteal.isAlive(myToken) then return false end
		if ok and accepted == true and autoSteal.waitCarryState(eggState, true, 0.35, myToken, uid) then
			return true
		end
		if not ok then autoSteal.lastError = tostring(accepted)
		elseif accepted ~= true and reason ~= nil then autoSteal.lastError = tostring(reason) end
		if autoSteal.lastInvFullAt > invMark then return false end
		if attempt == 1 and not autoSteal.sleep(0.1, myToken) then return false end
	end
	return false
end

function autoSteal.deliverViaRelay(eggState, carryUid, myToken)
	if not autoSteal.isAlive(myToken) or type(carryUid) ~= "string" or autoSteal.leftDropped[carryUid] then return false end
	local initialCarry = autoSteal.safeReadCarry(eggState)
	if not initialCarry or not initialCarry.IsCarrying or initialCarry.Uid ~= carryUid then return false end
	local claimMark = autoSteal.lastClaimedAt
	autoSteal.dropIdx = (autoSteal.dropIdx % #STEAL_DROP_POINTS) + 1
	local dropPt = STEAL_DROP_POINTS[autoSteal.dropIdx]
	local startPos = autoSteal.getStartPos()

	setStealStatus("Steal: voltando rapido...", Color3.fromRGB(162, 224, 188))
	local _, _, hrp0 = getCharacterParts()
	if hrp0 and hrp0.Position.X <= 640 then
		if autoSteal.sleep(0.18, myToken) then
			local failMark = autoSteal.lastDeliveryFailedAt
			autoSteal.tpTo(startPos, myToken)
			local w0 = os.clock()
			while os.clock() - w0 < 0.85 do
				if not autoSteal.isAlive(myToken) then
					return false
				end
				if autoSteal.lastClaimedAt > claimMark then
					return true
				end
				local stCheck = autoSteal.safeReadCarry(eggState)
				if autoSteal.lastDeliveryFailedAt > failMark then return false end
				if stCheck and stCheck.IsCarrying and stCheck.Uid ~= carryUid then return false end
				task.wait(0.03)
			end
		end
		if not autoSteal.isAlive(myToken) then return false end
		local stPost = autoSteal.safeReadCarry(eggState)
		if stPost and not stPost.IsCarrying then
			return autoSteal.lastClaimedAt > claimMark
		end
	end

	local retCruiseY = math.max(hrp0 and hrp0.Position.Y or dropPt.Y, dropPt.Y)
	if retCruiseY < dropPt.Y + STEAL_LIFT_Y then
		retCruiseY = dropPt.Y + STEAL_LIFT_Y
	end

	local flewBack = autoSteal.hopCorridorX(dropPt.X, retCruiseY, STEAL_RET_STEP, STEAL_RET_PAUSE, myToken, function()
		local st = autoSteal.safeReadCarry(eggState)
		return st ~= nil and st.IsCarrying == true and st.Uid == carryUid
	end)
	if not flewBack then
		if autoSteal.lastClaimedAt > claimMark then
			return true
		end
		autoSteal.returnSafe(myToken)
		return false
	end

	for attempt = 1, #STEAL_DROP_WAITS do
		if not autoSteal.isAlive(myToken) then
			return false
		end
		local stNow = autoSteal.safeReadCarry(eggState)
		if stNow and not stNow.IsCarrying then
			return autoSteal.lastClaimedAt > claimMark
		end
		if not stNow or stNow.Uid ~= carryUid then return false end
		local uid = carryUid

		setStealStatus("Steal: relay na entrada...", Color3.fromRGB(162, 224, 188))
		if not autoSteal.tpTo(dropPt + Vector3.new(0, 2.5, 0), myToken) then
			return false
		end
		if not autoSteal.sleep(STEAL_DROP_HOLD, myToken) then
			return false
		end

		local okDrop, acceptedDrop = pcall(eggState.DropFieldEgg, "PlayerRequest")
		if not autoSteal.isAlive(myToken) then return false end
		if not okDrop or acceptedDrop ~= true then return false end
		if not autoSteal.waitCarryState(eggState, false, 0.75, myToken) then
			if autoSteal.lastClaimedAt > claimMark then
				return true
			end
			autoSteal.returnSafe(myToken)
			return false
		end
		if not autoSteal.sleep(0.03, myToken) then
			return false
		end

		local preDropRec = uid and autoSteal.readLiveEgg(eggState, uid) or nil
		local preDropPos = preDropRec and typeof(preDropRec.BottomCFrame) == "CFrame" and preDropRec.BottomCFrame.Position or nil
		if not preDropRec or not preDropPos or preDropPos.X > 690 then
			autoSteal.tpTo(startPos, myToken)
			return false
		end

		local safeWait = STEAL_DROP_WAITS[attempt]
		autoSteal.tpTo(startPos, myToken)
		if not autoSteal.sleep(safeWait, myToken) then
			return false
		end

		local dropRec = uid and autoSteal.readLiveEgg(eggState, uid) or nil
		local dropPos = dropRec and typeof(dropRec.BottomCFrame) == "CFrame" and dropRec.BottomCFrame.Position or nil
		if not dropRec or not dropPos or dropPos.X > 690 then
			return false
		end

		autoSteal.tpTo(dropPos + Vector3.new(0, 3.0, 0), myToken)
		if not autoSteal.sleep(STEAL_REGRAB_HOLD, myToken) then
			return false
		end
		local regrabKey = (dropRec.State == "Slot") and autoSteal.slotKeyFor(dropRec) or nil
		if not autoSteal.tryGrabEgg(eggState, uid, regrabKey, myToken) then
			autoSteal.tpTo(startPos, myToken)
			return false
		end
		if not autoSteal.sleep(0.02, myToken) then
			return false
		end

		local failMark = autoSteal.lastDeliveryFailedAt
		autoSteal.tpTo(startPos, myToken)
		local waitStart = os.clock()
		local _, humClaim = getCharacterParts()
		while os.clock() - waitStart < 1.15 do
			if not autoSteal.isAlive(myToken) then return false end
			if autoSteal.lastClaimedAt > claimMark then
				if humClaim then
					humClaim:Move(Vector3.zero, false)
				end
				return true
			end
			local stCheck = autoSteal.safeReadCarry(eggState)
			if stCheck and not stCheck.IsCarrying then
				if humClaim then
					humClaim:Move(Vector3.zero, false)
				end
				if autoSteal.lastDeliveryFailedAt > failMark then break end
				task.wait(0.02)
				continue
			end
			if not stCheck or stCheck.Uid ~= carryUid then return false end
			local dt = os.clock() - waitStart
			if humClaim then
				humClaim:Move(Vector3.new(-1, 0, 0), false)
			end
			if dt > 0.14 then
				local wobbleX = startPos.X - math.min((dt - 0.14) * 14, 4.0)
				autoSteal.tpTo(Vector3.new(wobbleX, startPos.Y, STEAL_CORRIDOR_Z), myToken)
			end
			task.wait(0.02)
		end
		if not autoSteal.isAlive(myToken) then return false end
		if humClaim then
			humClaim:Move(Vector3.zero, false)
		end

		local stAfter = autoSteal.safeReadCarry(eggState)
		if stAfter and not stAfter.IsCarrying then
			return autoSteal.lastClaimedAt > claimMark
		end
	end

	return autoSteal.lastClaimedAt > claimMark
end

function autoSteal.takeTarget(eggState, target, myToken)
	local tUid = target.Uid
	local eggPos = target.BottomCFrame.Position
	local standPos = Vector3.new(eggPos.X, eggPos.Y + 3.0, eggPos.Z)
	local startPos = autoSteal.getStartPos()

	local _, _, hrp = getCharacterParts()
	if not hrp then
		return false
	end
	if hrp.Position.X > 640 then
		setStealStatus("Steal: resetando base...", Color3.fromRGB(240, 200, 120))
		if not autoSteal.returnSafe(myToken) then
			return false
		end
		if not autoSteal.sleep(0.06, myToken) then
			return false
		end
	elseif hrp.Position.X > autoSteal.getSepX() - 4 then
		if not autoSteal.tpTo(startPos, myToken) then
			return false
		end
		if not autoSteal.sleep(0.05, myToken) then
			return false
		end
	elseif (hrp.Position - startPos).Magnitude > 18 or hrp.Position.Y > 82 then
		if not autoSteal.tpTo(startPos, myToken) then
			return false
		end
		if not autoSteal.sleep(0.04, myToken) then
			return false
		end
	end

	setStealStatus(string.format("Steal: %s (%s)", tostring(target.AssetCategory), tostring(target.AreaId)), Color3.fromRGB(162, 224, 188))
	local outCruiseY = math.max(startPos.Y, eggPos.Y) + STEAL_LIFT_Y
	local okHop = autoSteal.hopCorridorX(eggPos.X, outCruiseY, STEAL_OUT_STEP, STEAL_OUT_PAUSE, myToken, function()
		local live = autoSteal.readLiveEgg(eggState, tUid)
		return live ~= nil and (live.State == "Slot" or live.State == "Dropped")
	end)
	if not okHop then
		return false
	end

	if not autoSteal.tpTo(standPos, myToken) then
		return false
	end

	local holdStart = os.clock()
	while os.clock() - holdStart < STEAL_HOLD_EGG do
		if not autoSteal.isAlive(myToken) then
			return false
		end
		local liveNow = autoSteal.readLiveEgg(eggState, tUid)
		if not liveNow or (liveNow.State ~= "Slot" and liveNow.State ~= "Dropped") then
			return false
		end
		local _, humNow, hrpNow = getCharacterParts()
		if not humNow or not hrpNow then
			return false
		end
		if (hrpNow.Position - standPos).Magnitude > 6 then
			autoSteal.tpTo(standPos, myToken)
		else
			humNow.Sit = false
			humNow.PlatformStand = false
		end
		task.wait(0.025)
	end

	local livePreVoid = autoSteal.readLiveEgg(eggState, tUid)
	if not livePreVoid or (livePreVoid.State ~= "Slot" and livePreVoid.State ~= "Dropped") then
		return false
	end

	setStealStatus(string.format("Steal: void reset (%s)", tostring(target.AreaId)), Color3.fromRGB(162, 224, 188))
	local relocMark = autoSteal.lastRelocateAt
	if not autoSteal.tpTo(STEAL_VOID_POS, myToken) then
		return false
	end

	local waitRelocStart = os.clock()
	local relocated = false
	while os.clock() - waitRelocStart < STEAL_VOID_TIMEOUT do
		if not autoSteal.isAlive(myToken) then
			return false
		end
		local _, _, hrpNow = getCharacterParts()
		if autoSteal.lastRelocateAt > relocMark then
			relocated = true
			break
		end
		if hrpNow and hrpNow.Position.Y < 500 and (hrpNow.Position - eggPos).Magnitude < 100 then
			relocated = true
			break
		end
		task.wait(0.02)
	end
	if not relocated then
		if autoSteal.isAlive(myToken) then
			autoSteal.markSkip(tUid, 6)
			setStealStatus("Steal: reset sem resposta; recuperando", Color3.fromRGB(240, 200, 120))
			autoSteal.returnSafe(myToken)
		end
		return false
	end
	if not autoSteal.sleep(0.035, myToken) then return false end

	local _, _, hrpAfter = getCharacterParts()
	if not hrpAfter then
		return false
	end
	local distFromEgg = (hrpAfter.Position - eggPos).Magnitude
	if distFromEgg > 45 then
		autoSteal.markSkip(tUid, 6)
		autoSteal.returnSafe(myToken)
		return false
	end
	if distFromEgg > 10 then
		autoSteal.tpTo(standPos, myToken)
		if not autoSteal.sleep(0.025, myToken) then
			return false
		end
	end

	local liveGrab = autoSteal.readLiveEgg(eggState, tUid)
	if not liveGrab or (liveGrab.State ~= "Slot" and liveGrab.State ~= "Dropped") then
		return false
	end

	local invMark = autoSteal.lastInvFullAt
	local slotKey = autoSteal.slotKeyFor(liveGrab)
	if not autoSteal.tryGrabEgg(eggState, tUid, slotKey, myToken) then
		if autoSteal.lastInvFullAt > invMark then
			setStealStatus("Steal: inventario cheio", Color3.fromRGB(230, 145, 130))
			autoSteal.returnSafe(myToken)
			autoSteal.sleep(3.0, myToken)
			return false
		end
		autoSteal.markSkip(tUid, 10)
		autoSteal.returnSafe(myToken)
		return false
	end

	return tUid
end

function autoSteal.stealTarget(eggState, target, myToken)
    if autoSteal.leftDropped[target.Uid] then return false end
    local uid = autoSteal.takeTarget(eggState, target, myToken)
    if not uid or not autoSteal.isAlive(myToken) then return false end
    return autoSteal.deliverViaRelay(eggState, uid, myToken)
end


function autoSteal.stop(keepStatus)
    if grabDropControl.autoActive and grabDropControl.ownedToken == autoSteal.token then
        grabDropControl.stopAuto("Auto interrompido",false)
    end
	autoSteal.token += 1
	autoSteal.active = false
	local testRun = autoSteal.testRun
	if testRun then
		autoSteal.testRun = nil
		autoSteal.disconnectTest(testRun)
		autoSteal.lastTestResult = {
			uid = testRun.uid, success = false, cancelled = true,
			attempts = testRun.attempts, recoveries = testRun.recoveries,
			message = "Teste cancelado", at = os.clock(),
		}
	end
	if autoSteal.dropOnlyUid and not autoSteal.dropPickupSent then
		autoSteal.leftDropped[autoSteal.dropOnlyUid] = nil
	end
	autoSteal.dropOnlyUid, autoSteal.dropPickupSent = nil, nil
	autoSteal.manualUid = nil
	if autoSteal.lockedAc then
		autoSteal.lockedAc = false
		pcall(setAcValidationLock, false)
	end
	pcall(function()
		local _, hum = getCharacterParts()
		if hum then hum:Move(Vector3.zero, false) end
	end)
	if syncAntiCheatBypass then pcall(syncAntiCheatBypass) end
	pcall(grabDropControl.render, false)
	if not keepStatus then
		pcall(setStealStatus, "Steal: pronto", Color3.fromRGB(175, 190, 208))
	end
end

function autoSteal.start()
    if missions.current then missions.stop("Missao interrompida por outra automacao") end
    if missions.retiring then gui:SetAttribute("AutoStealEnabled",false) return end
    if autoFarm.active then autoFarm.disable("Farm interrompido para Auto Steal") end
    if autoSteal.dropOnlyUid then gui:SetAttribute("AutoStealEnabled", false) return end
	if autoSteal.active then
        if autoSteal.manualUid then autoSteal.stop(true) else return end
	end
	if flag("SpeedEnabled") then
		gui:SetAttribute("SpeedEnabled", false)
	end
	autoSteal.token += 1
	local myToken = autoSteal.token
	autoSteal.active = true
	autoSteal.lastError = nil
	table.clear(autoSteal.skipUntil)
	if syncAntiCheatBypass then
		pcall(syncAntiCheatBypass)
	end

	task.spawn(function()
		local ok, problem = xpcall(function()
			while autoSteal.isAlive(myToken) do
				local _, hum, hrp = getCharacterParts()
				if not hum or not hrp then
					setStealStatus("Steal: aguardando char", Color3.fromRGB(240, 200, 120))
					autoSteal.sleep(0.4, myToken)
					continue
				end

				local eggState = eggs.eggStateMod
				if not eggState then
					loadEggModules()
					eggState = eggs.eggStateMod
				end
				if not eggState then
					setStealStatus("Steal: sem EggState", Color3.fromRGB(230, 145, 130))
					autoSteal.sleep(0.8, myToken)
					continue
				end

				if hrp.Position.Y <= 40 or hrp.Position.Y >= 350 or hrp.Position.Z <= -700 or hrp.Position.Z >= 200 then
					setStealStatus("Steal: recuperando posicao", Color3.fromRGB(240, 200, 120))
					autoSteal.returnSafe(myToken)
					autoSteal.sleep(0.4, myToken)
					continue
				end

				local st = autoSteal.safeReadCarry(eggState)
				if st and st.IsCarrying then
					autoSteal.deliverViaRelay(eggState, st.Uid, myToken)
					autoSteal.sleep(0.25, myToken)
					continue
				end

				local target = autoSteal.pickTarget(hrp.Position)
				if not target then
					local mode = tostring(gui:GetAttribute("StealPriority") or "Highest Rarity")
					local minInc = numAttr("StealMinIncome", 0)
					if mode == "Minimum Income" and minInc > 0 then
						setStealStatus("Steal: sem ovo >= " .. formatCompactNumber(minInc) .. "/s", Color3.fromRGB(240, 200, 120))
					elseif mode == "Indice" then
						setStealStatus("Steal: sem ovo faltando", Color3.fromRGB(162, 224, 188))
					else
						setStealStatus("Steal: sem ovos no corredor", Color3.fromRGB(240, 200, 120))
					end
					autoSteal.sleep(0.6, myToken)
					continue
				end

				autoSteal.stealTarget(eggState, target, myToken)
				autoSteal.sleep(0.06, myToken)
			end

		end, function(problem)
			if debug and type(debug.traceback) == "function" then
				return debug.traceback(tostring(problem), 2)
			end
			return tostring(problem)
		end)
		if autoSteal.token ~= myToken then return end
		autoSteal.stop(true)
		if not ok then
			autoSteal.lastError = tostring(problem)
			pcall(function()
				if not cleaned and gui.Parent then
					gui:SetAttribute("AutoStealEnabled", false)
					setStealStatus("Steal: erro - " .. tostring(problem), Color3.fromRGB(230, 145, 130))
				end
			end)
		else
			pcall(setStealStatus, "Steal: pronto", Color3.fromRGB(175, 190, 208))
		end
	end)
end

function autoSteal.requestSingle(uid)
    if missions.current then missions.stop("Missao interrompida por outra automacao") end
    if missions.retiring then return false,"Finalizando a acao anterior" end
    if autoFarm.active then return false, "Desative o Farm para coletar manualmente" end
    if cleaned or type(uid) ~= "string" then return false, "Alvo invalido" end
    if autoSteal.manualUid then return false, "Aguarde ou cancele a coleta atual" end
    if autoSteal.leftDropped and autoSteal.leftDropped[uid] then return false, "Ovo marcado para ficar no chao" end
    local target = eggs.byUid[uid]
    if not target or (target.State ~= "Slot" and target.State ~= "Dropped") then
        return false, "Esse ovo nao esta mais disponivel"
    end
    if not eggs.isMainCorridorEgg(target) then return false, "Ovo fora do corredor suportado" end
    local _, hum, root = getCharacterParts()
    if not hum or not root then return false, "Aguardando personagem" end
    if not eggs.eggStateMod then loadEggModules() end
    local eggState = eggs.eggStateMod
    if not eggState then return false, "EggState indisponivel" end
    local carryState = autoSteal.safeReadCarry(eggState)
    if carryState and carryState.IsCarrying then return false, "Entregue o ovo atual primeiro" end
    if flag("AutoStealEnabled") then gui:SetAttribute("AutoStealEnabled", false) end
    if autoSteal.active then autoSteal.stop(true) end
    if flag("SpeedEnabled") then gui:SetAttribute("SpeedEnabled", false) end
    autoSteal.token += 1
    local token = autoSteal.token
    autoSteal.manualUid, autoSteal.active = uid, true
    autoSteal.lastSingleResult = nil
    if syncAntiCheatBypass then syncAntiCheatBypass() end
    setStealStatus("Steal: alvo selecionado", Color3.fromRGB(162, 224, 188))
    task.spawn(function()
        local ok, success = pcall(function()
            task.wait(0.1)
            if not autoSteal.isAlive(token) then return false end
            local live = autoSteal.readLiveEgg(eggState, uid)
            if not live or (live.State ~= "Slot" and live.State ~= "Dropped") then return false end
            return autoSteal.stealTarget(eggState, live, token)
        end)
        if autoSteal.token ~= token then return end
        autoSteal.manualUid, autoSteal.active = nil, false
        if autoSteal.lockedAc then
            autoSteal.lockedAc = false
            setAcValidationLock(false)
        end
        if syncAntiCheatBypass then syncAntiCheatBypass() end
        local delivered = ok and success == true
        local message = delivered and "Ovo entregue" or (ok and "Coleta nao concluida" or ("Erro: " .. tostring(success)))
        autoSteal.lastSingleResult = {uid=uid, success=delivered, message=message, at=os.clock()}
        setStealStatus("Steal: " .. message, delivered and Color3.fromRGB(162,224,188) or Color3.fromRGB(240,200,120))
    end)
    return true
end


function autoSteal.disconnectTest(run)
	if not run or not run.links then return end
	for _, link in ipairs(run.links) do
		pcall(function() link:Disconnect() end)
	end
	table.clear(run.links)
end

function autoSteal.finishTest(run, success, message, problem)
	autoSteal.disconnectTest(run)
	if autoSteal.testRun ~= run or autoSteal.token ~= run.token then return end
	autoSteal.testRun = nil
	autoSteal.stop(true)
	autoSteal.lastTestResult = {
		uid = run.uid, success = success == true, attempts = run.attempts,
		recoveries = run.recoveries, message = message, error = problem, at = os.clock(),
	}
	if problem then autoSteal.lastError = tostring(problem) end
	pcall(setStealStatus, "Teste: " .. message,
		success and Color3.fromRGB(162, 224, 188) or Color3.fromRGB(240, 200, 120))
end

function autoSteal.readTestEgg(eggState, uid)
	if type(eggState.ReadFieldEgg) ~= "function" then return nil end
	local ok, record = pcall(eggState.ReadFieldEgg, uid)
	if ok and type(record) == "table" and record.Uid == uid then return record end
	return nil
end

function autoSteal.recoverTestEgg(eggState, record, myToken)
	if not autoSteal.isAlive(myToken) or not eggs.isMainCorridorEgg(record) then return false end
	local state = autoSteal.safeReadCarry(eggState)
	if not state then return false end
	if state.IsCarrying then return state.Uid == record.Uid end
	return autoSteal.takeTarget(eggState, record, myToken) == record.Uid
end

function autoSteal.requestTest(uid, farmGeneration, missionGeneration)
    if troll.active then return false,"Desative o Troll para coletar manualmente" end
    if grabDropControl.autoActive then return false,"Desative o Auto para coletar manualmente" end
    if missionGeneration ~= nil and (not missions.current or missions.current.generation ~= missionGeneration) then return false,"cancelado" end
    if missionGeneration == nil and missions.current then missions.stop("Missao interrompida por outra automacao") end
    if missions.retiring then return false,"Finalizando a acao anterior" end
    if farmGeneration ~= nil and not autoFarm.isAlive(farmGeneration) then return false, "cancelado" end
    if autoFarm.active and farmGeneration ~= autoFarm.generation then
        return false, "Desative o Farm para coletar manualmente"
    end
	if cleaned or type(uid) ~= "string" then return false, "Alvo invalido" end
	if autoSteal.manualUid then return false, "Aguarde ou cancele a coleta atual" end
	if autoSteal.leftDropped[uid] then return false, "Ovo marcado para ficar no chao" end
	if not eggs.eggStateMod then loadEggModules() end
	local eggState = eggs.eggStateMod
	if type(eggState) ~= "table" or type(eggState.ReadFieldEgg) ~= "function"
		or type(eggState.ReadCarryState) ~= "function" or type(eggState.CarryFieldEgg) ~= "function" then
		return false, "EggState indisponivel"
	end
	local target = autoSteal.readTestEgg(eggState, uid)
	if not target or type(target.AssetCategory) ~= "string" or not eggs.isMainCorridorEgg(target) then
		return false, "Ovo indisponivel ou fora do corredor"
	end
	local state = autoSteal.safeReadCarry(eggState)
	if not state then return false, "Aguardando estado do ovo" end
	if state.IsCarrying and state.Uid ~= uid then return false, "Entregue o outro ovo primeiro" end
	if not state.IsCarrying and target.State ~= "Slot" and target.State ~= "Dropped" then
		return false, "Esse ovo nao esta mais disponivel"
	end
	if not eggState.FieldClaimed or type(eggState.FieldClaimed.Connect) ~= "function" then
		return false, "Confirmacao de entrega indisponivel"
	end
	local _, hum, root = getCharacterParts()
	if not hum or not root then return false, "Aguardando personagem" end
    if farmGeneration ~= nil and not autoFarm.isAlive(farmGeneration) then return false, "cancelado" end
    if missionGeneration ~= nil and (not missions.current or missions.current.generation ~= missionGeneration) then return false,"cancelado" end
    if autoFarm.active and farmGeneration ~= autoFarm.generation then return false, "Farm ativo" end
	if flag("AutoStealEnabled") then gui:SetAttribute("AutoStealEnabled", false) end
	if autoSteal.active then autoSteal.stop(true) end
	if flag("SpeedEnabled") then gui:SetAttribute("SpeedEnabled", false) end
	autoSteal.token += 1
	local run = {
		uid = uid, category = target.AssetCategory, token = autoSteal.token,
		ownerFarmGeneration = farmGeneration,
        ownerMissionGeneration = missionGeneration,
		attempts = 0, recoveries = 0, links = {}, stage = "iniciando",
		hasCarried = state.IsCarrying == true and state.Uid == uid, delivered = false,
	}
	autoSteal.manualUid, autoSteal.active = uid, true
	autoSteal.testRun = run
	autoSteal.lastTestResult, autoSteal.lastError = nil, nil
    local function deliverCurrent()
        return autoSteal.deliverViaRelay(eggState,uid,run.token)
    end
	local connected, problem = pcall(function()
		table.insert(run.links, eggState.FieldClaimed:Connect(function(feedback)
			if autoSteal.testRun ~= run or not autoSteal.isAlive(run.token) or not run.hasCarried then return end
			if type(feedback) == "table" and feedback.AssetCategory == run.category then
				run.delivered = true
			end
		end))
		if eggState.CarryChanged and type(eggState.CarryChanged.Connect) == "function" then
			table.insert(run.links, eggState.CarryChanged:Connect(function(current)
				if autoSteal.testRun ~= run or not autoSteal.isAlive(run.token) then return end
				if type(current) == "table" and current.IsCarrying == true and current.Uid == uid then
					run.hasCarried = true
				end
			end))
		end
	end)
	if not connected then
		autoSteal.finishTest(run, false, "Falha ao iniciar teste", tostring(problem))
		return false, "Falha ao iniciar confirmacao de entrega"
	end
	if syncAntiCheatBypass then pcall(syncAntiCheatBypass) end
	setStealStatus("Teste: coleta persistente iniciada", Color3.fromRGB(162, 224, 188))
	task.spawn(function()
		local ok, delivered, message = xpcall(function()
			while autoSteal.isAlive(run.token) do
				if run.delivered then return true, "Ovo entregue" end
				local _, currentHum, currentRoot = getCharacterParts()
				if not currentHum or not currentRoot then
					run.stage = "personagem"
					autoSteal.sleep(0.4, run.token)
					continue
				end
				local current = autoSteal.safeReadCarry(eggState)
				if not current then
					run.stage = "aguardando estado"
					autoSteal.sleep(0.35, run.token)
					continue
				end
				if current.IsCarrying then
					if current.Uid ~= uid then return false, "Ovo carregado mudou" end
					run.hasCarried, run.stage = true, "entregando"
					deliverCurrent()
					if not autoSteal.isAlive(run.token) then return false, "Teste cancelado" end
					if run.delivered then return true, "Ovo entregue" end
				else
					local live = autoSteal.readTestEgg(eggState, uid)
					if live and (live.State == "Slot" or live.State == "Dropped") then
						run.attempts += 1
						run.stage = run.hasCarried and "recuperando" or "pegando"
						local invMark = autoSteal.lastInvFullAt
						if live.State == "Dropped" then
							local recovering = run.hasCarried
							if autoSteal.recoverTestEgg(eggState, live, run.token) and recovering then
								run.recoveries += 1
							end
						else
							autoSteal.takeTarget(eggState, live, run.token)
						end
						if not autoSteal.isAlive(run.token) then return false, "Teste cancelado" end
						if run.delivered then return true, "Ovo entregue" end
						local after = autoSteal.safeReadCarry(eggState)
						if after and after.IsCarrying and after.Uid == uid then
							run.hasCarried, run.stage = true, "entregando"
							deliverCurrent()
							if not autoSteal.isAlive(run.token) then return false, "Teste cancelado" end
							if run.delivered then return true, "Ovo entregue" end
						end
						if autoSteal.lastInvFullAt > invMark then
							run.stage = "mochila cheia"
							autoSteal.sleep(2, run.token)
						end
					else
						run.stage = "aguardando ovo"
					end
				end
				if not autoSteal.sleep(0.30, run.token) then break end
			end
			return false, "Teste cancelado"
		end, function(err)
			if debug and type(debug.traceback) == "function" then return debug.traceback(tostring(err), 2) end
			return tostring(err)
		end)
		if ok then
			autoSteal.finishTest(run, delivered, message or "Teste encerrado")
		else
			autoSteal.finishTest(run, false, "Erro durante teste", tostring(delivered))
		end
	end)
	return true
end

function autoSteal.leaveDropped(eggState,uid,myToken)
    if not autoSteal.isAlive(myToken) then return false,"Acao cancelada" end
    local carried = autoSteal.safeReadCarry(eggState)
    if not carried or not carried.IsCarrying or carried.Uid~=uid then
        return false,"Ovo carregado nao confirmado"
    end
    local _,_,root = getCharacterParts()
    if not root then return false,"Personagem indisponivel" end
    autoSteal.dropIdx = (autoSteal.dropIdx % #STEAL_DROP_POINTS)+1
    local dropPoint = STEAL_DROP_POINTS[autoSteal.dropIdx]
    if dropPoint.X <= autoSteal.getSepX()+8 then return false,"Ponto de drop indisponivel" end
    local claimMark = autoSteal.lastClaimedAt
    local cruiseY = math.max(root.Position.Y,dropPoint.Y+STEAL_LIFT_Y)
    local moved = autoSteal.hopCorridorX(dropPoint.X,cruiseY,STEAL_RET_STEP,STEAL_RET_PAUSE,myToken,function()
        local state = autoSteal.safeReadCarry(eggState)
        return state and state.IsCarrying and state.Uid==uid
    end)
    if not moved or not autoSteal.isAlive(myToken) then return false,"Retorno para o drop interrompido" end
    if not autoSteal.tpTo(dropPoint+Vector3.new(0,2.5,0), myToken) then return false,"Ponto de drop inacessivel" end
    if not autoSteal.sleep(STEAL_DROP_HOLD,myToken) then return false,"Acao cancelada" end
    carried = autoSteal.safeReadCarry(eggState)
    if not carried or not carried.IsCarrying or carried.Uid~=uid then
        return false,"Ovo nao esta mais sendo carregado"
    end
    local ok,accepted = pcall(eggState.DropFieldEgg,"PlayerRequest")
    if not autoSteal.isAlive(myToken) then return false,"Acao cancelada" end
    if not ok or accepted~=true then return false,"Servidor nao confirmou o pedido de drop" end
    local deadline = os.clock()+1.5
    repeat
        if not autoSteal.isAlive(myToken) then return false,"Acao cancelada" end
        if autoSteal.lastClaimedAt > claimMark then return false,"Ovo foi recolhido antes da confirmacao" end
        local state = autoSteal.safeReadCarry(eggState)
        local record = autoSteal.readLiveEgg(eggState,uid)
        if state and not state.IsCarrying and record and record.State=="Dropped" then
            autoSteal.tpTo(autoSteal.getStartPos(), myToken)
            return true,"Ovo deixado no chao"
        end
        if state and state.IsCarrying and state.Uid~=uid then return false,"Ovo carregado mudou" end
        task.wait(0.03)
    until os.clock()>=deadline
    return false,"Drop sem confirmacao; ovo continua ignorado"
end

function autoSteal.requestDrop(uid,ownerGeneration)
    if troll.active then return false,"Desative o Troll para coletar manualmente" end
    if grabDropControl.autoActive and ownerGeneration ~= grabDropControl.autoGeneration then
        return false,"Desative o Auto para coletar manualmente"
    end
    if ownerGeneration and (not grabDropControl.isAutoAlive(ownerGeneration) or grabDropControl.autoConflict()) then return false,"Auto interrompido" end
    if missions.current then missions.stop("Missao interrompida por outra automacao") end
    if missions.retiring then return false,"Finalizando a acao anterior" end
    if autoFarm.active then return false, "Desative o Farm para coletar manualmente" end
    if cleaned then return false,"Script encerrado" end
    if autoSteal.manualUid then return false,"Aguarde ou cancele a acao atual" end
    local _,hum,root = getCharacterParts()
    if not hum or not root then return false,"Aguardando personagem" end
    if not eggs.eggStateMod then loadEggModules() end
    local eggState = eggs.eggStateMod
    if type(eggState)~="table" or type(eggState.DropFieldEgg)~="function" then
        return false,"Funcao de drop indisponivel"
    end
    local state = autoSteal.safeReadCarry(eggState)
    if not state then return false,"Estado do ovo indisponivel" end
    if state.IsCarrying then return false,"Solte ou entregue o ovo atual primeiro" end
    if ownerGeneration and (not grabDropControl.isAutoAlive(ownerGeneration) or grabDropControl.autoConflict()) then return false,"Auto interrompido" end
    local target = uid and eggs.byUid[uid] or autoSteal.pickTarget(root.Position)
    if not target or (target.State~="Slot" and target.State~="Dropped") then
        return false,"Nenhum ovo disponivel para esta prioridade"
    end
    uid = target.Uid
    if type(uid)~="string" or autoSteal.leftDropped[uid] then return false,"Ovo ja marcado para ficar no chao" end
    if not eggs.isMainCorridorEgg(target) then return false,"Ovo fora do corredor suportado" end
    if flag("AutoStealEnabled") then gui:SetAttribute("AutoStealEnabled",false) end
    if autoSteal.active then autoSteal.stop(true) end
    if flag("SpeedEnabled") then gui:SetAttribute("SpeedEnabled",false) end
    autoSteal.token += 1
    local token = autoSteal.token
    autoSteal.manualUid,autoSteal.dropOnlyUid,autoSteal.active = uid,uid,true
    autoSteal.dropPickupSent = false
    if ownerGeneration then grabDropControl.ownedToken,grabDropControl.ownedUid = token,uid end
    autoSteal.leftDropped[uid] = true
    autoSteal.lastDropResult = nil
    if syncAntiCheatBypass then syncAntiCheatBypass() end
    grabDropControl.render(true,"Pegando e levando ao ponto de drop")
    task.spawn(function()
        local ok,success,reason = pcall(function()
            if not autoSteal.sleep(0.1,token) then return false,"Acao cancelada" end
            local live = autoSteal.readLiveEgg(eggState,uid)
            if not live or (live.State~="Slot" and live.State~="Dropped") then
                return false,"Ovo nao esta mais disponivel"
            end
            local taken = autoSteal.takeTarget(eggState,live,token)
            if taken~=uid then return false,"Nao foi possivel pegar o ovo" end
            return autoSteal.leaveDropped(eggState,uid,token)
        end)
        if autoSteal.token~=token then return end
        if not autoSteal.dropPickupSent then autoSteal.leftDropped[uid] = nil end
        autoSteal.manualUid,autoSteal.dropOnlyUid,autoSteal.active = nil,nil,false
        autoSteal.dropPickupSent = nil
        if autoSteal.lockedAc then autoSteal.lockedAc=false setAcValidationLock(false) end
        if syncAntiCheatBypass then syncAntiCheatBypass() end
        local dropped = ok and success==true
        local message = ok and (reason or "Acao nao concluida") or "Erro ao pegar e dropar"
        autoSteal.lastDropResult = {uid=uid,token=token,ownerGeneration=ownerGeneration,success=dropped,message=message,error=not ok and tostring(success) or nil,at=os.clock()}
        grabDropControl.render(false,message)
    end)
    return true,token,uid
end

function grabDropControl.isAutoAlive(generation)
    return not cleaned and gui.Parent ~= nil and grabDropControl.autoActive == true
        and grabDropControl.autoGeneration == generation
end

function grabDropControl.autoConflict()
    if missions.current or missions.retiring or autoFarm.active or troll.active then return true end
    for _,name in ipairs({"AutoStealEnabled","AutoFarmEnabled","AutoEventsEnabled","AutoFishingEnabled","SpeedEnabled"}) do
        if flag(name) then return true end
    end
    return false
end

function grabDropControl.autoSleep(seconds,generation)
    local deadline = os.clock()+seconds
    while grabDropControl.isAutoAlive(generation) and os.clock() < deadline do
        task.wait(math.min(0.1,deadline-os.clock()))
    end
    return grabDropControl.isAutoAlive(generation)
end

function grabDropControl.stopAuto(message,cancelOwned)
    local control = grabDropControl
    local token,uid = control.ownedToken,control.ownedUid
    control.autoActive = false
    control.autoGeneration = (control.autoGeneration or 0)+1
    control.ownedToken,control.ownedUid = nil,nil
    if cancelOwned ~= false and token and autoSteal.token == token and autoSteal.dropOnlyUid == uid then
        autoSteal.stop(true)
    end
    control.render(autoSteal.dropOnlyUid ~= nil,message)
end

function grabDropControl.startAuto()
    local control = grabDropControl
    if cleaned or not gui.Parent then return false,"Script encerrado" end
    if control.autoActive then return true end
    if control.autoConflict() then return false,"Desative as outras automacoes para iniciar" end
    if autoSteal.active or autoSteal.manualUid then return false,"Aguarde ou cancele a acao atual" end
    local state = eggs.eggStateMod and autoSteal.safeReadCarry(eggs.eggStateMod)
    if state and state.IsCarrying then return false,"Solte ou entregue o ovo atual primeiro" end
    control.autoGeneration = (control.autoGeneration or 0)+1
    local generation = control.autoGeneration
    control.autoActive = true
    control.render(false,"Auto: aguardando ovos")
    task.spawn(function()
        local ok,problem = xpcall(function()
            while control.isAutoAlive(generation) do
                if control.autoConflict() then control.stopAuto("Auto interrompido por outra automacao") return end
                local started,token,uid = autoSteal.requestDrop(nil,generation)
                if not control.isAutoAlive(generation) then return end
                if not started then
                    local reason = token
                    local current = eggs.eggStateMod and autoSteal.safeReadCarry(eggs.eggStateMod)
                    if current and current.IsCarrying then control.stopAuto(reason) return end
                    control.render(false,reason or "Auto: aguardando ovos")
                    if not control.autoSleep(0.8,generation) then return end
                    continue
                end
                local deadline = os.clock()+120
                local result
                while control.isAutoAlive(generation) do
                    if control.autoConflict() then control.stopAuto("Auto interrompido por outra automacao") return end
                    if autoSteal.token ~= token then control.stopAuto("Auto interrompido",false) return end
                    local last = autoSteal.lastDropResult
                    if last and last.token == token and last.uid == uid and last.ownerGeneration == generation then result=last break end
                    if os.clock() >= deadline then control.stopAuto("Auto: coleta demorou. Ative novamente.") return end
                    if not control.autoSleep(0.1,generation) then return end
                end
                if not control.isAutoAlive(generation) then return end
                control.ownedToken,control.ownedUid = nil,nil
                local current = eggs.eggStateMod and autoSteal.safeReadCarry(eggs.eggStateMod)
                if current and current.IsCarrying then
                    control.stopAuto(result and result.message or "Solte ou entregue o ovo atual primeiro")
                    return
                end
                if not control.autoSleep(result and result.success and 0.35 or 1.2,generation) then return end
            end
        end,tostring)
        if not ok and control.isAutoAlive(generation) then
            autoSteal.lastError = tostring(problem)
            control.stopAuto("Auto: erro. Ative novamente.")
        end
    end)
    return true
end

table.insert(connections,grabDropControl.autoButton.Activated:Connect(function()
    if grabDropControl.autoActive then grabDropControl.stopAuto("Auto desativado") return end
    local ok,reason = grabDropControl.startAuto()
    if not ok then grabDropControl.render(autoSteal.dropOnlyUid ~= nil,reason) end
end))

for _,name in ipairs({"AutoStealEnabled","AutoFarmEnabled","AutoEventsEnabled","AutoFishingEnabled","SpeedEnabled"}) do
    table.insert(connections,gui:GetAttributeChangedSignal(name):Connect(function()
        if flag(name) and grabDropControl.autoActive then grabDropControl.stopAuto("Auto interrompido por outra automacao") end
    end))
end


table.insert(connections,grabDropControl.button.Activated:Connect(function()
    if grabDropControl.autoActive then return end
    if autoSteal.dropOnlyUid then
        local uid = autoSteal.dropOnlyUid
        autoSteal.stop(true)
        autoSteal.lastDropResult = {uid=uid,success=false,message="Acao cancelada",at=os.clock()}
        grabDropControl.render(false,"Acao cancelada")
        return
    end
    local ok,reason = autoSteal.requestDrop()
    if not ok then grabDropControl.render(false,reason) end
end))

local function isSpeedBoostActive()
	return flag("SpeedEnabled") and not autoSteal.active
end

syncAntiCheatBypass = function()
	local needBypass = isSpeedBoostActive() or autoSteal.active or (autoEvents ~= nil and autoEvents.moving) or autoFarm.moving or missions.moving or troll.moving
	if (acSuspendTable == nil or acRecord == nil) and needBypass then
		local sTbl, rTbl = findAcSuspendTable()
		acSuspendTable = acSuspendTable or sTbl
		acRecord = acRecord or rTbl
	end
	if acSuspendTable ~= nil then
		acSuspendTable[SUSPEND_TOKEN] = needBypass and true or nil
	end

	if flag("ObbyBypassEnabled") then
		if Workspace:GetAttribute("ClientObbyAntiTp") ~= false then
			Workspace:SetAttribute("ClientObbyAntiTp", false)
		end
	else
		Workspace:SetAttribute("ClientObbyAntiTp", hadObbyAttr)
	end
end

local function neutralizeTrap(inst)
	if not flag("AntiTrapEnabled") then
		return
	end
	if inst:GetAttribute("Owner") == localPlayer.Name then
		return
	end

	local touchedAny = false
	local function disarm(obj)
		if obj:IsA("BasePart") then
			if obj.CanTouch then
				obj.CanTouch = false
				touchedAny = true
			end
			if obj.CanCollide then
				obj.CanCollide = false
				touchedAny = true
			end
		elseif obj:IsA("TouchTransmitter") then
			touchedAny = true
			pcall(function()
				obj:Destroy()
			end)
		end
	end

	disarm(inst)
	for _, desc in ipairs(inst:GetDescendants()) do
		disarm(desc)
	end
	if touchedAny then
		disarmedTraps += 1
	end
end

local function sweepTraps()
	if not flag("AntiTrapEnabled") then
		return
	end
	for _, tag in ipairs({ "PlacedTrap", "PlacedGravityDisruptor" }) do
		for _, inst in ipairs(CollectionService:GetTagged(tag)) do
			neutralizeTrap(inst)
		end
	end
	local transient = Workspace:FindFirstChild("Transient")
	if transient then
		for _, child in ipairs(transient:GetChildren()) do
			if child.Name == "PlayerTrap" or child.Name == "MineTrap" then
				neutralizeTrap(child)
			end
		end
	end
end

local antiStun = {
	lockUntil = 0,
	lockPos = nil,
	lastSafePos = nil,
	lastSafeAt = 0,
	lastJumpAt = 0,
}

local FOREIGN_MOVER_CLASSES = {
	BodyVelocity = true,
	BodyForce = true,
	BodyAngularVelocity = true,
	BodyThrust = true,
	BodyGyro = true,
	LinearVelocity = true,
	VectorForce = true,
	AngularVelocity = true,
}

local function applyHumanoidStunLock(hum, enabled)
	if not hum then
		return
	end
	local allowRagdoll = not enabled
	pcall(function()
		hum:SetStateEnabled(Enum.HumanoidStateType.Physics, allowRagdoll)
		hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, allowRagdoll)
		hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown, allowRagdoll)
	end)
end

local function isForeignKnockbackObj(obj)
	if not obj or not obj.Parent then
		return false
	end
	if obj.Name == "RagdollLocalLimp" then
		return true
	end
	if obj:GetAttribute("RagdollConstraint") ~= nil or obj:GetAttribute("RagdollAttachment") ~= nil then
		return true
	end
	if FOREIGN_MOVER_CLASSES[obj.ClassName] then
		return true
	end
	if (obj:IsA("BallSocketConstraint") or obj:IsA("HingeConstraint")) and obj.Name:find("Ragdoll", 1, true) then
		return true
	end
	return false
end

local function zeroCharacterVelocities(char, hrp)
	if hrp and hrp.Parent then
		hrp.AssemblyLinearVelocity = Vector3.zero
		hrp.AssemblyAngularVelocity = Vector3.zero
	end
	if not char then
		return
	end
	for _, child in ipairs(char:GetChildren()) do
		if child:IsA("BasePart") then
			child.AssemblyLinearVelocity = Vector3.zero
			child.AssemblyAngularVelocity = Vector3.zero
		end
	end
end

local function uprightCFrame(pos, refCFrame)
	local _, yaw = refCFrame:ToOrientation()
	return CFrame.new(pos) * CFrame.Angles(0, yaw, 0)
end

local function purgeCharConstraints(char)
	if not char then
		return false
	end
	local purged = false
	for _, desc in ipairs(char:GetDescendants()) do
		if isForeignKnockbackObj(desc) then
			purged = true
			pcall(function()
				desc:Destroy()
			end)
		elseif desc:IsA("Motor6D") and not desc.Enabled then
			local part1 = desc.Part1
			if desc:FindFirstAncestorOfClass("Tool") == nil and (part1 == nil or part1:FindFirstAncestorOfClass("Tool") == nil) then
				desc.Enabled = true
				purged = true
			end
		end
	end
	return purged
end

local function triggerAntiKnockback(duration)
	if cleaned or not flag("AntiTrapEnabled") or autoSteal.active or autoFarm.moving or missions.current ~= nil or troll.active then
		return
	end
	local char, hum, hrp = getCharacterParts()
	if not char or not hum or not hrp then
		return
	end
	local now = os.clock()
	if now >= antiStun.lockUntil or antiStun.lockPos == nil then
		local anchor = antiStun.lastSafePos
		if anchor == nil or (now - antiStun.lastSafeAt) > 0.45 or (anchor - hrp.Position).Magnitude > 140 then
			anchor = hrp.Position
		end
		antiStun.lockPos = anchor
	end
	antiStun.lockUntil = math.max(antiStun.lockUntil, now + (duration or 0.65))
	applyHumanoidStunLock(hum, true)
	purgeCharConstraints(char)
	hum.PlatformStand = false
	hum.Sit = false
	if hrp.Anchored then
		hrp.Anchored = false
	end
	local st = hum:GetState()
	if st == Enum.HumanoidStateType.Physics or st == Enum.HumanoidStateType.Ragdoll or st == Enum.HumanoidStateType.FallingDown then
		hum:ChangeState(Enum.HumanoidStateType.Running)
	end
	zeroCharacterVelocities(char, hrp)
	if antiStun.lockPos then
		hrp.CFrame = uprightCFrame(antiStun.lockPos, hrp.CFrame)
	end
end

local function enforceAntiKnockback(isPostSim)
	if cleaned or not flag("AntiTrapEnabled") or autoSteal.active or autoFarm.moving or missions.current ~= nil or troll.active then
		antiStun.lockUntil = 0
		antiStun.lockPos = nil
		antiStun.lastSafePos = nil
		antiStun.lastSafeAt = 0
		return
	end
	local char, hum, hrp = getCharacterParts()
	if not char or not hum or not hrp then
		antiStun.lastSafePos = nil
		antiStun.lastSafeAt = 0
		antiStun.lockPos = nil
		return
	end

	local now = os.clock()
	if hum.Jump or UserInputService:IsKeyDown(Enum.KeyCode.Space) then
		antiStun.lastJumpAt = now
	end
	local jumping = (now - antiStun.lastJumpAt) < 0.6 or hum:GetState() == Enum.HumanoidStateType.Jumping
	local expectedSpd = math.max(hum.WalkSpeed, isSpeedBoostActive() and numAttr("SpeedValue", 160) or 0)

	if not hum.Sit then
		local vel = hrp.AssemblyLinearVelocity
		local flatVel = Vector3.new(vel.X, 0, vel.Z)
		local jumpVel = hum.UseJumpPower
			and math.max(hum.JumpPower, 0)
			or math.sqrt(math.max(Workspace.Gravity, 0) * 2 * math.max(hum.JumpHeight, 0))
		local upwardSpike = (not jumping and vel.Y > 28) or (jumping and vel.Y > (jumpVel + 12))
		local shoveSpike = flatVel.Magnitude > (expectedSpd + 24)
			and (hum.MoveDirection.Magnitude < 0.1 or hum.MoveDirection.Unit:Dot(flatVel.Unit) < 0.35)
		if upwardSpike or shoveSpike then
			triggerAntiKnockback(0.55)
		end
	end

	if now < antiStun.lockUntil then
		hum.PlatformStand = false
		hum.Sit = false
		if hrp.Anchored then
			hrp.Anchored = false
		end
		local st = hum:GetState()
		if st == Enum.HumanoidStateType.Physics or st == Enum.HumanoidStateType.Ragdoll or st == Enum.HumanoidStateType.FallingDown then
			hum:ChangeState(Enum.HumanoidStateType.Running)
		end
		hrp.AssemblyAngularVelocity = Vector3.zero
		for _, child in ipairs(char:GetChildren()) do
			if child:IsA("BasePart") then
				child.AssemblyAngularVelocity = Vector3.zero
			end
		end
		if hum.MoveDirection.Magnitude < 0.05 then
			hrp.AssemblyLinearVelocity = Vector3.zero
			if antiStun.lockPos then
				hrp.CFrame = uprightCFrame(antiStun.lockPos, hrp.CFrame)
			end
		else
			local flatMove = Vector3.new(hum.MoveDirection.X, 0, hum.MoveDirection.Z)
			local curY = hrp.AssemblyLinearVelocity.Y
			local clampedY = jumping and curY or math.min(curY, 0)
			if flatMove.Magnitude > 0.01 then
				flatMove = flatMove.Unit
				hrp.AssemblyLinearVelocity = Vector3.new(flatMove.X * expectedSpd, clampedY, flatMove.Z * expectedSpd)
			else
				hrp.AssemblyLinearVelocity = Vector3.new(0, clampedY, 0)
			end
			hrp.CFrame = uprightCFrame(hrp.Position, hrp.CFrame)
			antiStun.lockPos = hrp.Position
		end
	elseif isPostSim then
		antiStun.lockPos = nil
		if hrp.AssemblyLinearVelocity.Y <= 28 then
			antiStun.lastSafePos = hrp.Position
			antiStun.lastSafeAt = now
		end
	end
end

local function clearTrapDebuffs(char, hum, hrp)
	if not flag("AntiTrapEnabled") then
		return
	end
	if char:GetAttribute("IsTrapped") == true then
		char:SetAttribute("IsTrapped", false)
	end
	if char:GetAttribute("RaygunStunEnds") ~= nil then
		char:SetAttribute("RaygunStunEnds", nil)
		pcall(function()
			RunService:UnbindFromRenderStep("RaygunStunJumpSink")
		end)
	end
	applyHumanoidStunLock(hum, true)
	if hrp.Anchored then
		hrp.Anchored = false
	end
	if hum.PlatformStand then
		hum.PlatformStand = false
	end
	local st = hum:GetState()
	if st == Enum.HumanoidStateType.Physics or st == Enum.HumanoidStateType.Ragdoll or st == Enum.HumanoidStateType.FallingDown then
		hum:ChangeState(Enum.HumanoidStateType.Running)
		triggerAntiKnockback(0.55)
	end
	if purgeCharConstraints(char) then
		triggerAntiKnockback(0.55)
	end
	enforceAntiKnockback(false)
end

local function bindCharacter(char)
	clearCharConns()
	antiStun.lockUntil = 0
	antiStun.lockPos = nil
	antiStun.lastSafePos = nil
	table.insert(charConnections, char:GetAttributeChangedSignal("IsTrapped"):Connect(function()
		if flag("AntiTrapEnabled") and char:GetAttribute("IsTrapped") == true then
			char:SetAttribute("IsTrapped", false)
		end
	end))
	table.insert(charConnections, char:GetAttributeChangedSignal("RaygunStunEnds"):Connect(function()
		if flag("AntiTrapEnabled") and char:GetAttribute("RaygunStunEnds") ~= nil then
			char:SetAttribute("RaygunStunEnds", nil)
			pcall(function()
				RunService:UnbindFromRenderStep("RaygunStunJumpSink")
			end)
		end
	end))
	table.insert(charConnections, char.DescendantAdded:Connect(function(desc)
		if not flag("AntiTrapEnabled") or cleaned then
			return
		end
		if isForeignKnockbackObj(desc) then
			pcall(function()
				desc:Destroy()
			end)
			if desc.Parent then
				task.defer(function()
					if desc.Parent then
						pcall(function()
							desc:Destroy()
						end)
					end
				end)
			end
			triggerAntiKnockback(0.6)
		end
	end))
	task.spawn(function()
		local hum = char:WaitForChild("Humanoid", 10)
		local hrp = char:WaitForChild("HumanoidRootPart", 10)
		if not hum or not hrp or localPlayer.Character ~= char or cleaned then
			return
		end
		antiStun.lastSafePos = hrp.Position
		antiStun.lastSafeAt = os.clock()
		applyHumanoidStunLock(hum, flag("AntiTrapEnabled"))
		table.insert(charConnections, hum:GetPropertyChangedSignal("Jump"):Connect(function()
			if hum.Jump then
				antiStun.lastJumpAt = os.clock()
			end
		end))
		table.insert(charConnections, hum.StateChanged:Connect(function(_, newState)
			if newState == Enum.HumanoidStateType.Jumping then
				antiStun.lastJumpAt = os.clock()
				return
			end
			if not flag("AntiTrapEnabled") or cleaned then
				return
			end
			if newState == Enum.HumanoidStateType.Physics or newState == Enum.HumanoidStateType.Ragdoll or newState == Enum.HumanoidStateType.FallingDown then
				hum:ChangeState(Enum.HumanoidStateType.Running)
				triggerAntiKnockback(0.6)
			end
		end))
	end)
end


local function applyCarryState(info)
	carry.known = type(info) == "table" and type(info.IsCarrying) == "boolean"
	carry.isCarrying = carry.known and info.IsCarrying == true
	carry.uid = carry.isCarrying and type(info.Uid) == "string" and info.Uid or nil
	carry.areaId = carry.isCarrying and type(info.AreaId) == "string" and info.AreaId or nil
	syncAntiCheatBypass()
end

loadEggModules = function()
	local ok1, es = pcall(function()
		local clientFolder = ReplicatedStorage:FindFirstChild("Client")
		local mod = clientFolder and clientFolder:FindFirstChild("EggState")
		return mod and require(mod) or nil
	end)
	if ok1 and type(es) == "table" then
		eggs.eggStateMod = es
	end
	local ok2, am = pcall(function()
		local dataFolder = ReplicatedStorage:FindFirstChild("Data")
		local mod = dataFolder and dataFolder:FindFirstChild("Assets")
		return mod and require(mod) or nil
	end)
	if ok2 and type(am) == "table" then
		eggs.assetsMod = am
	end
	local ok3, si = pcall(function()
		local shared = ReplicatedStorage:FindFirstChild("Shared")
		local util = shared and shared:FindFirstChild("Util")
		local mod = util and util:FindFirstChild("AreaEggSlotIdentity")
		return mod and require(mod) or nil
	end)
	if ok3 and type(si) == "table" then
		eggs.slotIdentityMod = si
	end
	local ok4, sm = pcall(function()
		local shared = ReplicatedStorage:FindFirstChild("Shared")
		local mod = shared and shared:FindFirstChild("Save")
		return mod and require(mod) or nil
	end)
	if ok4 and type(sm) == "table" then
		eggs.saveMod = sm
	end
	local ok5, ar = pcall(function()
		local dataFolder = ReplicatedStorage:FindFirstChild("Data")
		local mod = dataFolder and dataFolder:FindFirstChild("Areas")
		return mod and require(mod) or nil
	end)
	if ok5 and type(ar) == "table" then
		eggs.areasMod = ar
	end
	local ok6, mm = pcall(function()
		local shared = ReplicatedStorage:FindFirstChild("Shared")
		local mods = shared and shared:FindFirstChild("Modules")
		local mod = mods and mods:FindFirstChild("Mutations")
		return mod and require(mod) or nil
	end)
	if ok6 and type(mm) == "table" then
		eggs.mutationsMod = mm
	end
	local ok7, gb = pcall(function()
		local shared = ReplicatedStorage:FindFirstChild("Shared")
		local flags = shared and shared:FindFirstChild("Flags")
		local mod = flags and flags:FindFirstChild("GameplayBalance")
		return mod and require(mod) or nil
	end)
	if ok7 and type(gb) == "table" then
		eggs.balanceMod = gb
	end
    if eggs.invalidateEsp then
        eggs.invalidateEsp(true, true)
        eggs.bindEspSave()
    end
end

function eggs.getMutationMult(rec, muts)
	local list = muts or eggs.getMutations(rec)
	if eggs.mutationsMod and type(eggs.mutationsMod.EarningsFor) == "function" then
		local okM, val = pcall(eggs.mutationsMod.EarningsFor, list)
		if okM and type(val) == "number" and val > 0 then
			return val
		end
	end
	return 1 + #list
end

function eggs.getIncome(rec, scaleVal, muts, mutMultVal)
	local dir = eggs.assetsMod and eggs.assetsMod.Directory
	local entry = dir and dir[rec.AssetCategory]
	local baseRate = entry and tonumber(entry.EarningRate) or 0
	local scale = math.max(scaleVal or (type(rec.AssetScale) == "number" and rec.AssetScale or 1), 0.01)
	local earnCfg = eggs.balanceMod and eggs.balanceMod.Earnings
	local knee = (earnCfg and tonumber(earnCfg.TAPER_KNEE_SCALE)) or 5
	local steep = (earnCfg and tonumber(earnCfg.STEEP_SCALE_POWER)) or 1.85
	local tapered = (earnCfg and tonumber(earnCfg.TAPERED_SCALE_POWER)) or 1.2
	local minRate = (earnCfg and tonumber(earnCfg.MINIMUM_RATE)) or 1
	local scaleFactor = scale <= knee
		and (scale ^ steep)
		or ((knee ^ steep) * ((scale / knee) ^ tapered))
	local mutMult = mutMultVal or eggs.getMutationMult(rec, muts)
	return math.max(math.round(baseRate * scaleFactor * mutMult), minRate)
end

function eggs.getWeightKg(rec, scaleVal)
	local dir = eggs.assetsMod and eggs.assetsMod.Directory
	local entry = dir and dir[rec.AssetCategory]
	local modelWeight = entry and tonumber(entry.ModelWeight) or 1
	local scale = math.max(scaleVal or (type(rec.AssetScale) == "number" and rec.AssetScale or 1), 0)
	local sellCfg = eggs.balanceMod and eggs.balanceMod.SellRewards
	local weightPower = (sellCfg and tonumber(sellCfg.WEIGHT_SCALE_POWER)) or 3
	return modelWeight * (scale ^ weightPower)
end

function eggs.getAreaOrder(areaId)
	local dir = eggs.areasMod and eggs.areasMod.Directory
	local entry = dir and areaId and dir[areaId]
	if type(entry) == "table" then
		if type(entry.ProgressionOrder) == "number" then
			return entry.ProgressionOrder
		end
		if type(entry.Rarity) == "table" and type(entry.Rarity.Rank) == "number" then
			return entry.Rarity.Rank
		end
	end
	return 0
end

function eggs.getIndexTable()
	local saveMod = eggs.saveMod
	if type(saveMod) ~= "table" or type(saveMod.Peek) ~= "function" then
		return nil
	end
	local okP, data = pcall(saveMod.Peek)
	if okP and type(data) == "table" and type(data.Index) == "table" then
		return data.Index
	end
	return nil
end

function eggs.getPlantedSet()
	local planted = {}
	local saveMod = eggs.saveMod
	if type(saveMod) == "table" and type(saveMod.Peek) == "function" then
		local okP, data = pcall(saveMod.Peek)
		if okP and type(data) == "table" and type(data.EggInventory) == "table" then
			for _, entry in pairs(data.EggInventory) do
				if type(entry) == "table" and type(entry.Placement) == "table" and type(entry.AssetCategory) == "string" then
					planted[entry.AssetCategory] = true
				end
			end
		end
	end
	return planted
end

function eggs.getOwnedEggSet()
	local owned = {}
	local saveMod = eggs.saveMod
	if type(saveMod) == "table" and type(saveMod.Peek) == "function" then
		local okP, data = pcall(saveMod.Peek)
		if okP and type(data) == "table" and type(data.EggInventory) == "table" then
			for _, entry in pairs(data.EggInventory) do
				if type(entry) == "table" and type(entry.AssetCategory) == "string" then
					owned[entry.AssetCategory] = true
				end
			end
		end
	end
	return owned
end

function eggs.isMissingFromIndex(rec, idxTbl, plantedSet)
	if not rec or type(rec.AssetCategory) ~= "string" then
		return false
	end
	local cat = rec.AssetCategory
	local planted = plantedSet or eggs.getPlantedSet()
	if planted[cat] == true then
		return false
	end
	local idx = idxTbl or eggs.getIndexTable()
	if not idx then
		return true
	end
	return idx[cat] ~= true
end

function eggs.getMeta(category)
	local dir = eggs.assetsMod and eggs.assetsMod.Directory
	local entry = dir and dir[category]
	local rarity = entry and entry.Rarity
	if type(rarity) == "table" then
		return rarity.Rank or 1,
			rarity.DisplayName or rarity._id or "Common",
			rarity.Color or Color3.fromRGB(210, 220, 235)
	end
	return 1, "Common", Color3.fromRGB(210, 220, 235)
end

function eggs.getMutations(rec)
	local out = {}
	if type(rec.Mutations) == "table" then
		for _, m in ipairs(rec.Mutations) do
			if type(m) == "string" and m ~= "" and m ~= "None" then
				table.insert(out, m)
			end
		end
	end
	if #out == 0 and type(rec.BaseMutation) == "string" and rec.BaseMutation ~= "" and rec.BaseMutation ~= "None" then
		table.insert(out, rec.BaseMutation)
	end
	return out
end

function eggs.scoreRecord(rec)
	local rank = eggs.getMeta(rec.AssetCategory)
	local muts = eggs.getMutations(rec)
	local scale = type(rec.AssetScale) == "number" and rec.AssetScale or 1
	local score = rank * 100 + (#muts * 65)
	if scale >= 2 then
		score += scale * 30
	end
	if rec.HasParasite == true then
		score += 40
	end
	return score
end

function eggs.matchesFilter(rec)
	if espSelectedCount == 0 then
		return true
	end
	if type(rec) ~= "table" or type(rec.AssetCategory) ~= "string" then
		return false
	end
	local _, rarityName = eggs.getMeta(rec.AssetCategory)
	return espSelectedEggs[rarityName] == true
end

local function readableRarityColor(col)
	if typeof(col) ~= "Color3" then
		return Color3.fromRGB(215, 224, 236)
	end
	local lum = 0.299 * col.R + 0.587 * col.G + 0.114 * col.B
	if lum < 0.38 then
		return col:Lerp(Color3.fromRGB(228, 234, 244), 0.58)
	end
	return col
end

local function updateEspFilterButtonText()
    if eggs.invalidateEsp then eggs.invalidateEsp(false, true) end
	gui:SetAttribute("EggEspFilterCount", espSelectedCount)
	if espSelectedCount == 0 then
		espFilterBtn.Text = "Todas categorias  v"
		return
	end
	local names = {}
	for _, entry in ipairs(espFilterEntries) do
		if espSelectedEggs[entry.cat] then
			table.insert(names, entry.cat)
		end
	end
	if #names == 0 then
		for k in pairs(espSelectedEggs) do
			table.insert(names, k)
		end
	end
	local joined = table.concat(names, ", ")
	if #names <= 2 and #joined <= 20 then
		espFilterBtn.Text = joined .. "  v"
	else
		espFilterBtn.Text = string.format("%d categorias  v", espSelectedCount)
	end
end

local FALLBACK_RARITIES = {
	{ name = "Divine", rank = 10, color = Color3.fromRGB(251, 255, 0) },
	{ name = "Eternal", rank = 9, color = Color3.fromRGB(255, 30, 240) },
	{ name = "Secret", rank = 8, color = Color3.fromRGB(185, 195, 210) },
	{ name = "Cosmic", rank = 7, color = Color3.fromRGB(155, 115, 255) },
	{ name = "Mythic", rank = 6, color = Color3.fromRGB(254, 44, 102) },
	{ name = "Legendary", rank = 5, color = Color3.fromRGB(254, 132, 36) },
	{ name = "Epic", rank = 4, color = Color3.fromRGB(196, 2, 255) },
	{ name = "Rare", rank = 3, color = Color3.fromRGB(25, 144, 255) },
	{ name = "Uncommon", rank = 2, color = Color3.fromRGB(0, 255, 0) },
	{ name = "Common", rank = 1, color = Color3.fromRGB(151, 151, 151) },
}

local function ensureEspFilterCatalog()
	loadEggModules()
	local existing = {}
	for _, entry in ipairs(espFilterEntries) do
		existing[entry.cat] = entry
	end

	local rarities = {}
	local dir = eggs.assetsMod and eggs.assetsMod.Directory
	if type(dir) == "table" then
		for _, info in pairs(dir) do
			local r = type(info) == "table" and info.Rarity
			if type(r) == "table" then
				local name = r.DisplayName or r._id or "Common"
				if not rarities[name] then
					rarities[name] = {
						name = name,
						rank = r.Rank or 1,
						color = r.Color or Color3.fromRGB(210, 220, 235),
						count = 0,
					}
				end
				rarities[name].count += 1
			end
		end
	end

	if next(rarities) == nil then
		for _, fb in ipairs(FALLBACK_RARITIES) do
			rarities[fb.name] = {
				name = fb.name,
				rank = fb.rank,
				color = fb.color,
				count = 0,
			}
		end
	end

	for name, info in pairs(rarities) do
		local labelBase = info.count > 0
			and string.format("%s  (R%d | %d ovos)", name, info.rank, info.count)
			or string.format("%s  (R%d)", name, info.rank)
		if existing[name] then
			existing[name].labelBase = labelBase
			existing[name].rank = info.rank
		else
			local optBtn = button(espFilterScroll, "RarityOpt_" .. name:gsub("[^%w_]", "_"), labelBase, 0, 0, 390, 28)
			optBtn.TextSize = 12
			optBtn.TextXAlignment = Enum.TextXAlignment.Left
			optBtn.TextTruncate = Enum.TextTruncate.AtEnd
			optBtn.ZIndex = 44
			corner(optBtn, 6)
			create("UIPadding", { PaddingLeft = UDim.new(0, 10), PaddingRight = UDim.new(0, 8) }, optBtn)
			local entry = {
				cat = name,
				rank = info.rank,
				labelBase = labelBase,
				color = readableRarityColor(info.color),
				search = (name .. " r" .. tostring(info.rank)):lower(),
				btn = optBtn,
			}
			existing[name] = entry
			table.insert(espFilterEntries, entry)
			table.insert(connections, optBtn.Activated:Connect(function()
				if espSelectedEggs[name] then
					espSelectedEggs[name] = nil
					espSelectedCount = math.max(0, espSelectedCount - 1)
				else
					espSelectedEggs[name] = true
					espSelectedCount += 1
					if not flag("EggEspEnabled") then
						gui:SetAttribute("EggEspEnabled", true)
					end
				end
				updateEspFilterButtonText()
				if refreshEspFilterUi then
					refreshEspFilterUi()
				end
			end))
		end
	end
	table.sort(espFilterEntries, function(a, b)
		if a.rank ~= b.rank then
			return a.rank > b.rank
		end
		return a.cat < b.cat
	end)
	espFilterBuilt = true
end

refreshEspFilterUi = function()
	if not espFilterBuilt then
		ensureEspFilterCatalog()
	end
	updateEspFilterButtonText()
	local query = espFilterSearch.Text:lower():gsub("^%s+", ""):gsub("%s+$", "")
	local matched = {}
	for _, entry in ipairs(espFilterEntries) do
		local isMatch = i18n.matches(entry.labelBase,query) or entry.search:find(query,1,true) ~= nil
		if isMatch then
			table.insert(matched, entry)
		else
			entry.btn.Visible = false
		end
	end
	table.sort(matched, function(a, b)
		local sa = espSelectedEggs[a.cat] == true
		local sb = espSelectedEggs[b.cat] == true
		if sa ~= sb then
			return sa
		end
		if a.rank ~= b.rank then
			return a.rank > b.rank
		end
		return a.cat < b.cat
	end)
	for i, entry in ipairs(matched) do
		local selected = espSelectedEggs[entry.cat] == true
		entry.btn.Visible = true
		entry.btn.Position = UDim2.fromOffset(0, (i - 1) * 32)
		entry.btn.Text = (selected and "[x] " or "[ ] ") .. entry.labelBase
		entry.btn.BackgroundColor3 = selected and Color3.fromRGB(48, 86, 82) or Color3.fromRGB(28, 36, 48)
		entry.btn.BackgroundTransparency = selected and 0.22 or 0.55
		entry.btn.TextColor3 = selected and Color3.fromRGB(224, 246, 234) or entry.color
	end
	espFilterScroll.CanvasSize = UDim2.fromOffset(0, math.max(#matched * 32, 32))
end

table.insert(connections, espFilterBtn.Activated:Connect(function()
	espFilterMenu.Visible = not espFilterMenu.Visible
	if espFilterMenu.Visible then
		espFilterSearch.Text = ""
		ensureEspFilterCatalog()
		refreshEspFilterUi()
	end
end))
table.insert(connections, espFilterDoneBtn.Activated:Connect(function()
	espFilterMenu.Visible = false
end))
table.insert(connections, espFilterClearBtn.Activated:Connect(function()
	table.clear(espSelectedEggs)
	espSelectedCount = 0
	espFilterSearch.Text = ""
	updateEspFilterButtonText()
	refreshEspFilterUi()
end))
table.insert(connections, espFilterSearch:GetPropertyChangedSignal("Text"):Connect(function()
	if espFilterMenu.Visible then
		refreshEspFilterUi()
	end
end))
updateEspFilterButtonText()

function eggs.patchPrompt(prompt)
	if not prompt or not prompt:IsA("ProximityPrompt") or prompt.Name ~= "CarryAreaEgg" then
		return
	end
	if flag("InstantStealEnabled") then
		if eggs.promptOriginals[prompt] == nil then
			eggs.promptOriginals[prompt] = prompt.HoldDuration
		end
		if prompt.HoldDuration ~= 0 then
			prompt.HoldDuration = 0
		end
	else
		local orig = eggs.promptOriginals[prompt]
		if orig ~= nil and prompt.HoldDuration ~= orig then
			prompt.HoldDuration = orig
		end
	end
end

function eggs.sweepPrompts()
	if flag("InstantStealEnabled") then
		if Workspace:GetAttribute("FastEggPickupTime") ~= true then
			Workspace:SetAttribute("FastEggPickupTime", true)
		end
	else
		Workspace:SetAttribute("FastEggPickupTime", eggs.hadFastPickupAttr)
	end

	for _, child in ipairs(Workspace:GetChildren()) do
		if child.Name == "SmartPromptPart" then
			local p = child:FindFirstChild("CarryAreaEgg")
			if p then
				eggs.patchPrompt(p)
			end
		end
	end
	local slots = Workspace:FindFirstChild("AreaEggSlotsClient")
	if slots then
		for _, desc in ipairs(slots:GetDescendants()) do
			if desc:IsA("ProximityPrompt") and desc.Name == "CarryAreaEgg" then
				eggs.patchPrompt(desc)
			end
		end
	end
	for prompt in pairs(eggs.promptOriginals) do
		if not prompt.Parent then
			eggs.promptOriginals[prompt] = nil
		end
	end
end

function eggs.restorePrompts()
	Workspace:SetAttribute("FastEggPickupTime", eggs.hadFastPickupAttr)
	for prompt, orig in pairs(eggs.promptOriginals) do
		if prompt and prompt.Parent then
			pcall(function()
				prompt.HoldDuration = orig
			end)
		end
	end
	table.clear(eggs.promptOriginals)
end

function eggs.isMainCorridorEgg(rec)
	if not rec or typeof(rec.BottomCFrame) ~= "CFrame" then
		return false
	end
	local p = rec.BottomCFrame.Position
	return p.X >= 550 and p.X <= 9465 and p.Y >= 64 and p.Y <= 220 and p.Z >= -432 and p.Z <= -296
end

function eggs.isReachableEgg(rec, originPos)
	if not rec or typeof(rec.BottomCFrame) ~= "CFrame" then
		return false
	end
	if eggs.isMainCorridorEgg(rec) then
		if not originPos then
			return true
		end
		return originPos.Y > 40 and originPos.Y < 350 and originPos.Z > -700 and originPos.Z < 200
	end
	if not originPos then
		return false
	end
	return (rec.BottomCFrame.Position - originPos).Magnitude <= 350
end

function eggs.getBestEgg()
	local _, _, hrp = getCharacterParts()
	local originPos = hrp and hrp.Position or nil
	local bestRec, bestScore = nil, -1
	for _, rec in pairs(eggs.byUid) do
		if rec and (rec.State == "Slot" or rec.State == "Dropped") and eggs.isReachableEgg(rec, originPos) then
			local s = eggs.scoreRecord(rec)
			if s > bestScore then
				bestScore = s
				bestRec = rec
			end
		end
	end
	return bestRec
end

function eggs.ingestSnapshot(snapshot)
	if type(snapshot) ~= "table" or type(snapshot.Records) ~= "table" then
		return
	end
	local fresh = {}
	for _, rec in ipairs(snapshot.Records) do
		if type(rec) == "table" and type(rec.Uid) == "string" then
			fresh[rec.Uid] = rec
		end
	end
	eggs.byUid = fresh
    eggs.invalidateEsp(true)
    gui:SetAttribute("StealPetsRevision", (gui:GetAttribute("StealPetsRevision") or 0) + 1)
end

function eggs.ingestSingle(rec)
	if type(rec) ~= "table" or type(rec.Uid) ~= "string" then
		return
	end
	eggs.byUid[rec.Uid] = rec
    eggs.invalidateEspRecord(rec.Uid)
    gui:SetAttribute("StealPetsRevision", (gui:GetAttribute("StealPetsRevision") or 0) + 1)
end

function eggs.removeUid(uid)
	eggs.byUid[uid] = nil
    eggs.invalidateEspRecord(uid)
    gui:SetAttribute("StealPetsRevision", (gui:GetAttribute("StealPetsRevision") or 0) + 1)
end

function eggs.buildEspPool()
	local layer = create("Folder", { Name = "EggEspLayer" }, gui)
	eggs.espLayer = layer
	for i = 1, 35 do
		local tag = create("Frame", {
			Name = "EggTag" .. i,
			AnchorPoint = Vector2.new(0.5, 0.5),
			AutomaticSize = Enum.AutomaticSize.X,
			Size = UDim2.fromOffset(0, 20),
			BackgroundColor3 = Color3.fromRGB(13, 19, 28),
			BackgroundTransparency = 0.24,
			BorderSizePixel = 0,
			Visible = false,
		}, layer)
		corner(tag, 6)
		local tagStroke = create("UIStroke", {
			Color = Color3.fromRGB(200, 220, 240),
			Transparency = 0.25,
			Thickness = 1,
			ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
		}, tag)
		create("UIPadding", {
			PaddingLeft = UDim.new(0, 7),
			PaddingRight = UDim.new(0, 7),
		}, tag)
		local lbl = create("TextLabel", {
			Name = "Text",
			AutomaticSize = Enum.AutomaticSize.X,
			Size = UDim2.fromOffset(0, 20),
			BackgroundTransparency = 1,
			Font = Enum.Font.GothamBold,
			Text = "",
			TextSize = 11,
			TextColor3 = Color3.fromRGB(235, 240, 248),
		}, tag)
		table.insert(eggs.espPool, { frame = tag, stroke = tagStroke, label = lbl })
	end
end

eggs.espCache = {
	rows = {}, candidates = {}, selected = {}, changed = {},
	allDirty = true, dirty = true, nextRefresh = 0, nextText = 0,
	visible = false, saveConns = {}, camera = nil,
	rebuilds = 0, selections = 0,
}

function eggs.invalidateEsp(allRecords, immediate)
	local cache = eggs.espCache
	cache.dirty = true
	if allRecords then cache.allDirty = true end
	if immediate then cache.nextRefresh = 0 end
end

function eggs.invalidateEspRecord(uid)
	local cache = eggs.espCache
	cache.changed[uid] = true
	cache.dirty = true
end

function eggs.bindEspSave()
	local cache, save = eggs.espCache, eggs.saveMod
	if cache.save == save then return end
	for _, connection in ipairs(cache.saveConns) do connection:Disconnect() end
	table.clear(cache.saveConns)
	cache.save = save
	if type(save) ~= "table" then return end
	if save.Changed and type(save.Changed.Connect) == "function" then
		table.insert(cache.saveConns, save.Changed:Connect(function(field)
			if field == "Index" or field == "EggInventory" then eggs.invalidateEsp(false, true) end
		end))
	end
	if save.Loaded and type(save.Loaded.Connect) == "function" then
		table.insert(cache.saveConns, save.Loaded:Connect(function()
			eggs.invalidateEsp(false, true)
		end))
	end
end

function eggs.cacheEspRecord(uid, rec)
	local cache = eggs.espCache
	if not rec or (rec.State ~= "Slot" and rec.State ~= "Dropped") or typeof(rec.BottomCFrame) ~= "CFrame" then
		cache.rows[uid] = nil
		return
	end
	local row = cache.rows[uid] or {uid = uid}
	row.position = rec.BottomCFrame.Position + Vector3.new(0, 3.2, 0)
	local mutations = eggs.getMutations(rec)
	local mutationKey = table.concat(mutations, "/")
	local scale = type(rec.AssetScale) == "number" and rec.AssetScale or 1
	local rank, rarityName, rarityColor = eggs.getMeta(rec.AssetCategory)
	local signature = table.concat({tostring(rec.AssetCategory), tostring(scale), mutationKey,
		tostring(rec.HasParasite), tostring(rank), tostring(rarityName), tostring(rarityColor)}, "\0")
	if row.signature ~= signature or cache.allDirty then
		row.signature = signature
		row.category, row.rarity, row.color = rec.AssetCategory, rarityName, rarityColor
		row.score = eggs.scoreRecord(rec)
		row.stem = string.format("[%s] %s%s%s | ", rarityName,
			#mutations > 0 and ("[" .. mutationKey .. "] ") or "",
			tostring(rec.AssetCategory), scale >= 1.8 and string.format(" %.1fx", scale) or "")
	end
	cache.rows[uid] = row
end

function eggs.rebuildEspCandidates()
	local cache = eggs.espCache
	if cache.allDirty then
		for uid in pairs(cache.rows) do
			if not eggs.byUid[uid] then cache.rows[uid] = nil end
		end
		for uid, rec in pairs(eggs.byUid) do eggs.cacheEspRecord(uid, rec) end
	else
		for uid in pairs(cache.changed) do eggs.cacheEspRecord(uid, eggs.byUid[uid]) end
	end
	table.clear(cache.changed)
	local missing = flag("EggEspMissingIndex")
	local index = missing and eggs.getIndexTable() or nil
	local planted = missing and eggs.getPlantedSet() or nil
	table.clear(cache.candidates)
	for _, row in pairs(cache.rows) do
		local filtered = espSelectedCount == 0 or espSelectedEggs[row.rarity] == true
		local missingMatch = not missing or (not planted[row.category] and (not index or index[row.category] ~= true))
		if filtered and missingMatch then table.insert(cache.candidates, row) end
	end
	table.sort(cache.candidates, function(a, b)
		if a.score ~= b.score then return a.score > b.score end
		return a.uid < b.uid
	end)
	cache.prefix = missing and "[NOVO] " or (espSelectedCount > 0 and "[ALVO] " or "")
	cache.allDirty, cache.dirty = false, false
	cache.rebuilds += 1
end

function eggs.hideEspPool()
	local cache = eggs.espCache
	if not cache.visible then return end
	for _, item in ipairs(eggs.espPool) do
		if item.frame.Visible then item.frame.Visible = false end
	end
	cache.visible = false
end

function eggs.updateEsp(now)
	local cache = eggs.espCache
	if not flag("EggEspEnabled") then
		eggs.hideEspPool()
		cache.nextRefresh = 0
		return
	end
	local camera = Workspace.CurrentCamera
	if not camera then eggs.hideEspPool() return end
	if cache.camera ~= camera then cache.camera, cache.nextRefresh = camera, 0 end
	if now < cache.nextRefresh then return end
	cache.nextRefresh = now + 0.10
	eggs.bindEspSave()
	if cache.dirty then eggs.rebuildEspCandidates() end
	local _, _, root = getCharacterParts()
	local origin = root and root.Position or camera.CFrame.Position
	local selected, limit = cache.selected, #eggs.espPool
	table.clear(selected)
	if limit == 0 then return end
	for _, row in ipairs(cache.candidates) do
		if #selected == limit and row.score < selected[limit].score then break end
		local rec = eggs.byUid[row.uid]
		if not rec or (rec.State ~= "Slot" and rec.State ~= "Dropped") then continue end
		local screen, visible = camera:WorldToViewportPoint(row.position)
		if not visible or screen.Z <= 0 then continue end
		local delta = row.position - origin
		row.distance2 = delta:Dot(delta)
		local low, high = 1, #selected + 1
		while low < high do
			local middle = math.floor((low + high) / 2)
			local other = selected[middle]
			if row.score > other.score or (row.score == other.score and row.distance2 < other.distance2) then
				high = middle
			else
				low = middle + 1
			end
		end
		if low <= limit then
			table.insert(selected, low, row)
			if #selected > limit then table.remove(selected) end
		end
	end
	cache.selections += 1
end

function eggs.renderEsp()
	local cache = eggs.espCache
	local camera = Workspace.CurrentCamera
	if not flag("EggEspEnabled") or not camera then eggs.hideEspPool() return end
	local now = os.clock()
	local refreshText = now >= cache.nextText
	if refreshText then cache.nextText = now + 0.20 end
	local _, _, root = getCharacterParts()
	local origin = root and root.Position or camera.CFrame.Position
	local visibleAny = false
	for i, item in ipairs(eggs.espPool) do
		local row = cache.selected[i]
		local rec = row and eggs.byUid[row.uid]
		local screen, visible
		if rec and (rec.State == "Slot" or rec.State == "Dropped") then
			screen, visible = camera:WorldToViewportPoint(row.position)
		end
		if visible and screen.Z > 0 then
			if item.x ~= screen.X or item.y ~= screen.Y then
				item.x, item.y = screen.X, screen.Y
				item.frame.Position = UDim2.fromOffset(screen.X, screen.Y)
			end
			if item.color ~= row.color then
				item.color = row.color
				item.stroke.Color, item.label.TextColor3 = row.color, row.color
			end
			local stem = cache.prefix .. row.stem
			if refreshText or item.uid ~= row.uid or item.stem ~= stem then
				local label = stem .. tostring(math.floor((row.position - origin).Magnitude)) .. "m"
				if item.text ~= label then item.label.Text, item.text = label, label end
				item.uid, item.stem = row.uid, stem
			end
			if not item.frame.Visible then item.frame.Visible = true end
			visibleAny = true
		elseif item.frame.Visible then
			item.frame.Visible = false
		end
	end
	cache.visible = visibleAny
end

function eggs.cleanupEsp()
	local cache = eggs.espCache
	for _, connection in ipairs(cache.saveConns) do connection:Disconnect() end
	table.clear(cache.saveConns)
	table.clear(cache.rows)
	table.clear(cache.candidates)
	table.clear(cache.selected)
	table.clear(cache.changed)
	eggs.hideEspPool()
end


local function hookEggCarry()
	loadEggModules()
	local eggState = eggs.eggStateMod
	if type(eggState) ~= "table" then
		return
	end
	if type(eggState.ReadCarryState) == "function" then
		local okRead, current = pcall(eggState.ReadCarryState)
		if okRead then
			applyCarryState(current)
		end
	end
	if eggState.CarryChanged and eggState.CarryChanged.Connect then
		table.insert(eggSignalConns, eggState.CarryChanged:Connect(applyCarryState))
	end
	if type(eggState.ReadFieldEggs) == "function" then
		local okField, snap = pcall(eggState.ReadFieldEggs)
		if okField then
			eggs.ingestSnapshot(snap, true)
		end
	end
	if eggState.FieldRefreshed and eggState.FieldRefreshed.Connect then
		table.insert(eggSignalConns, eggState.FieldRefreshed:Connect(function(snap)
			eggs.ingestSnapshot(snap, false)
		end))
	end
	if eggState.FieldShifted and eggState.FieldShifted.Connect then
		table.insert(eggSignalConns, eggState.FieldShifted:Connect(eggs.ingestSingle))
	end
	if eggState.FieldGone and eggState.FieldGone.Connect then
		table.insert(eggSignalConns, eggState.FieldGone:Connect(eggs.removeUid))
	end
	if eggState.FieldClaimed and eggState.FieldClaimed.Connect then
		table.insert(eggSignalConns, eggState.FieldClaimed:Connect(function()
			autoSteal.lastClaimedAt = os.clock()
			if autoSteal.active then
				autoSteal.claimed += 1
				refreshStealCount()
			end
		end))
	end
	pcall(function()
		local shared = ReplicatedStorage:FindFirstChild("Shared")
		local remMod = shared and shared:FindFirstChild("Remotes")
		local rems = remMod and require(remMod)
		local refreshRem = rems and rems.RigSync and rems.RigSync.Refresh
		if typeof(refreshRem) == "Instance" and refreshRem:IsA("RemoteEvent") then
			table.insert(eggSignalConns, refreshRem.OnClientEvent:Connect(function(payload)
				if type(payload) ~= "string" then
					return
				end
				if
					payload:find("Relocate", 1, true)
					or payload:find("BeginImpulse", 1, true)
					or payload:find("BeginRagdoll", 1, true)
					or payload:find("EndRagdoll", 1, true)
				then
					local okDec, decoded = pcall(HttpService.JSONDecode, HttpService, payload)
					if okDec and type(decoded) == "table" then
						local action = decoded.Action
						local args = decoded.Arguments
						if action == "Relocate" then
							autoSteal.lastRelocateAt = os.clock()
							antiStun.lockUntil = 0
							antiStun.lockPos = nil
							antiStun.lastSafePos = nil
							if type(args) == "table" then
								local x, y, z = tonumber(args[1]), tonumber(args[2]), tonumber(args[3])
								if x and y and z then
									autoSteal.lastRelocatePos = Vector3.new(x, y, z)
								end
							end
						elseif (action == "BeginImpulse" or action == "BeginRagdoll") and flag("AntiTrapEnabled") and not autoSteal.active then
							local rawDur = type(args) == "table" and tonumber(args[1]) or nil
							local dur = rawDur and math.clamp(rawDur, 0.55, 1.5) or 0.75
							triggerAntiKnockback(dur)
							task.defer(function()
								enforceAntiKnockback(false)
							end)
						elseif action == "EndRagdoll" and flag("AntiTrapEnabled") and not autoSteal.active then
							local char = localPlayer.Character
							if char then
								purgeCharConstraints(char)
							end
							enforceAntiKnockback(false)
						end
					end
				end
			end))
		end
		local alertsRem = rems and rems.Alerts and rems.Alerts.Raise
		if typeof(alertsRem) == "Instance" and alertsRem:IsA("RemoteEvent") then
			table.insert(eggSignalConns, alertsRem.OnClientEvent:Connect(function(...)
				local txt = ""
				for i = 1, select("#", ...) do
					local v = select(i, ...)
					if type(v) == "string" then
						txt ..= " " .. v
					elseif type(v) == "table" then
						local okE, j = pcall(HttpService.JSONEncode, HttpService, v)
						if okE and type(j) == "string" then
							txt ..= " " .. j
						end
					end
				end
				local lower = txt:lower()
				if lower:find("delivery failed", 1, true) then
					autoSteal.lastDeliveryFailedAt = os.clock()
				end
				if lower:find("inventory is full", 1, true) or lower:find("mochila cheia", 1, true) then
					autoSteal.lastInvFullAt = os.clock()
				end
			end))
		end
	end)
end

local fpsBooster = {
	active = false,
	token = 0,
	count = 0,
	saved = {},
	origLighting = nil,
	origTerrain = nil,
	origQuality = nil,
	conns = {},
	fpsFrames = 0,
	fpsClock = os.clock(),
	fpsValue = 0,
}

local function refreshConfigBoostLabel()
	if not configBoostLabel or not configBoostLabel.Parent then
		return
	end
	if fpsBooster.active then
		configBoostLabel.Text = string.format("Boost: ativo (%d)", fpsBooster.count)
		configBoostLabel.TextColor3 = Color3.fromRGB(162, 224, 188)
	else
		configBoostLabel.Text = "Boost: desligado"
		configBoostLabel.TextColor3 = Color3.fromRGB(175, 190, 208)
	end
end

function fpsBooster.saveProp(inst, prop, newVal)
	local okCur, cur = pcall(function()
		return inst[prop]
	end)
	if not okCur or cur == newVal then
		return false
	end
	local bucket = fpsBooster.saved[inst]
	if not bucket then
		bucket = {}
		fpsBooster.saved[inst] = bucket
	end
	if bucket[prop] == nil then
		bucket[prop] = cur
	end
	local okSet = pcall(function()
		inst[prop] = newVal
	end)
	return okSet
end

function fpsBooster.applyInstance(inst)
	if not fpsBooster.active or cleaned or not inst or not inst.Parent then
		return
	end
	if inst:IsA("PostEffect") then
		if fpsBooster.saveProp(inst, "Enabled", false) then
			fpsBooster.count += 1
		end
	elseif inst:IsA("ParticleEmitter") or inst:IsA("Trail") or inst:IsA("Beam") or inst:IsA("Fire") or inst:IsA("Smoke") or inst:IsA("Sparkles") then
		if fpsBooster.saveProp(inst, "Enabled", false) then
			fpsBooster.count += 1
		end
	elseif inst:IsA("Explosion") then
		if fpsBooster.saveProp(inst, "Visible", false) then
			fpsBooster.count += 1
		end
	elseif inst:IsA("Decal") or inst:IsA("Texture") then
		local charAncestor = inst:FindFirstAncestorOfClass("Model")
		local isCharacter = charAncestor ~= nil and charAncestor:FindFirstChildOfClass("Humanoid") ~= nil
		if not isCharacter and fpsBooster.saveProp(inst, "Transparency", 1) then
			fpsBooster.count += 1
		end
	elseif inst:IsA("BasePart") and not inst:IsA("Terrain") then
		local changed = false
		if fpsBooster.saveProp(inst, "CastShadow", false) then
			changed = true
		end
		if fpsBooster.saveProp(inst, "Material", Enum.Material.SmoothPlastic) then
			changed = true
		end
		if fpsBooster.saveProp(inst, "Reflectance", 0) then
			changed = true
		end
		if changed then
			fpsBooster.count += 1
		end
	end
end

function fpsBooster.clearConns()
	for _, c in ipairs(fpsBooster.conns) do
		if c and c.Disconnect then
			pcall(function()
				c:Disconnect()
			end)
		end
	end
	table.clear(fpsBooster.conns)
end

function fpsBooster.disable(isCleanup)
	fpsBooster.token += 1
	fpsBooster.clearConns()
	if not fpsBooster.active and next(fpsBooster.saved) == nil then
		refreshConfigBoostLabel()
		return
	end
	fpsBooster.active = false

	for inst, props in pairs(fpsBooster.saved) do
		if typeof(inst) == "Instance" and inst.Parent then
			for prop, origVal in pairs(props) do
				pcall(function()
					inst[prop] = origVal
				end)
			end
		end
	end
	table.clear(fpsBooster.saved)

	if fpsBooster.origLighting then
		for prop, origVal in pairs(fpsBooster.origLighting) do
			pcall(function()
				Lighting[prop] = origVal
			end)
		end
		fpsBooster.origLighting = nil
	end

	local terrain = Workspace:FindFirstChildOfClass("Terrain")
	if terrain and fpsBooster.origTerrain then
		for prop, origVal in pairs(fpsBooster.origTerrain) do
			pcall(function()
				terrain[prop] = origVal
			end)
		end
		fpsBooster.origTerrain = nil
	end

	if fpsBooster.origQuality ~= nil then
		pcall(function()
			settings().Rendering.QualityLevel = fpsBooster.origQuality
		end)
		fpsBooster.origQuality = nil
	end

	fpsBooster.count = 0
	if not isCleanup then
		refreshConfigBoostLabel()
	end
end

function fpsBooster.enable()
	if fpsBooster.active or cleaned then
		return
	end
	fpsBooster.token += 1
	local myToken = fpsBooster.token
	fpsBooster.active = true
	fpsBooster.count = 0

	fpsBooster.origLighting = {
		GlobalShadows = Lighting.GlobalShadows,
		Technology = Lighting.Technology,
		ShadowSoftness = Lighting.ShadowSoftness,
		EnvironmentDiffuseScale = Lighting.EnvironmentDiffuseScale,
		EnvironmentSpecularScale = Lighting.EnvironmentSpecularScale,
	}
	pcall(function()
		Lighting.GlobalShadows = false
		Lighting.Technology = Enum.Technology.Compatibility
		Lighting.ShadowSoftness = 0
		Lighting.EnvironmentDiffuseScale = 0
		Lighting.EnvironmentSpecularScale = 0
	end)

	local terrain = Workspace:FindFirstChildOfClass("Terrain")
	if terrain then
		local decoOk, origDeco = pcall(function()
			return terrain.Decoration
		end)
		fpsBooster.origTerrain = {
			WaterWaveSize = terrain.WaterWaveSize,
			WaterWaveSpeed = terrain.WaterWaveSpeed,
			WaterReflectance = terrain.WaterReflectance,
		}
		if decoOk then
			fpsBooster.origTerrain.Decoration = origDeco
		end
		pcall(function()
			terrain.WaterWaveSize = 0
			terrain.WaterWaveSpeed = 0
			terrain.WaterReflectance = 0
			if decoOk then
				terrain.Decoration = false
			end
		end)
	end

	pcall(function()
		local r = settings().Rendering
		fpsBooster.origQuality = r.QualityLevel
		r.QualityLevel = Enum.QualityLevel.Level01
	end)

	fpsBooster.clearConns()
	table.insert(fpsBooster.conns, Lighting.ChildAdded:Connect(function(child)
		if fpsBooster.active and fpsBooster.token == myToken then
			fpsBooster.applyInstance(child)
		end
	end))
	table.insert(fpsBooster.conns, Workspace.DescendantAdded:Connect(function(desc)
		if fpsBooster.active and fpsBooster.token == myToken then
			fpsBooster.applyInstance(desc)
		end
	end))

	for _, child in ipairs(Lighting:GetChildren()) do
		fpsBooster.applyInstance(child)
	end
	refreshConfigBoostLabel()

	task.spawn(function()
		local all = Workspace:GetDescendants()
		for i, desc in ipairs(all) do
			if fpsBooster.token ~= myToken or not fpsBooster.active or cleaned then
				return
			end
			fpsBooster.applyInstance(desc)
			if i % 2500 == 0 then
				refreshConfigBoostLabel()
				task.wait()
			end
		end
		if fpsBooster.token == myToken and fpsBooster.active and not cleaned then
			refreshConfigBoostLabel()
		end
	end)
end

function fpsBooster.sync()
	if flag("FpsBoosterEnabled") then
		fpsBooster.enable()
	else
		fpsBooster.disable(false)
	end
end

local cachedRemotes = nil
local function getGameRemotes()
	if type(cachedRemotes) == "table" then
		return cachedRemotes
	end
	local shared = ReplicatedStorage:FindFirstChild("Shared")
	local remMod = shared and shared:FindFirstChild("Remotes")
	if remMod and remMod:IsA("ModuleScript") then
		local ok, mod = pcall(require, remMod)
		if ok and type(mod) == "table" then
			cachedRemotes = mod
		end
	end
	return cachedRemotes
end

local antiAfk = {
	active = false,
	token = 0,
	pulses = 0,
	kicksBlocked = 0,
	idledConn = nil,
}

local function refreshConfigAfkLabels()
	if configAfkLabel and configAfkLabel.Parent then
		if antiAfk.active then
			configAfkLabel.Text = "Anti-AFK: ativo"
			configAfkLabel.TextColor3 = Color3.fromRGB(162, 224, 188)
		else
			configAfkLabel.Text = "Anti-AFK: desligado"
			configAfkLabel.TextColor3 = Color3.fromRGB(175, 190, 208)
		end
	end
	if configAfkPulseLabel and configAfkPulseLabel.Parent then
		configAfkPulseLabel.Text = string.format("Pulsos: %d | Bloq: %d", antiAfk.pulses, antiAfk.kicksBlocked)
	end
end

function antiAfk.pulse(fromIdled)
	if cleaned then
		return
	end
	if fromIdled then
		antiAfk.kicksBlocked += 1
	end
	if type(mousemoverel) == "function" then
		local focused = type(isrbxactive) ~= "function" or (pcall(isrbxactive) and isrbxactive())
		if focused then
			pcall(mousemoverel, 1, 0)
			task.delay(0.05, function()
				if not cleaned then
					pcall(mousemoverel, -1, 0)
				end
			end)
		end
	end
	if type(getconnections) == "function" then
		local okIn, inConns = pcall(getconnections, UserInputService.InputBegan)
		if okIn and type(inConns) == "table" then
			for _, conn in ipairs(inConns) do
				local fn = conn and conn.Function
				if type(fn) == "function" then
					local src = debug.info and debug.info(fn, "s") or ""
					if src:find("AntiAFKController", 1, true) then
						pcall(fn)
					end
				end
			end
		end
	end
	antiAfk.pulses += 1
	refreshConfigAfkLabels()
end

function antiAfk.disable(isCleanup)
	antiAfk.token += 1
	antiAfk.active = false
	if antiAfk.idledConn then
		pcall(function()
			antiAfk.idledConn:Disconnect()
		end)
		antiAfk.idledConn = nil
	end
	if not isCleanup then
		refreshConfigAfkLabels()
	end
end

function antiAfk.enable()
	if antiAfk.active or cleaned then
		return
	end
	antiAfk.token += 1
	local myToken = antiAfk.token
	antiAfk.active = true

	if antiAfk.idledConn then
		pcall(function()
			antiAfk.idledConn:Disconnect()
		end)
		antiAfk.idledConn = nil
	end
	antiAfk.idledConn = localPlayer.Idled:Connect(function()
		if antiAfk.active and antiAfk.token == myToken and not cleaned then
			antiAfk.pulse(true)
		end
	end)

	antiAfk.pulse(false)
	task.spawn(function()
		while antiAfk.active and antiAfk.token == myToken and not cleaned do
			local deadline = os.clock() + 40
			while os.clock() < deadline do
				if not antiAfk.active or antiAfk.token ~= myToken or cleaned then
					return
				end
				task.wait(0.25)
			end
			if antiAfk.active and antiAfk.token == myToken and not cleaned then
				antiAfk.pulse(false)
			end
		end
	end)
end

function antiAfk.sync()
	if flag("AntiAfkEnabled") then
		antiAfk.enable()
	else
		antiAfk.disable(false)
	end
end

autoEvents = {
	active = false,
	moving = false,
	token = 0,
	collected = 0,
	conns = {},
	star = nil,
	feathers = {},
	scrambleDrops = {},
	butterflies = {},
	lastSwarmSync = 0,
	lastSwingAt = 0,
	lastFireflyAt = 0,
	netClaimTried = false,
	butterflyCatalog = nil,
	butterflyFlags = nil,
	turkeyUtil = nil,
}

local function setEventStatus(txt, col)
	if eventStatusLabel and eventStatusLabel.Parent then
		eventStatusLabel.Text = txt
		eventStatusLabel.TextColor3 = col or Color3.fromRGB(175, 190, 208)
	end
end

function autoEvents.clearConns()
	for _, c in ipairs(autoEvents.conns) do
		if c and c.Disconnect then
			pcall(function()
				c:Disconnect()
			end)
		end
	end
	table.clear(autoEvents.conns)
end

function autoEvents.loadMods()
	local shared = ReplicatedStorage:FindFirstChild("Shared")
	if not shared then
		return
	end
	if not autoEvents.butterflyCatalog then
		local mods = shared:FindFirstChild("Modules")
		local m = mods and mods:FindFirstChild("ButterflyCatalog")
		if m and m:IsA("ModuleScript") then
			local ok, r = pcall(require, m)
			if ok and type(r) == "table" then
				autoEvents.butterflyCatalog = r
			end
		end
	end
	if not autoEvents.butterflyFlags then
		local flags = shared:FindFirstChild("Flags")
		local m = flags and flags:FindFirstChild("ButterflyFlags")
		if m and m:IsA("ModuleScript") then
			local ok, r = pcall(require, m)
			if ok and type(r) == "table" then
				autoEvents.butterflyFlags = r
			end
		end
	end
	if not autoEvents.turkeyUtil then
		local util = shared:FindFirstChild("Util")
		local m = util and util:FindFirstChild("TurkeyRampage")
		if m and m:IsA("ModuleScript") then
			local ok, r = pcall(require, m)
			if ok and type(r) == "table" then
				autoEvents.turkeyUtil = r
			end
		end
	end
end

function autoEvents.sleep(sec, myToken)
	local deadline = os.clock() + sec
	while os.clock() < deadline do
		if not autoEvents.active or autoEvents.token ~= myToken or cleaned then
			return false
		end
		task.wait(math.min(0.05, math.max(0.01, deadline - os.clock())))
	end
	return autoEvents.active and autoEvents.token == myToken and not cleaned
end

function autoEvents.moveNear(targetPos, myToken)
	local char, hum, hrp = getCharacterParts()
	if not char or not hum or not hrp then
		return false
	end
	local goal = targetPos + Vector3.new(0, 3, 0)
	local dist = (hrp.Position - goal).Magnitude
	if dist <= 12 then
		return true
	end
	autoEvents.moving = true
	syncAntiCheatBypass()
	local steps = math.max(1, math.ceil(dist / 280))
	local startPos = hrp.Position
	for i = 1, steps do
		if not autoEvents.active or autoEvents.token ~= myToken or cleaned or autoSteal.active then
			autoEvents.moving = false
			syncAntiCheatBypass()
			return false
		end
		local alpha = i / steps
		local wp = startPos:Lerp(goal, alpha)
		hrp.AssemblyLinearVelocity = Vector3.zero
		hrp.AssemblyAngularVelocity = Vector3.zero
		hrp.CFrame = CFrame.new(wp)
		if i < steps and not autoEvents.sleep(0.07, myToken) then
			autoEvents.moving = false
			syncAntiCheatBypass()
			return false
		end
	end
	autoEvents.moving = false
	syncAntiCheatBypass()
	return true
end

function autoEvents.starPos(starData)
	if type(starData) ~= "table" then
		return nil
	end
	local leg = starData.Leg
	if type(leg) == "table" and typeof(leg.From) == "Vector3" and typeof(leg.To) == "Vector3" then
		local sAt = tonumber(leg.StartAt) or 0
		local aAt = tonumber(leg.ArriveAt) or sAt
		local nowSrv = Workspace:GetServerTimeNow()
		if aAt <= sAt or nowSrv >= aAt then
			return leg.To
		elseif nowSrv <= sAt then
			return leg.From
		else
			local t = math.clamp((nowSrv - sAt) / (aAt - sAt), 0, 1)
			return leg.From:Lerp(leg.To, t)
		end
	end
	local landing = starData.Landing
	if typeof(landing) == "CFrame" then
		return landing.Position
	elseif typeof(landing) == "Vector3" then
		return landing
	end
	return nil
end

function autoEvents.equipNet(char, hum)
	for _, child in ipairs(char:GetChildren()) do
		if child:IsA("Tool") and child:GetAttribute("ButterflyNet") == true then
			return child
		end
	end
	local bp = localPlayer:FindFirstChildOfClass("Backpack")
	if bp then
		for _, child in ipairs(bp:GetChildren()) do
			if child:IsA("Tool") and child:GetAttribute("ButterflyNet") == true then
				pcall(function()
					hum:EquipTool(child)
				end)
				return child
			end
		end
	end
	return nil
end

function autoEvents.collectTurkey(rems)
	if next(autoEvents.feathers) == nil then
		return
	end
	local tRem = rems and rems.TurkeyRampage
	if not (tRem and tRem.Collect and tRem.Collect.FireServer) then
		return
	end
	local nowT = autoEvents.turkeyUtil and type(autoEvents.turkeyUtil.Now) == "function"
		and autoEvents.turkeyUtil.Now()
		or Workspace:GetServerTimeNow()
	local batch = nil
	local batchCount = 0
	for id, rec in pairs(autoEvents.feathers) do
		if type(rec) ~= "table" or (type(rec.ExpiresAt) == "number" and rec.ExpiresAt <= nowT) then
			autoEvents.feathers[id] = nil
		elseif type(rec.MagnetAt) ~= "number" or nowT >= rec.MagnetAt then
			batch = batch or {}
			batch[id] = true
			batchCount += 1
			autoEvents.feathers[id] = nil
		end
	end
	if batch then
		pcall(function()
			tRem.Collect:FireServer(batch)
		end)
		autoEvents.collected += batchCount
		setEventStatus(string.format("Eventos: pena (%d)", autoEvents.collected), Color3.fromRGB(162, 224, 188))
	end
end

function autoEvents.collectScramble(rems)
	if next(autoEvents.scrambleDrops) == nil then
		return
	end
	local sRem = rems and rems.Scramble
	if not (sRem and sRem.Collect and sRem.Collect.FireServer) then
		return
	end
	local nowSrv = Workspace:GetServerTimeNow()
	local nowClk = os.clock()
	local list = {}
	for id, drop in pairs(autoEvents.scrambleDrops) do
		if type(drop) ~= "table" or (type(drop.ExpiresAt) == "number" and drop.ExpiresAt <= nowSrv) then
			autoEvents.scrambleDrops[id] = nil
		elseif #list < 8 and (type(drop.CollectAfter) ~= "number" or drop.CollectAfter <= nowSrv) and nowClk >= (drop.NextTry or 0) then
			drop.NextTry = nowClk + 1
			table.insert(list, id)
		end
	end
	if #list > 0 then
		pcall(function()
			sRem.Collect:FireServer(list)
		end)
		autoEvents.collected += #list
		setEventStatus(string.format("Eventos: drops (%d)", autoEvents.collected), Color3.fromRGB(162, 224, 188))
	end
end

function autoEvents.collectFirefly(rems)
	local bRem = rems and rems.BeanstalkEvent
	if not (bRem and bRem.AskCatchFirefly and bRem.AskCatchFirefly.FireServer) then
		return
	end
	local nowClk = os.clock()
	if nowClk - autoEvents.lastFireflyAt < 0.35 then
		return
	end
	local participating = localPlayer:GetAttribute("BeanstalkParticipating") == true
	if participating then
		autoEvents.lastFireflyAt = nowClk
		pcall(function()
			bRem.AskCatchFirefly:FireServer()
		end)
	end
end

function autoEvents.stepStar(rems, myToken)
	local star = autoEvents.star
	if type(star) ~= "table" or autoSteal.active then
		return false
	end
	local ssRem = rems and rems.ShootingStar
	if not (ssRem and ssRem.Hold and ssRem.Catch) then
		return false
	end
	local nowSrv = Workspace:GetServerTimeNow()
	if type(star.ExpiresAt) == "number" and nowSrv >= star.ExpiresAt then
		autoEvents.star = nil
		return false
	end
	if type(star.LandAt) == "number" and nowSrv < star.LandAt then
		setEventStatus("Eventos: estrela caindo", Color3.fromRGB(245, 220, 145))
		return false
	end
	local pos = autoEvents.starPos(star)
	if not pos then
		return false
	end
	setEventStatus("Eventos: pegando estrela", Color3.fromRGB(245, 220, 145))
	if not autoEvents.moveNear(pos, myToken) then
		return false
	end
	local starId = star.Id
	local holdSec = math.max(tonumber(star.HoldSeconds) or 1.5, 0.4)
	pcall(function()
		ssRem.Hold:FireServer(starId, true)
	end)
	local deadline = os.clock() + holdSec + 0.08
	while os.clock() < deadline do
		if not autoEvents.active or autoEvents.token ~= myToken or cleaned or autoSteal.active or autoEvents.star ~= star then
			pcall(function()
				ssRem.Hold:FireServer(starId, false)
			end)
			return false
		end
		local curPos = autoEvents.starPos(star)
		local _, _, hrp = getCharacterParts()
		if curPos and hrp and (hrp.Position - curPos).Magnitude > 13 then
			autoEvents.moveNear(curPos, myToken)
		end
		task.wait(0.08)
	end
	pcall(function()
		ssRem.Catch:FireServer(starId)
	end)
	autoEvents.sleep(0.35, myToken)
	return true
end

function autoEvents.stepButterfly(rems, myToken)
	if autoSteal.active or next(autoEvents.butterflies) == nil then
		return false
	end
	local bfRem = rems and rems.Butterflies
	if not (bfRem and bfRem.AskSwing) then
		return false
	end
	local char, hum, hrp = getCharacterParts()
	if not char or not hum or not hrp then
		return false
	end
	local net = autoEvents.equipNet(char, hum)
	if not net then
		if not autoEvents.netClaimTried and bfRem.AskClaimNet then
			autoEvents.netClaimTried = true
			pcall(function()
				bfRem.AskClaimNet:InvokeServer()
			end)
		end
		return false
	end
	local nowClk = os.clock()
	local cd = 0.55
	if autoEvents.butterflyFlags and autoEvents.butterflyFlags.SwingCooldownSeconds then
		local okCd, valCd = pcall(function()
			return autoEvents.butterflyFlags.SwingCooldownSeconds:Get()
		end)
		if okCd and type(valCd) == "number" then
			cd = math.max(valCd + 0.05, 0.25)
		end
	end
	if nowClk - autoEvents.lastSwingAt < cd then
		return false
	end
	local reach = 12
	if autoEvents.butterflyFlags and autoEvents.butterflyFlags.NetReach then
		local okR, valR = pcall(function()
			return autoEvents.butterflyFlags.NetReach:Get()
		end)
		if okR and type(valR) == "number" then
			reach = math.max(valR - 2, 6)
		end
	end
	local nowSrv = Workspace:GetServerTimeNow()
	local bestId, bestPos, bestDist = nil, nil, math.huge
	for id, flight in pairs(autoEvents.butterflies) do
		local pos = nil
		if autoEvents.butterflyCatalog and type(autoEvents.butterflyCatalog.PositionAt) == "function" then
			local okP, p = pcall(autoEvents.butterflyCatalog.PositionAt, flight, nowSrv)
			if okP and typeof(p) == "Vector3" then
				pos = p
			end
		end
		if pos then
			local d = (pos - hrp.Position).Magnitude
			if d < bestDist then
				bestDist = d
				bestId = id
				bestPos = pos
			end
		end
	end
	if not bestId or not bestPos then
		return false
	end
	if bestDist > reach then
		if not autoEvents.moveNear(bestPos, myToken) then
			return false
		end
	end
	autoEvents.lastSwingAt = os.clock()
	setEventStatus(string.format("Eventos: borboleta (%d)", autoEvents.collected), Color3.fromRGB(162, 224, 188))
	local okSwing, res = pcall(function()
		return bfRem.AskSwing:InvokeServer(bestId)
	end)
	if okSwing and res == "Caught" then
		autoEvents.butterflies[bestId] = nil
		autoEvents.collected += 1
		setEventStatus(string.format("Eventos: ativo (%d)", autoEvents.collected), Color3.fromRGB(162, 224, 188))
	elseif okSwing and res == "Gone" then
		autoEvents.butterflies[bestId] = nil
	end
	return true
end

function autoEvents.disable(isCleanup)
	autoEvents.token += 1
	autoEvents.active = false
	autoEvents.moving = false
	autoEvents.clearConns()
	autoEvents.star = nil
	table.clear(autoEvents.feathers)
	table.clear(autoEvents.scrambleDrops)
	table.clear(autoEvents.butterflies)
	if not isCleanup then
		syncAntiCheatBypass()
		setEventStatus("Eventos: desligado", Color3.fromRGB(175, 190, 208))
	end
end

function autoEvents.enable()
    if missions.current then missions.stop("Missao interrompida por outra automacao") end
    if missions.retiring then gui:SetAttribute("AutoEventsEnabled",false) return end
	if autoEvents.active or cleaned then
		return
	end
	autoEvents.token += 1
	local myToken = autoEvents.token
	autoEvents.active = true
	autoEvents.netClaimTried = false
	autoEvents.clearConns()
	autoEvents.loadMods()
	setEventStatus(string.format("Eventos: ativo (%d)", autoEvents.collected), Color3.fromRGB(162, 224, 188))

	local rems = getGameRemotes()
	if rems then
		local ss = rems.ShootingStar
		if ss then
			if ss.Fall and ss.Fall.OnClientEvent then
				table.insert(autoEvents.conns, ss.Fall.OnClientEvent:Connect(function(payload)
					if autoEvents.active and type(payload) == "table" then
						autoEvents.star = payload
					end
				end))
			end
			if ss.Wander and ss.Wander.OnClientEvent then
				table.insert(autoEvents.conns, ss.Wander.OnClientEvent:Connect(function(id, leg)
					if autoEvents.active and autoEvents.star and autoEvents.star.Id == id and type(leg) == "table" then
						autoEvents.star.Leg = leg
					end
				end))
			end
			if ss.Claimed and ss.Claimed.OnClientEvent then
				table.insert(autoEvents.conns, ss.Claimed.OnClientEvent:Connect(function(id)
					if autoEvents.star and autoEvents.star.Id == id then
						autoEvents.star = nil
						autoEvents.collected += 1
						setEventStatus(string.format("Eventos: estrela (%d)", autoEvents.collected), Color3.fromRGB(162, 224, 188))
					end
				end))
			end
			if ss.Expired and ss.Expired.OnClientEvent then
				table.insert(autoEvents.conns, ss.Expired.OnClientEvent:Connect(function(id)
					if autoEvents.star and autoEvents.star.Id == id then
						autoEvents.star = nil
					end
				end))
			end
			if ss.AskState and ss.AskState.InvokeServer and Workspace:FindFirstChild("ShootingStarClient") then
				task.spawn(function()
					local okS, cur = pcall(function()
						return ss.AskState:InvokeServer()
					end)
					if okS and type(cur) == "table" and autoEvents.active and autoEvents.token == myToken and not autoEvents.star then
						autoEvents.star = cur
					end
				end)
			end
		end

		local tr = rems.TurkeyRampage
		if tr and tr.Drops and tr.Drops.OnClientEvent then
			table.insert(autoEvents.conns, tr.Drops.OnClientEvent:Connect(function(tbl)
				if autoEvents.active and type(tbl) == "table" then
					for k, rec in pairs(tbl) do
						if type(k) == "string" and type(rec) == "table" then
							autoEvents.feathers[k] = rec
						end
					end
				end
			end))
		end

		local sc = rems.Scramble
		if sc then
			if sc.Drops and sc.Drops.OnClientEvent then
				table.insert(autoEvents.conns, sc.Drops.OnClientEvent:Connect(function(drops)
					if autoEvents.active and type(drops) == "table" then
						for _, d in pairs(drops) do
							if type(d) == "table" and d.Id ~= nil then
								if d.OwnerUserId == nil or d.OwnerUserId == localPlayer.UserId then
									autoEvents.scrambleDrops[d.Id] = d
								end
							end
						end
					end
				end))
			end
			if sc.RemoveDrops and sc.RemoveDrops.OnClientEvent then
				table.insert(autoEvents.conns, sc.RemoveDrops.OnClientEvent:Connect(function(ids)
					if type(ids) == "table" then
						for _, id in pairs(ids) do
							autoEvents.scrambleDrops[id] = nil
						end
					end
				end))
			end
		end

		local bf = rems.Butterflies
		if bf then
			if bf.Spawned and bf.Spawned.OnClientEvent then
				table.insert(autoEvents.conns, bf.Spawned.OnClientEvent:Connect(function(flight)
					if autoEvents.active and type(flight) == "table" and flight.Id ~= nil then
						autoEvents.butterflies[flight.Id] = flight
					end
				end))
			end
			if bf.Escaped and bf.Escaped.OnClientEvent then
				table.insert(autoEvents.conns, bf.Escaped.OnClientEvent:Connect(function(flight)
					if autoEvents.active and type(flight) == "table" and flight.Id ~= nil then
						autoEvents.butterflies[flight.Id] = flight
					end
				end))
			end
			if bf.Removed and bf.Removed.OnClientEvent then
				table.insert(autoEvents.conns, bf.Removed.OnClientEvent:Connect(function(id)
					if id ~= nil then
						autoEvents.butterflies[id] = nil
					end
				end))
			end
		end
	end

	task.spawn(function()
		while autoEvents.active and autoEvents.token == myToken and not cleaned do
			local curRems = getGameRemotes()
			autoEvents.collectTurkey(curRems)
			autoEvents.collectScramble(curRems)
			autoEvents.collectFirefly(curRems)

			if curRems and curRems.Butterflies and curRems.Butterflies.AskSwarm and Workspace:FindFirstChild("ButterflyBloomSwarm") then
				local nowClk = os.clock()
				if nowClk - autoEvents.lastSwarmSync >= 12 then
					autoEvents.lastSwarmSync = nowClk
					local okSw, swarmList = pcall(function()
						return curRems.Butterflies.AskSwarm:InvokeServer()
					end)
					if okSw and type(swarmList) == "table" and autoEvents.active and autoEvents.token == myToken then
						for _, fl in pairs(swarmList) do
							if type(fl) == "table" and fl.Id ~= nil then
								autoEvents.butterflies[fl.Id] = fl
							end
						end
					end
				end
			end

			if not autoEvents.stepStar(curRems, myToken) then
				autoEvents.stepButterfly(curRems, myToken)
			end
			if not autoEvents.sleep(0.18, myToken) then
				return
			end
		end
	end)
end

function autoEvents.sync()
	if flag("AutoEventsEnabled") then
		autoEvents.enable()
	else
		autoEvents.disable(false)
	end
end

local autoFish = {
	active = false,
	token = 0,
	caught = 0,
	activeCastId = 0,
	fishingUtil = nil,
	fishingFlags = nil,
	fishingMastery = nil,
	alienLagoon = nil,
	saveMod = nil,
}

local function setFishStatus(txt, col)
	if fishStatusLabel and fishStatusLabel.Parent then
		fishStatusLabel.Text = txt
		fishStatusLabel.TextColor3 = col or Color3.fromRGB(175, 190, 208)
	end
end

function autoFish.loadMods()
	local shared = ReplicatedStorage:FindFirstChild("Shared")
	if shared then
		if not autoFish.fishingUtil then
			local util = shared:FindFirstChild("Util")
			local m = util and util:FindFirstChild("Fishing")
			if m and m:IsA("ModuleScript") then
				local ok, r = pcall(require, m)
				if ok and type(r) == "table" then
					autoFish.fishingUtil = r
				end
			end
		end
		if not autoFish.fishingFlags then
			local fl = shared:FindFirstChild("Flags")
			local m = fl and fl:FindFirstChild("FishingFlags")
			if m and m:IsA("ModuleScript") then
				local ok, r = pcall(require, m)
				if ok and type(r) == "table" then
					autoFish.fishingFlags = r
				end
			end
		end
		if not autoFish.alienLagoon then
			local util = shared:FindFirstChild("Util")
			local m = util and util:FindFirstChild("AlienLagoon")
			if m and m:IsA("ModuleScript") then
				local ok, r = pcall(require, m)
				if ok and type(r) == "table" then
					autoFish.alienLagoon = r
				end
			end
		end
		if not autoFish.saveMod then
			local m = shared:FindFirstChild("Save")
			if m and m:IsA("ModuleScript") then
				local ok, r = pcall(require, m)
				if ok and type(r) == "table" then
					autoFish.saveMod = r
				end
			end
		end
	end
	if not autoFish.fishingMastery then
		local data = ReplicatedStorage:FindFirstChild("Data")
		local m = data and data:FindFirstChild("FishingMastery")
		if m and m:IsA("ModuleScript") then
			local ok, r = pcall(require, m)
			if ok and type(r) == "table" then
				autoFish.fishingMastery = r
			end
		end
	end
end

function autoFish.flagNum(key, fallback)
	local fl = autoFish.fishingFlags
	local entry = fl and fl[key]
	if entry and type(entry.Get) == "function" then
		local ok, v = pcall(function()
			return entry:Get()
		end)
		if ok and type(v) == "number" then
			return v
		end
	end
	return fallback
end

function autoFish.flagBool(key, fallback)
	local fl = autoFish.fishingFlags
	local entry = fl and fl[key]
	if entry and type(entry.Get) == "function" then
		local ok, v = pcall(function()
			return entry:Get()
		end)
		if ok and type(v) == "boolean" then
			return v
		end
	end
	return fallback
end

function autoFish.sleep(sec, myToken)
	local deadline = os.clock() + sec
	while os.clock() < deadline do
		if not autoFish.active or autoFish.token ~= myToken or cleaned then
			return false
		end
		task.wait(math.min(0.05, math.max(0.01, deadline - os.clock())))
	end
	return autoFish.active and autoFish.token == myToken and not cleaned
end

function autoFish.isRod(tool)
	if not tool or not tool:IsA("Tool") then
		return false
	end
	if autoFish.fishingUtil and type(autoFish.fishingUtil.IsRod) == "function" then
		local ok, r = pcall(autoFish.fishingUtil.IsRod, tool)
		if ok then
			return r == true
		end
	end
	return tool:GetAttribute("GhostDogRod") == true
end

function autoFish.equipRod(char, hum)
	for _, child in ipairs(char:GetChildren()) do
		if autoFish.isRod(child) then
			return child
		end
	end
	local bp = localPlayer:FindFirstChildOfClass("Backpack")
	if bp then
		for _, child in ipairs(bp:GetChildren()) do
			if autoFish.isRod(child) then
				pcall(function()
					hum:EquipTool(child)
				end)
				return child
			end
		end
	end
	return nil
end

function autoFish.holdTimeForCharge(charge)
	local chargeSec = autoFish.flagNum("ChargeSeconds", 1.2)
	local clamped = math.clamp(charge, 0.02, 0.999)
	return chargeSec * (clamped ^ (1 / 1.4))
end

function autoFish.findWaterTarget(char, hrp)
	local util = autoFish.fishingUtil
	if not util or type(util.Aim) ~= "function" or type(util.Probe) ~= "function" then
		return nil, nil
	end
	local pMin = autoFish.flagNum("PerfectMin", 0.8)
	local pMax = autoFish.flagNum("PerfectMax", 0.95)
	local midPerfect = (pMin + pMax) * 0.5
	local origin = hrp.Position
	local ignore = { char }

	local function testDir(dir, chargeVal)
		local okAim, aimPos = pcall(util.Aim, origin, dir, chargeVal)
		if not okAim or typeof(aimPos) ~= "Vector3" then
			return nil
		end
		local okPr, probeRes = pcall(util.Probe, aimPos, ignore)
		if okPr and type(probeRes) == "table" and probeRes.Water and typeof(probeRes.Point) == "Vector3" then
			return probeRes.Point
		end
		return nil
	end

	-- 1) direcao atual do personagem / camera no charge perfeito
	local forward = hrp.CFrame.LookVector
	local pt = testDir(forward, midPerfect)
	if pt then
		return pt, midPerfect
	end
	local cam = Workspace.CurrentCamera
	if cam then
		pt = testDir(cam.CFrame.LookVector, midPerfect)
		if pt then
			return pt, midPerfect
		end
	end

	-- 2) busca 360 graus mantendo charge perfeito
	local perfectCharges = { midPerfect, math.min(pMax - 0.015, 0.99), math.max(pMin + 0.015, 0.05) }
	for _, ch in ipairs(perfectCharges) do
		for i = 0, 23 do
			local ang = i * (math.pi * 2 / 24)
			local dir = Vector3.new(math.cos(ang), 0, math.sin(ang))
			pt = testDir(dir, ch)
			if pt then
				return pt, ch
			end
		end
	end

	-- 3) fallback em outras distancias se a agua estiver muito perto ou longe
	for _, ch in ipairs({ 0.25, 0.45, 0.65, 1.0, 0.1 }) do
		for i = 0, 15 do
			local ang = i * (math.pi * 2 / 16)
			local dir = Vector3.new(math.cos(ang), 0, math.sin(ang))
			pt = testDir(dir, ch)
			if pt then
				return pt, ch
			end
		end
	end

	return nil, nil
end

function autoFish.claimReadyMastery(rems)
	local fm = autoFish.fishingMastery
	local sm = autoFish.saveMod
	local fRem = rems and rems.Fishing
	if not (fm and sm and fRem and fRem.AskClaimMastery) then
		return
	end
	local okOpen, isOpen = pcall(fm.IsOpen, Workspace:GetServerTimeNow())
	if not okOpen or not isOpen then
		return
	end
	local okPeek, saveTbl = pcall(sm.Peek)
	local fmSave = okPeek and type(saveTbl) == "table" and saveTbl.FishingMastery or nil
	if type(fmSave) ~= "table" or type(fmSave.Caught) ~= "number" or type(fmSave.ClaimedMilestoneIds) ~= "table" then
		return
	end
	for _, ms in ipairs(fm.Milestones or {}) do
		if type(ms) == "table" and fmSave.Caught >= (ms.Fish or math.huge) and not fmSave.ClaimedMilestoneIds[ms.Id] then
			pcall(function()
				fRem.AskClaimMastery:InvokeServer(ms.Id)
			end)
		end
	end
end

function autoFish.cancelActive()
	if autoFish.activeCastId ~= 0 then
		local id = autoFish.activeCastId
		autoFish.activeCastId = 0
		local rems = getGameRemotes()
		if rems and rems.Fishing and rems.Fishing.Cancel then
			pcall(function()
				rems.Fishing.Cancel:FireServer(id)
			end)
		end
	end
end

function autoFish.disable(isCleanup)
	autoFish.token += 1
	autoFish.active = false
	autoFish.cancelActive()
	if not isCleanup then
		setFishStatus("Pesca: desligado", Color3.fromRGB(175, 190, 208))
	end
end

function autoFish.enable()
    if missions.current then missions.stop("Missao interrompida por outra automacao") end
    if missions.retiring then gui:SetAttribute("AutoFishingEnabled",false) return end
	if autoFish.active or cleaned then
		return
	end
	autoFish.token += 1
	local myToken = autoFish.token
	autoFish.active = true
	autoFish.loadMods()
	setFishStatus(string.format("Pesca: iniciando (%d)", autoFish.caught), Color3.fromRGB(162, 224, 188))

	task.spawn(function()
		while autoFish.active and autoFish.token == myToken and not cleaned do
			if autoSteal.active then
				setFishStatus("Pesca: pausa (steal)", Color3.fromRGB(245, 220, 145))
				if not autoFish.sleep(0.5, myToken) then
					return
				end
				continue
			end

			autoFish.loadMods()
			local rems = getGameRemotes()
			local fRem = rems and rems.Fishing
			if not (fRem and fRem.Hold and fRem.Cast and fRem.Reel) then
				setFishStatus("Pesca: remotes indisponiveis", Color3.fromRGB(230, 145, 130))
				if not autoFish.sleep(2, myToken) then
					return
				end
				continue
			end

			if not autoFish.flagBool("Enabled", true) then
				setFishStatus("Pesca: fechada no servidor", Color3.fromRGB(230, 145, 130))
				if not autoFish.sleep(2, myToken) then
					return
				end
				continue
			end

			local inHallow = localPlayer:GetAttribute("InHalloweenDimension") == true
			local inSewer = localPlayer:GetAttribute("InSewerCave") == true
			if autoFish.flagBool("DimensionOnly", false) and not inHallow and not inSewer then
				setFishStatus("Pesca: va a dimensao", Color3.fromRGB(245, 220, 145))
				if not autoFish.sleep(1.5, myToken) then
					return
				end
				continue
			end

			if not inHallow and not inSewer and autoFish.alienLagoon and autoFish.saveMod then
				local okPk, sv = pcall(autoFish.saveMod.Peek)
				local spdPow = okPk and type(sv) == "table" and sv.SpeedPower or nil
				local okFast, isFast = pcall(autoFish.alienLagoon.FastEnough, spdPow)
				if okFast and isFast == false then
					setFishStatus("Pesca: velocidade baixa", Color3.fromRGB(230, 145, 130))
					if not autoFish.sleep(2, myToken) then
						return
					end
					continue
				end
			end

			local char, hum, hrp = getCharacterParts()
			if not char or not hum or not hrp then
				setFishStatus("Pesca: aguardando boneco", Color3.fromRGB(175, 190, 208))
				if not autoFish.sleep(0.6, myToken) then
					return
				end
				continue
			end

			local rod = autoFish.equipRod(char, hum)
			if not rod then
				setFishStatus("Pesca: sem vara na mochila", Color3.fromRGB(245, 220, 145))
				if not autoFish.sleep(1.5, myToken) then
					return
				end
				continue
			end
			if rod.Parent ~= char then
				if not autoFish.sleep(0.2, myToken) then
					return
				end
				if rod.Parent ~= char then
					continue
				end
			end

			local waterPoint, usedCharge = autoFish.findWaterTarget(char, hrp)
			if not waterPoint or not usedCharge then
				setFishStatus("Pesca: aproxime da agua", Color3.fromRGB(245, 220, 145))
				if not autoFish.sleep(0.65, myToken) then
					return
				end
				continue
			end

			if hum.MoveDirection.Magnitude < 0.05 then
				local lookTarget = Vector3.new(waterPoint.X, hrp.Position.Y, waterPoint.Z)
				if (lookTarget - hrp.Position).Magnitude > 0.5 then
					hrp.CFrame = CFrame.lookAt(hrp.Position, lookTarget)
				end
			end

			local holdSec = autoFish.holdTimeForCharge(usedCharge)
			setFishStatus(string.format("Pesca: carregando (%d)", autoFish.caught), Color3.fromRGB(162, 224, 188))
			pcall(function()
				fRem.Hold:FireServer()
			end)
			if not autoFish.sleep(holdSec, myToken) then
				return
			end

			local okCast, castRes, castErr = pcall(function()
				return fRem.Cast:InvokeServer(holdSec, waterPoint)
			end)
			if not autoFish.active or autoFish.token ~= myToken or cleaned then
				if okCast and type(castRes) == "table" and castRes.Id then
					pcall(function()
						fRem.Cancel:FireServer(castRes.Id)
					end)
				end
				return
			end

			local castCooldown = autoFish.flagNum("CastCooldown", 1)
			if not okCast or type(castRes) ~= "table" or not castRes.Id then
				local reasonTxt = type(castErr) == "string" and castErr ~= "" and castErr or "falhou"
				if #reasonTxt > 20 then
					reasonTxt = reasonTxt:sub(1, 20)
				end
				setFishStatus("Pesca: " .. reasonTxt, Color3.fromRGB(245, 220, 145))
				if not autoFish.sleep(math.max(castCooldown + 0.35, 1), myToken) then
					return
				end
				continue
			end

			autoFish.activeCastId = castRes.Id
			if castRes.Mode == "Hint" or castRes.Mode == "Nothing" then
				autoFish.cancelActive()
				setFishStatus(string.format("Pesca: nada (%d)", autoFish.caught), Color3.fromRGB(175, 190, 208))
				if not autoFish.sleep(castCooldown + 0.15, myToken) then
					return
				end
				continue
			end

			local waitBite = math.max(tonumber(castRes.Wait) or 2, 0.25) + 0.08
			setFishStatus(string.format("Pesca: esperando (%d)", autoFish.caught), Color3.fromRGB(162, 224, 188))
			if not autoFish.sleep(waitBite, myToken) then
				autoFish.cancelActive()
				return
			end

			local reelStart = autoFish.flagNum("ReelStart", 0.3)
			local reelGain = autoFish.flagNum("ReelClickGain", 0.075)
			local reelDrain = autoFish.flagNum("ReelDrainPerSecond", 0.3)
			local reelMin = autoFish.flagNum("ReelMinSeconds", 0.6)
			local maxCps = autoFish.flagNum("ReelMaxClicksPerSecond", 25)
			local targetCps = math.min(maxCps * 0.72, 18)
			local netRate = math.max(targetCps * reelGain - reelDrain, 0.2)
			local reelWait = math.max(reelMin + 0.18, (1.08 - reelStart) / netRate)
			local clicks = math.max(1, math.min(math.ceil(reelWait * targetCps), math.floor(reelWait * maxCps * 0.85)))

			setFishStatus(string.format("Pesca: puxando (%d)", autoFish.caught), Color3.fromRGB(162, 224, 188))
			if not autoFish.sleep(reelWait, myToken) then
				autoFish.cancelActive()
				return
			end

			local castId = autoFish.activeCastId
			autoFish.activeCastId = 0
			local okReel, caught, reward, reason = pcall(function()
				return fRem.Reel:InvokeServer(castId, "Caught", clicks)
			end)
			if not autoFish.active or autoFish.token ~= myToken or cleaned then
				return
			end

			if okReel and caught == true then
				autoFish.caught += 1
				local rName = type(reward) == "table" and tostring(reward.Name or reward.Id or reward.Kind or "ok") or "ok"
				if #rName > 14 then
					rName = rName:sub(1, 14)
				end
				setFishStatus(string.format("Pesca: %d | %s", autoFish.caught, rName), Color3.fromRGB(162, 224, 188))
				autoFish.claimReadyMastery(rems)
			elseif okReel and autoFish.fishingUtil and reason == autoFish.fishingUtil.BackpackFull then
				setFishStatus("Pesca: mochila cheia", Color3.fromRGB(230, 145, 130))
				if not autoFish.sleep(3, myToken) then
					return
				end
				continue
			else
				setFishStatus(string.format("Pesca: escapou (%d)", autoFish.caught), Color3.fromRGB(245, 220, 145))
			end

			if not autoFish.sleep(castCooldown + 0.15, myToken) then
				return
			end
		end
	end)
end

function autoFish.sync()
	if flag("AutoFishingEnabled") then
		autoFish.enable()
	else
		autoFish.disable(false)
	end
end

local hideSkipGrowth = {
	active = false,
	conns = {},
	watchedPrompts = {},
	hiddenPrompts = {},
	hiddenButtons = {},
}

local function isSkipGrowthPrompt(prompt)
	if not prompt or not prompt:IsA("ProximityPrompt") then
		return false
	end
	local act = tostring(prompt.ActionText or ""):lower()
	local obj = tostring(prompt.ObjectText or ""):lower()
	return act:find("skip growth", 1, true) ~= nil
		or obj:find("skip growth", 1, true) ~= nil
		or act:find("pular crescimento", 1, true) ~= nil
		or obj:find("pular crescimento", 1, true) ~= nil
end

function hideSkipGrowth.applyPrompt(prompt)
	if not hideSkipGrowth.active or cleaned or not prompt or not prompt.Parent then
		return
	end
	if isSkipGrowthPrompt(prompt) then
		hideSkipGrowth.hiddenPrompts[prompt] = true
		if prompt.Enabled then
			prompt.Enabled = false
		end
	elseif hideSkipGrowth.hiddenPrompts[prompt] then
		hideSkipGrowth.hiddenPrompts[prompt] = nil
		if not prompt.Enabled then
			prompt.Enabled = true
		end
	end
end

function hideSkipGrowth.watchPrompt(prompt)
	if not hideSkipGrowth.active or cleaned or not prompt or not prompt:IsA("ProximityPrompt") then
		return
	end
	if hideSkipGrowth.watchedPrompts[prompt] then
		hideSkipGrowth.applyPrompt(prompt)
		return
	end
	if prompt:GetAttribute("PlacedEggPrompt") ~= true and not isSkipGrowthPrompt(prompt) then
		return
	end
	hideSkipGrowth.watchedPrompts[prompt] = true
	table.insert(hideSkipGrowth.conns, prompt:GetPropertyChangedSignal("Enabled"):Connect(function()
		if hideSkipGrowth.active and not cleaned and prompt.Enabled and isSkipGrowthPrompt(prompt) then
			hideSkipGrowth.hiddenPrompts[prompt] = true
			prompt.Enabled = false
		end
	end))
	table.insert(hideSkipGrowth.conns, prompt:GetPropertyChangedSignal("ActionText"):Connect(function()
		hideSkipGrowth.applyPrompt(prompt)
	end))
	table.insert(hideSkipGrowth.conns, prompt.AncestryChanged:Connect(function(_, newParent)
		if newParent == nil then
			hideSkipGrowth.watchedPrompts[prompt] = nil
			hideSkipGrowth.hiddenPrompts[prompt] = nil
		end
	end))
	hideSkipGrowth.applyPrompt(prompt)
end

function hideSkipGrowth.hideMenuSkip(item)
	if not hideSkipGrowth.active or cleaned or not item then
		return
	end
	local spacer = item:FindFirstChild("Spacer")
	local skipBtn = spacer and spacer:FindFirstChild("Skip")
	if skipBtn and skipBtn:IsA("GuiObject") then
		if not hideSkipGrowth.hiddenButtons[skipBtn] then
			hideSkipGrowth.hiddenButtons[skipBtn] = true
			table.insert(hideSkipGrowth.conns, skipBtn:GetPropertyChangedSignal("Visible"):Connect(function()
				if hideSkipGrowth.active and not cleaned and skipBtn.Visible then
					skipBtn.Visible = false
				end
			end))
		end
		if skipBtn.Visible then
			skipBtn.Visible = false
		end
	end
end

function hideSkipGrowth.clearConns()
	for _, c in ipairs(hideSkipGrowth.conns) do
		if c and c.Disconnect then
			pcall(function()
				c:Disconnect()
			end)
		end
	end
	table.clear(hideSkipGrowth.conns)
	table.clear(hideSkipGrowth.watchedPrompts)
end

function hideSkipGrowth.disable()
	hideSkipGrowth.active = false
	hideSkipGrowth.clearConns()
	for prompt in pairs(hideSkipGrowth.hiddenPrompts) do
		if typeof(prompt) == "Instance" and prompt.Parent and isSkipGrowthPrompt(prompt) then
			pcall(function()
				prompt.Enabled = true
			end)
		end
	end
	table.clear(hideSkipGrowth.hiddenPrompts)
	for btn in pairs(hideSkipGrowth.hiddenButtons) do
		if typeof(btn) == "Instance" and btn.Parent then
			pcall(function()
				btn.Visible = true
			end)
		end
	end
	table.clear(hideSkipGrowth.hiddenButtons)
end

function hideSkipGrowth.enable()
	if hideSkipGrowth.active or cleaned then
		return
	end
	hideSkipGrowth.active = true
	hideSkipGrowth.clearConns()

	local function inspectPart(inst)
		if not hideSkipGrowth.active or cleaned or not inst then
			return
		end
		if inst:IsA("ProximityPrompt") then
			hideSkipGrowth.watchPrompt(inst)
		elseif inst.Name == "SmartPromptPart" then
			for _, child in ipairs(inst:GetChildren()) do
				if child:IsA("ProximityPrompt") then
					hideSkipGrowth.watchPrompt(child)
				end
			end
			table.insert(hideSkipGrowth.conns, inst.ChildAdded:Connect(function(ch)
				if ch:IsA("ProximityPrompt") then
					hideSkipGrowth.watchPrompt(ch)
				end
			end))
		end
	end

	for _, child in ipairs(Workspace:GetChildren()) do
		inspectPart(child)
	end
	table.insert(hideSkipGrowth.conns, Workspace.ChildAdded:Connect(function(child)
		if child.Name == "SmartPromptPart" then
			inspectPart(child)
			task.defer(inspectPart, child)
		end
	end))

	local ge = playerGui:FindFirstChild("GrowingEggs")
	local geFrame = ge and ge:FindFirstChild("Frame")
	local geScroll = geFrame and geFrame:FindFirstChild("ScrollingFrame")
	if geScroll then
		for _, item in ipairs(geScroll:GetChildren()) do
			hideSkipGrowth.hideMenuSkip(item)
		end
		table.insert(hideSkipGrowth.conns, geScroll.ChildAdded:Connect(function(item)
			hideSkipGrowth.hideMenuSkip(item)
			task.defer(hideSkipGrowth.hideMenuSkip, item)
		end))
	end
end

function hideSkipGrowth.sync()
	if flag("HideSkipGrowthEnabled") then
		hideSkipGrowth.enable()
	else
		hideSkipGrowth.disable()
	end
end

local plantAll = {
	running = false,
	token = 0,
	statusUntil = 0,
	plotStateMod = nil,
	rendererMod = nil,
}

function plantAll.loadMods()
	loadEggModules()
	local client = ReplicatedStorage:FindFirstChild("Client")
	if client and not plantAll.plotStateMod then
		local m = client:FindFirstChild("PlotState")
		if m and m:IsA("ModuleScript") then
			local ok, r = pcall(require, m)
			if ok and type(r) == "table" then
				plantAll.plotStateMod = r
			end
		end
	end
	local shared = ReplicatedStorage:FindFirstChild("Shared")
	local shEggs = shared and shared:FindFirstChild("Eggs")
	if shEggs and not plantAll.rendererMod then
		local m = shEggs:FindFirstChild("PlacedEggRenderer")
		if m and m:IsA("ModuleScript") then
			local ok, r = pcall(require, m)
			if ok and type(r) == "table" then
				plantAll.rendererMod = r
			end
		end
	end
end

function plantAll.getUnplantedList()
	local list = {}
	local saveMod = eggs.saveMod
	if type(saveMod) ~= "table" or type(saveMod.Peek) ~= "function" then
		return list
	end
	local okP, data = pcall(saveMod.Peek)
	if not okP or type(data) ~= "table" or type(data.EggInventory) ~= "table" then
		return list
	end
	local idx = type(data.Index) == "table" and data.Index or nil
	for uid, rec in pairs(data.EggInventory) do
		if type(uid) == "string" and type(rec) == "table" and rec.Placement == nil then
			local cat = tostring(rec.AssetCategory or "")
			local rank = eggs.getMeta(cat)
			local missing = (idx ~= nil and idx[cat] ~= true) and 1 or 0
			local scale = type(rec.AssetScale) == "number" and rec.AssetScale or 1
			table.insert(list, {
				uid = uid,
				cat = cat,
				rank = rank,
				missing = missing,
				scale = scale,
			})
		end
	end
	table.sort(list, function(a, b)
		if a.missing ~= b.missing then
			return a.missing > b.missing
		end
		if a.rank ~= b.rank then
			return a.rank > b.rank
		end
		if a.scale ~= b.scale then
			return a.scale > b.scale
		end
		return a.uid < b.uid
	end)
	return list
end

function plantAll.refreshButton()
	if not plantAllBtn or not plantAllBtn.Parent then
		return
	end
	if plantAll.running then
		return
	end
	local count = #plantAll.getUnplantedList()
	plantAllBtn.Text = string.format("Plantar (%d)", count)
	if count > 0 then
		plantAllBtn.BackgroundColor3 = Color3.fromRGB(34, 62, 58)
		plantAllBtn.TextColor3 = Color3.fromRGB(215, 244, 230)
	else
		plantAllBtn.BackgroundColor3 = Color3.fromRGB(26, 33, 44)
		plantAllBtn.TextColor3 = Color3.fromRGB(145, 158, 174)
	end
	if plantAllLabel and plantAllLabel.Parent and os.clock() >= plantAll.statusUntil then
		plantAllLabel.Text = "Plantar Ovos do Inventario"
		plantAllLabel.TextColor3 = Color3.fromRGB(231, 234, 240)
	end
end

function plantAll.setSummary(txt, col, duration)
	plantAll.statusUntil = os.clock() + (duration or 4)
	if plantAllLabel and plantAllLabel.Parent then
		plantAllLabel.Text = txt
		plantAllLabel.TextColor3 = col or Color3.fromRGB(162, 224, 188)
	end
end

function plantAll.buildSpots(petArea, centerPoint)
	local occupied = {}
	local saveMod = eggs.saveMod
	if type(saveMod) == "table" and type(saveMod.Peek) == "function" then
		local okP, data = pcall(saveMod.Peek)
		if okP and type(data) == "table" and type(data.EggInventory) == "table" then
			for _, rec in pairs(data.EggInventory) do
				local pl = type(rec) == "table" and rec.Placement
				local lcf = type(pl) == "table" and pl.LocalCFrame
				if type(lcf) == "table" and type(lcf[1]) == "number" and type(lcf[2]) == "number" and type(lcf[3]) == "number" then
					local worldP = centerPoint.CFrame:PointToWorldSpace(Vector3.new(lcf[1], lcf[2], lcf[3]))
					local areaP = petArea.CFrame:PointToObjectSpace(worldP)
					table.insert(occupied, { x = areaP.X, z = areaP.Z })
				end
			end
		end
	end

	local halfX = math.max(petArea.Size.X * 0.5 - 4.0, 1)
	local halfZ = math.max(petArea.Size.Z * 0.5 - 4.0, 1)

	local function isClear(x, z, minDist)
		local minSq = minDist * minDist
		for _, pt in ipairs(occupied) do
			local dx = x - pt.x
			local dz = z - pt.z
			if dx * dx + dz * dz < minSq then
				return false
			end
		end
		return true
	end

	local spots = {}
	local passes = {
		{ step = 6.5, clear = 5.0 },
		{ step = 4.2, clear = 3.4 },
		{ step = 2.6, clear = 2.0 },
	}
	for _, pass in ipairs(passes) do
		local z = -halfZ
		while z <= halfZ do
			local x = -halfX
			while x <= halfX do
				if isClear(x, z, pass.clear) then
					table.insert(spots, { x = x, z = z })
					table.insert(occupied, { x = x, z = z })
				end
				x += pass.step
			end
			z += pass.step
		end
		if #spots >= 80 then
			break
		end
	end
	return spots
end

function plantAll.stop(isCleanup)
	plantAll.token += 1
	plantAll.running = false
	if not isCleanup then
		plantAll.refreshButton()
	end
end

function plantAll.start()
    if missions.current then missions.stop("Missao interrompida por outra automacao") end
    if missions.retiring then return end
	if cleaned then
		return
	end
	if plantAll.running then
		plantAll.stop(false)
		plantAll.setSummary("Plantio cancelado", Color3.fromRGB(245, 220, 145), 3)
		return
	end
	plantAll.loadMods()
	local eggState = eggs.eggStateMod
	local plotState = plantAll.plotStateMod
	if type(eggState) ~= "table" or type(eggState.PlantEgg) ~= "function" or type(plotState) ~= "table" or type(plotState.ResolvePlot) ~= "function" then
		plantAll.setSummary("Modulos de plantio indisponiveis", Color3.fromRGB(230, 145, 130), 3.5)
		return
	end
	local okPl, plot = pcall(plotState.ResolvePlot)
	if not okPl or type(plot) ~= "table" or not plot.PetArea or not plot.CenterPoint then
		plantAll.setSummary("Base nao encontrada", Color3.fromRGB(230, 145, 130), 3.5)
		return
	end
	local queue = plantAll.getUnplantedList()
	if #queue == 0 then
		plantAll.setSummary("Nenhum ovo no inventario", Color3.fromRGB(245, 220, 145), 3)
		plantAll.refreshButton()
		return
	end

	plantAll.token += 1
	local myToken = plantAll.token
	plantAll.running = true
	local total = #queue
	local spots = plantAll.buildSpots(plot.PetArea, plot.CenterPoint)
	local spotIdx = 1
	local plantedCount = 0
	local wornAny = false
	local stopReason = nil

	plantAllBtn.BackgroundColor3 = Color3.fromRGB(82, 38, 42)
	plantAllBtn.TextColor3 = Color3.fromRGB(246, 210, 210)
	plantAllBtn.Text = string.format("Parar (0/%d)", total)
	plantAll.setSummary(string.format("Plantando 0/%d...", total), Color3.fromRGB(162, 224, 188), 30)

	task.spawn(function()
		local petArea = plot.PetArea
		local centerPoint = plot.CenterPoint
		local topOffset = petArea.Size.Y * 0.5

		for idx, item in ipairs(queue) do
			if not plantAll.running or plantAll.token ~= myToken or cleaned then
				break
			end
			if spotIdx > #spots then
				stopReason = "sem espaco na base"
				break
			end

			local placedThis = false
			local triedWear = false
			for attempt = 1, 3 do
				if not plantAll.running or plantAll.token ~= myToken or cleaned or spotIdx > #spots then
					break
				end
				local sp = spots[spotIdx]
				spotIdx += 1
				local worldPos = (petArea.CFrame * CFrame.new(sp.x, topOffset, sp.z)).Position
				local localCF = centerPoint.CFrame:ToObjectSpace(CFrame.new(worldPos))
				local okCall, okPlant, errMsg = pcall(eggState.PlantEgg, item.uid, localCF, 0)
				if okCall and okPlant == true then
					placedThis = true
					break
				end
				local lowErr = type(errMsg) == "string" and errMsg:lower() or ""
				if lowErr:find("full", 1, true) or lowErr:find("limit", 1, true) or lowErr:find("max", 1, true) or lowErr:find("cap", 1, true) then
					stopReason = "limite da base atingido"
					break
				end
				if not triedWear and type(eggState.WearEggTool) == "function" then
					triedWear = true
					wornAny = true
					pcall(eggState.WearEggTool, item.uid)
					task.wait(0.08)
					local ok2, okP2, err2 = pcall(eggState.PlantEgg, item.uid, localCF, 0)
					if ok2 and okP2 == true then
						placedThis = true
						break
					end
					local low2 = type(err2) == "string" and err2:lower() or ""
					if low2:find("full", 1, true) or low2:find("limit", 1, true) or low2:find("max", 1, true) or low2:find("cap", 1, true) then
						stopReason = "limite da base atingido"
						break
					end
				end
				if attempt < 3 then
					task.wait(0.05)
				end
			end

			if stopReason then
				break
			end
			if placedThis then
				plantedCount += 1
				if plantAll.rendererMod and type(plantAll.rendererMod.Refresh) == "function" then
					pcall(plantAll.rendererMod.Refresh)
				end
			end
			if plantAll.running and plantAll.token == myToken and not cleaned then
				plantAllBtn.Text = string.format("Parar (%d/%d)", idx, total)
				plantAll.setSummary(string.format("Plantando %d/%d...", plantedCount, total), Color3.fromRGB(162, 224, 188), 30)
				task.wait(0.12)
			end
		end

		if wornAny and type(eggState.DoffEggTool) == "function" then
			pcall(eggState.DoffEggTool)
		end
		if plantAll.rendererMod and type(plantAll.rendererMod.Refresh) == "function" then
			pcall(plantAll.rendererMod.Refresh)
		end
		if plantAll.token == myToken then
			plantAll.running = false
			if stopReason then
				plantAll.setSummary(string.format("Plantados: %d (%s)", plantedCount, stopReason), Color3.fromRGB(245, 220, 145), 4.5)
			else
				plantAll.setSummary(string.format("Plantados: %d/%d", plantedCount, total), Color3.fromRGB(162, 224, 188), 4.0)
			end
			plantAll.refreshButton()
		end
	end)
end

table.insert(connections, plantAllBtn.Activated:Connect(function()
	plantAll.start()
end))

function autoFarm.isAlive(generation)
	return autoFarm.active and autoFarm.generation == generation and flag("AutoFarmEnabled") and not cleaned
end

function autoFarm.sleep(seconds, generation)
	local deadline = os.clock() + seconds
	while os.clock() < deadline do
		if not autoFarm.isAlive(generation) then return false end
		task.wait(math.min(0.05, math.max(0.01, deadline - os.clock())))
	end
	return autoFarm.isAlive(generation)
end

function autoFarm.setStatus(message)
	autoFarm.status = tostring(message)
	if autoFarm.statusLabel and autoFarm.statusLabel.Parent then
		autoFarm.statusLabel.Text = autoFarm.status
	end
	if autoFarm.countLabel and autoFarm.countLabel.Parent then
		autoFarm.countLabel.Text = string.format("Entregues: %d  |  No lote: %d",
			autoFarm.delivered or 0, autoFarm.remaining or 0)
	end
end

function autoFarm.loadModules()
	local modules = autoFarm.modules
	local function obtain(key, parent, name)
		if modules[key] then return end
		local source = parent and parent:FindFirstChild(name)
		if source then
			local ok, value = pcall(require, source)
			if ok and type(value) == "table" then modules[key] = value end
		end
	end
	local client = ReplicatedStorage:FindFirstChild("Client")
	local shared = ReplicatedStorage:FindFirstChild("Shared")
	local data = ReplicatedStorage:FindFirstChild("Data")
	obtain("plot", client, "PlotState")
	obtain("remotes", shared, "Remotes")
	obtain("rarity", data, "Rarity")
	return modules.plot ~= nil and modules.remotes ~= nil and modules.remotes.Treadmill ~= nil
end

function autoFarm.setRarityMenuOpen(value)
    local open = value == true and not cleaned and autoFarm.page.Visible and gui:GetAttribute("FarmSelectionMode") ~= "Value"
    autoFarm.rarityMenu.Visible,autoFarm.rarityDismiss.Visible = open,open
    autoFarm.rarityArrow.Text = open and "^" or "v"
    if open then autoFarm.refreshCatalog() end
end

function autoFarm.refreshSelection()
	local count = 0
	for key, value in pairs(autoFarm.selected) do
		if type(key) == "string" and value == true then count += 1 end
	end
	gui:SetAttribute("FarmRarityCount", count)
    local names = {}
	for _, item in ipairs(autoFarm.options) do
		local selected = autoFarm.selected[item.id] == true
        if selected then table.insert(names,item.name) end
		item.button.Text = (selected and "[x] " or "[ ] ") .. item.name
		item.button.BackgroundColor3 = selected and Color3.fromRGB(48, 86, 82) or Color3.fromRGB(28, 36, 48)
		item.button.BackgroundTransparency = selected and 0.22 or 0.55
		item.button.TextColor3 = selected and Color3.fromRGB(224, 246, 234) or item.color
	end
    if autoFarm.rarityValue then
        local caption = "Selecione raridades"
        if #autoFarm.options > 0 and #names == #autoFarm.options then caption = "Todas"
        elseif count == 1 then caption = names[1] or "1 selecionada"
        elseif count > 1 then caption = string.format("%d selecionadas",count) end
        autoFarm.rarityValue.Text = caption
    end
end

function autoFarm.selectAll(selected)
	table.clear(autoFarm.selected)
	if selected then
		for _, item in ipairs(autoFarm.options) do autoFarm.selected[item.id] = true end
	end
	autoFarm.refreshSelection()
end

function autoFarm.refreshCatalog()
	autoFarm.loadModules()
	local catalog = autoFarm.modules.rarity
	local tiers = catalog and catalog.Rarities
	if type(tiers) ~= "table" then return end
	local sorted, seen = {}, {}
	for key, rarity in pairs(tiers) do
		if type(rarity) == "table" then
			local id = rarity._id or key
			if type(id) == "string" and not seen[id] then
				seen[id] = true
				table.insert(sorted, {id=id, name=rarity.DisplayName or id, rank=rarity.Rank or 0,
					color=typeof(rarity.Color) == "Color3" and readableRarityColor(rarity.Color) or Color3.fromRGB(215,224,236)})
			end
		end
	end
	table.sort(sorted, function(a,b)
		if a.rank ~= b.rank then return a.rank > b.rank end
		return a.id < b.id
	end)
	local existing = {}
	for _, item in ipairs(autoFarm.options) do existing[item.id] = item end
	local options = {}
	for index, item in ipairs(sorted) do
		local entry = existing[item.id]
		if not entry then
			local control = button(autoFarm.rarityScroll, "FarmRarity_" .. item.id, "", 6, 0, 386, 28)
			control.TextSize = 12
            control.ZIndex = 44
			control.TextXAlignment = Enum.TextXAlignment.Left
			control.TextTruncate = Enum.TextTruncate.AtEnd
			corner(control, 6)
			create("UIPadding", {PaddingLeft=UDim.new(0,10),PaddingRight=UDim.new(0,8)}, control)
			entry = {id=item.id, button=control}
			local id = item.id
			table.insert(connections, control.Activated:Connect(function()
				autoFarm.selected[id] = not autoFarm.selected[id] or nil
				autoFarm.refreshSelection()
			end))
		end
		entry.name, entry.rank, entry.color = item.name, item.rank, item.color
		entry.button.Position = UDim2.fromOffset(6, (index-1)*32+5)
		entry.button.Visible = true
		table.insert(options, entry)
	end
	for id, entry in pairs(existing) do
		if not seen[id] then entry.button.Visible = false end
	end
	autoFarm.options = options
	autoFarm.rarityScroll.CanvasSize = UDim2.fromOffset(0, #options*32+10)
	autoFarm.refreshSelection()
end

function autoFarm.matches(record)
	if type(record) ~= "table" or type(record.Uid) ~= "string"
		or (record.State ~= "Slot" and record.State ~= "Dropped")
		or not eggs.isMainCorridorEgg(record) or autoSteal.leftDropped[record.Uid] then return false end
	local directory = eggs.assetsMod and eggs.assetsMod.Directory
	local asset = directory and directory[record.AssetCategory]
	if type(asset) ~= "table" then return false end
	if gui:GetAttribute("FarmSelectionMode") == "Value" then
		local minimum = numAttr("FarmMinIncome",0)
		local income = eggs.getIncome(record)
		return type(income) == "number" and income > minimum and income < math.huge
	end
	local rarity = asset.Rarity
	if type(rarity) ~= "table" then return false end
	return autoFarm.selected[rarity._id or rarity.DisplayName] == true
		or autoFarm.selected[rarity.DisplayName] == true
end

function autoFarm.scanTargets()
	local now, targets = os.clock(), {}
	for uid, deadline in pairs(autoFarm.skipUntil) do
		if deadline <= now then autoFarm.skipUntil[uid] = nil end
	end
	for uid, record in pairs(eggs.byUid) do
		if not autoFarm.skipUntil[uid] and autoFarm.matches(record) then
			local rank = eggs.getMeta(record.AssetCategory)
			table.insert(targets, {uid=uid, rank=rank, x=record.BottomCFrame.Position.X})
		end
	end
	table.sort(targets, function(a,b)
		if a.rank ~= b.rank then return a.rank > b.rank end
		if a.x ~= b.x then return a.x < b.x end
		return a.uid < b.uid
	end)
	local list = {}
	for _, target in ipairs(targets) do table.insert(list, target.uid) end
	return list
end

function autoFarm.bindTraining(generation)
	if not autoFarm.isAlive(generation) then return false end
	if autoFarm.bound then return true end
	if not autoFarm.loadModules() or not autoFarm.isAlive(generation) then return false end
	local treadmill = autoFarm.modules.remotes.Treadmill
	if not treadmill.AssignedBeltShifted then return false end
	local ok, link = pcall(function()
		return treadmill.AssignedBeltShifted.OnClientEvent:Connect(function(id)
			if not autoFarm.isAlive(generation) then return end
			autoFarm.beltId = type(id) == "string" and id or nil
			autoFarm.assumedBelt = nil
		end)
	end)
	if not ok then return false end
	if not autoFarm.isAlive(generation) then
		pcall(function() link:Disconnect() end)
		return false
	end
	table.insert(autoFarm.links, link)
	autoFarm.bound = true
	autoFarm.beltId = nil
	local okTags, tagged = pcall(function() return CollectionService:GetTagged("ActiveTreadmill") end)
	if okTags then
		for _, model in ipairs(tagged) do
			local id = model:GetAttribute("ActiveTreadmillId")
			if model.Parent and type(id) == "string" then
				autoFarm.beltId, autoFarm.assumedBelt = id, model
				break
			end
		end
	end
	return true
end

function autoFarm.isTraining()
	local assumed = autoFarm.assumedBelt
	if assumed and (not assumed.Parent or assumed:GetAttribute("ActiveTreadmillId") ~= autoFarm.beltId) then
		autoFarm.beltId, autoFarm.assumedBelt = nil, nil
	end
	return autoFarm.beltId ~= nil
end

function autoFarm.invoke(remote, generation)
	if not autoFarm.isAlive(generation) then return false, "cancelado" end
	if not remote then return false, "acao da esteira indisponivel" end
	if autoFarm.pending and not autoFarm.pending.done then return false, "aguardando servidor" end
	local pending = {done=false}
	autoFarm.pending = pending
	task.spawn(function()
		if not autoFarm.isAlive(generation) then
			pending.result,pending.done = {true,false,"cancelado"},true
			return
		end
		pending.result = table.pack(pcall(function() return remote:InvokeServer() end))
		pending.done = true
	end)
	local deadline = os.clock()+4
	while autoFarm.isAlive(generation) and not pending.done and os.clock()<deadline do task.wait(0.05) end
	if not autoFarm.isAlive(generation) then return false, "cancelado" end
	if not pending.done then return false, "aguardando servidor" end
	if autoFarm.pending == pending then autoFarm.pending = nil end
	if not pending.result[1] then return false, tostring(pending.result[2]) end
	return pending.result[2] == true, pending.result[3]
end

function autoFarm.leaveTraining(generation)
	if not autoFarm.isAlive(generation) then return false end
	if not autoFarm.isTraining() then return true end
	autoFarm.setStatus("Saindo da esteira")
	local accepted = autoFarm.invoke(autoFarm.modules.remotes.Treadmill.AskDoff, generation)
	if not accepted then return false end
	local deadline = os.clock()+1.5
	while autoFarm.isAlive(generation) and autoFarm.isTraining() and os.clock()<deadline do
		autoFarm.sleep(0.05,generation)
	end
	if not autoFarm.isAlive(generation) or autoFarm.isTraining() then return false end
	autoFarm.ownsTraining = false
	return true
end

function autoFarm.resolveHome()
	local plot = autoFarm.modules.plot
	if not plot or type(plot.ResolveLocalSlot) ~= "function" then return nil end
	local ok, slot = pcall(plot.ResolveLocalSlot)
	if not ok or slot == nil then return nil end
	local plots = Workspace:FindFirstChild("Plots")
	local ownPlot = plots and plots:FindFirstChild(tostring(slot))
	local bottom = ownPlot and ownPlot:FindFirstChild("TreadmillBottom")
	if not bottom or not bottom:IsA("BasePart") then return nil end
	local _, hum, root = getCharacterParts()
	if not hum or not root then return nil end
	local height = math.clamp(bottom.Size.Y*0.5 + hum.HipHeight + root.Size.Y*0.5, 3.25, 6)
	return bottom.CFrame * CFrame.new(0,height,0)
end

function autoFarm.releaseMovement(generation)
	if autoFarm.movingGeneration ~= generation then return end
	autoFarm.moving,autoFarm.movingGeneration = false,nil
	if autoFarm.validationLocked then
		autoFarm.validationLocked = false
		pcall(setAcValidationLock,false)
	end
	if syncAntiCheatBypass then pcall(syncAntiCheatBypass) end
end

function autoFarm.moveHome(destination,generation)
	if not autoFarm.isAlive(generation) then return false end
	local _, hum, root = getCharacterParts()
	if not hum or not root then return false end
	autoFarm.moving,autoFarm.movingGeneration,autoFarm.validationLocked = true,generation,true
	local moved, problem = pcall(function()
		setAcValidationLock(true)
		if root.Anchored then root.Anchored = false end
		hum.PlatformStand, hum.Sit = false, false
		hum:Move(Vector3.zero,false)
		root.AssemblyLinearVelocity, root.AssemblyAngularVelocity = Vector3.zero,Vector3.zero
		root.CFrame = destination
	end)
	if not moved then
		autoFarm.lastError = tostring(problem)
		autoFarm.releaseMovement(generation)
	end
	return moved and autoFarm.isAlive(generation)
end

function autoFarm.enterTraining(generation)
	if not autoFarm.isAlive(generation) then return false end
	if autoFarm.isTraining() then
		autoFarm.ownsTraining = true
		autoFarm.setStatus(os.clock()<autoFarm.blockedUntil and "Mochila cheia; treinando na esteira" or "Treinando na esteira")
		return true
	end
	local state = autoSteal.safeReadCarry(eggs.eggStateMod)
	if not state or state.IsCarrying then return false end
	local destination = autoFarm.resolveHome()
	if not destination then autoFarm.setStatus("Aguardando a esteira da sua base") return false end
	autoFarm.setStatus("Voltando para a esteira")
	if not autoFarm.moveHome(destination,generation) then return false end
	local ok, trained, reason = xpcall(function()
		-- Allow the game's normal raycast entry before requesting it ourselves.
		local deadline = os.clock()+1.5
		while autoFarm.isAlive(generation) and not autoFarm.isTraining() and os.clock()<deadline do
			autoFarm.sleep(0.10,generation)
		end
		if not autoFarm.isAlive(generation) then return false,"cancelado" end
		if not autoFarm.isTraining() then
			local accepted, detail = autoFarm.invoke(autoFarm.modules.remotes.Treadmill.AskWearStill,generation)
			if not accepted then return false,detail or "aguardando liberacao" end
			deadline = os.clock()+2
			while autoFarm.isAlive(generation) and not autoFarm.isTraining() and os.clock()<deadline do
				autoFarm.sleep(0.05,generation)
			end
		end
		if not autoFarm.isAlive(generation) then return false,"cancelado" end
		if not autoFarm.isTraining() then return false,"aguardando confirmacao" end
		return true
	end,tostring)
	autoFarm.releaseMovement(generation)
	if not ok then error(trained,0) end
	if not trained then
		if autoFarm.isAlive(generation) then autoFarm.setStatus("Esteira: " .. tostring(reason)) end
		return false
	end
	if not autoFarm.isAlive(generation) then return false end
	autoFarm.ownsTraining = true
	autoFarm.setStatus("Treinando na esteira")
	return true
end

function autoFarm.collect(uid,generation)
	if not autoFarm.isAlive(generation) then return false,"cancelado" end
	if autoSteal.active or autoSteal.manualUid then return false,"ocupado" end
	local startedAt = os.clock()
	local ok, started, reason = pcall(autoSteal.requestTest, uid, generation)
	if not ok or not started then return false, tostring(ok and reason or started) end
	if not autoFarm.isAlive(generation) then
		local run = autoSteal.testRun
		if run and run.ownerFarmGeneration == generation then autoSteal.stop(true) end
		return false,"cancelado"
	end
	local ownedToken = autoSteal.token
	autoFarm.ownedStealToken, autoFarm.currentUid = ownedToken,uid
	local function releaseOwnership()
		if autoFarm.ownedStealToken == ownedToken and autoFarm.currentUid == uid then
			autoFarm.ownedStealToken,autoFarm.currentUid = nil,nil
		end
	end
	local deadline, missingSince = os.clock()+30,nil
	while autoFarm.isAlive(generation) do
		local outcome = autoSteal.lastTestResult
		if outcome and outcome.uid == uid and outcome.at >= startedAt then
			releaseOwnership()
			if outcome.success then return true end
			return false,outcome.cancelled and "cancelado" or outcome.message
		end
		if autoSteal.token ~= ownedToken or not autoSteal.active then break end
		local run = autoSteal.testRun
		autoFarm.setStatus("Coletando ovo: " .. tostring(run and run.stage or "aguardando"))
		if run and run.stage == "mochila cheia" then reason="mochila cheia" break end
		local state = autoSteal.safeReadCarry(eggs.eggStateMod)
		local live = autoSteal.readTestEgg(eggs.eggStateMod,uid)
		local _, hum = getCharacterParts()
		local unavailable = hum ~= nil and state ~= nil and not state.IsCarrying
			and (not live or (live.State ~= "Slot" and live.State ~= "Dropped"))
		if unavailable then missingSince=missingSince or os.clock() else missingSince=nil end
		if missingSince and os.clock()-missingSince>=3 then reason="ovo indisponivel" break end
		if os.clock()>=deadline then reason="nova tentativa depois" break end
		if not autoFarm.sleep(0.1,generation) then break end
	end
	if autoSteal.token == ownedToken and autoSteal.manualUid == uid then autoSteal.stop(true) end
	releaseOwnership()
	return false, autoFarm.isAlive(generation) and (reason or "coleta interrompida") or "cancelado"
end

function autoFarm.stop(message)
	local running = autoFarm.active or autoFarm.moving or autoFarm.ownedStealToken ~= nil or autoFarm.bound
	if not running then
		if message then autoFarm.setStatus(message) end
		return
	end
	local previousGeneration = autoFarm.generation
	autoFarm.active = false
	autoFarm.generation += 1
	local ownedToken,uid = autoFarm.ownedStealToken,autoFarm.currentUid
	autoFarm.ownedStealToken,autoFarm.currentUid = nil,nil
	local run = autoSteal.testRun
	if (ownedToken and autoSteal.token == ownedToken and autoSteal.manualUid == uid)
		or (run and run.ownerFarmGeneration == previousGeneration) then autoSteal.stop(true) end
	local exit = autoFarm.ownsTraining and autoFarm.beltId ~= nil
	local remote = autoFarm.modules.remotes and autoFarm.modules.remotes.Treadmill
	remote = remote and remote.AskDoff
	for _, link in ipairs(autoFarm.links) do pcall(function() link:Disconnect() end) end
	table.clear(autoFarm.links)
	autoFarm.bound,autoFarm.beltId,autoFarm.assumedBelt,autoFarm.ownsTraining = false,nil,nil,false
	autoFarm.remaining = 0
	autoFarm.releaseMovement(previousGeneration)
	if syncAntiCheatBypass then pcall(syncAntiCheatBypass) end
	autoFarm.setStatus(message or "Farm desativado")
	if exit and remote then
		local stoppedGeneration = autoFarm.generation
		task.spawn(function()
			if not autoFarm.active and autoFarm.generation == stoppedGeneration then
				pcall(function() remote:InvokeServer() end)
			end
		end)
	end
end

function autoFarm.disable(message)
	autoFarm.stop(message)
	if gui.Parent and gui:GetAttribute("AutoFarmEnabled") == true then gui:SetAttribute("AutoFarmEnabled",false) end
end

function autoFarm.start()
    if missions.current then missions.stop("Missao interrompida por outra automacao") end
    if missions.retiring then gui:SetAttribute("AutoFarmEnabled",false) return end
	if autoFarm.active or cleaned then return end
	for _, attribute in ipairs({"AutoStealEnabled","AutoEventsEnabled","AutoFishingEnabled","SpeedEnabled"}) do
		if flag(attribute) then gui:SetAttribute(attribute,false) end
	end
	if autoSteal.active or autoSteal.manualUid then autoSteal.stop(true) end
	autoFarm.generation += 1
	local generation = autoFarm.generation
	autoFarm.active,autoFarm.moving = true,false
	autoFarm.delivered,autoFarm.remaining,autoFarm.blockedUntil = 0,0,0
	autoFarm.lastError = nil
	table.clear(autoFarm.skipUntil)
	autoFarm.setStatus("Iniciando Farm")
	task.spawn(function()
		local ok, problem = xpcall(function()
			while autoFarm.isAlive(generation) do
				if not eggs.eggStateMod or not eggs.assetsMod then loadEggModules() end
				if not autoFarm.bindTraining(generation) or not eggs.eggStateMod then
					autoFarm.setStatus("Aguardando os sistemas do jogo")
					autoFarm.sleep(1,generation)
					continue
				end
				local _, hum = getCharacterParts()
				if not hum then autoFarm.setStatus("Aguardando personagem") autoFarm.sleep(0.4,generation) continue end
				local state = autoSteal.safeReadCarry(eggs.eggStateMod)
				if not state then autoFarm.setStatus("Aguardando estado dos ovos") autoFarm.sleep(0.4,generation) continue end
                if state.IsCarrying and type(state.Uid) ~= "string" then
                    autoFarm.setStatus("Aguardando identificacao do ovo")
                    autoFarm.sleep(0.3,generation)
                    continue
                end
				local batch = state.IsCarrying and {state.Uid}
					or (os.clock()>=autoFarm.blockedUntil and autoFarm.scanTargets() or {})
				if #batch>0 then
					if not autoFarm.leaveTraining(generation) then
						autoFarm.setStatus("Aguardando saida da esteira")
						autoFarm.sleep(1,generation)
						continue
					end
					autoFarm.remaining = #batch
					for _, uid in ipairs(batch) do
						if not autoFarm.isAlive(generation) then break end
						local live = autoSteal.readTestEgg(eggs.eggStateMod,uid)
						local carried = autoSteal.safeReadCarry(eggs.eggStateMod)
						if (carried and carried.IsCarrying and carried.Uid == uid) or autoFarm.matches(live) then
							local delivered, reason = autoFarm.collect(uid,generation)
							if not autoFarm.isAlive(generation) then break end
							if delivered then
								autoFarm.delivered += 1
								autoFarm.skipUntil[uid] = os.clock()+2
							elseif reason == "cancelado" then
								autoFarm.disable("Farm cancelado")
								return
							else
								autoFarm.skipUntil[uid] = os.clock()+8
								if reason == "mochila cheia" then
									autoFarm.blockedUntil = os.clock()+10
									break
								end
							end
						end
						autoFarm.remaining = math.max(0,autoFarm.remaining-1)
					end
					autoFarm.remaining = 0
					if not autoFarm.isAlive(generation) then break end
				end
				autoFarm.enterTraining(generation)
				autoFarm.sleep(0.5,generation)
			end
		end,function(err)
			return debug and type(debug.traceback)=="function" and debug.traceback(tostring(err),2) or tostring(err)
		end)
		if autoFarm.generation ~= generation then return end
		if not ok then
			autoFarm.lastError = tostring(problem)
			autoFarm.disable("Farm: erro; ative novamente")
		else
			autoFarm.disable("Farm desativado")
		end
	end)
end


function missions.requireModule(path)
    if missions.modules[path] then return missions.modules[path] end
    local instance = ReplicatedStorage
    for name in path:gmatch("[^.]+") do
        instance = instance and instance:FindFirstChild(name)
    end
    if not instance or not instance:IsA("ModuleScript") then return nil end
    local ok, result = pcall(require,instance)
    if ok and type(result) == "table" then
        missions.modules[path] = result
        return result
    end
    return nil
end

function missions.profile()
    local save = eggs.saveMod
    if save and type(save.Peek) == "function" then
        local ok, result = pcall(save.Peek)
        if ok and type(result) == "table" then return result end
    end
    return nil
end

function missions.isAlive(context)
    return context ~= nil and missions.current == context
        and missions.generation == context.generation and not context.cancelled and not cleaned
end

function missions.sleep(context,seconds)
    local deadline = os.clock()+seconds
    while missions.isAlive(context) and os.clock() < deadline do
        task.wait(math.min(0.1,deadline-os.clock()))
    end
    return missions.isAlive(context)
end

function missions.setStatus(context,message)
    if not missions.isAlive(context) then return end
    context.status = message
    missions.rows[context.id].status.Text = message
end

function missions.flagValue(module,key,fallback)
    local value = module and module[key]
    if type(value) == "table" and type(value.Get) == "function" then
        local ok, result = pcall(value.Get,value)
        if ok then return result end
    end
    return fallback
end

function missions.completed(id,profile)
    if not profile then return false end
    if id == "bounty" then return false end
    if id == "lab" then return profile.AbandonedLaboratory and profile.AbandonedLaboratory.Corebreaker == true end
    if id == "echo" then return profile.GhostDogQuest and profile.GhostDogQuest.Ticket == true end
    if id == "wisp" then return profile.WispCompanion and profile.WispCompanion.Unlocked == true end
    local config = missions.modules["Data.OnboardingQuestline"]
    local state = profile[config and config.ProfileKey or "OnboardingQuestline"]
    return state and state.RewardGranted == true
end

function missions.availability(id,profile)
    if not missions.loaded or not profile then return false,"Aguardando os sistemas do jogo" end
    if missions.completed(id,profile) then return false,"Missao concluida" end
    if id == "bounty" then
        local event = missions.modules["Shared.BountyHunt.Event"]
        local storm = missions.modules["Shared.BountyHunt.Storm"]
        if not event or not storm or not event.HuntOn() or not event.BunkerOn() then
            return false,"Cacadas indisponiveis neste servidor"
        end
        if not storm.FastEnough(tonumber(profile.SpeedPower) or 0) then
            return false,"Speed insuficiente para iniciar cacadas"
        end
    elseif id == "lab" then
        local config = missions.modules["Data.AbandonedLaboratory"]
        if not config or not config.Live() then return false,"Laboratorio indisponivel neste servidor" end
    elseif id == "echo" then
        local flags = missions.modules["Shared.Flags.HalloweenDimensionFlags"]
        local questFlags = missions.modules["Shared.Flags.GhostDogQuestFlags"]
        local dimension = missions.modules["Shared.Util.HalloweenDimension"]
        local inside = dimension and localPlayer:GetAttribute(dimension.PlayerAttributes.Inside) == true
        if not missions.flagValue(questFlags,"Enabled",false)
            or (not inside and not missions.flagValue(flags,"ContentEnabled",false)) then
            return false,"Evento do cachorro desativado neste servidor"
        end
        local eligibility = missions.modules["Shared.Util.HalloweenDimensionEligibility"]
        if not eligibility or not eligibility.IsEligible(tonumber(profile.SpeedPower) or 0) then
            return false,"Speed insuficiente para o evento do cachorro"
        end
        if not (profile.GuardTutorialProgress and profile.GuardTutorialProgress.Completed) then
            return false,"Conclua o tutorial do guarda primeiro"
        end
    elseif id == "wisp" then
        local config = missions.modules["Data.WispQuests"]
        if not config then return false,"Wisp indisponivel neste servidor" end
        local state = profile.WispCompanion or {}
        if not state.Accepted and (tonumber(profile.SpeedPower) or 0) < config.RequiredSpeedPower then
            return false,"Requer 50 bilhoes de speed"
        end
        local world = Workspace:FindFirstChild("World")
        local build = world and world:FindFirstChild("Build")
        if not build or build:GetAttribute("EnchantedForestZoneRevealed") ~= true then
            return false,"Floresta encantada ainda bloqueada"
        end
    elseif id == "dragon" then
        local config = missions.modules["Data.OnboardingQuestline"]
        if not config or (type(config.IsFeatureEnabled) == "function" and not config.IsFeatureEnabled()) then
            return false,"Missao do dragao indisponivel neste servidor"
        end
    end
    return true,"Pronta para iniciar"
end

function missions.refresh(now,force)
    if not force and now < missions.nextRefresh then return end
    missions.nextRefresh = now+0.4
    local profile = missions.profile()
    for _, definition in ipairs(missions.definitions) do
        local row = missions.rows[definition.id]
        local ready, reason = missions.availability(definition.id,profile)
        local active = missions.current and missions.current.id == definition.id
        local complete = missions.completed(definition.id,profile)
        row.control.Text = active and "Parar" or (complete and "Concluida" or (ready and "Iniciar" or "Indisponivel"))
        row.control.Active = active or (ready and missions.current == nil and missions.retiring == nil)
        row.control.AutoButtonColor = row.control.Active
        row.control.BackgroundColor3 = active and Color3.fromRGB(82,38,42) or Color3.fromRGB(24,40,52)
        row.control.TextColor3 = row.control.Active and Color3.fromRGB(227,236,244) or Color3.fromRGB(120,136,151)
        if active then
            row.status.Text = missions.current.status or "Iniciando missao"
        elseif complete then
            row.status.Text = "Missao concluida"
        elseif not ready then
            row.status.Text = reason
        elseif missions.retiring then
            row.status.Text = "Finalizando a acao anterior"
        else
            row.status.Text = row.lastStatus or reason
        end
        row.status.TextColor3 = complete and Color3.fromRGB(162,224,188) or Color3.fromRGB(175,190,208)
    end
end

function missions.releaseFusion(context)
    local remotes = missions.modules["Shared.Remotes"]
    local fuse = remotes and remotes.Fusery
    if not fuse then return end
    local profile = missions.profile()
    if not profile or profile.FusionLocked or profile.FusionEggReward ~= false then return end
    for uid in pairs(context.loadedPets) do
        profile = missions.profile()
        if not profile or profile.FusionLocked or profile.FusionEggReward ~= false then break end
        if table.find(profile.FusionSlots or {},uid) then
            context.pendingCalls += 1
            pcall(function() fuse.EjectPet:InvokeServer(uid) end)
            context.pendingCalls -= 1
        end
    end
    table.clear(context.loadedPets)
end

function missions.releaseMovement(context)
    if not context.validationLocked then return end
    context.validationLocked = false
    missions.moving = false
    if not autoSteal.lockedAc and not autoFarm.validationLocked then pcall(setAcValidationLock,false) end
    if syncAntiCheatBypass then pcall(syncAntiCheatBypass) end
end

function missions.stop(message)
    local context = missions.current
    if not context then return end
    context.cancelled = true
    if context.id == "bounty" and missions.bountyCleanup then missions.bountyCleanup(context) end
    missions.current = nil
    missions.generation += 1
    missions.rows[context.id].lastStatus = message or "Missao interrompida"
    if context.steering then context.steering() context.steering = nil end
    if context.ownsMovement then
        local _, humanoid, root = getCharacterParts()
        if humanoid and root then
            humanoid:Move(Vector3.zero,false)
            humanoid:MoveTo(root.Position)
        end
    end
    missions.releaseMovement(context)
    missions.moving = false
    local run = autoSteal.testRun
    if run and run.ownerMissionGeneration == context.generation then autoSteal.stop(true) end
    if context.pendingCalls == 0 and not context.castRunning and next(context.loadedPets) == nil then
        if not cleaned then missions.refresh(os.clock(),true) end
        return
    end
    missions.retiring = context
    task.spawn(function()
        local abortedSlot
        while context.pendingCalls > 0 or context.castRunning do
            if context.castRunning then
                local config = missions.modules["Data.GhostDogQuest"]
                local slot = config and localPlayer:GetAttribute(config.ChaseAttribute)
                local remotes = missions.modules["Shared.Remotes"]
                if slot ~= nil and slot ~= abortedSlot and remotes and remotes.GhostDogQuest then
                    abortedSlot = slot
                    pcall(function() remotes.GhostDogQuest.Abort:InvokeServer() end)
                end
            end
            task.wait(0.1)
        end
        missions.releaseFusion(context)
        if missions.retiring == context then missions.retiring = nil end
        if not cleaned then missions.refresh(os.clock(),true) end
    end)
    if not cleaned then missions.refresh(os.clock(),true) end
end

function missions.call(context,callback,...)
    if not missions.isAlive(context) then return false end
    local arguments = table.pack(...)
    local result
    context.pendingCalls += 1
    task.spawn(function()
        result = table.pack(pcall(callback,table.unpack(arguments,1,arguments.n)))
        context.pendingCalls -= 1
    end)
    local deadline = os.clock()+12
    while missions.isAlive(context) and not result and os.clock() < deadline do task.wait(0.05) end
    if not missions.isAlive(context) then return false end
    if not result then
        missions.stop("Servidor demorou para responder. Tente novamente.")
        return false
    end
    if not result[1] then
        context.lastError = tostring(result[2])
        context.failures += 1
        missions.setStatus(context,"Falha na acao. Tentando novamente.")
        return false
    end
    return table.unpack(result,2,result.n)
end

function missions.invoke(context,remote,...)
    if not remote then
        missions.setStatus(context,"Aguardando os sistemas do jogo")
        return false
    end
    local arguments = table.pack(...)
    local result, reason, value = missions.call(context,function()
        return remote:InvokeServer(table.unpack(arguments,1,arguments.n))
    end)
    if not missions.isAlive(context) then return false end
    if result == false or result == nil then
        context.failures += 1
        context.lastError = tostring(reason)
        missions.setStatus(context,"Servidor recusou a etapa. Tentando novamente.")
    else
        context.failures = 0
    end
    missions.sleep(context,0.4)
    return result,reason,value
end

function missions.near(a,b,radius)
    local difference = a-b
    return Vector3.new(difference.X,0,difference.Z).Magnitude <= radius and math.abs(difference.Y) < 14
end

function missions.go(context,destination,radius)
    if not missions.isAlive(context) or typeof(destination) ~= "Vector3" then return false end
    local character, humanoid, root = getCharacterParts()
    if not root or not humanoid then missions.setStatus(context,"Aguardando personagem") return false end
    radius = radius or 6
    if context.id == "bounty" and missions.bountyDangerous
        and (not missions.bountyDodgeMoveValid(context) or missions.bountyDangerous(context,destination)) then return false end
    if missions.near(root.Position,destination,radius) then return true end
    context.ownsMovement, missions.moving = true,true
    context.validationLocked = true
    for _=1,3 do
        if not missions.isAlive(context) or localPlayer.Character ~= character or not root.Parent or humanoid.Health <= 0 then return false end
        if context.id == "bounty" and missions.bountyDangerous
        and (not missions.bountyDodgeMoveValid(context) or missions.bountyDangerous(context,destination)) then return false end
        local moved, problem = pcall(function()
            setAcValidationLock(true)
            if syncAntiCheatBypass then syncAntiCheatBypass() end
            root.Anchored = false
            humanoid.PlatformStand,humanoid.Sit = false,false
            humanoid:Move(Vector3.zero,false)
            root.AssemblyLinearVelocity,root.AssemblyAngularVelocity = Vector3.zero,Vector3.zero
            root.CFrame = CFrame.new(destination+Vector3.new(0,3.2,0))
        end)
        if not moved then context.lastError = tostring(problem) return false end
        if not missions.sleep(context,0.4) then return false end
        if context.id == "bounty" and missions.bountyDangerous
        and (not missions.bountyDodgeMoveValid(context) or missions.bountyDangerous(context,destination)) then return false end
        if localPlayer.Character ~= character or not root.Parent then return false end
        if missions.near(root.Position,destination,radius) then return true end
        missions.setStatus(context,"Repetindo teleporte apos correcao de posicao")
    end
    return false
end

function missions.position(instance)
    if not instance then return nil end
    if instance:IsA("Attachment") then return instance.WorldPosition end
    if instance:IsA("BasePart") then return instance.Position end
    if instance:IsA("Model") then return instance:GetPivot().Position end
    return nil
end

function missions.prompt(context,prompt)
    if not prompt or not prompt.Enabled or prompt.MaxActivationDistance <= 0 then return false end
    local position = missions.position(prompt.Parent)
    if not position or not missions.go(context,position,math.max(1,math.min(prompt.MaxActivationDistance-1,6))) then return false end
    if not missions.sleep(context,0.35) or not prompt.Parent or not prompt.Enabled then return false end
    if type(fireproximityprompt) == "function" then
        local ok = pcall(fireproximityprompt,prompt,prompt.HoldDuration)
        return ok and missions.sleep(context,prompt.HoldDuration+0.3)
    end
    prompt:InputHoldBegin()
    local alive = missions.sleep(context,prompt.HoldDuration+0.1)
    prompt:InputHoldEnd()
    return alive
end

function missions.labStep(context,profile)
    local config = missions.modules["Data.AbandonedLaboratory"]
    local remotes = missions.modules["Shared.Remotes"]
    local lab = Workspace.World.Build:FindFirstChild("AbandonedLaboratory")
    if not lab then missions.setStatus(context,"Aguardando o mapa da missao") return end
    local state = profile.AbandonedLaboratory or {}
    if localPlayer:GetAttribute(config.InsideAttribute) ~= true then
        missions.setStatus(context,"Entrando no laboratorio")
        local entry = lab:FindFirstChild("TeleportFrom")
        missions.prompt(context,entry and entry:FindFirstChildWhichIsA("ProximityPrompt",true))
        return
    end
    local quest = lab:FindFirstChild("Quest")
    if not quest then return end
    local remote = remotes and remotes.AbandonedLaboratory and remotes.AbandonedLaboratory.Ask
    if not state.CoreTaken then
        missions.setStatus(context,"Investigando o robo")
        if missions.go(context,missions.position(quest:FindFirstChild("Robot")),7) then
            missions.invoke(context,remote,"Robot")
        end
    elseif not state.CodeCracked then
        missions.setStatus(context,"Resolvendo o codigo do computador")
        local code = config.ServerCode()
        if type(code) ~= "string" or #code ~= config.CodeLength then
            missions.setStatus(context,"Aguardando o codigo do laboratorio")
            return
        end
        if missions.go(context,missions.position(quest:FindFirstChild("Computer")),7) then
            missions.invoke(context,remote,"Code",code)
        end
    elseif not state.RecordingWatched then
        missions.setStatus(context,"Assistindo a gravacao do laboratorio")
        local tape = missions.requireModule("Controllers.Game.AbandonedLaboratoryController.Tape")
        local nativeGui = playerGui:FindFirstChild("AbandonedLaboratoryUI")
        if not tape or not nativeGui or tape.IsPlaying() or context.tapePending then return end
        if not missions.go(context,missions.position(quest:FindFirstChild("Computer")),7) then return end
        if not missions.invoke(context,remote,"Replay") then return end
        context.tapePending = true
        tape.Play(nativeGui,function()
            if missions.isAlive(context) then missions.invoke(context,remote,"Recording") end
            context.tapePending = false
        end)
    elseif not state.ShelfOpened then
        missions.setStatus(context,"Abrindo a passagem da estante")
        if missions.go(context,missions.position(quest:FindFirstChild("Bookshelf")),8) then
            if missions.invoke(context,remote,"Shelf") then missions.sleep(context,config.ShelfSlideSeconds or 2) end
        end
    else
        missions.setStatus(context,"Pegando a Cryo Drill")
        local compartment = quest:FindFirstChild("Compartment")
        local pedestal = compartment and compartment:FindFirstChild("Pedestal")
        if missions.go(context,missions.position(pedestal),6) then missions.invoke(context,remote,"Drill") end
    end
end

function missions.chooseEgg(context,match)
    local chosen, closest
    local _, _, root = getCharacterParts()
    if not root then return nil end
    for uid, record in pairs(eggs.byUid) do
        if (record.State == "Slot" or record.State == "Dropped") and eggs.isMainCorridorEgg(record)
            and not autoSteal.leftDropped[uid] and (context.skipEggs[uid] or 0) <= os.clock() then
            local asset = eggs.assetsMod and eggs.assetsMod.Directory[record.AssetCategory]
            local rarity = asset and asset.Rarity
            local matches = (not match.AreaId or record.AreaId == match.AreaId)
                and (not match.Rarity or (rarity and (rarity._id == match.Rarity or rarity.DisplayName == match.Rarity)))
                and (not match.AssetCategory or record.AssetCategory == match.AssetCategory)
            local position = record.BottomCFrame and record.BottomCFrame.Position
            local distance = position and (position-root.Position).Magnitude or math.huge
            if matches and (not closest or distance < closest) then chosen,closest = uid,distance end
        end
    end
    return chosen
end

function missions.collectEgg(context,match)
    local uid = missions.chooseEgg(context,match)
    if not uid then missions.setStatus(context,"Aguardando ovos da etapa no mapa") return false end
    missions.setStatus(context,"Coletando e entregando ovo da missao")
    missions.releaseMovement(context)
    local startedAt = os.clock()
    local started = autoSteal.requestTest(uid,nil,context.generation)
    if not started or not missions.isAlive(context) then return false end
    local token = autoSteal.token
    local deadline = os.clock()+120
    while missions.isAlive(context) and autoSteal.token == token and os.clock() < deadline do
        local result = autoSteal.lastTestResult
        if result and result.uid == uid and result.at >= startedAt then
            context.skipEggs[uid] = os.clock()+(result.success and 2 or 8)
            return result.success == true
        end
        if not autoSteal.active then break end
        missions.sleep(context,0.15)
    end
    local run = autoSteal.testRun
    if run and run.ownerMissionGeneration == context.generation and autoSteal.token == token then autoSteal.stop(true) end
    context.skipEggs[uid] = os.clock()+8
    return false
end

function missions.forestCategories()
    local categories = {}
    local directory = eggs.areasMod and eggs.areasMod.Directory
    local area = directory and directory["Enchanted Forest"]
    for _, entry in ipairs(area and area.DropTable or {}) do categories[entry[1]] = true end
    return categories
end

function missions.fusionPlan(profile,requiredCount)
    local categories = missions.forestCategories()
    local equipped, groups = {},{}
    for _, uid in ipairs(profile.EquippedAssets or {}) do equipped[uid] = true end
    for uid, record in pairs(profile.Inventory or {}) do
        local asset = eggs.assetsMod and eggs.assetsMod.Directory[record.Category]
        if categories[record.Category] and asset and not asset.CannotFuse and not equipped[uid]
            and not record.IsFavorite and not record.InFuse and not record.CreatorTemporary
            and #(record.Mutations or {}) == 0 then
            local group = groups[record.Category] or {category=record.Category,pets={},eggs={},value=tonumber(asset.EarningRate) or math.huge}
            groups[record.Category] = group
            table.insert(group.pets,{uid=uid,scale=tonumber(record.Scale) or 1})
        end
    end
    for uid, record in pairs(profile.EggInventory or {}) do
        local asset = eggs.assetsMod and eggs.assetsMod.Directory[record.AssetCategory]
        if categories[record.AssetCategory] and asset and not asset.CannotFuse and not record.IsFavorite
            and not record.CreatorTemporary and #(record.Mutations or {}) == 0 then
            local group = groups[record.AssetCategory] or {category=record.AssetCategory,pets={},eggs={},value=tonumber(asset.EarningRate) or math.huge}
            groups[record.AssetCategory] = group
            table.insert(group.eggs,uid)
        end
    end
    local best
    for _, group in pairs(groups) do
        if #group.pets+#group.eggs >= requiredCount
            and (not best or group.value < best.value or (group.value == best.value and group.category < best.category)) then best = group end
    end
    if best then
        table.sort(best.pets,function(a,b) return a.scale == b.scale and a.uid < b.uid or a.scale < b.scale end)
        table.sort(best.eggs)
    end
    return best
end

function missions.prepareFusionEgg(context,plan)
    plantAll.loadMods()
    local eggState, plotState = eggs.eggStateMod,plantAll.plotStateMod
    if not eggState or not plotState then missions.setStatus(context,"Aguardando os sistemas do jogo") return end
    local ok, plot = pcall(plotState.ResolvePlot)
    if not ok or not plot or not plot.PetArea or not plot.CenterPoint then
        missions.setStatus(context,"Aguardando a base do jogador")
        return
    end
    if not missions.go(context,plot.CenterPoint.Position,12) then return end
    local profile = missions.profile()
    if not profile then return end
    local requiredCount = eggs.balanceMod and eggs.balanceMod.Fusion.INPUT_COUNT or 3
    for index, uid in ipairs(plan.eggs) do
        if index > requiredCount-#plan.pets then break end
        local record = profile.EggInventory and profile.EggInventory[uid]
        if record then
            if not record.Placement then
                missions.setStatus(context,"Plantando ovos para preparar a fusao")
                local spots = plantAll.buildSpots(plot.PetArea,plot.CenterPoint)
                local spot = spots[1]
                if not spot then missions.setStatus(context,"Abra espaco na base para os ovos") return end
                local position = (plot.PetArea.CFrame*CFrame.new(spot.x,plot.PetArea.Size.Y*0.5,spot.z)).Position
                local localFrame = plot.CenterPoint.CFrame:ToObjectSpace(CFrame.new(position))
                missions.call(context,eggState.WearEggTool,uid)
                if missions.sleep(context,0.15) then missions.call(context,eggState.PlantEgg,uid,localFrame,0) end
                return
            end
            if eggState.IsReadyToHatch(uid) then
                missions.setStatus(context,"Chocando ovos para preparar a fusao")
                local placement = record.Placement.LocalCFrame
                if type(placement) == "table" and type(placement[1]) == "number" then
                    local position = plot.CenterPoint.CFrame:PointToWorldSpace(Vector3.new(placement[1],placement[2],placement[3]))
                    if not missions.go(context,position,8) then return end
                end
                local started = missions.call(context,eggState.BeginHatch,uid)
                if missions.sleep(context,started and 3 or 0.5) then
                    local finished = missions.call(context,eggState.FinishHatch,uid)
                    if not finished then context.pendingHatch = uid end
                end
                return
            end
        end
    end
    missions.setStatus(context,"Aguardando crescimento natural dos ovos para a fusao")
end

function missions.fusionStep(context,profile)
    local remotes = missions.modules["Shared.Remotes"]
    local fuse = remotes and remotes.Fusery
    local balance = eggs.balanceMod and eggs.balanceMod.Fusion
    local requiredCount = balance and balance.INPUT_COUNT or 3
    if not fuse then return end
    if context.pendingHatch then
        local uid = context.pendingHatch
        if not (profile.EggInventory and profile.EggInventory[uid]) then
            context.pendingHatch = nil
        else
            missions.setStatus(context,"Concluindo o nascimento do mascote")
            if missions.call(context,eggs.eggStateMod.FinishHatch,uid) then context.pendingHatch = nil end
            return
        end
    end
    if profile.FusionLocked then missions.setStatus(context,"Aguardando a fusao em andamento") return end
    if profile.FusionEggReward ~= false then
        missions.setStatus(context,"Recebendo o ovo da fusao")
        missions.invoke(context,fuse.FinishReveal)
        return
    end
    if context.fusionStarted then
        local state = profile.WispCompanion or {}
        if (tonumber(state.Progress and state.Progress.forest_fusion) or 0) > 0 then
            context.fusionStarted = nil
            table.clear(context.loadedPets)
        else
            missions.setStatus(context,"Aguardando confirmacao da fusao")
        end
        return
    end
    local slots = profile.FusionSlots or {}
    for _, uid in ipairs(slots) do
        if not context.loadedPets[uid] then missions.setStatus(context,"Esvazie a maquina de fusao antes de iniciar") return end
    end
    local plan = context.fusionPlan or missions.fusionPlan(profile,requiredCount)
    if not plan then
        missions.setStatus(context,"Buscando tres mascotes compativeis da floresta")
        missions.collectEgg(context,{AreaId="Enchanted Forest"})
        return
    end
    if #plan.pets < requiredCount then missions.prepareFusionEgg(context,plan) return end
    local kernel = missions.requireModule("Shared.Util.FuseKernel")
    local items = missions.requireModule("Shared.Util.AssetItems")
    if not kernel or not items then return end
    local pets = {}
    local equipped = {}
    for _, uid in ipairs(profile.EquippedAssets or {}) do equipped[uid] = true end
    for index=1,requiredCount do
        local uid = plan.pets[index].uid
        local pet = profile.Inventory and profile.Inventory[uid]
        if not pet or equipped[uid] or pet.IsFavorite or pet.CreatorTemporary or #(pet.Mutations or {}) > 0
            or not kernel.MayEnterFuse(uid,pet,plan.category,context.loadedPets[uid] == true,false) then
            missions.releaseFusion(context)
            context.fusionPlan = nil
            return
        end
        table.insert(pets,items.Decode(pet))
    end
    local price = kernel.PriceFor(pets)
    if (tonumber(profile.Money) or 0) < price then missions.setStatus(context,"Aguardando moedas para a fusao") return end
    if type(profile.EggInventory) == "table" then
        local count = 0
        for _ in pairs(profile.EggInventory) do count += 1 end
        local types = missions.requireModule("Shared.Types.Eggs")
        if types and count >= types.MAX_INVENTORY then missions.setStatus(context,"Abra espaco no inventario de ovos") return end
    end
    local machine = Workspace.World.Machines:FindFirstChild("FuseMachine")
    if not machine or not missions.go(context,missions.position(machine:FindFirstChild("Machine")),8) then return end
    if not profile.FusionInfoAcknowledged then missions.invoke(context,fuse.ConfirmBriefing) return end
    context.fusionPlan = plan
    missions.setStatus(context,"Fundindo tres mascotes da floresta")
    for index=1,requiredCount do
        local uid = plan.pets[index].uid
        if not table.find(slots,uid) then
            context.loadedPets[uid] = true
            missions.invoke(context,fuse.LoadPet,uid,false)
            return
        end
    end
    local result = missions.invoke(context,fuse.BeginFuse)
    if result then context.fusionStarted = true context.fusionPlan = nil end
end

function missions.wispStep(context,profile)
    local config = missions.modules["Data.WispQuests"]
    local remotes = missions.modules["Shared.Remotes"]
    local request = remotes and remotes.WispCompanion and remotes.WispCompanion.Request
    local forest = Workspace.World.Build:FindFirstChild("EnchantedForestZone")
    local state = profile.WispCompanion or {}
    if not forest then missions.setStatus(context,"Aguardando o mapa da missao") return end
    if context.fusionStarted then missions.fusionStep(context,profile) return end
    if not state.Accepted then
        missions.setStatus(context,"Encontrando e aceitando a missao do Wisp")
        if missions.go(context,missions.position(forest:FindFirstChild("WispSpawn")),6) then missions.invoke(context,request,"Accept") end
        return
    end
    local quest = config.List[state.Stage or 1]
    if quest then
        local progress = tonumber(state.Progress and state.Progress[quest.Id]) or 0
        missions.setStatus(context,string.format("Etapa %d/3 - progresso %d/%d",state.Stage,math.min(progress,quest.Target),quest.Target))
        if progress >= quest.Target then
            missions.invoke(context,request,"Claim",quest.Id)
        elseif quest.Event == "EggSecured" then
            missions.collectEgg(context,quest.Match or {})
        elseif quest.Event == "PetFused" then
            missions.fusionStep(context,profile)
        else
            missions.setStatus(context,"Aguardando uma etapa reconhecida pelo jogo")
        end
        return
    end
    if not state.Returning then missions.invoke(context,request,"BeginReturn") return end
    missions.setStatus(context,"Levando o Wisp ate a arvore encantada")
    local props = forest:FindFirstChild("Zone13Props")
    local tree = props and props:FindFirstChild("EnchantedTree")
    local anchor = tree and tree:FindFirstChild("WispAnchor")
    if missions.go(context,missions.position(anchor),6) then missions.invoke(context,request,"Return") end
end

function missions.steerGhost(context)
    local config = missions.modules["Data.GhostDogQuest"]
    local name = "CpioaMissionSteering"..tostring(context.generation)
    local stopped = false
    context.steering = function()
        if stopped then return end
        stopped = true
        RunService:UnbindFromRenderStep(name)
        local _, humanoid = getCharacterParts()
        if humanoid then humanoid:Move(Vector3.zero,false) end
    end
    RunService:BindToRenderStep(name,Enum.RenderPriority.Camera.Value,function()
        if not missions.isAlive(context) then return end
        if not context.chaseScene or not context.chaseScene.Parent then
            if os.clock() < (context.nextSceneSearch or 0) then return end
            context.nextSceneSearch = os.clock()+0.3
            context.chaseScene = Workspace:FindFirstChild("GhostDogChaseScene",true)
        end
        local scene = context.chaseScene
        local slot = localPlayer:GetAttribute(config.ChaseAttribute)
        local _, humanoid, root = getCharacterParts()
        if not scene or type(slot) ~= "number" or not root or not humanoid then return end
        local track = config.Chase
        local radial = root.Position-track.Center
        if math.abs(Vector3.new(radial.X,0,radial.Z).Magnitude-track.Radius) > 40 then return end
        local angle = math.atan2(radial.Z,radial.X)
        local progress = ((angle-track.StartAngle)%(2*math.pi))*track.Radius
        local frame = config.ChaseFrame(slot,progress)
        local offset = frame:PointToObjectSpace(root.Position).X
        local mines, nearest = {},math.huge
        for _, mine in ipairs(scene:GetChildren()) do
            if mine.Name == "SeaMine" and mine:IsA("Model") then
                local position = mine:GetPivot().Position
                local relative = position-track.Center
                local ahead = ((math.atan2(relative.Z,relative.X)-angle+math.pi)%(2*math.pi)-math.pi)*track.Radius
                if ahead > -5 and ahead < 125 and math.abs(position.Y-root.Position.Y) < 30 then
                    table.insert(mines,{ahead=ahead,offset=frame:PointToObjectSpace(position).X})
                    nearest = math.min(nearest,ahead)
                end
            end
        end
        local best, score = offset,math.huge
        for candidate=-12,12,3 do
            local cost = math.abs(candidate-offset)*0.3
            for _, mine in ipairs(mines) do
                if mine.ahead <= nearest+24 then
                    local clearance = math.abs(candidate-mine.offset)
                    cost += math.max(0,7-clearance)^2*12
                end
            end
            if cost < score then best,score = candidate,cost end
        end
        local direction = math.abs(best-offset) < 0.7 and 0 or math.clamp((best-offset)*0.09,-0.75,0.75)
        humanoid:Move(frame.RightVector*direction,false)
    end)
end

function missions.ghostCast(context)
    local controller = missions.requireModule("Controllers.Game.GhostDogQuestController")
    if not controller or type(controller.Hooked) ~= "function" then return end
    missions.setStatus(context,"Pescando e desviando das minas")
    missions.steerGhost(context)
    context.castRunning = true
    context.pendingCalls += 1
    task.spawn(function()
        local ok, result = pcall(controller.Hooked,nil)
        context.castRunning = false
        context.pendingCalls -= 1
        if not ok then context.lastError = tostring(result) end
    end)
    local deadline = os.clock()+300
    while missions.isAlive(context) and context.castRunning and os.clock() < deadline do missions.sleep(context,0.15) end
    if context.steering then context.steering() context.steering = nil end
    if context.castRunning and missions.isAlive(context) then missions.stop("Perseguicao interrompida. Tente novamente.") end
end

function missions.echoStep(context,profile)
    local config = missions.modules["Data.GhostDogQuest"]
    local dimension = missions.modules["Shared.Util.HalloweenDimension"]
    local remotes = missions.modules["Shared.Remotes"]
    if not config or not dimension or not remotes then return end
    if localPlayer:GetAttribute(dimension.PlayerAttributes.Inside) ~= true then
        missions.setStatus(context,"Entrando no evento do cachorro")
        local portal = Workspace.World:FindFirstChild(dimension.PortalName)
        if not portal then missions.setStatus(context,"Aguardando o portal do evento") return end
        local prompt = portal:FindFirstChildWhichIsA("ProximityPrompt",true)
        if prompt then missions.prompt(context,prompt) else missions.go(context,missions.position(portal),1) end
        return
    end
    local map = Workspace:FindFirstChild(dimension.MapName)
    local folder = map and map:FindFirstChild(config.FolderName)
    local markers = folder and folder:FindFirstChild(config.MarkersName)
    if not markers then missions.setStatus(context,"Aguardando o mapa da missao") return end
    local npcs = missions.requireModule("Controllers.Game.GhostDogQuestController.Npcs")
    local speech = missions.requireModule("Controllers.Game.GhostDogQuestController.Speech")
    if not npcs or not speech then return end
    if speech.IsTalking() then missions.setStatus(context,"Aguardando o dialogo da missao") return end
    local state = profile.GhostDogQuest or {Stage=0,Artifacts={}}
    local dog = npcs.Dog()
    if state.Stage == config.Stage.NotMet then
        missions.setStatus(context,"Conversando com Echo")
        missions.prompt(context,dog and dog.Prompt)
    elseif state.Stage == config.Stage.Collecting then
        for _, artifact in ipairs(config.Artifacts) do
            if not (state.Artifacts and state.Artifacts[artifact.Id]) then
                missions.setStatus(context,"Procurando os objetos perdidos de Echo")
                if missions.go(context,missions.position(markers:FindFirstChild(artifact.Marker)),6) then
                    missions.invoke(context,remotes.GhostDogQuest.Collect,artifact.Id)
                end
                return
            end
        end
        missions.setStatus(context,"Devolvendo os objetos para Echo")
        missions.prompt(context,dog and dog.Prompt)
    elseif state.Stage == config.Stage.Reunion then
        missions.setStatus(context,"Acompanhando Echo ate o pescador")
        local fisherman = npcs.Fisherman()
        local home = markers:FindFirstChild("DogHome")
        local dogPosition = dog and dog.Rig and dog.Rig.Root.Position
        if dogPosition and home and not missions.near(dogPosition,home.Position,10) then
            missions.go(context,dogPosition,8)
        else
            missions.prompt(context,fisherman and fisherman.Prompt)
        end
    elseif state.Stage == config.Stage.HasRod then
        if missions.go(context,missions.position(markers:FindFirstChild("CastSpot")),5) then missions.ghostCast(context) end
    else
        missions.setStatus(context,"Aguardando confirmacao do Train Pass")
    end
end

function missions.dragonStep(context,profile)
    local config = missions.modules["Data.OnboardingQuestline"]
    if not config then missions.stop("Missao do dragao indisponivel neste servidor") return end
    local state = profile[config.ProfileKey] or {}
    local quests = config.GetActiveQuests(state) or {}
    local rows = config.BuildQuestRows(state)
    local remotes = missions.modules["Shared.Remotes"]
    for index, quest in ipairs(quests) do
        local row = rows[index]
        if row and row.State == "Claimable" then
            missions.setStatus(context,"Resgatando recompensa da etapa do dragao")
            missions.invoke(context,remotes.OnboardingQuestline.AskClaim,quest.Id)
            return
        end
        if not (state.Claimed and state.Claimed[quest.Id]) then
            if quest.Event == "EggSecured" then missions.collectEgg(context,quest.Match or {}) return end
            missions.setStatus(context,"Aguardando uma etapa reconhecida pelo jogo")
            return
        end
    end
    missions.setStatus(context,"Abrindo o painel de resgate do dragao")
    local cage = Workspace:FindFirstChild(config.CageModelName)
    missions.prompt(context,cage and cage:FindFirstChild("RescueDragonPrompt",true))
end

function missions.bountyModules(context)
    if not missions.isAlive(context) then return nil end
    if context.bounty and context.bounty.modules then return context.bounty.modules end
    local modules = {}
    for key,path in pairs({
        state="Controllers.Game.BountyHuntController.State",
        contract="Shared.Types.BountyContract", storm="Shared.BountyHunt.Storm",
        hatch="Controllers.Game.BountyHuntController.Hatch",
        detector="Controllers.Game.BountyHuntController.Detector",
        dial="Controllers.Game.BountyHuntController.Dial",
        entry="Controllers.Game.BountyHuntController.Entry",
        contents="Controllers.Game.BountyBunkerController.Contents",
        huntFlags="Shared.Flags.BountyHuntFlags",
    }) do
        modules[key] = missions.requireModule(path)
        if not missions.isAlive(context) or not modules[key] then return nil end
    end
    modules.batBalance = missions.requireModule("Shared.Flags.GameplayBalance")
    modules.attacks = missions.requireModule("Shared.BountyHunt.Attacks")
    modules.bunkerFlags = missions.requireModule("Shared.Flags.BountyBunkerFlags")
    modules.codeGate = missions.requireModule("Controllers.Game.BountyBunkerController.CodeGate")
    modules.tabs = missions.requireModule("Client.Tabs")
    context.bounty = context.bounty or {skipLoot=setmetatable({},{__mode="k"}),nextAction=0}
    context.bounty.modules = modules
    return modules
end

function missions.bountyCleanup(context)
    local bounty = context.bounty
    if not bounty then return end
    local modules = bounty.modules
    if bounty.fightLink then pcall(function() bounty.fightLink:Disconnect() end) bounty.fightLink=nil end
    missions.bountyStopWeaponSwaps(context)
    bounty.dodge,bounty.rotation=nil,nil
    if bounty.bonusLink then pcall(function() bounty.bonusLink:Disconnect() end) bounty.bonusLink = nil end
    if modules then missions.bountyCloseBonus(context,modules) end
    if bounty.ownsDial and modules and modules.dial.IsOpen() then
        local current = modules.state.Raw()
        if current and current.Id == bounty.dialContractId then pcall(modules.dial.Cancel) end
    end
    bounty.ownsDial = false
    local character,humanoid = getCharacterParts()
    local tool = bounty.ownedTool
    if humanoid and tool and tool.Parent == character then
        pcall(function() tool:Deactivate() humanoid:UnequipTools() end)
    end
    bounty.ownedTool = nil
end

function missions.bountyEquip(context,kind)
    if not missions.isAlive(context) then return nil end
    local character,humanoid = getCharacterParts()
    local backpack = localPlayer:FindFirstChildOfClass("Backpack")
    if not character or not humanoid or humanoid.Health <= 0 or not backpack then return nil end
    local selected,rank
    for _,container in ipairs({character,backpack}) do
        for _,tool in ipairs(container:GetChildren()) do
            if tool:IsA("Tool") then
                local matches = kind == "Bat" and tool:GetAttribute("IsBat") == true
                    or tool:GetAttribute("BountyItem") == kind
                    or kind == "AdminKeycard" and tool:GetAttribute("ItemId") == "AdminKeycard"
                if matches then
                    local score = tool:GetAttribute("ItemId") == "IceDrill" and 3 or (tool.Parent == character and 2 or 1)
                    if not rank or score > rank then selected,rank = tool,score end
                end
            end
        end
    end
    if not selected then
        missions.setStatus(context,kind == "Bat" and "Equipe uma arma para enfrentar a cacada" or "Aguardando as ferramentas da cacada")
        return nil
    end
    if selected.Parent ~= character then
        if not missions.isAlive(context) then return nil end
        context.bounty.ownedTool = selected
        humanoid:EquipTool(selected)
        if not missions.sleep(context,0.15) then return nil end
    end
    if selected.Parent == character then return selected end
    return nil
end

function missions.bountyAct(context,action)
    if not missions.isAlive(context) then return false end
    local bounty = context.bounty
    if os.clock() < bounty.nextAction then return false end
    bounty.nextAction = os.clock()+0.9
    local remotes = missions.modules["Shared.Remotes"]
    local remote = remotes and remotes.BountyHunt and remotes.BountyHunt.Act
    if not remote then return false end
    local ok,problem = pcall(function() remote:FireServer(action) end)
    if not ok then context.lastError = tostring(problem) end
    return ok
end

function missions.bountyGunner(context)
    local gunner = Workspace:FindFirstChild("BountyGunner")
    if not gunner then missions.setStatus(context,"Aguardando o Gunner aparecer") return false end
    local point = gunner:FindFirstChild("PromptPoint",true) or gunner.PrimaryPart
    return missions.go(context,missions.position(point or gunner),6)
end

function missions.bountyUnlock(context,contract,modules)
    local bounty = context.bounty
    local anchor = modules.hatch.Anchor()
    if not anchor or not anchor.Parent then missions.setStatus(context,"Aguardando a entrada do bunker") return end
    if not missions.go(context,missions.position(anchor),5) then return end
    missions.setStatus(context,"Destravando a fechadura do bunker")
    bounty.nextUnlock = bounty.nextUnlock or 0
    if not modules.dial.IsOpen() then
        if os.clock() < (bounty.nextUnlock or 0) then return end
        local prompt = anchor:FindFirstChildWhichIsA("ProximityPrompt")
        if not prompt or not prompt.Enabled then return end
        bounty.nextUnlock = os.clock()+3
        bounty.ownsDial,bounty.dialContractId = true,contract.Id
        if not missions.prompt(context,prompt) then return end
    end
    local deadline = os.clock()+18
    local lastPress = 0
    while missions.isAlive(context) and os.clock() < deadline do
        local current = modules.state.Get()
        if not current or current.Id ~= contract.Id or current.Stage ~= "Dug" then break end
        if modules.dial.IsOpen() then
            local gui = playerGui:FindFirstChild("BountyUnlock")
            local panel = gui and gui:FindFirstChild("Panel")
            local dial = panel and panel:FindFirstChild("Dial")
            local needle = dial and dial:FindFirstChild("Needle")
            local notch = dial and dial:FindFirstChild("Notch")
            local tap = gui and gui:FindFirstChild("Tap")
            if gui and gui.Enabled and needle and notch and tap then
                local difference = math.abs((needle.Rotation-notch.Rotation+180)%360-180)
                local half = missions.flagValue(modules.huntFlags,"UnlockZoneDegrees",62)*0.5
                local interval = missions.flagValue(modules.huntFlags,"UnlockMinHitSeconds",0.35)+0.08
                if difference < math.max(2,half-6) and os.clock()-lastPress >= interval then
                    if not missions.isAlive(context) then break end
                    if type(firesignal) == "function" then
                        pcall(firesignal,tap.Activated)
                    else
                        local input = getService("VirtualInputManager")
                        pcall(function()
                            input:SendKeyEvent(true,Enum.KeyCode.E,false,game)
                            input:SendKeyEvent(false,Enum.KeyCode.E,false,game)
                        end)
                    end
                    lastPress = os.clock()
                end
            end
        elseif os.clock() > bounty.nextUnlock then
            break
        end
        if not missions.sleep(context,0.02) then break end
    end
    if missions.isAlive(context) then
        local current = modules.state.Raw()
        if current and current.Id == contract.Id and current.Stage == "Dug" and modules.dial.IsOpen() then
            if bounty.ownsDial then pcall(modules.dial.Cancel) end
        end
    end
    bounty.ownsDial = false
end

function missions.bountyTarget(context,room,name)
    local center = missions.position(room)
    local _,_,root = getCharacterParts()
    if not center or not root then return nil end
    local best,distance
    for _,part in ipairs(CollectionService:GetTagged("BatAutoSwing")) do
        if part:IsA("BasePart") and part.Parent and part.Name == name
            and (tonumber(part:GetAttribute("Health")) or 0) > 0
            and (part.Position-center).Magnitude < 600
            and (context.bounty.skipLoot[part] or 0) <= os.clock() then
            local length = (part.Position-root.Position).Magnitude
            if not distance or length < distance then best,distance = part,length end
        end
    end
    return best
end

function missions.bountyDodgeState(context,modules)
    local bounty = context.bounty
    local room = modules.state.Room()
    if not room or not modules.state.Inside() then bounty.dodge=nil return nil end
    if not bounty.dodge or bounty.dodge.room ~= room then
        bounty.dodge={room=room,threats={},moves=0,telegraphs=0,hits=0,avoided=0}
    end
    return bounty.dodge
end

function missions.bountyDodgePrune(context)
    local bounty = context.bounty
    local dodge = bounty and bounty.dodge
    if not dodge then return nil end
    local modules = bounty.modules
    if not modules or not modules.state.Inside() or modules.state.Room() ~= dodge.room then return nil end
    local now = Workspace:GetServerTimeNow()
    for i=#dodge.threats,1,-1 do
        if dodge.threats[i].untilAt <= now then table.remove(dodge.threats,i) end
    end
    return dodge
end

function missions.bountyDodgeMoveValid(context)
    local bounty = context.bounty
    local movement = bounty and bounty.dodgeMove
    if not movement then return true end
    return bounty.modules.state.Inside() and bounty.modules.state.Room() == movement.room
end

function missions.bountyDangerous(context,position)
    if context.id ~= "bounty" or not missions.isAlive(context) then return false end
    local dodge = missions.bountyDodgePrune(context)
    if not dodge or typeof(position) ~= "Vector3" then return false end
    local attacks = context.bounty.modules.attacks
    if not attacks or type(attacks.Hits) ~= "function" then return false end
    for _,threat in ipairs(dodge.threats) do
        local strike = threat.strike
        local ok,hit = pcall(attacks.Hits,strike,position,4)
        if not ok or hit then return true end
        if strike.Kind == "Charge" and typeof(strike.From) == "Vector3" then
            local delta = strike.Center-strike.From
            local line = Vector3.new(delta.X,0,delta.Z)
            if line.Magnitude > 0.1 then
                local offset = position-strike.From
                local flat = Vector3.new(offset.X,0,offset.Z)
                local along = math.clamp(flat:Dot(line.Unit),0,line.Magnitude)
                if (flat-line.Unit*along).Magnitude <= (tonumber(strike.Width) or 0)*0.5+4 then return true end
            end
        end
    end
    return false
end

function missions.bountyDodgeFloor(context,position,root)
    local dodge = context.bounty.dodge
    local center = missions.position(dodge.room)
    if not center or (Vector3.new(position.X,center.Y,position.Z)-center).Magnitude > 400 then return nil end
    if not dodge.ray then
        local params = RaycastParams.new()
        params.FilterType = Enum.RaycastFilterType.Include
        params.FilterDescendantsInstances = {dodge.room}
        params.RespectCanCollide = true
        dodge.ray = params
    end
    local hit = Workspace:Raycast(Vector3.new(position.X,root.Position.Y+24,position.Z),Vector3.new(0,-80,0),dodge.ray)
    if not hit or hit.Normal.Y < 0.6 or math.abs(hit.Position.Y-(root.Position.Y-3.2)) > 20 then return nil end
    if missions.bountyDangerous(context,hit.Position) then return nil end
    return hit.Position
end

function missions.bountyDodgePoint(context,root)
    local dodge = missions.bountyDodgePrune(context)
    if not dodge then return nil end
    local origin = root.Position
    local best,bestDistance
    local function consider(position)
        if missions.bountyDangerous(context,position) then return end
        local delta = position-origin
        local distance = Vector3.new(delta.X,0,delta.Z).Magnitude
        if bestDistance and distance >= bestDistance then return end
        local floor = missions.bountyDodgeFloor(context,position,root)
        if floor then best,bestDistance = floor,distance end
    end
    for _,threat in ipairs(dodge.threats) do
        if threat.strike.Kind == "Ring" and (tonumber(threat.strike.Inner) or 0) > 6 then consider(threat.strike.Center) end
    end
    local first = dodge.threats[1]
    local away = first and origin-first.strike.Center or Vector3.new(1,0,0)
    local angle = math.atan2(away.Z,away.X)
    for _,distance in ipairs({12,20,32,48,72,104,152,208}) do
        for i=0,15 do
            local heading = angle+i*math.pi/8
            consider(origin+Vector3.new(math.cos(heading)*distance,0,math.sin(heading)*distance))
        end
        if best and bestDistance <= distance then break end
    end
    return best
end

function missions.bountyDodgeStep(context,target)
    if not missions.isAlive(context) then return false end
    local dodge = missions.bountyDodgePrune(context)
    if not dodge then return false end
    if dodge.busy then return true end
    local _,_,root = getCharacterParts()
    if not root then return true end
    local currentDanger = missions.bountyDangerous(context,root.Position)
    local destinationDanger = false
    if target and target.Parent then
        local ground = target.Position-Vector3.new(0,target.Size.Y*0.5,0)
        destinationDanger = missions.bountyDangerous(context,ground-target.CFrame.LookVector*math.clamp(target.Size.X*0.45,5,10))
    end
    if not currentDanger and not destinationDanger then
        if dodge.evading then dodge.evading=false missions.setStatus(context,"Retomando o ataque") end
        return false
    end
    dodge.evading = true
    missions.setStatus(context,"Desviando do golpe do alvo")
    if not currentDanger then return true end
    local point = missions.bountyDodgePoint(context,root)
    if not point then missions.setStatus(context,"Aguardando area segura para desviar") return true end
    dodge.busy = true
    local movement = {room=dodge.room}
    context.bounty.dodgeMove = movement
    local ok,moved = pcall(missions.go,context,point,2)
    if context.bounty.dodgeMove == movement then context.bounty.dodgeMove=nil end
    dodge.busy = false
    if ok and moved and missions.isAlive(context) and context.bounty.dodge == dodge then
        dodge.moves += 1
        dodge.lastMoveAt = Workspace:GetServerTimeNow()
        for _,threat in ipairs(dodge.threats) do threat.evaded = true end
    elseif not ok then context.lastError = tostring(moved) end
    return true
end

function missions.bountyWatchFight(context,modules)
    if context.bounty.fightLink or not modules.attacks then return end
    local remotes = missions.modules["Shared.Remotes"]
    local remote = remotes and remotes.BountyBunker and remotes.BountyBunker.Fight
    if not remote or not remote.OnClientEvent then return end
    context.bounty.fightLink = remote.OnClientEvent:Connect(function(action,value)
        if not missions.isAlive(context) or type(value) ~= "table" or (action ~= "Tele" and action ~= "Strike") then return end
        local dodge = missions.bountyDodgeState(context,modules)
        if not dodge or type(value.Strike) ~= "table" then return end
        local strike = value.Strike
        local center = missions.position(dodge.room)
        if typeof(strike.Center) ~= "Vector3" or not center or (strike.Center-center).Magnitude > 600 then return end
        local ok,definition = pcall(modules.attacks.Get,value.Attack)
        if not ok or type(definition) ~= "table" or strike.Kind ~= definition.Kind then return end
        if (strike.Kind == "Sweep" or strike.Kind == "Cone") and typeof(strike.Direction) ~= "Vector3" then return end
        local now = Workspace:GetServerTimeNow()
        local at = tonumber(value.At)
        if action == "Tele" and (not at or at ~= at or at < now-0.4 or at > now+15) then return end
        missions.bountyDodgePrune(context)
        local threat
        for _,entry in ipairs(dodge.threats) do
            if entry.id == value.Id and entry.attack == value.Attack and (action == "Strike" or math.abs(entry.at-at) < 0.01) then threat=entry break end
        end
        local linger = math.clamp(math.max(tonumber(definition.Linger) or 0,
            strike.Kind == "Charge" and (tonumber(definition.Grace) or 0) or 0),0,10)
        if not threat then
            if #dodge.threats >= 24 then table.remove(dodge.threats,1) end
            threat={id=value.Id,attack=value.Attack,strike=table.clone(strike),at=at or now}
            table.insert(dodge.threats,threat)
            if action == "Tele" then dodge.telegraphs += 1 end
        end
        threat.untilAt = math.max(threat.untilAt or 0,(action == "Tele" and at or now)+linger+0.25)
        if action == "Strike" then
            if table.find(value.Hits or {},localPlayer.UserId) then dodge.hits+=1
            elseif threat.evaded then dodge.avoided+=1 end
        end
        if action == "Tele" and not dodge.busy then
            task.spawn(function()
                if missions.isAlive(context) and context.bounty.dodge == dodge then missions.bountyDodgeStep(context) end
            end)
        end
    end)
end

function missions.bountyCombatWeapons(context,character,backpack)
    local rotation = context.bounty.rotation
    local tools = {}
    for _,container in ipairs({character,backpack}) do
        for _,tool in ipairs(container:GetChildren()) do
            if tool:IsA("Tool") and tool:GetAttribute("IsBat") == true then
                if not rotation.order[tool] then rotation.sequence+=1 rotation.order[tool]=rotation.sequence end
                table.insert(tools,tool)
            end
        end
    end
    table.sort(tools,function(a,b)
        local priorities = {IceDrill=1,ClassifiedSword=2}
        local ar,br = priorities[a:GetAttribute("ItemId")] or 3,priorities[b:GetAttribute("ItemId")] or 3
        if ar ~= br then return ar < br end
        local an,bn = tostring(a:GetAttribute("GearName") or a.Name),tostring(b:GetAttribute("GearName") or b.Name)
        if an ~= bn then return an < bn end
        return rotation.order[a] < rotation.order[b]
    end)
    return tools
end

function missions.bountyCombatValid(context,part,room,character,contractId)
    if not missions.isAlive(context) or localPlayer.Character ~= character or not part or not part.Parent
        or (tonumber(part:GetAttribute("Health")) or 0) <= 0 then return false end
    local _,humanoid,root = getCharacterParts()
    if not humanoid or humanoid.Health <= 0 or not root or not root.Parent then return false end
    local state = context.bounty.modules.state
    local contract = state.Get()
    return state.Inside() and state.Room() == room and contract and contract.Id == contractId and contract.Stage ~= "Defeated"
end

function missions.bountyWeaponCooling(rotation,tool)
    return os.clock() < (rotation.readyAt[tool] or 0)
        or Workspace:GetServerTimeNow() < (tonumber(tool:GetAttribute("CooldownEndTime")) or 0)
end

function missions.bountyStopWeaponSwaps(context,rotation)
    rotation = rotation or (context.bounty and context.bounty.rotation)
    if not rotation then return end
    if rotation.swapLink then
        rotation.swapLink:Disconnect()
        rotation.swapLink = nil
    end
    rotation.keepSwapping = false
end

function missions.bountyKeepWeaponSwaps(context,part,room,character,contractId)
    local bounty = context.bounty
    local rotation = bounty.rotation
    rotation.swapTarget,rotation.swapRoom,rotation.swapContractId = part,room,contractId
    if rotation.swapLink then return end
    rotation.swapLink = RunService.Heartbeat:Connect(function()
        local target = rotation.swapTarget
        if context.bounty ~= bounty or bounty.rotation ~= rotation
            or not missions.bountyCombatValid(context,target,rotation.swapRoom,character,rotation.swapContractId) then
            missions.bountyStopWeaponSwaps(context,rotation)
            return
        end
        local now = os.clock()
        if rotation.busy or now < (rotation.nextSwapAt or 0)
            or (bounty.dodge and (bounty.dodge.evading or bounty.dodge.busy)) then return end
        rotation.nextSwapAt = now+0.08
        local currentCharacter,humanoid,root = getCharacterParts()
        local backpack = localPlayer:FindFirstChildOfClass("Backpack")
        if currentCharacter ~= character or not humanoid or not root or not backpack
            or missions.bountyDangerous(context,root.Position) then return end
        local relative = root.Position-target.Position
        local reach = math.max(target.Size.X,target.Size.Z)*0.5+15
        if Vector3.new(relative.X,0,relative.Z).Magnitude > reach then return end
        local tools = missions.bountyCombatWeapons(context,character,backpack)
        rotation.keepSwapping = #tools > 1
        if not rotation.keepSwapping then return end
        local current
        for index,tool in ipairs(tools) do
            if tool.Parent == character then current=index break end
        end
        current = current or table.find(tools,rotation.swapLastTool) or 0
        local selected = tools[current%#tools+1]
        local ok,problem = pcall(function() humanoid:EquipTool(selected) end)
        if ok and selected.Parent == character then
            bounty.ownedTool,rotation.swapLastTool = selected,selected
            rotation.swaps += 1
            rotation.idleSwaps = (rotation.idleSwaps or 0)+1
            rotation.lastSwapAt = Workspace:GetServerTimeNow()
            missions.setStatus(context,"Alternando armas contra o alvo")
        elseif not ok then
            context.lastError = tostring(problem)
        end
    end)
end

function missions.bountyRotateWeapons(context,part)
    if not missions.isAlive(context) then return end
    local character,humanoid,root = getCharacterParts()
    local backpack = localPlayer:FindFirstChildOfClass("Backpack")
    if not character or not humanoid or not root or not backpack then return end
    local bounty = context.bounty
    local room = bounty.modules.state.Room()
    local contract = bounty.modules.state.Get()
    if not contract or not missions.bountyCombatValid(context,part,room,character,contract.Id) then return end
    local contractId = contract.Id
    if not bounty.rotation or bounty.rotation.character ~= character then
        missions.bountyStopWeaponSwaps(context)
        bounty.rotation={character=character,readyAt=setmetatable({},{__mode="k"}),order=setmetatable({},{__mode="k"}),sequence=0,swings=0,swaps=0,recent={}}
    end
    local rotation = bounty.rotation
    if rotation.busy then return end
    local tools = missions.bountyCombatWeapons(context,character,backpack)
    if #tools == 0 then missions.setStatus(context,"Equipe uma arma para enfrentar a cacada") return end
    missions.bountyKeepWeaponSwaps(context,part,room,character,contractId)
    local balance = bounty.modules.batBalance or {}
    local server,client = balance.BatServer or {},balance.BatClient or {}
    local cooldown = math.max(tonumber(server.PLAYER_COOLDOWN) or 0.7,tonumber(client.CLIENT_COOLDOWN) or 0.6)+0.04
    local cap = math.max(0,math.floor(tonumber(server.MAX_BATS_ON_COOLDOWN) or 4))
    local start = (table.find(tools,rotation.lastTool) or 0)%#tools+1
    rotation.busy = true
    local used = false
    local ok,problem = pcall(function()
        for offset=0,#tools-1 do
            if not missions.bountyCombatValid(context,part,room,character,contractId) then return end
            if missions.bountyDodgeStep(context,part) then return end
            local tool = tools[(start+offset-1)%#tools+1]
            if (tool.Parent ~= character and tool.Parent ~= backpack) or missions.bountyWeaponCooling(rotation,tool) then continue end
            local cooling = 0
            for _,other in ipairs(tools) do
                if other ~= tool and (other.Parent == character or other.Parent == backpack) and missions.bountyWeaponCooling(rotation,other) then cooling+=1 end
            end
            if cooling >= cap then continue end
            if tool.Parent ~= character then
                bounty.ownedTool = tool
                local equipped = pcall(function() humanoid:EquipTool(tool) end)
                if not equipped then continue end
                rotation.swaps += 1
                if not missions.sleep(context,0.08) then return end
            end
            if not missions.bountyCombatValid(context,part,room,character,contractId) then return end
            if tool.Parent ~= character or missions.bountyDodgeStep(context,part) then return end
            local _,_,currentRoot = getCharacterParts()
            if not currentRoot then return end
            local relative = currentRoot.Position-part.Position
            local reach = math.max(part.Size.X,part.Size.Z)*0.5+15
            if Vector3.new(relative.X,0,relative.Z).Magnitude > reach then return end
            local ready = Workspace:GetServerTimeNow() >= (tonumber(tool:GetAttribute("CooldownEndTime")) or 0)
            rotation.readyAt[tool] = os.clock()+cooldown
            local activated = not ready or pcall(function() tool:Activate() end)
            if not missions.isAlive(context) then return end
            if activated then
                used = true
                rotation.lastTool = tool
                rotation.swings += 1
                table.insert(rotation.recent,{name=tostring(tool:GetAttribute("GearName") or tool.Name),at=Workspace:GetServerTimeNow(),nativeAutoSwing=not ready})
                if #rotation.recent > 12 then table.remove(rotation.recent,1) end
                missions.setStatus(context,"Alternando armas contra o alvo")
                if not missions.sleep(context,0.025) then return end
            end
        end
    end)
    rotation.busy = false
    if not ok then context.lastError=tostring(problem) end
    if missions.isAlive(context) and not used and not (bounty.dodge and bounty.dodge.evading) then
        missions.setStatus(context,rotation.keepSwapping and "Alternando armas contra o alvo" or "Aguardando as armas recarregarem")
    end
end

function missions.bountyStrike(context,part,combat)
    if not missions.isAlive(context) or not part or not part.Parent then return end
    if combat and missions.bountyDodgeStep(context,part) then return end
    local tool
    if not combat then
        tool = missions.bountyEquip(context,"Bat")
        if not tool or not missions.isAlive(context) or not part.Parent then return end
    end
    local ground = part.Position-Vector3.new(0,part.Size.Y*0.5,0)
    local offset = combat and math.clamp(part.Size.X*0.45,5,10) or math.clamp(part.Size.X*0.5+2,4,8)
    local destination = ground-part.CFrame.LookVector*offset
    if not missions.go(context,destination,3.5) then return end
    if not missions.isAlive(context) or not part.Parent or (not combat and tool.Parent ~= localPlayer.Character) then return end
    if combat and missions.bountyDodgeStep(context,part) then return end
    local _,_,root = getCharacterParts()
    if root then
        local target = Vector3.new(part.Position.X,root.Position.Y,part.Position.Z)
        if (target-root.Position).Magnitude > 0.1 then root.CFrame = CFrame.lookAt(root.Position,target) end
    end
    if combat then missions.bountyRotateWeapons(context,part) return end
    local cooldown = tonumber(tool:GetAttribute("CooldownEndTime")) or 0
    if Workspace:GetServerTimeNow() >= cooldown then pcall(function() tool:Activate() end) end
end

function missions.bountyRoomData(context,modules)
    if not missions.isAlive(context) or type(getupvalues) ~= "function" then return nil end
    local room = modules.state.Room()
    if not room or not modules.state.Inside() then return nil end
    local ok,values = pcall(getupvalues,modules.contents.Remaining)
    if not ok or type(values) ~= "table" then return nil end
    for _,value in pairs(values) do
        if type(value) == "table" and value.Root == room and type(value.Prompts) == "table"
            and type(value.State) == "table" and type(value.Items) == "table" then return value end
    end
    return nil
end

function missions.bountyCloseBonus(context,modules)
    local extras = context.bounty and context.bounty.extras
    if not extras then return end
    if modules.state.Room() == extras.room then
        if extras.ownsSafe and modules.dial.IsOpen() then pcall(modules.dial.Cancel) end
        if extras.ownsCode and modules.codeGate then pcall(modules.codeGate.Close) end
    end
    extras.ownsSafe,extras.ownsCode = false,false
end

function missions.bountyBonusState(context,room,modules)
    local bounty = context.bounty
    if not bounty.extras or bounty.extras.room ~= room then
        missions.bountyCloseBonus(context,modules)
        bounty.extras = {room=room,events={},attempts={},retryAt={},done={},quietUntil=0}
    end
    if not bounty.bonusLink then
        local remotes = missions.modules["Shared.Remotes"]
        local remote = remotes and remotes.BountyBunker and remotes.BountyBunker.Run
        if remote and remote.OnClientEvent then
            bounty.bonusLink = remote.OnClientEvent:Connect(function(action,value)
                if not missions.isAlive(context) then return end
                local extras = bounty.extras
                if not extras or not modules.state.Inside() or modules.state.Room() ~= extras.room then return end
                if action == "Mystery" and type(value) == "table" and type(value.Kind) == "string" then
                    extras.events[value.Kind] = value.State
                    if value.Kind == "Safe" and value.State == "Dial" then extras.safeOpenedAt = os.clock() end
                    extras.quietUntil = os.clock()+1.2
                elseif action == "Contents" then
                    extras.quietUntil = os.clock()+1.2
                end
            end)
        end
    end
    return bounty.extras
end

function missions.bountyHasKeycard()
    local character = localPlayer.Character
    local backpack = localPlayer:FindFirstChildOfClass("Backpack")
    for _,container in pairs({character,backpack}) do
        for _,tool in ipairs(container:GetChildren()) do
            if tool:IsA("Tool") and tool:GetAttribute("ItemId") == "AdminKeycard" then return true end
        end
    end
    return false
end

function missions.bountyBonusPlan(data,extras,hasKeycard)
    local prompts,state = data.Prompts,data.State
    local battery = state.Battery or {}
    local carrying = battery.Carrying or extras.events.Battery == "Carrying"
        or (data.Carry ~= nil and not battery.Done)
    local candidates = {
        {"BatteryLoot",true}, {"Treasure",true}, {"VaultGrab",true},
        {"Battery",true}, {"Socket",carrying == true}, {"Code",true},
        {"Vault",hasKeycard}, {"Safe",true},
    }
    for _,candidate in ipairs(candidates) do
        local key = candidate[1]
        local prompt = prompts[key]
        if candidate[2] and not extras.done[key] and (extras.attempts[key] or 0) < 3
            and prompt and prompt.Parent and prompt.Enabled then return key,prompt end
    end
    return nil
end

function missions.bountyBonusConfirmed(key,data,extras)
    local state,events = data.State,extras.events
    if key == "Battery" then
        return events.Battery == "Carrying" or events.Battery == "Powered" or events.Battery == "Looted"
            or (state.Battery and (state.Battery.Carrying or state.Battery.Done)) == true
    elseif key == "Socket" then
        return events.Battery == "Powered" or events.Battery == "Looted" or (state.Battery and state.Battery.Done) == true
    elseif key == "BatteryLoot" then
        return events.Battery == "Looted" or (state.Battery and state.Battery.Looted) == true
    elseif key == "Code" then
        return events.Alien == "Open" or events.Alien == "Looted" or (state.Alien and state.Alien.Open) == true
    elseif key == "Treasure" then
        return events.Alien == "Looted" or (state.Alien and state.Alien.Looted) == true
    elseif key == "Vault" then
        return events.Vault == "Open" or events.Vault == "Claimed" or (state.Vault and state.Vault.Open) == true
    elseif key == "VaultGrab" then
        return events.Vault == "Claimed" or (state.Vault and state.Vault.Claimed) == true
    elseif key == "Safe" then
        return events.Safe == "Open" or (state.Safe and state.Safe.Done) == true
    end
    return false
end

function missions.bountyGuiPress(context,control,keyCode)
    if not missions.isAlive(context) then return false end
    if control and type(firesignal) == "function" then return pcall(firesignal,control.Activated) end
    if not keyCode then return false end
    local input = getService("VirtualInputManager")
    return pcall(function()
        input:SendKeyEvent(true,keyCode,false,game)
        input:SendKeyEvent(false,keyCode,false,game)
    end)
end

function missions.bountySafeInput(context,modules,extras,pending)
    if not modules.dial.IsOpen() then return end
    local minimum = missions.flagValue(modules.bunkerFlags,"SafeMinSeconds",0.6)
    if os.clock()-(extras.safeOpenedAt or pending.startedAt) < minimum+0.15 then return end
    local gui = playerGui:FindFirstChild("BountyUnlock")
    local panel = gui and gui:FindFirstChild("Panel")
    local dial = panel and panel:FindFirstChild("Dial")
    local needle = dial and dial:FindFirstChild("Needle")
    local notch = dial and dial:FindFirstChild("Notch")
    local tap = gui and gui:FindFirstChild("Tap")
    if not gui or not gui.Enabled or not needle or not notch then return end
    local difference = math.abs((needle.Rotation-notch.Rotation+180)%360-180)
    local half = missions.flagValue(modules.huntFlags,"UnlockZoneDegrees",62)*0.5
    local interval = missions.flagValue(modules.huntFlags,"UnlockMinHitSeconds",0.35)+0.08
    if difference < math.max(2,half-6) and os.clock()-(pending.lastPress or 0) >= interval then
        if missions.bountyGuiPress(context,tap,Enum.KeyCode.E) then pending.lastPress = os.clock() end
    end
end

function missions.bountyCodeInput(context,modules,extras,pending,data)
    if not modules.tabs or not modules.tabs.IsActive("OssuaryCodeGate") or pending.submitted then return end
    local gui = playerGui:FindFirstChild("OssuaryCodeGate")
    local frame = gui and gui:FindFirstChild("Frame")
    local collection = frame and frame:FindFirstChild("Collection")
    local keys = collection and collection:FindFirstChild("Keys")
    if not keys then return end
    local order = missions.flagValue(modules.bunkerFlags,"OssuaryCode",nil)
    local layout = data.State.Alien and data.State.Alien.Layout
    if type(order) ~= "table" or #order ~= 3 or type(layout) ~= "table" then return end
    local index = pending.codeIndex or 1
    if os.clock() < (pending.nextKeyAt or 0) then return end
    local symbol = order[index]
    if type(symbol) ~= "number" or symbol%1 ~= 0 or symbol < 1 or symbol > 3 then return end
    local keyboardIndex = table.find(layout,symbol)
    local keyCode = keyboardIndex and ({Enum.KeyCode.One,Enum.KeyCode.Two,Enum.KeyCode.Three})[keyboardIndex]
    if missions.bountyGuiPress(context,keys:FindFirstChild("Key"..symbol),keyCode) then
        pending.codeIndex,pending.nextKeyAt = index+1,os.clock()+0.2
        if index == 3 then pending.submitted = true end
    end
end

function missions.bountyBonuses(context,room,modules)
    if not missions.isAlive(context) then return false end
    local data = missions.bountyRoomData(context,modules)
    if not data then return false end
    local extras = missions.bountyBonusState(context,room,modules)
    local pending = extras.pending
    if pending then
        if missions.bountyBonusConfirmed(pending.key,data,extras) then
            extras.done[pending.key] = true
            missions.bountyCloseBonus(context,modules)
            extras.pending,extras.quietUntil = nil,os.clock()+1.2
            return true
        end
        if os.clock()-pending.startedAt > 12 then
            missions.bountyCloseBonus(context,modules)
            extras.retryAt[pending.key],extras.pending = os.clock()+1.5,nil
            context.lastError = "Bonus sem confirmacao: "..pending.key
            return true
        end
        if pending.key == "Safe" then
            missions.setStatus(context,"Resolvendo o cofre do bunker")
            missions.bountySafeInput(context,modules,extras,pending)
        elseif pending.key == "Code" then
            missions.setStatus(context,"Resolvendo os simbolos da porta")
            missions.bountyCodeInput(context,modules,extras,pending,data)
        else
            missions.setStatus(context,"Aguardando confirmacao do bonus do bunker")
        end
        return true
    end
    local key,prompt = missions.bountyBonusPlan(data,extras,missions.bountyHasKeycard())
    if not key then return os.clock() < extras.quietUntil end
    if os.clock() < (extras.retryAt[key] or 0) then return true end
    if key == "Safe" and modules.dial.IsOpen() then return false end
    if key == "Code" and modules.tabs and modules.tabs.IsActive("OssuaryCodeGate") then return false end
    if key == "Vault" and not missions.bountyEquip(context,"AdminKeycard") then return false end
    local messages = {
        Battery="Pegando a bateria da sala extra",Socket="Instalando a bateria no receptor",
        BatteryLoot="Coletando o bau de bonus",Safe="Resolvendo o cofre do bunker",
        Code="Resolvendo os simbolos da porta",Treasure="Coletando o tesouro alienigena",
        Vault="Abrindo o cofre com o cartao",VaultGrab="Coletando a recompensa do cofre",
    }
    missions.setStatus(context,messages[key])
    extras.attempts[key] = (extras.attempts[key] or 0)+1
    extras.pending = {key=key,startedAt=os.clock()}
    extras.ownsSafe,extras.ownsCode = key == "Safe",key == "Code"
    local ok,result = pcall(missions.prompt,context,prompt)
    if not ok or not result then
        missions.bountyCloseBonus(context,modules)
        extras.pending,extras.retryAt[key] = nil,os.clock()+1.5
    end
    return true
end

function missions.bountyInside(context,contract,modules,storm)
    if not missions.isAlive(context) then return end
    local bounty = context.bounty
    local room = modules.state.Room()
    if not room or not room.Parent then missions.setStatus(context,"Aguardando o interior do bunker") return end
    if missions.bountyDodgeStep(context) then return end
    if contract.Stage ~= "Defeated" then
        bounty.lootStartedAt = nil
        missions.setStatus(context,"Enfrentando o alvo da cacada")
        local target = missions.bountyTarget(context,room,"BountyTargetSwing")
        if target then
            missions.bountyStrike(context,target,true)
        else
            missions.setStatus(context,"Aguardando o alvo ou a confirmacao da captura")
        end
        return
    end
    bounty.lootStartedAt = bounty.lootStartedAt or os.clock()
    local untilClosing = (tonumber(storm.DiscoveryEndsAt) or 0)-Workspace:GetServerTimeNow()
    local timeForLoot = contract.Shared or untilClosing > 14 or not storm.DiscoveryOpen
    local withinBudget = os.clock()-bounty.lootStartedAt < 120
    if timeForLoot and withinBudget and missions.bountyBonuses(context,room,modules) then return end
    local remaining = modules.contents.Remaining()
    if remaining > 0 and timeForLoot and withinBudget then
        local target = missions.bountyTarget(context,room,"BountySmashSwing")
        if target then
            missions.setStatus(context,"Coletando circuitos e nucleos do bunker")
            local health = target:GetAttribute("Health")
            if bounty.lootTarget ~= target or bounty.lootHealth ~= health then
                bounty.lootTarget,bounty.lootHealth,bounty.lootProgressAt = target,health,os.clock()
            elseif os.clock()-(bounty.lootProgressAt or 0) > 8 then
                bounty.skipLoot[target] = os.clock()+30
                bounty.lootTarget = nil
                return
            end
            missions.bountyStrike(context,target,false)
            return
        end
        if os.clock()-bounty.lootStartedAt < 5 then return end
    end
    if os.clock() < (bounty.nextExit or 0) then return end
    missions.bountyCloseBonus(context,modules)
    missions.setStatus(context,"Saindo do bunker para entregar a cacada")
    missions.releaseMovement(context)
    local tool = bounty.ownedTool
    if tool and tool.Parent == localPlayer.Character then
        local _,humanoid = getCharacterParts()
        if humanoid then humanoid:UnequipTools() end
    end
    bounty.nextExit = os.clock()+9
    if missions.isAlive(context) then modules.entry.RequestExit() end
end

function missions.bountyStep(context,profile)
    local modules = missions.bountyModules(context)
    if not modules then missions.setStatus(context,"Aguardando os sistemas das cacadas") return end
    local bounty = context.bounty
    missions.bountyWatchFight(context,modules)
    local character,humanoid = getCharacterParts()
    if not character or not humanoid or humanoid.Health <= 0 then
        missions.releaseMovement(context)
        missions.setStatus(context,"Aguardando personagem para retomar a cacada")
        return
    end
    if bounty.character ~= character then
        bounty.character,bounty.readyAt = character,os.clock()+2
        bounty.ownedTool = nil
    end
    if os.clock() < bounty.readyAt then return end
    local storm = modules.storm.Read()
    local contract = modules.state.Get()
    if modules.state.Paused() and not modules.state.Inside() then
        missions.releaseMovement(context)
        missions.setStatus(context,"Cacada pausada durante a invasao do evento")
        return
    end
    if not contract then missions.setStatus(context,"Aguardando o contrato da cacada") return end
    if bounty.contractId ~= contract.Id then
        missions.bountyCloseBonus(context,modules)
        missions.bountyStopWeaponSwaps(context)
        bounty.extras,bounty.dodge,bounty.rotation = nil,nil,nil
        bounty.contractId = contract.Id
        bounty.lootStartedAt,bounty.lootTarget,bounty.nextExit,bounty.nextEnter = nil,nil,nil,nil
        table.clear(bounty.skipLoot)
    end
    if modules.state.Inside() then
        missions.bountyInside(context,contract,modules,storm)
        return
    end
    if contract.Stage == "Defeated" then
        if modules.state.TurnInDue() then
            missions.setStatus(context,"Entregando a cacada ao Gunner")
            if missions.bountyGunner(context) then missions.bountyAct(context,"TurnIn") end
        else
            missions.releaseMovement(context)
            missions.setStatus(context,"Aguardando a proxima janela de cacadas")
        end
        return
    end
    if contract.Stage == "Inside" then
        missions.releaseMovement(context)
        missions.setStatus(context,"Aguardando entrada ou retorno ao bunker")
        return
    end
    if not contract.GunnerMet then
        missions.setStatus(context,"Encontrando o Gunner para iniciar as cacadas")
        if missions.bountyGunner(context) then missions.bountyAct(context,"GunnerMet") end
        return
    end
    if not storm.DiscoveryOpen then
        missions.releaseMovement(context)
        local remaining = math.max(0,(tonumber(storm.NextAt) or 0)-Workspace:GetServerTimeNow())
        missions.setStatus(context,string.format("Proxima tempestade em %d:%02d",math.ceil(remaining)//60,math.ceil(remaining)%60))
        return
    end
    if contract.Stage == "None" then
        missions.setStatus(context,"Aguardando o Gunner liberar o proximo contrato")
        return
    end
    if not modules.contract.KitHeld(contract) then
        missions.setStatus(context,"Pegando o detector e a pa com o Gunner")
        if missions.bountyGunner(context) then missions.bountyAct(context,"ClaimKit") end
        return
    end
    local position = modules.contract.SpotOf(contract)
    if not position then missions.setStatus(context,"Aguardando a localizacao do bunker") return end
    if contract.Stage == "Tracking" then
        if not modules.detector.IsRevealed() then
            missions.setStatus(context,"Localizando o bunker com o detector")
            if missions.bountyEquip(context,"Detector") and missions.go(context,position,4) then missions.sleep(context,0.3) end
            return
        end
        missions.setStatus(context,"Escavando a entrada do bunker")
        local shovel = missions.bountyEquip(context,"Shovel")
        if shovel and missions.go(context,position,4) and missions.isAlive(context) then
            local interval = missions.flagValue(modules.huntFlags,"DigMinIntervalSeconds",0.55)+0.1
            if os.clock() >= (bounty.nextDig or 0) then
                bounty.nextDig = os.clock()+interval
                pcall(function() shovel:Activate() end)
            end
        end
    elseif contract.Stage == "Dug" then
        missions.bountyUnlock(context,contract,modules)
    elseif contract.Stage == "Unlocked" then
        local anchor = modules.hatch.Anchor()
        if not anchor or os.clock() < (bounty.nextEnter or 0) then return end
        missions.setStatus(context,"Entrando no bunker da cacada")
        if missions.go(context,missions.position(anchor),5) then
            if not missions.isAlive(context) then return end
            bounty.nextEnter = os.clock()+10
            missions.releaseMovement(context)
            modules.entry.Request(anchor)
            missions.sleep(context,1)
        end
    end
end


function missions.start(id)
    if missions.current then
        if missions.current.id == id then missions.stop("Missao interrompida") end
        return
    end
    if missions.retiring or cleaned then return end
    local ready, reason = missions.availability(id,missions.profile())
    if not ready then missions.rows[id].lastStatus = reason missions.refresh(os.clock(),true) return end
    if troll.active then troll.disable("Troll interrompido por outra automacao") end
    if autoFarm.active or autoSteal.active or grabDropControl.autoActive or plantAll.running or flag("AutoEventsEnabled") or flag("AutoFishingEnabled") then
        missions.rows[id].lastStatus = "Desative as outras automacoes para iniciar a missao"
        missions.refresh(os.clock(),true)
        return
    end
    if flag("SpeedEnabled") then gui:SetAttribute("SpeedEnabled",false) end
    missions.generation += 1
    local context = {
        id=id, generation=missions.generation, status="Iniciando missao", pendingCalls=0,
        failures=0, skipEggs={}, loadedPets={},
    }
    missions.current = context
    missions.rows[id].lastStatus = nil
    missions.refresh(os.clock(),true)
    task.spawn(function()
        local ok, problem = xpcall(function()
            while missions.isAlive(context) do
                local profile = missions.profile()
                if missions.completed(id,profile) then missions.stop("Missao concluida") return end
                local available, blocked = missions.availability(id,profile)
                if not available then missions.setStatus(context,blocked)
                elseif id == "bounty" then missions.bountyStep(context,profile)
                elseif id == "lab" then missions.labStep(context,profile)
                elseif id == "echo" then missions.echoStep(context,profile)
                elseif id == "wisp" then missions.wispStep(context,profile)
                else missions.dragonStep(context,profile) end
                if context.failures >= 5 then
                    missions.stop("Etapa recusada varias vezes. Tente novamente.")
                    return
                end
                missions.sleep(context,id == "bounty" and 0.15 or 0.7)
            end
        end,function(err) return tostring(err) end)
        if not ok then
            context.lastError = tostring(problem)
            warn("[Cpioa Missions] "..tostring(problem))
            if missions.isAlive(context) then missions.stop("Erro na missao. Tente novamente.") end
        end
    end)
end

do
    task.spawn(function()
        for _, path in ipairs({
            "Shared.Remotes", "Data.AbandonedLaboratory", "Data.GhostDogQuest", "Data.WispQuests",
            "Shared.Flags.HalloweenDimensionFlags", "Shared.Flags.GhostDogQuestFlags",
            "Shared.Util.HalloweenDimension", "Shared.Util.HalloweenDimensionEligibility", "Data.OnboardingQuestline",
            "Shared.BountyHunt.Event", "Shared.BountyHunt.Storm",
        }) do
            if cleaned then return end
            missions.requireModule(path)
        end
        if not cleaned then missions.loaded = true missions.refresh(os.clock(),true) end
    end)
    for _, attribute in ipairs({"AutoFarmEnabled","AutoStealEnabled","AutoEventsEnabled","AutoFishingEnabled","SpeedEnabled"}) do
        table.insert(connections,gui:GetAttributeChangedSignal(attribute):Connect(function()
            if missions.current and flag(attribute) then missions.stop("Missao interrompida por outra automacao") end
        end))
    end
end


function troll.setStatus(message)
    if cleaned or not troll.statusLabel or not troll.statusLabel.Parent then return end
    if troll.status ~= message then troll.status=message troll.statusLabel.Text=message end
end

function troll.isAlive(generation)
    return not cleaned and gui.Parent ~= nil and troll.active and troll.generation == generation and flag("TrollEnabled")
end

function troll.sleep(seconds,generation)
    local deadline = os.clock()+seconds
    while troll.isAlive(generation) and os.clock() < deadline do task.wait(math.min(0.05,deadline-os.clock())) end
    return troll.isAlive(generation)
end

function troll.releaseMovement(generation)
    if troll.movingGeneration ~= generation then return end
    troll.moving,troll.movingGeneration = false,nil
    if not autoSteal.lockedAc and not autoFarm.validationLocked and not missions.moving then pcall(setAcValidationLock,false) end
    if syncAntiCheatBypass then pcall(syncAntiCheatBypass) end
end

function troll.stop(message)
    local generation = troll.generation
    troll.active,troll.generation = false,generation+1
    for _,link in ipairs(troll.links) do pcall(function() link:Disconnect() end) end
    table.clear(troll.links)
    troll.target,troll.rotation,troll.snapshot = nil,nil,nil
    troll.releaseMovement(generation)
    local tool,character = troll.ownedTool,troll.ownedCharacter
    troll.ownedTool,troll.ownedCharacter = nil,nil
    if tool and character == localPlayer.Character and tool.Parent == character then
        local _,humanoid = getCharacterParts()
        if humanoid then pcall(function() tool:Deactivate() humanoid:UnequipTools() end) end
    end
    troll.setStatus(message or "Troll desativado")
end

function troll.disable(message)
    troll.stop(message)
    if gui.Parent and flag("TrollEnabled") then troll.stopReason=message gui:SetAttribute("TrollEnabled",false) end
end

function troll.load()
    if troll.modules then return troll.modules end
    local modules = {}
    for key,path in pairs({state="Client.EggState",guard="Client.ToolGameplayGuard",ragdoll="Shared.Modules.Ragdoll",
        gears="Data.Gears",config="Shared.Modules.BatController.Config",balance="Shared.Flags.GameplayBalance"}) do
        modules[key] = missions.requireModule(path)
        if not modules[key] then return nil end
    end
    troll.modules = modules
    return modules
end

function troll.playerParts(player)
    local character = player and player.Character
    local root = character and character:FindFirstChild("HumanoidRootPart")
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    if not character or not root or not root:IsA("BasePart") or not humanoid or humanoid.Health <= 0 then return nil end
    return character,humanoid,root
end

function troll.blocked(player)
    if not player or not player.Parent or not player:IsDescendantOf(Players) or Workspace:GetAttribute("PvPDisabled") == true then return true end
    local character = player.Character
    for _,name in ipairs({"PvPDisabled","InBossArena","InScrambleArena","InPumpkinArena","InBountyBunker","InBountyBreach","InRareUFO"}) do
        if player:GetAttribute(name) == true or (character and character:GetAttribute(name) == true) then return true end
    end
    return false
end

function troll.eligible(player)
    if not player or player.UserId == localPlayer.UserId or troll.blocked(player) then return false end
    local character,_,root = troll.playerParts(player)
    if not character then return false end
    local modules = troll.modules
    local ok,valid = pcall(function()
        return modules.guard.IsInsideArena(player) and not modules.guard.IsInsideSafeZone(player)
            and not modules.ragdoll.IsRagdolled(character)
    end)
    if not ok or not valid then return false end
    return true,root
end

function troll.carriedRecord(uid,userId)
    local ok,record = pcall(troll.modules.state.ReadFieldEgg,uid)
    if not ok or type(record) ~= "table" or record.Uid ~= uid or record.State ~= "Carried" or record.CarrierUserId ~= userId then return nil end
    return record
end

function troll.ownsTarget(target,generation)
    if not troll.isAlive(generation) or not target or target.player.Character ~= target.character then return false end
    if not target.player.Parent or not target.player:IsDescendantOf(Players) then return false end
    return troll.carriedRecord(target.uid,target.player.UserId) ~= nil
end

function troll.targetValid(target,generation)
    if not troll.ownsTarget(target,generation) then return false end
    return troll.eligible(target.player)
end

function troll.chooseTarget(generation)
    if not troll.isAlive(generation) then return nil end
    local _,_,root = getCharacterParts()
    if not root then return nil end
    if troll.target and troll.ownsTarget(troll.target,generation) then return troll.target end
    if troll.dirty or not troll.snapshot or os.clock() >= (troll.nextSnapshot or 0) then
        local ok,snapshot = pcall(troll.modules.state.ReadFieldEggs)
        if not ok or type(snapshot) ~= "table" or type(snapshot.Records) ~= "table" then return nil end
        troll.snapshot,troll.nextSnapshot,troll.dirty = snapshot,os.clock()+0.3,false
    end
    local best,bestDistance
    for _,record in pairs(troll.snapshot.Records) do
        if record.State == "Carried" and type(record.Uid) == "string" and type(record.CarrierUserId) == "number"
            and record.CarrierUserId ~= localPlayer.UserId then
            local player = Players:GetPlayerByUserId(record.CarrierUserId)
            local eligible,targetRoot = troll.eligible(player)
            if eligible then
                local distance = (targetRoot.Position-root.Position).Magnitude
                if not bestDistance or distance < bestDistance then
                    best,bestDistance = {player=player,uid=record.Uid,character=player.Character,startedAt=os.clock()},distance
                end
            end
        end
    end
    return best
end

function troll.follow(target,generation)
    if not troll.ownsTarget(target,generation) then
        if troll.isAlive(generation) and troll.target == target then troll.target=nil troll.releaseMovement(generation) end
        return false
    end
    local valid,targetRoot = troll.targetValid(target,generation)
    local character,humanoid,root = getCharacterParts()
    local ownCarry = autoSteal.safeReadCarry(troll.modules.state)
    if not valid or not root or not humanoid or troll.blocked(localPlayer) or not ownCarry or ownCarry.IsCarrying then
        troll.releaseMovement(generation)
        return false
    end
    local facing = targetRoot.CFrame.LookVector
    local direction = Vector3.new(facing.X,0,facing.Z)
    direction = direction.Magnitude > 0.1 and direction.Unit or Vector3.new(1,0,0)
    local position = targetRoot.Position-direction*2.5
    if (position-root.Position).Magnitude <= 0.45 then return true end
    if not troll.targetValid(target,generation) or localPlayer.Character ~= character then return false end
    local beginMovement = troll.movingGeneration ~= generation
    troll.moving,troll.movingGeneration = true,generation
    local ok,problem = pcall(function()
        if beginMovement then
            setAcValidationLock(true)
            if syncAntiCheatBypass then syncAntiCheatBypass() end
        end
        root.Anchored = false
        humanoid.Sit,humanoid.PlatformStand = false,false
        humanoid:Move(Vector3.zero,false)
        root.AssemblyLinearVelocity,root.AssemblyAngularVelocity = Vector3.zero,Vector3.zero
        root.CFrame = CFrame.lookAt(position,Vector3.new(targetRoot.Position.X,position.Y,targetRoot.Position.Z))
    end)
    if not ok then troll.lastError=tostring(problem) return false end
    if not troll.isAlive(generation) then return false end
    troll.followUpdates = (troll.followUpdates or 0)+1
    return true
end

function troll.approach(target,generation)
    local character,_,root = getCharacterParts()
    if not troll.follow(target,generation) or not troll.sleep(0.03,generation) then return false end
    if localPlayer.Character ~= character or not troll.targetValid(target,generation) then return false end
    local valid,targetRoot = troll.targetValid(target,generation)
    return valid and root and (targetRoot.Position-root.Position).Magnitude <= 6
end

function troll.weapons(character,backpack)
    local rotation = troll.rotation
    local list = {}
    for _,container in ipairs({character,backpack}) do
        for _,tool in ipairs(container:GetChildren()) do
            if tool:IsA("Tool") and tool:GetAttribute("IsBat") == true then
                if not rotation.order[tool] then rotation.sequence+=1 rotation.order[tool]=rotation.sequence end
                table.insert(list,tool)
            end
        end
    end
    table.sort(list,function(a,b) return rotation.order[a] < rotation.order[b] end)
    return list
end

function troll.canSwing(target,tool,generation)
    local valid,targetRoot = troll.targetValid(target,generation)
    local character,_,root = getCharacterParts()
    if not valid or not root or tool.Parent ~= character or troll.blocked(localPlayer) then return false end
    local modules = troll.modules
    local carrying = autoSteal.safeReadCarry(modules.state)
    if not carrying or carrying.IsCarrying then return false end
    local ok,allowed = pcall(function()
        return modules.guard.IsInsideArena(localPlayer) and not modules.guard.IsInsideSafeZone(localPlayer)
            and not modules.ragdoll.IsRagdolled(character)
    end)
    if not ok or not allowed then return false end
    local gear = modules.gears.Directory[tool:GetAttribute("GearName")]
    local data = gear and gear.BatControllerData
    if not data then return false end
    local range = (tonumber(modules.config.Range) or 15)+(tonumber(data.RangeBonus) or 0)
    local distance = (targetRoot.Position-root.Position).Magnitude
    if distance > range then return false end
    for _,player in ipairs(Players:GetPlayers()) do
        if player ~= target.player then
            local eligible,other = troll.eligible(player)
            if eligible and (other.Position-root.Position).Magnitude < distance+0.05 then return false end
        end
    end
    return true
end

function troll.attack(target,generation)
    if not troll.approach(target,generation) then return end
    local character,humanoid = getCharacterParts()
    local backpack = localPlayer:FindFirstChildOfClass("Backpack")
    if not character or not humanoid or not backpack then return end
    if not troll.rotation or troll.rotation.character ~= character then
        troll.rotation={character=character,order=setmetatable({},{__mode="k"}),readyAt=setmetatable({},{__mode="k"}),sequence=0}
    end
    local rotation = troll.rotation
    local tools = troll.weapons(character,backpack)
    if #tools == 0 then troll.setStatus("Equipe uma arma de combate") return end
    local balance = troll.modules.balance
    local interval = math.max(tonumber(balance.BatServer.PLAYER_COOLDOWN) or 0.7,tonumber(balance.BatClient.CLIENT_COOLDOWN) or 0.6)+0.04
    local cap = math.max(0,tonumber(balance.BatServer.MAX_BATS_ON_COOLDOWN) or 4)
    local start = (table.find(tools,rotation.lastTool) or 0)%#tools+1
    local function cooling(tool)
        return os.clock() < (rotation.readyAt[tool] or 0) or Workspace:GetServerTimeNow() < (tonumber(tool:GetAttribute("CooldownEndTime")) or 0)
    end
    for offset=0,#tools-1 do
        if not troll.targetValid(target,generation) or localPlayer.Character ~= character then return end
        local tool = tools[(start+offset-1)%#tools+1]
        if (tool.Parent ~= character and tool.Parent ~= backpack) or cooling(tool) then continue end
        local count = 0
        for _,other in ipairs(tools) do if other ~= tool and cooling(other) then count+=1 end end
        if count >= cap then continue end
        if tool.Parent ~= character then
            troll.ownedTool,troll.ownedCharacter = tool,character
            local ok = pcall(function() humanoid:EquipTool(tool) end)
            if not ok then continue end
            if not troll.sleep(0.08,generation) then return end
        end
        if not troll.follow(target,generation) or not troll.canSwing(target,tool,generation) or localPlayer.Character ~= character then return end
        if cooling(tool) then continue end
        rotation.readyAt[tool],rotation.lastTool = os.clock()+interval,tool
        local ok = pcall(function() tool:Activate() end)
        if not troll.isAlive(generation) then return end
        if ok then troll.swings+=1 end
        if not troll.sleep(0.05,generation) then return end
    end
end

function troll.start()
    if cleaned or troll.active or not flag("TrollEnabled") then return end
    local requestedGeneration = troll.generation
    local modules = troll.load()
    if cleaned or not flag("TrollEnabled") or troll.generation ~= requestedGeneration then return end
    if not modules then troll.disable("Aguardando os sistemas do Troll") return end
    if missions.current then missions.stop("Missao interrompida por outra automacao") end
    if missions.retiring then troll.disable("Finalizando a acao anterior") return end
    if autoFarm.active then autoFarm.disable("Farm interrompido por outra opcao") end
    if grabDropControl.autoActive then grabDropControl.stopAuto("Auto interrompido por outra automacao") end
    for _,name in ipairs({"AutoFarmEnabled","AutoStealEnabled","AutoEventsEnabled","AutoFishingEnabled","SpeedEnabled"}) do
        if flag(name) then gui:SetAttribute(name,false) end
    end
    if autoSteal.active or autoSteal.manualUid then autoSteal.stop(true) end
    troll.generation+=1
    local generation = troll.generation
    troll.active,troll.target,troll.rotation,troll.snapshot,troll.dirty = true,nil,nil,nil,true
    troll.skipUntil,troll.swings,troll.followUpdates = {},0,0
    troll.setStatus("Aguardando jogadores carregarem ovos")
    local function dirty() if troll.isAlive(generation) then troll.dirty=true end end
    for _,signal in ipairs({troll.modules.state.FieldShifted,troll.modules.state.FieldRefreshed,troll.modules.state.FieldGone}) do
        if signal then table.insert(troll.links,signal:Connect(dirty)) end
    end
    table.insert(troll.links,Players.PlayerRemoving:Connect(dirty))
    table.insert(troll.links,RunService.Heartbeat:Connect(function()
        if not troll.isAlive(generation) or not troll.target then return end
        local ok,problem = pcall(troll.follow,troll.target,generation)
        if not ok and troll.isAlive(generation) then troll.lastError=tostring(problem) troll.disable("Troll: erro. Ative novamente.") end
    end))
    task.spawn(function()
        local ok,problem = xpcall(function()
            while troll.isAlive(generation) do
                local _,humanoid = getCharacterParts()
                local ownCarry = autoSteal.safeReadCarry(troll.modules.state)
                if not humanoid then troll.releaseMovement(generation) troll.setStatus("Aguardando personagem")
                elseif troll.blocked(localPlayer) then troll.releaseMovement(generation) troll.setStatus("Aguardando area com combate liberado")
                elseif not ownCarry then troll.releaseMovement(generation) troll.setStatus("Aguardando estado dos ovos")
                elseif ownCarry.IsCarrying then troll.releaseMovement(generation) troll.setStatus("Solte ou entregue o ovo atual primeiro")
                else
                    local previous = troll.target
                    local target = troll.chooseTarget(generation)
                    if previous and not troll.carriedRecord(previous.uid,previous.player.UserId) then troll.setStatus("Ovo solto; aguardando outro alvo") end
                    troll.target = target
                    if target then
                        troll.setStatus(string.format("Alvo com ovo: %s",target.player.DisplayName or target.player.Name))
                        troll.attack(target,generation)
                    else
                        troll.releaseMovement(generation)
                        troll.setStatus("Aguardando jogadores carregarem ovos")
                    end
                end
                if not troll.sleep(0.08,generation) then return end
            end
        end,tostring)
        if not ok and troll.isAlive(generation) then troll.lastError=tostring(problem) troll.disable("Troll: erro. Ative novamente.") end
    end)
end

table.insert(connections,gui:GetAttributeChangedSignal("TrollEnabled"):Connect(function()
    if flag("TrollEnabled") then troll.start() else troll.stop(troll.stopReason) troll.stopReason=nil end
end))
for _,name in ipairs({"AutoFarmEnabled","AutoStealEnabled","AutoEventsEnabled","AutoFishingEnabled","SpeedEnabled"}) do
    table.insert(connections,gui:GetAttributeChangedSignal(name):Connect(function()
        if troll.active and flag(name) then troll.disable("Troll interrompido por outra automacao") end
    end))
end

local stealPetsPanel = {
    icons = {}, links = {}, rows = {}, items = {}, dirty = true,
    open = false, nextRefresh = 0, nextLayout = 0, rateEpoch = 0,
    effects = {}, billionOnly = false,
}
do
    local ui = stealPetsPanel
    local function connect(signal, callback)
        local link = signal:Connect(callback)
        table.insert(ui.links, link)
        return link
    end
    local function caption(root, value)
        if root:IsA("TextLabel") or root:IsA("TextButton") then
            root.Text, root.AutoLocalize = value, false
        end
        for _, object in ipairs(root:GetDescendants()) do
            if object:IsA("TextLabel") or object:IsA("TextButton") then
                object.Text, object.AutoLocalize = value, false
            end
        end
    end
    local function stripScripts(root)
        for _, object in ipairs(root:GetDescendants()) do
            if object:IsA("LuaSourceContainer") then object:Destroy() end
        end
    end
    local function animateButton(button)
        if ui.buttonFX and not ui.effects[button] then
            ui.effects[button] = ui.buttonFX(button, 1.08)
        end
    end
    local function releaseButton(button)
        local release = ui.effects[button]
        if release then release() ui.effects[button] = nil end
    end
    local function closeDockInstant()
        if not ui.dock then return end
        -- SetOpen(false) returns early during an exit. Balance a synchronous
        -- reopen to cancel that tween without consuming another dock's escort.
        if not ui.dock:IsOpen() then ui.dock:SetOpen(true, true) end
        ui.dock:SetOpen(false, true)
    end
    function ui.invalidate()
        ui.dirty, ui.nextRefresh = true, 0
    end
    function ui.message(message)
        ui.lastMessage = tostring(message)
    end
    function ui.setBillionFilter(value)
        ui.billionOnly = value == true
        if ui.filterGradient then
            ui.filterGradient.Color = ui.billionOnly
                and ColorSequence.new(Color3.fromRGB(35,150,62), Color3.fromRGB(73,218,100))
                or ui.filterDefaultGradient
        elseif ui.filterButton then
            ui.filterButton.BackgroundColor3 = ui.billionOnly
                and Color3.fromRGB(43,180,75) or ui.filterDefaultColor
        end
        if ui.scroll then ui.scroll.CanvasPosition = Vector2.zero end
        ui.invalidate()
        ui.refresh(os.clock())
    end
    function ui.setOpen(value, instant)
        value = value == true and flag("StealPetsPanelEnabled")
        ui.open = value
        if value then
            ui.invalidate()
            ui.refresh(os.clock())
        end
        if ui.dock then
            if not value and instant then closeDockInstant()
            else ui.dock:SetOpen(value, instant) end
        elseif ui.screen then
            ui.screen.Enabled = value
        end
    end
    function ui.cancel()
        if autoSteal.manualUid and not autoSteal.testRun then
            autoSteal.stop(true)
            ui.message("Coleta cancelada")
        end
    end
    function ui.select(uid)
        if not uid or autoSteal.manualUid then return false, "Aguarde a coleta atual" end
        local ok, reason = autoSteal.requestSingle(uid)
        ui.message(ok and "Coletando o ovo selecionado..." or reason)
        ui.nextRefresh = 0
        ui.refresh(os.clock())
        return ok, reason
    end
    local function shortNumber(value)
        if ui.numbers then return ui.numbers.FormatCompact(value, ".#") end
        return formatCompactNumber(value)
    end
    local function estimate(record)
        local save = eggs.saveMod and eggs.saveMod.Peek()
        local mutations = eggs.getMutations(record)
        if ui.mutations then mutations = ui.mutations.Sanitize(record.Mutations, record.BaseMutation) end
        local item = {Category=record.AssetCategory, Scale=math.max(record.AssetScale or 1, 0.002), Mutations=mutations}
        if ui.earnings then
            local ok, rate = pcall(ui.earnings.LiveRatePerSecond, item,
                save and save.Gamepasses, save and save.Products, localPlayer)
            if ok and type(rate) == "number" and rate == rate and rate >= 0 and rate < math.huge then
                return rate, mutations
            end
        end
        return eggs.getIncome(record, item.Scale, mutations), mutations
    end
    function ui.buildItems()
        local list = {}
        local directory = eggs.assetsMod and eggs.assetsMod.Directory or {}
        for uid, record in pairs(eggs.byUid) do
            if (record.State == "Slot" or record.State == "Dropped") and type(record.AssetCategory) == "string" then
                local catalog = directory[record.AssetCategory]
                local rank = eggs.getMeta(record.AssetCategory)
                local income, mutations = estimate(record)
                local rarity = catalog and catalog.Rarity
                if not ui.billionOnly or income >= 1000000000 then
                    table.insert(list, {uid=uid, record=record, rank=rank, rate=income, mutations=mutations,
                        gradient=rarity and rarity.RarityGradient,
                        color=rarity and rarity.Color or Color3.new(1,1,1),
                        name=catalog and catalog.DisplayName or record.AssetCategory,
                        icon=catalog and catalog.Icon or ""})
                end
            end
        end
        table.sort(list, function(a,b)
            if a.rank ~= b.rank then return a.rank > b.rank end
            if a.rate ~= b.rate then return a.rate > b.rate end
            return a.uid < b.uid
        end)
        ui.items = list
        ui.rateEpoch += 1
        ui.dirty = false
        if ui.title then caption(ui.title, string.format("%d Pets", #list)) end
        if ui.empty then
            ui.empty.Text = ui.billionOnly and "Nenhum pet com $1B/s ou mais" or "Nenhum ovo disponivel"
            ui.empty.Visible = #list == 0
        end
        if ui.scroll then
            ui.scroll.CanvasSize = UDim2.fromOffset(0, #list * ui.rowHeight + 8)
            local maximum = math.max(0, #list * ui.rowHeight + 8 - ui.scroll.AbsoluteSize.Y)
            if ui.scroll.CanvasPosition.Y > maximum then
                ui.scroll.CanvasPosition = Vector2.new(0, maximum)
            end
        end
    end
    local function bindRow(row, item, index)
        row.uid = item.uid
        row.root.Name = "StealPet_" .. item.uid
        row.root.Position = UDim2.fromOffset(4, (index - 1) * ui.rowHeight + 4)
        row.root.Size = UDim2.new(1, -12, 0, ui.rowHeight - 6)
        row.root.Visible = true
        local key = item.uid .. ":" .. ui.rateEpoch
        if row.key ~= key then
            local income, mutations = item.rate, item.mutations
            local label = tostring(item.name)
            if type(label) ~= "string" or label == "" then label = item.record.AssetCategory end
            if #mutations > 0 then
                local names = {}
                for _, mutation in ipairs(mutations) do
                    names[#names+1] = ui.mutations and ui.mutations.LabelOf(mutation) or tostring(mutation)
                end
                label = table.concat(names, " + ") .. " " .. label
            end
            caption(row.label, label .. "\n($" .. shortNumber(income) .. "/s)")
            row.icon.Image = item.icon
            row.key = key
        end
        if not row.paletteLoaded or row.gradient ~= item.gradient or row.color ~= item.color then
            local color = typeof(item.color) == "Color3" and item.color or Color3.new(1,1,1)
            local labels = {row.label}
            for _, label in ipairs(row.label:GetDescendants()) do
                if label:IsA("TextLabel") then labels[#labels+1] = label end
            end
            for _, label in ipairs(labels) do
                if ui.swapGradient then ui.swapGradient(label, item.gradient) end
                label.TextColor3 = item.gradient and Color3.new(1,1,1) or color
            end
            row.paletteLoaded, row.gradient, row.color = true, item.gradient, item.color
        end
        local busy = autoSteal.manualUid ~= nil
        local ignored = autoSteal.leftDropped and autoSteal.leftDropped[item.uid]
        row.action.Active = not busy and not ignored
        row.action.AutoButtonColor = not busy and not ignored
        local state = busy and (autoSteal.manualUid == item.uid and (autoSteal.dropOnlyUid and "Dropando" or "Coletando") or "Aguarde")
            or (ignored and "Ignorado" or "Steal")
        if row.actionState ~= state then caption(row.action, state) row.actionState = state end

    end
    function ui.renderRows()
        if not ui.open or not ui.scroll then return end
        local top = math.max(0, ui.scroll.CanvasPosition.Y)
        local first = math.max(1, math.floor(top / ui.rowHeight))
        local needed = math.min(#ui.rows, math.ceil(ui.scroll.AbsoluteSize.Y / ui.rowHeight) + 2)
        for slot, row in ipairs(ui.rows) do
            local index = first + slot - 1
            local item = slot <= needed and ui.items[index] or nil
            if item then bindRow(row, item, index)
            else row.uid = nil row.root.Visible = false end
        end
    end
    function ui.refresh(now)
        if not ui.open or now < ui.nextRefresh then return end
        ui.nextRefresh = now + 0.20
        if ui.dirty or now >= (ui.nextRate or 0) then
            ui.buildItems()
            ui.nextRate = now + 1
        end
        if ui.cancelButton then ui.cancelButton.Visible = autoSteal.manualUid ~= nil and autoSteal.testRun == nil end
        local outcome = autoSteal.lastSingleResult
        if outcome and outcome ~= ui.outcome then ui.outcome = outcome ui.message(outcome.message) end
        if ui.title then caption(ui.title, string.format("%d Pets", #ui.items)) end
        ui.renderRows()
    end
    function ui.addIcon(variant)
        local hud = playerGui:FindFirstChild("HUD")
        local frame = hud and hud:FindFirstChild(variant)
        local buttons = frame and frame:FindFirstChild("RightButtons")
        local eggsButton = buttons and buttons:FindFirstChild("EggsButton")
        local petsButton = buttons and buttons:FindFirstChild("PetsButton")
        if not eggsButton or not petsButton then return end
        local current = ui.icons[variant]
        if current and current.Parent == buttons then
            current.LayoutOrder = eggsButton.LayoutOrder - 1
            current.Visible = flag("StealPetsPanelEnabled")
            return
        end
        if current then releaseButton(current) current:Destroy() end
        local icon = petsButton:Clone()
        stripScripts(icon)
        icon.Name = "CpioaStealPetsButton"
        icon.LayoutOrder = eggsButton.LayoutOrder - 1
        icon.Visible = flag("StealPetsPanelEnabled")
        icon.Active, icon.Selectable = true, true
        for _, child in ipairs(icon:GetDescendants()) do
            if child:IsA("UIScale") and child.Name == "PressScale" then child.Scale = 1 end
        end
        connect(icon.Activated, function() ui.setOpen(not ui.open) end)
        icon.Parent = buttons
        i18n.watchRoot(icon)
        animateButton(icon)
        ui.icons[variant] = icon
    end
    function ui.bindDock()
        if not ui.slideDock then return end
        local icons = {}
        for _, variant in ipairs({"GameHUD", "TradmilHud"}) do
            local icon = ui.icons[variant]
            if icon and icon.Parent then icons[#icons+1] = icon end
        end
        local parents = ui.slideDock.EscortFramesOf(icons)
        local unchanged = ui.escortParents and #ui.escortParents == #parents
        if unchanged then
            for i, parent in ipairs(parents) do
                if ui.escortParents[i] ~= parent then unchanged = false break end
            end
        end
        if unchanged and ui.dock then return end
        closeDockInstant()
        ui.frame.Position = ui.home
        ui.escortParents = parents
        ui.dock = ui.slideDock.new(ui.screen, ui.frame, parents)
        -- The native dock's initial false transition decrements escort counts.
        -- Pair initial transitions so existing open panels retain ownership.
        ui.dock:SetOpen(true, true)
        if not ui.open then ui.dock:SetOpen(false, true) end
    end
    function ui.initialize()
        local native = playerGui:FindFirstChild("ActivePets")
        local nativeFrame = native and native:FindFirstChild("Frame")
        local nativeScroll = nativeFrame and nativeFrame:FindFirstChild("ScrollingFrame")
        local template = nativeScroll and nativeScroll:FindFirstChild("Template")
        if not nativeFrame or not template then return false end
        local modules = {
            earnings=ReplicatedStorage.Shared.Util:FindFirstChild("AssetEarnings"),
            mutations=ReplicatedStorage.Shared.Modules:FindFirstChild("Mutations"),
            numbers=ReplicatedStorage.Packages.FormatNumber:FindFirstChild("Simple"),
            swapGradient=ReplicatedStorage.Shared.Utils:FindFirstChild("SwapGradient"),
            buttonFX=ReplicatedStorage.Client.UI.VFX:FindFirstChild("ButtonFX"),
            slideDock=ReplicatedStorage.Client.UI:FindFirstChild("SlideDock"),
        }
        for key, module in pairs(modules) do
            if module then local ok, value = pcall(require, module) if ok then ui[key] = value end end
        end
        local root = Instance.new("ScreenGui")
        root.Name, root.ResetOnSpawn = "CpioaStealPets", false
        root.IgnoreGuiInset, root.DisplayOrder = native.IgnoreGuiInset, native.DisplayOrder + 1
        root.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
        root.Enabled = false
        local frame = nativeFrame:Clone()
        stripScripts(frame)
        frame.Name = "Frame"
        frame.Visible = true
        frame.AnchorPoint = Vector2.new(1,0.5)
        frame.Position = UDim2.new(1,-20,0.52,0)
        ui.home = frame.Position
        frame.Parent = root
        local equipBest = frame:FindFirstChild("EquipBest")
        if equipBest then equipBest:Destroy() end
        local scroll = frame.ScrollingFrame
        for _, child in ipairs(scroll:GetChildren()) do
            if child:IsA("GuiObject") or child:IsA("UIListLayout") or child:IsA("UIGridLayout") then child:Destroy() end
        end
        scroll.AutomaticCanvasSize = Enum.AutomaticSize.None
        scroll.ElasticBehavior = Enum.ElasticBehavior.Never
        scroll.ScrollBarThickness = 5
        ui.screen, ui.frame, ui.scroll = root, frame, scroll
        ui.title, ui.cancelButton = frame.Header.Title, frame.Header.PlusEquip
        local filterButton = ui.cancelButton:Clone()
        stripScripts(filterButton)
        filterButton.Name = "BillionFilter"
        filterButton.AnchorPoint = Vector2.new(0.5,0.5)
        filterButton.Position = UDim2.fromScale(0.875,0.5)
        filterButton.Size = UDim2.fromScale(0.20,0.68)
        filterButton.Visible, filterButton.Active, filterButton.Selectable = true, true, true
        caption(filterButton,"B/s")
        filterButton.Parent = frame.Header
        ui.filterButton = filterButton
        ui.filterGradient = filterButton:FindFirstChildOfClass("UIGradient")
        ui.filterDefaultGradient = ui.filterGradient and ui.filterGradient.Color
        ui.filterDefaultColor = filterButton.BackgroundColor3
        connect(filterButton.Activated,function() ui.setBillionFilter(not ui.billionOnly) end)
        ui.cancelButton.AnchorPoint = Vector2.new(0.5,0.5)
        ui.cancelButton.Position = UDim2.fromScale(0.61,0.5)
        ui.cancelButton.Size = UDim2.fromScale(0.28,0.68)
        caption(ui.cancelButton, "Cancelar")
        ui.cancelButton.Visible = false
        connect(ui.cancelButton.Activated, ui.cancel)
        connect(frame.Close.Activated, function() ui.setOpen(false) end)
        ui.rowHeight = math.max(58, math.floor(template.AbsoluteSize.Y + 6))
        local empty = Instance.new("TextLabel")
        empty.Name, empty.BackgroundTransparency = "Empty", 1
        empty.Size, empty.Text = UDim2.new(1,-10,1,0), "Nenhum ovo disponivel"
        empty.TextColor3, empty.TextSize = Color3.new(1,1,1), 13
        empty.Font, empty.Parent = Enum.Font.GothamBold, scroll
        ui.empty = empty
        for i=1,14 do
            local row = template:Clone()
            stripScripts(row)
            row.Visible = false
            row:SetAttribute("PetListRowClone",nil)
            row.AutomaticSize = Enum.AutomaticSize.None
            local spacer = row.Spacer
            local holder = spacer.ButtonsHolder
            local action = holder.Unequip
            holder.Ride:Destroy()
            local layout = holder:FindFirstChildOfClass("UIListLayout")
            if layout then
                layout.FillDirection = Enum.FillDirection.Horizontal
                layout.SortOrder = Enum.SortOrder.LayoutOrder
                layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
                layout.VerticalAlignment = Enum.VerticalAlignment.Center
                layout.Padding = UDim.new(0.04,0)
            end
            action.Size = UDim2.new(0.9,0,0.8,0)
            action.LayoutOrder = 1
            action.Name, action.AutoLocalize = "Steal", false
            action.AnchorPoint = Vector2.new(0.5,0.5)
            action.Position = UDim2.fromScale(0.5,0.5)
            caption(action,"Steal")
            local data = {root=row, label=spacer.TextLabel, icon=spacer.Icon, action=action}
            connect(action.Activated,function()
                ui.select(data.uid)
            end)
            row.Parent = scroll
            animateButton(action)
            ui.rows[i] = data
        end
        connect(scroll:GetPropertyChangedSignal("CanvasPosition"),ui.renderRows)
        connect(scroll:GetPropertyChangedSignal("AbsoluteSize"),ui.renderRows)
        connect(gui:GetAttributeChangedSignal("StealPetsPanelEnabled"),function()
            ui.sync()
            if not flag("StealPetsPanelEnabled") then ui.cancel() end
        end)
        local save = eggs.saveMod
        if save and save.Changed then
            connect(save.Changed,function(field)
                if field=="Gamepasses" or field=="Products" then ui.rateEpoch+=1 end
            end)
        end
        root.Parent = playerGui
        i18n.watchRoot(root)
        ui.setBillionFilter(ui.billionOnly)
        animateButton(filterButton)
        animateButton(ui.cancelButton)
        animateButton(frame.Close)
        return true
    end
    function ui.sync()
        if cleaned then return end
        if not ui.screen and not ui.initialize() then return end
        ui.addIcon("GameHUD")
        ui.addIcon("TradmilHud")
        ui.bindDock()
        if not flag("StealPetsPanelEnabled") and (ui.open or ui.screen.Enabled) then ui.setOpen(false, true) end
    end
    function ui.tick(now)
        if now >= ui.nextLayout then ui.nextLayout = now + 0.5 ui.sync() end
        ui.refresh(now)
    end
    function ui.cleanup()
        closeDockInstant()
        for _, connection in ipairs(ui.links) do connection:Disconnect() end
        table.clear(ui.links)
        for button, release in pairs(ui.effects) do release() ui.effects[button] = nil end
        for _, icon in pairs(ui.icons) do icon:Destroy() end
        table.clear(ui.icons)
        if ui.screen then ui.screen:Destroy() end
        table.clear(ui.rows)
        table.clear(ui.items)
        ui.screen, ui.dock, ui.open = nil, nil, false
    end
    connect(gui:GetAttributeChangedSignal("StealPetsRevision"),ui.invalidate)
    ui.sync()
end


for _, attrName in ipairs({ "SpeedEnabled", "ObbyBypassEnabled", "AntiTrapEnabled", "InstantStealEnabled", "EggEspEnabled", "EggEspMissingIndex", "AutoStealEnabled", "FpsBoosterEnabled", "AntiAfkEnabled", "AutoEventsEnabled", "AutoFishingEnabled", "HideSkipGrowthEnabled", "AutoFarmEnabled" }) do
	table.insert(connections, gui:GetAttributeChangedSignal(attrName):Connect(function()
        if autoFarm.active and flag(attrName) and
            (attrName == "AutoStealEnabled" or attrName == "AutoEventsEnabled"
            or attrName == "AutoFishingEnabled" or attrName == "SpeedEnabled") then
            autoFarm.disable("Farm interrompido por outra opcao")
        end
		if attrName == "AntiTrapEnabled" then
			local _, humNow = getCharacterParts()
			applyHumanoidStunLock(humNow, flag("AntiTrapEnabled"))
			if flag("AntiTrapEnabled") then
				sweepTraps()
			else
				antiStun.lockUntil = 0
				antiStun.lockPos = nil
			end
		elseif attrName == "InstantStealEnabled" then
			eggs.sweepPrompts()
		elseif attrName == "EggEspEnabled" then
            eggs.invalidateEsp(true, true)
            if not flag("EggEspEnabled") then eggs.hideEspPool() end
		elseif attrName == "EggEspMissingIndex" then
            eggs.invalidateEsp(false, true)
            if flag("EggEspMissingIndex") and not flag("EggEspEnabled") then
                gui:SetAttribute("EggEspEnabled", true)
            end
        elseif attrName == "AutoFarmEnabled" then
            if flag("AutoFarmEnabled") then autoFarm.start() else autoFarm.stop("Farm desativado") end
		elseif attrName == "AutoStealEnabled" then
			if flag("AutoStealEnabled") then
				autoSteal.start()
			elseif not autoSteal.manualUid then
				autoSteal.stop(false)
			end
		elseif attrName == "FpsBoosterEnabled" then
			fpsBooster.sync()
		elseif attrName == "AntiAfkEnabled" then
			antiAfk.sync()
		elseif attrName == "AutoEventsEnabled" then
			autoEvents.sync()
		elseif attrName == "AutoFishingEnabled" then
			autoFish.sync()
		elseif attrName == "HideSkipGrowthEnabled" then
			hideSkipGrowth.sync()
		end
		syncAntiCheatBypass()
	end))
end

table.insert(connections, Workspace.ChildAdded:Connect(function(child)
	if child.Name == "SmartPromptPart" and flag("InstantStealEnabled") then
		local p = child:FindFirstChild("CarryAreaEgg")
		if p then
			eggs.patchPrompt(p)
		end
		task.defer(function()
			local p2 = child.Parent and child:FindFirstChild("CarryAreaEgg")
			if p2 then
				eggs.patchPrompt(p2)
			end
		end)
	end
end))

for _, tag in ipairs({ "PlacedTrap", "PlacedGravityDisruptor" }) do
	table.insert(connections, CollectionService:GetInstanceAddedSignal(tag):Connect(neutralizeTrap))
end
local transientFolder = Workspace:FindFirstChild("Transient")
if transientFolder then
	table.insert(connections, transientFolder.ChildAdded:Connect(function(child)
		if child.Name == "PlayerTrap" or child.Name == "MineTrap" then
			neutralizeTrap(child)
			task.defer(neutralizeTrap, child)
		end
	end))
end

table.insert(connections, UserInputService.InputBegan:Connect(function(inputObj, gameProcessed)
	if cleaned or UserInputService:GetFocusedTextBox() then
		return
	end
	if inputObj.KeyCode == Enum.KeyCode.RightShift then
		dragging = false
		panel.Visible = not panel.Visible
		return
	end
	if gameProcessed then
		return
	end
	if inputObj.KeyCode == Enum.KeyCode.V then
		gui:SetAttribute("SpeedEnabled", not flag("SpeedEnabled"))
	elseif inputObj.KeyCode == Enum.KeyCode.H then
		gui:SetAttribute("AutoStealEnabled", not flag("AutoStealEnabled"))
	end
end))

if localPlayer.Character then
	bindCharacter(localPlayer.Character)
end
table.insert(connections, localPlayer.CharacterAdded:Connect(function(char)
	wasSpeedMoving = false
	carry.isCarrying = false
	carry.areaId = nil
	carry.uid = nil
	carry.known = false
	bindCharacter(char)
	syncAntiCheatBypass()
end))

eggs.buildEspPool()
sweepTraps()
eggs.sweepPrompts()
hookEggCarry()
autoFarm.refreshCatalog()
eggs.bindEspSave()
refreshStealCount()
setStealStatus("Steal: pronto", Color3.fromRGB(175, 190, 208))
configFpsLabel.Text = "FPS: --"
fpsBooster.sync()
antiAfk.sync()
autoEvents.sync()
autoFish.sync()
hideSkipGrowth.sync()
syncAntiCheatBypass()

table.insert(connections, UserInputService.JumpRequest:Connect(function()
	antiStun.lastJumpAt = os.clock()
end))
table.insert(connections, localPlayer:GetAttributeChangedSignal("RagdollEndTime"):Connect(function()
	if not flag("AntiTrapEnabled") or autoSteal.active or autoFarm.moving or troll.active or cleaned then
		return
	end
	local endTime = tonumber(localPlayer:GetAttribute("RagdollEndTime"))
	if endTime and endTime > Workspace:GetServerTimeNow() then
		triggerAntiKnockback(0.75)
	end
end))
if RunService.PreSimulation then
	table.insert(connections, RunService.PreSimulation:Connect(function()
		enforceAntiKnockback(false)
	end))
else
	table.insert(connections, RunService.Stepped:Connect(function()
		enforceAntiKnockback(false)
	end))
end
if RunService.PostSimulation then
	table.insert(connections, RunService.PostSimulation:Connect(function()
		enforceAntiKnockback(true)
	end))
end

table.insert(connections, RunService.RenderStepped:Connect(function()
	if cleaned then
		return
	end
	fpsBooster.fpsFrames += 1
	local nowFps = os.clock()
	local dtFps = nowFps - fpsBooster.fpsClock
	if dtFps >= 0.5 then
		fpsBooster.fpsValue = math.floor((fpsBooster.fpsFrames / dtFps) + 0.5)
		fpsBooster.fpsFrames = 0
		fpsBooster.fpsClock = nowFps
		if configFpsLabel and configFpsLabel.Parent then
			configFpsLabel.Text = string.format("FPS: %d", fpsBooster.fpsValue)
		end
	end
	eggs.renderEsp()
end))

table.insert(connections, RunService.Heartbeat:Connect(function()
	if cleaned then
		return
	end

	local now = os.clock()
    eggs.updateEsp(now)
    stealPetsPanel.tick(now)
    missions.refresh(now)
	if flag("AntiTrapEnabled") and now - lastTrapSweep >= 0.1 then
		lastTrapSweep = now
		sweepTraps()
	end
	if flag("InstantStealEnabled") and now - eggs.lastPromptSweep >= 0.25 then
		eggs.lastPromptSweep = now
		eggs.sweepPrompts()
	end

	local char, hum, hrp = getCharacterParts()
	miscTrapLabel.Text = string.format("Traps neutras: %d", disarmedTraps)

	local needBypass = isSpeedBoostActive() or autoSteal.active or (autoEvents ~= nil and autoEvents.moving) or autoFarm.moving or missions.moving or troll.moving
	if acSuspendTable ~= nil then
		local desired = needBypass and true or nil
		if acSuspendTable[SUSPEND_TOKEN] ~= desired then
			acSuspendTable[SUSPEND_TOKEN] = desired
		end
		mainAcLabel.Text = needBypass and "Bypass AC: ativo" or "Bypass AC: pronto"
		mainAcLabel.TextColor3 = Color3.fromRGB(162, 224, 188)
	else
		mainAcLabel.Text = "Bypass AC: indisponivel"
		mainAcLabel.TextColor3 = Color3.fromRGB(230, 145, 130)
	end

	if now - eggs.lastUiRefresh >= 0.2 then
		eggs.lastUiRefresh = now
		plantAll.refreshButton()
		local missingOnly = flag("EggEspMissingIndex")
		local hasFilter = espSelectedCount > 0
		local idxTbl = missingOnly and eggs.getIndexTable() or nil
		local plantedSet = missingOnly and eggs.getPlantedSet() or nil
		local totalAvail, matchedAvail = 0, 0
		local bestMatched, bestMatchedScore = nil, -1
		for _, rec in pairs(eggs.byUid) do
			if rec and (rec.State == "Slot" or rec.State == "Dropped") then
				totalAvail += 1
				if (hasFilter or missingOnly) and eggs.matchesFilter(rec) and ((not missingOnly) or eggs.isMissingFromIndex(rec, idxTbl, plantedSet)) then
					matchedAvail += 1
					local s = eggs.scoreRecord(rec)
					if s > bestMatchedScore then
						bestMatchedScore = s
						bestMatched = rec
					end
				end
			end
		end
		if hasFilter then
			eggsCountLabel.Text = string.format("Alvos no mapa: %d/%d", matchedAvail, totalAvail)
			if bestMatched then
				local r = eggs.getMeta(bestMatched.AssetCategory)
				eggsBestLabel.Text = string.format("Achado: %s (R%d)", tostring(bestMatched.AssetCategory), r)
				eggsBestLabel.TextColor3 = Color3.fromRGB(162, 224, 188)
			else
				eggsBestLabel.Text = "Alvo: nenhum aqui"
				eggsBestLabel.TextColor3 = Color3.fromRGB(245, 220, 145)
			end
		elseif missingOnly then
			eggsCountLabel.Text = string.format("Faltam Indice: %d/%d", matchedAvail, totalAvail)
			if bestMatched then
				local r = eggs.getMeta(bestMatched.AssetCategory)
				eggsBestLabel.Text = string.format("Falta: %s (R%d)", tostring(bestMatched.AssetCategory), r)
				eggsBestLabel.TextColor3 = Color3.fromRGB(162, 224, 188)
			else
				eggsBestLabel.Text = "Indice: completo aqui"
				eggsBestLabel.TextColor3 = Color3.fromRGB(162, 224, 188)
			end
		else
			eggsCountLabel.Text = string.format("Ovos livres: %d", totalAvail)
			local best = eggs.getBestEgg()
			if best then
				local r = eggs.getMeta(best.AssetCategory)
				eggsBestLabel.Text = string.format("Melhor: %s (R%d)", tostring(best.AssetCategory), r)
				eggsBestLabel.TextColor3 = Color3.fromRGB(175, 190, 208)
			else
				eggsBestLabel.Text = "Melhor: --"
				eggsBestLabel.TextColor3 = Color3.fromRGB(175, 190, 208)
			end
		end
	end

	if not char or not hum or not hrp then
		miscWsLabel.Text = "WalkSpeed: --"
		return
	end
	miscWsLabel.Text = string.format("WalkSpeed: %.1f", hum.WalkSpeed)

	if carry.isCarrying then
		if autoSteal.active then
			mainCarryLabel.Text = string.format("Auto Steal: entregando (%.0f)", hum.WalkSpeed)
			mainCarryLabel.TextColor3 = Color3.fromRGB(162, 224, 188)
		else
			mainCarryLabel.Text = string.format("Ovo: %s", tostring(carry.areaId or "carregando"))
			mainCarryLabel.TextColor3 = Color3.fromRGB(162, 224, 188)
		end
	else
		mainCarryLabel.Text = "Ovo: livre"
		mainCarryLabel.TextColor3 = Color3.fromRGB(175, 190, 208)
	end

	if flag("AntiTrapEnabled") and not missions.current then
		clearTrapDebuffs(char, hum, hrp)
	end

	if autoSteal.active or missions.current ~= nil or troll.active then
		wasSpeedMoving = false
		return
	end

	if isSpeedBoostActive() and not hum.Sit then
		local moveDir = hum.MoveDirection
		local currentVel = hrp.AssemblyLinearVelocity
		if moveDir.Magnitude > 0.01 then
			local flat = Vector3.new(moveDir.X, 0, moveDir.Z)
			if flat.Magnitude > 0.001 then
				flat = flat.Unit
				local spd = numAttr("SpeedValue", 160)
				hrp.AssemblyLinearVelocity = Vector3.new(
					flat.X * spd,
					currentVel.Y,
					flat.Z * spd
				)
				wasSpeedMoving = true
			end
		elseif wasSpeedMoving then
			wasSpeedMoving = false
			hrp.AssemblyLinearVelocity = Vector3.new(0, currentVel.Y, 0)
		end
	else
		wasSpeedMoving = false
	end
end))

local function cleanup()
	if cleaned then
		return
	end
	cleaned = true
    troll.stop()
    grabDropControl.stopAuto()
    missions.stop("Missao interrompida")
	autoFarm.stop("Farm encerrado")
	autoSteal.stop(true)
	fpsBooster.disable(true)
	antiAfk.disable(true)
	autoEvents.disable(true)
	autoFish.disable(true)
	hideSkipGrowth.disable()
	plantAll.stop(true)
    serverBrowser.cleanup()
	eggs.restorePrompts()
    stealPetsPanel.cleanup()
    eggs.cleanupEsp()
	if acSuspendTable ~= nil then
		acSuspendTable[SUSPEND_TOKEN] = nil
	end
	if autoSteal.lockedAc then
		autoSteal.lockedAc = false
		setAcValidationLock(false)
	end
	clearCharConns()
	local _, humEnd = getCharacterParts()
	applyHumanoidStunLock(humEnd, false)
	antiStun.lockUntil = 0
	antiStun.lockPos = nil
	antiStun.lastSafePos = nil
	Workspace:SetAttribute("ClientObbyAntiTp", hadObbyAttr)
	for _, c in ipairs(eggSignalConns) do
		if c and c.Disconnect then
			pcall(function()
				c:Disconnect()
			end)
		end
	end
	table.clear(eggSignalConns)
	for _, connection in ipairs(connections) do
		pcall(function()
			connection:Disconnect()
		end)
	end
	table.clear(connections)
	if cameraConnection then
		pcall(function()
			cameraConnection:Disconnect()
		end)
		cameraConnection = nil
	end
    i18n.cleanup()
	if gui.Parent then
		gui:Destroy()
	end
	if env.CpioaCleanup == cleanup then
		env.CpioaCleanup = nil
	end
end

env.CpioaCleanup = cleanup
table.insert(connections, close.Activated:Connect(cleanup))
gui.Destroying:Connect(cleanup)


serverBrowser.replayTemplate = __CPIOA_REPLAY_TEMPLATE__
]==]
