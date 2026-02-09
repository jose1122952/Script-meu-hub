-- SINTONÍA RP HUB - VERSÃO MOBILE
-- Otimizado para celular com botões grandes

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local VirtualUser = game:GetService("VirtualUser")
local UserInputService = game:GetService("UserInputService")
local player = Players.LocalPlayer

-- Configurações Mobile
local Config = {
    AutoFarm = false,
    WalkSpeed = 16,
    ESP_Lixo = false,
    DelayFind = 0.3,
    DelayPickup = 0.3,
    DelayDeposit = 0.3
}

-- Variáveis
local farming = false
local ESP_LIXOS = {}

-- Funções básicas MOBILE
local function getChar()
    return player.Character or player.CharacterAdded:Wait()
end

local function getRoot()
    local char = getChar()
    local root = char:WaitForChild("HumanoidRootPart", 2)
    return root
end

-- TP Mobile (simples e funcional)
local function tpMobile(pos)
    local root = getRoot()
    if root then
        root.CFrame = CFrame.new(pos.X, pos.Y + 3, pos.Z)
        task.wait(0.1)
        return true
    end
    return false
end

-- Interação Mobile
local function interactMobile(obj)
    if not obj then return false end
    
    for _,v in pairs(obj:GetDescendants()) do
        if v:IsA("ProximityPrompt") then
            fireproximityprompt(v)
            task.wait(0.15)
            return true
        end
    end
    return false
end

-- AUTOFARM MOBILE (simples e eficiente)
task.spawn(function()
    while true do
        task.wait(1)
        
        if Config.AutoFarm and not farming then
            farming = true
            
            while Config.AutoFarm do
                -- Procura pasta de lixos
                local lixosFolder = workspace:FindFirstChild("Lixos")
                
                if lixosFolder then
                    for _, lixo in pairs(lixosFolder:GetChildren()) do
                        if not Config.AutoFarm then break end
                        
                        if lixo:IsA("BasePart") then
                            -- TP para lixo
                            tpMobile(lixo.Position)
                            task.wait(Config.DelayFind)
                            
                            -- Pega lixo
                            if interactMobile(lixo) then
                                task.wait(Config.DelayPickup)
                                
                                -- Procura depósito
                                local deposito = workspace:FindFirstChild("Deposito")
                                if deposito then
                                    local depositoPos = deposito.Position
                                    if deposito:IsA("Model") and deposito.PrimaryPart then
                                        depositoPos = deposito.PrimaryPart.Position
                                    end
                                    
                                    -- TP para depósito
                                    tpMobile(depositoPos)
                                    task.wait(Config.DelayDeposit)
                                    
                                    -- Deposita
                                    interactMobile(deposito)
                                end
                            end
                        end
                    end
                end
                
                task.wait(0.5)
            end
            
            farming = false
        end
    end
end)

-- WALKSPEED MOBILE
task.spawn(function()
    while true do
        task.wait(0.3)
        if player.Character then
            local humanoid = player.Character:FindFirstChild("Humanoid")
            if humanoid then
                humanoid.WalkSpeed = Config.WalkSpeed
            end
        end
    end
end)

-- ANTI AFK MOBILE
task.spawn(function()
    while true do
        task.wait(35) -- Mais tempo para mobile
        pcall(function()
            VirtualUser:CaptureController()
            VirtualUser:ClickButton2(Vector2.new())
        end)
    end
end)

-- ESP LIXO MOBILE (simples)
task.spawn(function()
    while true do
        task.wait(0.3)
        
        if Config.ESP_Lixo then
            local lixosFolder = workspace:FindFirstChild("Lixos")
            if lixosFolder then
                for _, lixo in pairs(lixosFolder:GetChildren()) do
                    if lixo:IsA("BasePart") and not ESP_LIXOS[lixo] then
                        -- ESP simples para mobile
                        local billboard = Instance.new("BillboardGui")
                        billboard.Name = "ESPMobile"
                        billboard.Size = UDim2.new(0, 100, 0, 40)
                        billboard.AlwaysOnTop = true
                        billboard.Parent = lixo
                        
                        local text = Instance.new("TextLabel")
                        text.Size = UDim2.new(1, 0, 1, 0)
                        text.BackgroundTransparency = 1
                        text.Text = "🗑️"
                        text.TextColor3 = Color3.fromRGB(0, 255, 0)
                        text.Font = Enum.Font.SourceSansBold
                        text.TextSize = 24
                        text.Parent = billboard
                        
                        ESP_LIXOS[lixo] = {billboard = billboard, text = text}
                    end
                end
            end
        else
            -- Limpa ESP
            for lixo, esp in pairs(ESP_LIXOS) do
                if esp.billboard then
                    esp.billboard:Destroy()
                end
            end
            ESP_LIXOS = {}
        end
    end
end)

