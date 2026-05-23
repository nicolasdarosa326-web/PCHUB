-- [[ Serviços Roblox ]]
local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local VirtualInputManager = game:GetService("VirtualInputManager")

-- [[ Variáveis Globais ]]
local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")
local rootPart = character:WaitForChild("HumanoidRootPart")
local camera = workspace.CurrentCamera

-- [[ Configurações do Hub ]]
local HUB_NAME = "Os Peça Hub 👺"
local THEME_COLOR = {
    Background = Color3.fromRGB(10, 10, 10),       -- #0a0a0a
    Accent = Color3.fromRGB(255, 255, 255),        -- Branco neon
    ToggleOn = Color3.fromRGB(0, 200, 80),         -- Verde
    ToggleOff = Color3.fromRGB(200, 50, 50),       -- Vermelho
    Glow = Color3.fromRGB(255, 255, 255),          -- Branco glow
    Shadow = Color3.fromRGB(0, 0, 0)               -- Sombra
}

-- [[ Verificação de Personagem ]]
local function getCharacter()
    return player.Character or player.CharacterAdded:Wait()
end

-- [[ Funções de Movimentação Suave ]]
local function tweenToPosition(part, targetPos, duration)
    local tweenInfo = TweenInfo.new(
        duration or 0.5,
        Enum.EasingStyle.Quad,
        Enum.EasingDirection.Out
    )
    local tween = TweenService:Create(part, tweenInfo, { CFrame = CFrame.new(targetPos) })
    tween:Play()
    return tween
end

local function lookAt(part, target)
    local direction = (target.Position - part.Position).Unit
    part.CFrame = CFrame.lookAt(part.Position, part.Position + direction)
end

-- [[ Funções de Combate ]]
local function equipBestWeapon()
    local backpack = player:WaitForChild("Backpack")
    local tools = backpack:GetChildren()

    for _, tool in ipairs(tools) do
        if tool:IsA("Tool") then
            player.Character.Humanoid:EquipTool(tool)
            break
        end
    end
end

local function enableHaki()
    -- Simulação de Haki (ajuste conforme seu jogo)
    if player.Character:FindFirstChild("Haki") then
        player.Character.Haki:Activate(true)
    end
end

local function fastAttack()
    -- Simulação de ataque rápido (ajuste conforme seu jogo)
    if player.Character:FindFirstChild("Combat") then
        player.Character.Combat.AttackSpeed = 0.1
    end
end

local function bringMob(mob)
    if mob and mob:FindFirstChild("HumanoidRootPart") then
        local mobRoot = mob.HumanoidRootPart
        local tweenInfo = TweenInfo.new(1, Enum.EasingStyle.Linear)
        local tween = TweenService:Create(
            mobRoot,
            tweenInfo,
            { CFrame = rootPart.CFrame * CFrame.new(0, 0, 5) }
        )
        tween:Play()
    end
end

-- [[ Sistema Anti-Lag & Anti-AFK ]]
local function antiLag()
    for _, part in ipairs(workspace:GetDescendants()) do
        if part:IsA("BasePart") then
            part.CanCollide = false
        end
    end
end

local function antiAFK()
    VirtualInputManager:SendKeyEvent(true, Enum.KeyCode.W, false, game)
    task.wait(1)
    VirtualInputManager:SendKeyEvent(false, Enum.KeyCode.W, false, game)
end

-- [[ Lógica do Auto Farm ]]
local autoFarmEnabled = false
local currentMission = nil
local currentMob = nil
local farmDistance = 10 -- Distância acima do NPC

local function findNearestMob()
    local nearestMob = nil
    local shortestDistance = math.huge

    for _, npc in ipairs(workspace:GetChildren()) do
        if npc:FindFirstChild("Humanoid") and npc.Humanoid.Health > 0 then
            local distance = (npc.HumanoidRootPart.Position - rootPart.Position).Magnitude
            if distance < shortestDistance then
                shortestDistance = distance
                nearestMob = npc
            end
        end
    end

    return nearestMob
end

local function startAutoFarm()
    autoFarmEnabled = true

    spawn(function()
        while autoFarmEnabled do
            task.wait(0.5)

            -- 1. Verificar missão atual (simulação)
            if not currentMission then
                print("🔍 Procurando missão...")
                currentMission = { Objective = "Mate 5 inimigos", Progress = 0, Required = 5 }
            end

            -- 2. Encontrar NPC mais próximo
            currentMob = findNearestMob()

            if currentMob and currentMob:FindFirstChild("HumanoidRootPart") then
                -- 3. Voar até o NPC suavemente
                local mobPos = currentMob.HumanoidRootPart.Position
                local targetPos = mobPos + Vector3.new(0, farmDistance, 0)

                tweenToPosition(rootPart, targetPos, 1)
                lookAt(rootPart, currentMob.HumanoidRootPart)

                -- 4. Atacar automaticamente
                equipBestWeapon()
                enableHaki()
                fastAttack()

                -- 5. Bring Mob (opcional)
                bringMob(currentMob)

                -- 6. Verificar se o NPC morreu
                repeat task.wait(0.1) until not currentMob or currentMob.Humanoid.Health <= 0

                if currentMob.Humanoid.Health <= 0 then
                    currentMission.Progress = currentMission.Progress + 1
                    print(`⚔️ Inimigo derrotado! Progresso: {currentMission.Progress}/{currentMission.Required}`)

                    -- 7. Missão completada? Pegar outra.
                    if currentMission.Progress >= currentMission.Required then
                        print("🎉 Missão completada! Pegando outra...")
                        currentMission = nil
                        task.wait(2)
                    end
                end
            else
                print("⚠️ Nenhum NPC encontrado. Procurando...")
            end

            -- Anti-Lag & Anti-AFK
            antiLag()
            antiAFK()
        end
    end)
