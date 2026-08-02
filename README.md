```lua
--[[
    Painel de Traits - Script para FiveM/QBCore/ESX
    Criado por: Assistente IA
    Funcionalidades:
    - Lock Trait Principal
    - Roll Sub Trait
    - Visualização de Traits disponíveis
    - Lock em Trait específica
]]

local QBCore = exports['qb-core']:GetCoreObject()

-- Configurações
local Config = {
    Command = "traits", -- Comando para abrir o painel
    KeyBind = 166, -- Tecla F5 (opcional)
    Traits = {
        {name = "Soberano", description = "Domínio e controle sobre os outros", icon = "crown"},
        {name = "Duplicado", description = "Capacidade de se multiplicar ou clonar", icon = "clone"},
        {name = "Fortuna", description = "Sorte e prosperidade em tudo", icon = "coins"}
    }
}

-- Variáveis do jogador
local PlayerData = {
    mainTrait = nil,
    subTrait = nil,
    lockedTrait = nil,
    hasRolled = false
}

-- Função para abrir o NUI
function OpenTraitPanel()
    SetNuiFocus(true, true)
    SendNUIMessage({
        action = "openPanel",
        traits = Config.Traits,
        playerData = PlayerData
    })
end

-- Função para fechar o NUI
function CloseTraitPanel()
    SetNuiFocus(false, false)
    SendNUIMessage({
        action = "closePanel"
    })
end

-- Callbacks do NUI
RegisterNUICallback('lockMainTrait', function(data, cb)
    local trait = data.trait
    if not trait then
        cb({success = false, message = "Trait inválida"})
        return
    end
    
    -- Verifica se a trait existe
    local traitExists = false
    for _, t in ipairs(Config.Traits) do
        if t.name == trait then
            traitExists = true
            break
        end
    end
    
    if not traitExists then
        cb({success = false, message = "Trait não encontrada"})
        return
    end
    
    -- Aplica lock na trait principal
    PlayerData.mainTrait = trait
    PlayerData.lockedTrait = trait
    
    -- Aqui você pode adicionar lógica para salvar no banco de dados
    TriggerServerEvent('trait:lockMainTrait', trait)
    
    cb({success = true, message = "Trait principal bloqueada: " .. trait})
end)

RegisterNUICallback('rollSubTrait', function(data, cb)
    -- Verifica se já tem uma trait principal
    if not PlayerData.mainTrait then
        cb({success = false, message = "Você precisa primeiro bloquear uma trait principal!"})
        return
    end
    
    -- Sorteia uma sub trait aleatória (excluindo a principal)
    local availableTraits = {}
    for _, t in ipairs(Config.Traits) do
        if t.name ~= PlayerData.mainTrait then
            table.insert(availableTraits, t.name)
        end
    end
    
    if #availableTraits == 0 then
        cb({success = false, message = "Nenhuma sub trait disponível!"})
        return
    end
    
    local randomIndex = math.random(1, #availableTraits)
    local subTrait = availableTraits[randomIndex]
    
    PlayerData.subTrait = subTrait
    PlayerData.hasRolled = true
    
    -- Aqui você pode adicionar lógica para salvar no banco de dados
    TriggerServerEvent('trait:rollSubTrait', subTrait)
    
    cb({
        success = true, 
        message = "Sub trait rolada: " .. subTrait,
        subTrait = subTrait
    })
end)

RegisterNUICallback('lockSpecificTrait', function(data, cb)
    local trait = data.trait
    if not trait then
        cb({success = false, message = "Trait inválida"})
        return
    end
    
    -- Verifica se a trait existe
    local traitExists = false
    for _, t in ipairs(Config.Traits) do
        if t.name == trait then
            traitExists = true
            break
        end
    end
    
    if not traitExists then
        cb({success = false, message = "Trait não encontrada"})
        return
    end
    
    -- Aplica lock na trait específica
    PlayerData.lockedTrait = trait
    
    -- Aqui você pode adicionar lógica para salvar no banco de dados
    TriggerServerEvent('trait:lockSpecificTrait', trait)
    
    cb({success = true, message = "Trait " .. trait .. " bloqueada com sucesso!"})
end)

RegisterNUICallback('closePanel', function(data, cb)
    CloseTraitPanel()
    cb({success = true})
end)

-- Eventos do servidor (para salvar dados)
RegisterNetEvent('trait:updatePlayerData', function(data)
    PlayerData = data
end)

-- Comando para abrir o painel
RegisterCommand(Config.Command, function()
    OpenTraitPanel()
end, false)

-- Bind de tecla (opcional)
RegisterKeyMapping(Config.Command, "Abrir Painel de Traits", "keyboard", "F5")

-- Quando o jogador spawna, carrega os dados
RegisterNetEvent('QBCore:Client:OnPlayerLoaded', function()
    TriggerServerEvent('trait:loadPlayerData')
end)

-- Código HTML/CSS/JS (será injetado via NUI)
local NUI_CODE = [[
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Painel de Traits</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Arial, sans-serif;
        }

        body {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: rgba(0, 0, 0, 0.7);
            backdrop-filter: blur(8px);
        }

        .panel {
            background: linear-gradient(145deg, #1a1a2e, #16213e);
            border-radius: 20px;
            padding: 30px;
            width: 600px;
            max-width: 90vw;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.8);
            border: 1px solid rgba(255, 255, 255, 0.1);
            color: #fff;
        }

        .panel h1 {
            text-align: center;
            font-size: 28px;
            margin-bottom: 25px;
            background: linear-gradient(90deg, #f7971e, #ffd200);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .section {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 12px;
            padding: 20px;
            margin-bottom: 20px;
            border: 1px solid rgba(255, 255, 255, 0.08);
        }

        .section-title {
            font-size: 16px;
            color: #f7971e;
            margin-bottom: 15px;
            text-transform: uppercase;
            letter-spacing: 1px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .section-title i {
            font-size: 20px;
        }

        .trait-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            gap: 10px;
        }

        .trait-card {
            background: rgba(255, 255, 255, 0.08);
            border-radius: 10px;
            padding: 15px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s ease;
            border: 2px solid transparent;
        }

        .trait-card:hover {
            background: rgba(255, 255, 255, 0.15);
            transform: translateY(-3px);
            box-shadow: 0 5px 20px rgba(247, 151, 30, 0.2);
        }

        .trait-card.selected {
            border-color: #f7971e;
            background: rgba(247, 151, 30, 0.15);
        }

        .trait-card.locked {
            border-color: #00ff88;
            background: rgba(0, 255, 136, 0.1);
        }

        .trait-card .icon {
            font-size: 30px;
            margin-bottom: 8px;
            display: block;
        }

        .trait-card .name {
            font-size: 14px;
            font-weight: bold;
            color: #fff;
        }

        .trait-card .description {
            font-size: 11px;
            color: #aaa;
            margin-top: 5px;
        }

        .btn {
            background: linear-gradient(90deg, #f7971e, #ffd200);
            color: #1a1a2e;
            border: none;
            padding: 12px 24px;
            border-radius: 10px;
            font-size: 14px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            width: 100%;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .btn:hover {
            transform: scale(1.02);
            box-shadow: 0 5px 25px rgba(247, 151, 30, 0.4);
        }

        .btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
            transform: none;
        }

        .btn-secondary {
            background: rgba(255, 255, 255, 0.1);
            color: #fff;
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        .btn-secondary:hover {
            background: rgba(255, 255, 255, 0.2);
            box-shadow: 0 5px 25px rgba(255, 255, 255, 0.1);
        }

        .btn-danger {
            background: linear-gradient(90deg, #ff6b6b, #ee5a24);
            color: #fff;
        }

        .status-text {
            text-align: center;
            padding: 10px;
            border-radius: 8px;
            margin-top: 10px;
            font-size: 13px;
        }

        .status-success {
            background: rgba(0, 255, 136, 0.15);
            color: #00ff88;
            border: 1px solid rgba(0, 255, 136, 0.2);
        }

        .status-error {
            background: rgba(255, 107, 107, 0.15);
            color: #ff6b6b;
            border: 1px solid rgba(255, 107, 107, 0.2);
        }

        .status-info {
            background: rgba(100, 149, 237, 0.15);
            color: #6495ed;
            border: 1px solid rgba(100, 149, 237, 0.2);
        }

        .current-traits {
            display: flex;
            justify-content: space-around;
            padding: 10px;
            background: rgba(0, 0, 0, 0.3);
            border-radius: 10px;
            margin-top: 10px;
        }

        .current-trait-item {
            text-align: center;
        }

        .current-trait-item .label {
            font-size: 11px;
            color: #888;
            text-transform: uppercase;
        }

        .current-trait-item .value {
            font-size: 16px;
            font-weight: bold;
            color: #f7971e;
        }

        .close-btn {
            position: absolute;
            top: 10px;
            right: 15px;
            background: none;
            border: none;
            color: #fff;
            font-size: 24px;
            cursor: pointer;
            opacity: 0.5;
            transition: opacity 0.3s;
        }

        .close-btn:hover {
            opacity: 1;
        }

        .panel {
            position: relative;
        }

        .toast {
            position: fixed;
            top: 20px;
            right: 20px;
            padding: 15px 25px;
            border-radius: 10px;
            color: #fff;
            font-weight: bold;
            z-index: 9999;
            animation: slideIn 0.3s ease;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.3);
        }

        .toast-success {
            background: linear-gradient(90deg, #00b894, #00cec9);
        }

        .toast-error {
            background: linear-gradient(90deg, #ff7675, #d63031);
        }

        .toast-info {
            background: linear-gradient(90deg, #74b9ff, #0984e3);
        }

        @keyframes slideIn {
            from {
                transform: translateX(100px);
                opacity: 0;
            }
            to {
                transform: translateX(0);
                opacity: 1;
            }
        }

        .loading {
            text-align: center;
            padding: 20px;
            color: #888;
        }

        .badge {
            display: inline-block;
            padding: 2px 10px;
            border-radius: 20px;
            font-size: 10px;
            font-weight: bold;
            margin-left: 5px;
        }

        .badge-locked {
            background: #00ff88;
            color: #1a1a2e;
        }

        .badge-main {
            background: #f7971e;
            color: #1a1a2e;
        }
    </style>
</head>
<body>
    <div class="panel">
        <button class="close-btn" onclick="closePanel()">✕</button>
        <h1>🎯 PAINEL DE TRAITS</h1>

        <!-- Status Atual -->
        <div class="section">
            <div class="section-title">
                <span>📊</span> Status Atual
            </div>
            <div class="current-traits">
                <div class="current-trait-item">
                    <div class="label">Trait Principal</div>
                    <div class="value" id="mainTraitDisplay">Nenhuma</div>
                </div>
                <div class="current-trait-item">
                    <div class="label">Sub Trait</div>
                    <div class="value" id="subTraitDisplay">Nenhuma</div>
                </div>
                <div class="current-trait-item">
                    <div class="label">Trait Bloqueada</div>
                    <div class="value" id="lockedTraitDisplay">Nenhuma</div>
                </div>
            </div>
        </div>

        <!-- Lock Trait Principal -->
        <div class="section">
            <div class="section-title">
                <span>🔒</span> Lock Trait Principal
            </div>
            <div class="trait-grid" id="mainTraitGrid">
                <!-- Traits serão inseridas via JS -->
            </div>
        </div>

        <!-- Roll Sub Trait -->
        <div class="section">
            <div class="section-title">
                <span>🎲</span> Roll Sub Trait
            </div>
            <button class="btn" id="rollSubBtn" onclick="rollSubTrait()">
                🎲 ROLAR SUB TRAIT
            </button>
            <div id="rollStatus" class="status-text status-info" style="margin-top: 10px;">
                Clique no botão para rolar uma sub trait!
            </div>
        </div>

        <!-- Todas as Traits -->
        <div class="section">
            <div class="section-title">
                <span>📋</span> Todas as Traits
            </div>
            <div class="trait-grid" id="allTraitsGrid">
                <!-- Traits serão inseridas via JS -->
            </div>
            <div style="margin-top: 10px;">
                <button class="btn btn-secondary" onclick="lockSpecificTrait()">
                    🔒 BLOQUEAR TRAIT SELECIONADA
                </button>
            </div>
        </div>
    </div>

    <script>
        let traitsData = [];
        let playerData = {};
        let selectedTrait = null;

        // Receber dados do Lua
        window.addEventListener('message', function(event) {
            const data = event.data;
            
            if (data.action === 'openPanel') {
                traitsData = data.traits || [];
                playerData = data.playerData || {};
                renderAll();
                document.body.style.display = 'flex';
            } else if (data.action === 'closePanel') {
                document.body.style.display = 'none';
            }
        });

        function renderAll() {
            renderMainTraits();
            renderAllTraits();
            updateStatus();
        }

        function renderMainTraits() {
            const grid = document.getElementById('mainTraitGrid');
            grid.innerHTML = '';
            
            traitsData.forEach(trait => {
                const card = document.createElement('div');
                card.className = 'trait-card';
                if (playerData.mainTrait === trait.name) {
                    card.classList.add('selected');
                }
                if (playerData.lockedTrait === trait.name) {
                    card.classList.add('locked');
                }
                
                card.innerHTML = `
                    <span class="icon">${getTraitIcon(trait.name)}</span>
                    <div class="name">${trait.name}</div>
                    <div class="description">${trait.description || ''}</div>
                    ${playerData.mainTrait === trait.name ? '<div class="badge badge-main">PRINCIPAL</div>' : ''}
                    ${playerData.lockedTrait === trait.name ? '<div class="badge badge-locked">🔒</div>' : ''}
                `;
                
                card.onclick = function() {
                    lockMainTrait(trait.name);
                };
                
                grid.appendChild(card);
            });
        }

        function renderAllTraits() {
            const grid = document.getElementById('allTraitsGrid');
            grid.innerHTML = '';
            
            traitsData.forEach(trait => {
                const card = document.createElement('div');
                card.className = 'trait-card';
                if (selectedTrait === trait.name) {
                    card.classList.add('selected');
                }
                if (playerData.lockedTrait === trait.name) {
                    card.classList.add('locked');
                }
                
                card.innerHTML = `
                    <span class="icon">${getTraitIcon(trait.name)}</span>
                    <div class="name">${trait.name}</div>
                    <div class="description">${trait.description || ''}</div>
                    ${playerData.lockedTrait === trait.name ? '<div class="badge badge-locked">🔒</div>' : ''}
                `;
                
                card.onclick = function() {
                    selectTrait(trait.name);
                };
                
                grid.appendChild(card);
            });
        }

        function selectTrait(traitName) {
            selectedTrait = traitName;
            renderAllTraits();
            showToast('Trait selecionada: ' + traitName, 'info');
        }

        function lockMainTrait(traitName) {
            fetch('https://' + GetParentResourceName() + '/lockMainTrait', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ trait: traitName })
            })
            .then(res => res.json())
            .then(data => {
                if (data.success) {
                    showToast(data.message, 'success');
                    updatePlayerData(traitName, null, traitName);
                } else {
                    showToast(data.message, 'error');
                }
            });
        }

        function rollSubTrait() {
            const btn = document.getElementById('rollSubBtn');
            btn.disabled = true;
            btn.textContent = '⏳ ROLANDO...';
            
            fetch('https://' + GetParentResourceName() + '/rollSubTrait', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({})
            })
            .then(res => res.json())
            .then(data => {
                btn.disabled = false;
                btn.textContent = '🎲 ROLAR SUB TRAIT';
                
                if (data.success) {
                    showToast(data.message, 'success');
                    updatePlayerData(null, data.subTrait, null);
                    document.getElementById('rollStatus').className = 'status-text status-success';
                    document.getElementById('rollStatus').textContent = '✅ Sub trait rolada: ' + data.subTrait;
                } else {
                    showToast(data.message, 'error');
                    document.getElementById('rollStatus').className = 'status-text status-error';
                    document.getElementById('rollStatus').textContent = '❌ ' + data.message;
                }
            });
        }

        function lockSpecificTrait() {
            if (!selectedTrait) {
                showToast('Selecione uma trait primeiro!', 'error');
                return;
            }
            
            fetch('https://' + GetParentResourceName() + '/local