-- GUI MOBILE COM BOTÕES GRANDES
local gui = Instance.new("ScreenGui")
gui.Name = "MobileHub"
gui.ResetOnSpawn = false
gui.DisplayOrder = 999

-- Espera PlayerGui
repeat task.wait() until player:FindFirstChild("PlayerGui")
gui.Parent = player.PlayerGui

-- Container principal
local mainContainer = Instance.new("Frame")
mainContainer.Size = UDim2.new(1, 0, 0, 250)
mainContainer.Position = UDim2.new(0, 0, 1, -250) -- Parte inferior
mainContainer.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
mainContainer.BackgroundTransparency = 0.2
mainContainer.Parent = gui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 15)
corner.Parent = mainContainer

-- Barra de título (arrasta para cima/baixo)
local dragBar = Instance.new("Frame")
dragBar.Size = UDim2.new(1, 0, 0, 40)
dragBar.BackgroundColor3 = Color3.fromRGB(0, 100, 200)
dragBar.Parent = mainContainer

local dragCorner = Instance.new("UICorner")
dragCorner.CornerRadius = UDim.new(0, 15)
dragCorner.Parent = dragBar

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 1, 0)
title.BackgroundTransparency = 1
title.Text = "📱 SINTONÍA MOBILE"
title.TextColor3 = Color3.new(1, 1, 1)
title.Font = Enum.Font.SourceSansBold
title.TextSize = 20
title.Parent = dragBar

-- Grid de botões (2x2)
local buttonGrid = Instance.new("UIGridLayout")
buttonGrid.CellPadding = UDim2.new(0, 10, 0, 10)
buttonGrid.CellSize = UDim2.new(0.5, -15, 0, 80)
buttonGrid.Parent = mainContainer
buttonGrid.HorizontalAlignment = Enum.HorizontalAlignment.Center
buttonGrid.StartCorner = Enum.StartCorner.TopLeft

-- Container dos botões
local buttonsContainer = Instance.new("Frame")
buttonsContainer.Size = UDim2.new(1, -20, 1, -50)
buttonsContainer.Position = UDim2.new(0, 10, 0, 50)
buttonsContainer.BackgroundTransparency = 1
buttonsContainer.Parent = mainContainer

-- Função para criar botões móveis
local function createMobileButton(text, icon, key, color)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, 0, 1, 0)
    button.BackgroundColor3 = color
    button.Text = icon .. "\n" .. text .. "\n" .. (Config[key] and "ON" or "OFF")
    button.TextColor3 = Color3.new(1, 1, 1)
    button.Font = Enum.Font.SourceSansBold
    button.TextSize = 16
    button.TextWrapped = true
    
    local buttonCorner = Instance.new("UICorner")
    buttonCorner.CornerRadius = UDim.new(0, 12)
    buttonCorner.Parent = button
    
    -- Efeito de clique
    button.MouseButton1Down:Connect(function()
        button.BackgroundColor3 = Color3.fromRGB(
            math.floor(color.R * 255 * 0.7),
            math.floor(color.G * 255 * 0.7),
            math.floor(color.B * 255 * 0.7)
        )
    end)
    
    button.MouseButton1Up:Connect(function()
        button.BackgroundColor3 = color
        task.wait(0.1)
        
        -- Ação do botão
        Config[key] = not Config[key]
        button.Text = icon .. "\n" .. text .. "\n" .. (Config[key] and "ON" or "OFF")
        
        if key == "AutoFarm" then
            if Config[key] then
                print("[MOBILE] Farm ativado!")
            else
                print("[MOBILE] Farm desativado!")
            end
        end
    end)
    
    button.MouseLeave:Connect(function()
        button.BackgroundColor3 = color
    end)
    
    return button
end

-- Cria botões móveis
local farmBtn = createMobileButton("AUTOFARM", "🤖", "AutoFarm", Color3.fromRGB(0, 150, 0))
farmBtn.Parent = buttonsContainer

local espBtn = createMobileButton("ESP LIXO", "🗑️", "ESP_Lixo", Color3.fromRGB(0, 100, 200))
espBtn.Parent = buttonsContainer

-- Botão de velocidade
local speedBtn = Instance.new("TextButton")
speedBtn.Size = UDim2.new(1, 0, 1, 0)
speedBtn.BackgroundColor3 = Color3.fromRGB(200, 100, 0)
speedBtn.Text = "⚡ VELOCIDADE\n" .. Config.WalkSpeed
speedBtn.TextColor3 = Color3.new(1, 1, 1)
speedBtn.Font = Enum.Font.SourceSansBold
speedBtn.TextSize = 18
speedBtn.TextWrapped = true
speedBtn.Parent = buttonsContainer

local speedCorner = Instance.new("UICorner")
speedCorner.CornerRadius = UDim.new(0, 12)
speedCorner.Parent = speedBtn