end

local function stopAutoFarm()
    autoFarmEnabled = false
    currentMission = nil
    currentMob = nil
    print("❌ Auto Farm desativado.")
end

-- [[ GUI - Sistema de Menu ]]
local library = {}
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "OsPecaHubGUI"
screenGui.Parent = player:WaitForChild("PlayerGui")
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

-- [[ Funções de Animação ]]
local function createGlow(element, color)
    local glow = Instance.new("ImageLabel")
    glow.Name = "Glow"
    glow.BackgroundTransparency = 1
    glow.Image = "rbxassetid://5028857084" -- Efeito glow
    glow.ImageColor3 = color
    glow.ScaleType = Enum.ScaleType.Slice
    glow.SliceCenter = Rect.new(100, 100, 900, 900)
    glow.Size = UDim2.new(1, 20, 1, 20)
    glow.Position = UDim2.new(0, -10, 0, -10)
    glow.ZIndex = element.ZIndex - 1
    glow.Parent = element
    return glow
end

local function createShadow(element)
    local shadow = Instance.new("ImageLabel")
    shadow.Name = "Shadow"
    shadow.BackgroundTransparency = 1
    shadow.Image = "rbxassetid://1316045217" -- Sombra suave
    shadow.ScaleType = Enum.ScaleType.Slice
    shadow.SliceCenter = Rect.new(100, 100, 900, 900)
    shadow.Size = UDim2.new(1, 10, 1, 10)
    shadow.Position = UDim2.new(0, -5, 0, -5)
    shadow.ZIndex = element.ZIndex - 2
    shadow.Parent = element
    return shadow
end

local function createRoundedFrame(frame, radius)
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, radius)
    corner.Parent = frame
    return corner
end

-- [[ Criação da GUI Principal ]]
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 450, 0, 300)
mainFrame.Position = UDim2.new(0.5, -225, 0.5, -150)
mainFrame.AnchorPoint = Vector2.new(0.5, 0.5)
mainFrame.BackgroundColor3 = THEME_COLOR.Background
mainFrame.BorderSizePixel = 0
mainFrame.ClipsDescendants = true
mainFrame.Parent = screenGui

-- [[ Efeitos Visuais ]]
createRoundedFrame(mainFrame, 8)
createShadow(mainFrame)
createGlow(mainFrame, THEME_COLOR.Glow)

-- [[ Barra de Título (Drag & Minimize) ]]
local titleBar = Instance.new("Frame")
titleBar.Name = "TitleBar"
titleBar.Size = UDim2.new(1, 0, 0, 30)
titleBar.BackgroundColor3 = THEME_COLOR.Background
titleBar.BorderSizePixel = 0
titleBar.Parent = mainFrame

local titleText = Instance.new("TextLabel")
titleText.Name = "TitleText"
titleText.Text = HUB_NAME
titleText.Font = Enum.Font.GothamBold
titleText.TextColor3 = THEME_COLOR.Accent
titleText.TextSize = 16
titleText.BackgroundTransparency = 1
titleText.Size = UDim2.new(0.8, 0, 1, 0)
titleText.Position = UDim2.new(0, 10, 0, 0)
titleText.TextXAlignment = Enum.TextXAlignment.Left
titleText.Parent = titleBar

local minimizeButton = Instance.new("TextButton")
minimizeButton.Name = "MinimizeButton"
minimizeButton.Text = "_"
minimizeButton.Font = Enum.Font.GothamBold
minimizeButton.TextColor3 = THEME_COLOR.Accent
minimizeButton.TextSize = 18
minimizeButton.BackgroundTransparency = 1
minimizeButton.Size = UDim2.new(0, 30, 0, 30)
minimizeButton.Position = UDim2.new(1, -30, 0, 0)
minimizeButton.Parent = titleBar

-- [[ Sistema Draggable ]]
local dragging = false
local dragInput, dragStart, startPos

local function update(input)
    local delta = input.Position - dragStart
    mainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
end

titleBar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = mainFrame.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

titleBar.InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        dragInput = input
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        update(input)
    end
end)