speedBtn.MouseButton1Click:Connect(function()
    Config.WalkSpeed = Config.WalkSpeed + 4
    if Config.WalkSpeed > 40 then
        Config.WalkSpeed = 16
    end
    speedBtn.Text = "⚡ VELOCIDADE\n" .. Config.WalkSpeed
end)

-- Botão de fechar/abrir
local toggleBtn = Instance.new("TextButton")
toggleBtn.Size = UDim2.new(1, 0, 1, 0)
toggleBtn.BackgroundColor3 = Color3.fromRGB(150, 40, 40)
toggleBtn.Text = "⬇️ OCULTAR"
toggleBtn.TextColor3 = Color3.new(1, 1, 1)
toggleBtn.Font = Enum.Font.SourceSansBold
toggleBtn.TextSize = 18
toggleBtn.TextWrapped = true
toggleBtn.Parent = buttonsContainer

local toggleCorner = Instance.new("UICorner")
toggleCorner.CornerRadius = UDim.new(0, 12)
toggleCorner.Parent = toggleBtn

-- Sistema de arrastar para cima/baixo
local draggingMobile = false
local dragStartMobile = nil
local startPosMobile = nil

dragBar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch then
        draggingMobile = true
        dragStartMobile = input.Position
        startPosMobile = mainContainer.Position
        
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                draggingMobile = false
                
                -- Snap para posições
                local currentY = mainContainer.Position.Y.Offset
                if currentY > -150 then
                    -- Abre
                    mainContainer:TweenPosition(
                        UDim2.new(0, 0, 1, -250),
                        Enum.EasingDirection.Out,
                        Enum.EasingStyle.Quad,
                        0.3,
                        true
                    )
                    toggleBtn.Text = "⬇️ OCULTAR"
                else
                    -- Fecha
                    mainContainer:TweenPosition(
                        UDim2.new(0, 0, 1, -80),
                        Enum.EasingDirection.Out,
                        Enum.EasingStyle.Quad,
                        0.3,
                        true
                    )
                    toggleBtn.Text = "⬆️ MOSTRAR"
                end
            end
        end)
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if draggingMobile and input.UserInputType == Enum.UserInputType.Touch then
        local delta = input.Position - dragStartMobile
        local newY = math.clamp(startPosMobile.Y.Offset + delta.Y, -250, 0)
        mainContainer.Position = UDim2.new(0, 0, 1, newY)
    end
end)

-- Toggle com botão
toggleBtn.MouseButton1Click:Connect(function()
    if mainContainer.Position.Y.Offset > -150 then
        -- Fecha
        mainContainer:TweenPosition(
            UDim2.new(0, 0, 1, -80),
            Enum.EasingDirection.Out,
            Enum.EasingStyle.Quad,
            0.3,
            true
        )
        toggleBtn.Text = "⬆️ MOSTRAR"
    else
        -- Abre
        mainContainer:TweenPosition(
            UDim2.new(0, 0, 1, -250),
            Enum.EasingDirection.Out,
            Enum.EasingStyle.Quad,
            0.3,
            true
        )
        toggleBtn.Text = "⬇️ OCULTAR"
    end
end)

-- Layout para mobile
buttonGrid:ApplyLayout()

-- Ajusta para diferentes tamanhos de tela
local function adjustForScreen()
    local screenSize = workspace.CurrentCamera.ViewportSize
    
    if screenSize.Y < 700 then
        -- Telas pequenas
        mainContainer.Size = UDim2.new(1, 0, 0, 220)
        buttonGrid.CellSize = UDim2.new(0.5, -15, 0, 70)
    else
        -- Telas normais
        mainContainer.Size = UDim2.new(1, 0, 0, 250)
        buttonGrid.CellSize = UDim2.new(0.5, -15, 0, 80)
    end
end

adjustForScreen()

-- Ajusta quando a tela muda de tamanho
workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(adjustForScreen)

-- Feedback de toque para mobile
local function touchFeedback(button)
    local originalColor = button.BackgroundColor3
    
    task.spawn(function()
        button.BackgroundColor3 = Color3.fromRGB(
            math.min(255, originalColor.R * 255 * 1.3),
            math.min(255, originalColor.G * 255 * 1.3),
            math.min(255, originalColor.B * 255 * 1.3)
        )
        task.wait(0.1)
        button.BackgroundColor3 = originalColor
    end)
end

-- Aplica feedback a todos os botões
for _, button in pairs(buttonsContainer:GetChildren()) do
    if button:IsA("TextButton") then
        button.MouseButton1Click:Connect(function()
            touchFeedback(button)
        end)
    end
end

print("=======================================")
print("SINTONÍA RP HUB MOBILE - CARREGADO!")
print("Arraste a barra azul para cima/baixo")
print("Botões grandes para touch")
print("=======================================")