-- [[ Abas do Menu ]]
local tabContainer = Instance.new("Frame")
tabContainer.Name = "TabContainer"
tabContainer.Size = UDim2.new(1, -10, 1, -40)
tabContainer.Position = UDim2.new(0, 5, 0, 35)
tabContainer.BackgroundTransparency = 1
tabContainer.Parent = mainFrame

local tabList = Instance.new("Frame")
tabList.Name = "TabList"
tabList.Size = UDim2.new(0, 120, 1, 0)
tabList.BackgroundTransparency = 1
tabList.Parent = tabContainer

local tabContent = Instance.new("Frame")
tabContent.Name = "TabContent"
tabContent.Size = UDim2.new(1, -130, 1, 0)
tabContent.Position = UDim2.new(0, 125, 0, 0)
tabContent.BackgroundTransparency = 1
tabContent.Parent = tabContainer

-- [[ Função para Criar Abas ]]
local function createTab(name)
    local tabButton = Instance.new("TextButton")
    tabButton.Name = name .. "Tab"
    tabButton.Text = name
    tabButton.Font = Enum.Font.GothamSemibold
    tabButton.TextColor3 = THEME_COLOR.Accent
    tabButton.TextSize = 14
    tabButton.BackgroundColor3 = THEME_COLOR.Background
    tabButton.BorderSizePixel = 0
    tabButton.Size = UDim2.new(1, -10, 0, 30)
    tabButton.Position = UDim2.new(0, 5, 0, (#tabList:GetChildren() - 1) * 35)
    tabButton.AutoButtonColor = false
    tabButton.Parent = tabList

    local tabPage = Instance.new("ScrollingFrame")
    tabPage.Name = name .. "Page"
    tabPage.Size = UDim2.new(1, 0, 1, 0)
    tabPage.BackgroundTransparency = 1
    tabPage.ScrollBarThickness = 5
    tabPage.ScrollBarImageColor3 = THEME_COLOR.Accent
    tabPage.Visible = false
    tabPage.Parent = tabContent

    createRoundedFrame(tabButton, 4)
    createGlow(tabButton, THEME_COLOR.Glow)

    tabButton.MouseButton1Click:Connect(function()
        for _, page in ipairs(tabContent:GetChildren()) do
            page.Visible = false
        end
        tabPage.Visible = true
    end)

    return tabPage
end

-- [[ Aba "Auto Farm Level" ]]
local autoFarmTab = createTab("Auto Farm Level")

local autoFarmToggle = Instance.new("TextButton")
autoFarmToggle.Name = "AutoFarmToggle"
autoFarmToggle.Text = "Auto Farm: OFF"
autoFarmToggle.Font = Enum.Font.GothamSemibold
autoFarmToggle.TextColor3 = THEME_COLOR.Accent
autoFarmToggle.TextSize = 14
autoFarmToggle.BackgroundColor3 = THEME_COLOR.ToggleOff
autoFarmToggle.BorderSizePixel = 0
autoFarmToggle.Size = UDim2.new(0, 200, 0, 30)
autoFarmToggle.Position = UDim2.new(0.5, -100, 0, 10)
autoFarmToggle.AutoButtonColor = false
autoFarmToggle.Parent = autoFarmTab

createRoundedFrame(autoFarmToggle, 4)
createGlow(autoFarmToggle, THEME_COLOR.Glow)

autoFarmToggle.MouseButton1Click:Connect(function()
    if not autoFarmEnabled then
        startAutoFarm()
        autoFarmToggle.Text = "Auto Farm: ON"
        autoFarmToggle.BackgroundColor3 = THEME_COLOR.ToggleOn
    else
        stopAutoFarm()
        autoFarmToggle.Text = "Auto Farm: OFF"
        autoFarmToggle.BackgroundColor3 = THEME_COLOR.ToggleOff
    end
end)

-- [[ Função de Minimizar ]]
local isMinimized = false
minimizeButton.MouseButton1Click:Connect(function()
    isMinimized = not isMinimized
    if isMinimized then
        TweenService:Create(mainFrame, TweenInfo.new(0.3), { Size = UDim2.new(0, 450, 0, 30) }):Play()
    else
        TweenService:Create(mainFrame, TweenInfo.new(0.3), { Size = UDim2.new(0, 450, 0, 300) }):Play()
    end
end)

-- [[ Animação de Abertura ]]
mainFrame.Size = UDim2.new(0, 450, 0, 0)
mainFrame.Visible = true
TweenService:Create(mainFrame, TweenInfo.new(0.5, Enum.EasingStyle.Back, Enum.EasingDirection.Out), { Size = UDim2.new(0, 450, 0, 300) }):Play()

-- [[ Abrir a primeira aba por padrão ]]
for _, tab in ipairs(tabContent:GetChildren()) do
    if tab:IsA("ScrollingFrame") then
        tab.Visible = true
        break
    end
end

-- [[ Sistema Anti-AFK Contínuo ]]
coroutine.wrap(function()
    while true do
        task.wait(300) -- 5 minutos
        antiAFK()
    end
end)()

print("👺 " .. HUB_NAME .. " carregado com sucesso!")
