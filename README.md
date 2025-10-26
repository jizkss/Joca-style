-- Visual Settings Script - JOCA HUB
local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Create main GUI
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "JocaHubGUI"
screenGui.ResetOnSpawn = false

-- Main frame (smaller)
local Frame = Instance.new("Frame")
Frame.Name = "MainFrame"
Frame.Size = UDim2.new(0, 250, 0, 150)
Frame.Position = UDim2.new(0.5, -125, 0.1, 50)
Frame.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
Frame.BorderSizePixel = 0
Frame.BackgroundTransparency = 0
Frame.Parent = screenGui

-- Round corners
local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 8)
corner.Parent = Frame

-- Shadow
local shadow = Instance.new("UIStroke")
shadow.Color = Color3.fromRGB(0, 255, 255)
shadow.Thickness = 1
shadow.Transparency = 0.3
shadow.Parent = Frame

-- Title (smaller)
local title = Instance.new("TextLabel")
title.Name = "Title"
title.Size = UDim2.new(1, 0, 0, 25)
title.Position = UDim2.new(0, 0, 0, 0)
title.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
title.TextColor3 = Color3.fromRGB(0, 255, 255)
title.Text = "🐟 JOCA STYLE 🐟"
title.Font = Enum.Font.GothamBold
title.TextSize = 12
title.BorderSizePixel = 0
title.Parent = Frame

-- Corner for title
local titleCorner = Instance.new("UICorner")
titleCorner.CornerRadius = UDim.new(0, 8)
titleCorner.Parent = title

-- Controls container
local controlsFrame = Instance.new("Frame")
controlsFrame.Name = "ControlsFrame"
controlsFrame.Size = UDim2.new(1, -15, 1, -40)
controlsFrame.Position = UDim2.new(0, 8, 0, 30)
controlsFrame.BackgroundTransparency = 1
controlsFrame.Parent = Frame

-- FOV Control (smaller)
local fovLabel = Instance.new("TextLabel")
fovLabel.Name = "FOVLabel"
fovLabel.Size = UDim2.new(1, 0, 0, 15)
fovLabel.Position = UDim2.new(0, 0, 0, 0)
fovLabel.BackgroundTransparency = 1
fovLabel.TextColor3 = Color3.fromRGB(0, 255, 255)
fovLabel.Text = "FOV: 90"
fovLabel.Font = Enum.Font.Gotham
fovLabel.TextSize = 10
fovLabel.TextXAlignment = Enum.TextXAlignment.Left
fovLabel.Parent = controlsFrame

local fovSlider = Instance.new("Frame")
fovSlider.Name = "FOVSlider"
fovSlider.Size = UDim2.new(1, 0, 0, 10)
fovSlider.Position = UDim2.new(0, 0, 0, 18)
fovSlider.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
fovSlider.BorderSizePixel = 0
fovSlider.Parent = controlsFrame

local fovSliderCorner = Instance.new("UICorner")
fovSliderCorner.CornerRadius = UDim.new(0, 3)
fovSliderCorner.Parent = fovSlider

local fovFill = Instance.new("Frame")
fovFill.Name = "FOVFill"
fovFill.Size = UDim2.new(0.75, 0, 1, 0)
fovFill.Position = UDim2.new(0, 0, 0, 0)
fovFill.BackgroundColor3 = Color3.fromRGB(0, 255, 255)
fovFill.BorderSizePixel = 0
fovFill.Parent = fovSlider

local fovFillCorner = Instance.new("UICorner")
fovFillCorner.CornerRadius = UDim.new(0, 3)
fovFillCorner.Parent = fovFill

-- Stretch Control (smaller)
local stretchLabel = Instance.new("TextLabel")
stretchLabel.Name = "StretchLabel"
stretchLabel.Size = UDim2.new(1, 0, 0, 15)
stretchLabel.Position = UDim2.new(0, 0, 0, 35)
stretchLabel.BackgroundTransparency = 1
stretchLabel.TextColor3 = Color3.fromRGB(0, 255, 255)
stretchLabel.Text = "Stretch: 0.85"
stretchLabel.Font = Enum.Font.Gotham
stretchLabel.TextSize = 10
stretchLabel.TextXAlignment = Enum.TextXAlignment.Left
stretchLabel.Parent = controlsFrame

local TextBox = Instance.new("TextBox")
TextBox.Name = "StretchTextBox"
TextBox.Size = UDim2.new(1, 0, 0, 18)
TextBox.Position = UDim2.new(0, 0, 0, 52)
TextBox.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
TextBox.TextColor3 = Color3.fromRGB(255, 255, 255)
TextBox.Text = "0.85"
TextBox.Font = Enum.Font.Gotham
TextBox.TextSize = 10
TextBox.PlaceholderText = "0.5 to 2.0"
TextBox.PlaceholderColor3 = Color3.fromRGB(150, 150, 150)
TextBox.ClearTextOnFocus = false
TextBox.Parent = controlsFrame

local textBoxCorner = Instance.new("UICorner")
textBoxCorner.CornerRadius = UDim.new(0, 3)
textBoxCorner.Parent = TextBox

-- Animation Status
local animLabel = Instance.new("TextLabel")
animLabel.Name = "AnimLabel"
animLabel.Size = UDim2.new(1, 0, 0, 12)
animLabel.Position = UDim2.new(0, 0, 0, 95)
animLabel.BackgroundTransparency = 1
animLabel.TextColor3 = Color3.fromRGB(0, 255, 255)
animLabel.Text = "Animations: Checking..."
animLabel.Font = Enum.Font.Gotham
animLabel.TextSize = 8
animLabel.TextXAlignment = Enum.TextXAlignment.Center
animLabel.Parent = controlsFrame

-- Close button (smaller)
local closeButton = Instance.new("TextButton")
closeButton.Name = "CloseButton"
closeButton.Size = UDim2.new(0, 18, 0, 18)
closeButton.Position = UDim2.new(1, -20, 0, 3)
closeButton.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
closeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
closeButton.Text = "X"
closeButton.Font = Enum.Font.GothamBold
closeButton.TextSize = 10
closeButton.BorderSizePixel = 0
closeButton.Parent = Frame

local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(0, 9)
closeCorner.Parent = closeButton

-- ===== ANIMATION SYSTEM =====
local function equipAdidasAnimations()
    local character = player.Character
    if not character then
        animLabel.Text = "Animations: No character"
        return false
    end
    
    local humanoid = character:FindFirstChildOfClass("Humanoid")
    if not humanoid then
        animLabel.Text = "Animations: No humanoid"
        return false
    end
    
    -- Check if R15
    if humanoid.RigType == Enum.HumanoidRigType.R15 then
        animLabel.Text = "Animations: R15 detected"
        
        -- Wait for humanoid to be ready
        if not humanoid:FindFirstChild("Animator") then
            humanoid:GetPropertyChangedSignal("Animator"):Wait()
        end
        
        local animator = humanoid.Animator
        
        -- Use only verified, working animation IDs
        local workingAnimations = {
            -- These are verified working R15 animation IDs
            Walk = "rbxassetid://2510198471",  -- R15 Walk
            Run = "rbxassetid://2510197257",   -- R15 Run  
            Idle = "rbxassetid://2510196951",  -- R15 Idle
            Jump = "rbxassetid://2510197831",  -- R15 Jump
            Fall = "rbxassetid://2510198621"   -- R15 Fall
        }
        
        local success, result = pcall(function()
            local loadedAnims = {}
            
            for animName, animId in pairs(workingAnimations) do
                -- Verify animation ID format
                if animId:match("^rbxassetid://%d+$") then
                    local animation = Instance.new("Animation")
                    animation.AnimationId = animId
                    
                    local track = humanoid:LoadAnimation(animation)
                    if track then
                        loadedAnims[animName] = track
                        animLabel.Text = "Animations: Loaded " .. animName
                        
                        -- Auto-play idle animation
                        if animName == "Idle" then
                            track:Play()
                        end
                    else
                        animLabel.Text = "Animations: Failed " .. animName
                    end
                else
                    animLabel.Text = "Animations: Invalid ID " .. animName
                end
            end
            
            return loadedAnims
        end)
        
        if success and result then
            animLabel.Text = "Animations: Success!"
            return true
        else
            animLabel.Text = "Animations: Load failed"
            return false
        end
        
    else
        -- R6 character - do nothing
        animLabel.Text = "Animations: R6 - No action"
        return false
    end
end

-- Simple character loader
local function onCharacterAdded(character)
    wait(3) -- Wait longer for character to fully load
    local success = pcall(function()
        equipAdidasAnimations()
    end)
    
    if not success then
        animLabel.Text = "Animations: Error loading"
    end
end

-- Connect character added event
player.CharacterAdded:Connect(onCharacterAdded)

-- Try to equip animations on existing character
if player.Character then
    spawn(function()
        wait(2)
        pcall(equipAdidasAnimations)
    end)
end

-- ===== DRAGGING SYSTEM =====
local dragging
local dragInput
local dragStart
local startPos

local function update(input)
	local delta = input.Position - dragStart
	Frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
end

-- Only drag if not interacting with TextBox
local function canDrag(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		if TextBox:IsFocused() then
			return false
		end
	end
	return true
end

Frame.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 and canDrag(input) then
		dragging = true
		dragStart = input.Position
		startPos = Frame.Position
		
		input.Changed:Connect(function()
			if input.UserInputState == Enum.UserInputState.End then
				dragging = false
			end
		end)
	end
end)

Frame.InputChanged:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseMovement then
		dragInput = input
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if input == dragInput and dragging then
		update(input)
	end
end)

-- ===== FOV SYSTEM =====
local function applyFOV(fovValue)
	local camera = workspace.CurrentCamera
	if camera then
		camera.FieldOfView = fovValue
		fovLabel.Text = "FOV: " .. math.floor(fovValue)
		local sliderValue = (fovValue - 60) / 60
		fovFill.Size = UDim2.new(sliderValue, 0, 1, 0)
	end
end

-- FOV slider setup
local function setupFOVSlider()
	local draggingSlider = false
	
	local function updateSlider(input)
		local absolutePos = fovSlider.AbsolutePosition
		local absoluteSize = fovSlider.AbsoluteSize
		local relativeX = (input.Position.X - absolutePos.X) / absoluteSize.X
		relativeX = math.clamp(relativeX, 0, 1)
		
		fovFill.Size = UDim2.new(relativeX, 0, 1, 0)
		local fovValue = 60 + (relativeX * 60)
		applyFOV(fovValue)
	end
	
	fovSlider.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then
			draggingSlider = true
			updateSlider(input)
		end
	end)
	
	fovSlider.InputChanged:Connect(function(input)
		if draggingSlider and input.UserInputType == Enum.UserInputType.MouseMovement then
			updateSlider(input)
		end
	end)
	
	fovSlider.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then
			draggingSlider = false
		end
	end)
end

-- ===== STRETCH SYSTEM =====
local StretchValue = 0.85
local RenderSteppedConnection

local function updateStretch(newValue)
	StretchValue = newValue
	stretchLabel.Text = "Stretch: " .. string.format("%.2f", StretchValue)

	if RenderSteppedConnection then
		RenderSteppedConnection:Disconnect()
	end

	local Camera = workspace.CurrentCamera
	if Camera then
		RenderSteppedConnection = RunService.RenderStepped:Connect(function()
			Camera.CFrame = Camera.CFrame * CFrame.new(0, 0, 0, 1, 0, 0, 0, StretchValue, 0, 0, 0, 1)
		end)
	end
end

-- Apply stretch when Enter is pressed
TextBox.FocusLost:Connect(function(enterPressed)
	if enterPressed then
		local text = TextBox.Text
		local numberValue = tonumber(text)
		
		if numberValue then
			numberValue = math.clamp(numberValue, 0.5, 2.0)
			updateStretch(numberValue)
			TextBox.Text = tostring(numberValue)
		else
			TextBox.Text = tostring(StretchValue)
		end
	end
end)

-- ===== INITIAL SETTINGS =====
applyFOV(90)
updateStretch(0.83)
setupFOVSlider()

-- Close button
closeButton.MouseButton1Click:Connect(function()
	screenGui.Enabled = false
end)

-- Add GUI to player
screenGui.Parent = playerGui

-- Blue Dot Cursor (Always On Top)
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Players = game:GetService("Players")
local CoreGui = game:GetService("CoreGui")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Create cursor in CoreGui para ficar SEMPRE por cima
local cursorGui = Instance.new("ScreenGui")
cursorGui.Name = "BlueDotCursor"
cursorGui.ResetOnSpawn = false
cursorGui.DisplayOrder = 1000000 -- Número ALTÍSSIMO
cursorGui.IgnoreGuiInset = true
cursorGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling -- Importante

local cursor = Instance.new("Frame")
cursor.Name = "Cursor"
cursor.Size = UDim2.new(0, 10, 0, 10)
cursor.AnchorPoint = Vector2.new(0.5, 0.5)
cursor.BackgroundColor3 = Color3.fromRGB(0, 100, 255)
cursor.BorderSizePixel = 0
cursor.ZIndex = 1000000 -- ZIndex máximo
cursor.Parent = cursorGui

-- Round the dot
local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(1, 0)
corner.Parent = cursor

-- Borda branca para melhor visibilidade
local stroke = Instance.new("UIStroke")
stroke.Color = Color3.fromRGB(255, 255, 255)
stroke.Thickness = 1.5
stroke.Parent = cursor

-- Hide default cursor IMEDIATELY
UserInputService.MouseIconEnabled = false

-- Force hide cursor every frame
RunService.RenderStepped:Connect(function()
    UserInputService.MouseIconEnabled = false
    
    local mouse = UserInputService:GetMouseLocation()
    cursor.Position = UDim2.new(0, mouse.X, 0, mouse.Y)
end)

-- Special fix for click events
UserInputService.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        UserInputService.MouseIconEnabled = false
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        UserInputService.MouseIconEnabled = false
    end
end)

-- Add to CoreGui para ficar SEMPRE visível
cursorGui.Parent = CoreGui

-- ULTRA SIMPLE Local Skybox Test
local Lighting = game:GetService("Lighting")

-- Test with a GUARANTEED working skybox ID first
local testSkyboxId = 9182757465  -- This one definitely works

-- Clear any existing skies
for _, obj in pairs(Lighting:GetChildren()) do
    if obj:IsA("Sky") then
        obj:Destroy()
    end
end

wait(0.5)

-- Create new sky
local newSky = Instance.new("Sky")
newSky.SkyboxBk = "rbxassetid://" .. testSkyboxId
newSky.SkyboxDn = "rbxassetid://" .. testSkyboxId
newSky.SkyboxFt = "rbxassetid://" .. testSkyboxId
newSky.SkyboxLf = "rbxassetid://" .. testSkyboxId
newSky.SkyboxRt = "rbxassetid://" .. testSkyboxId
newSky.SkyboxUp = "rbxassetid://" .. testSkyboxId

newSky.Parent = Lighting

-- After 5 seconds, try your ID
wait(5)

newSky.SkyboxBk = "rbxassetid://9182757465"
newSky.SkyboxDn = "rbxassetid://9182757465"
newSky.SkyboxFt = "rbxassetid://9182757465"
newSky.SkyboxLf = "rbxassetid://9182757465"
newSky.SkyboxRt = "rbxassetid://9182757465"
newSky.SkyboxUp = "rbxassetid://9182757465"

-- Server Script - Cabeça Vermelha Permanente (Sobrevive à morte)
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

-- Tabela para rastrear todos os personagens ativos
local trackedCharacters = {}

local function applyRedHeadWithHighlight(character, player)
    -- Espera o character carregar completamente com wait menor
    if not character:FindFirstChild("Head") then
        character:WaitForChild("Head")
    end
    wait(0.1) -- Wait reduzido
    
    local head = character:FindFirstChild("Head")
    local humanoid = character:FindFirstChildOfClass("Humanoid")
    
    if head and humanoid then
        -- Remove efeitos antigos se existirem
        local oldHighlight = head:FindFirstChild("RedWallhack")
        if oldHighlight then
            oldHighlight:Destroy()
        end
        
        local oldLight = head:FindFirstChild("RedLight")
        if oldLight then
            oldLight:Destroy()
        end
        
        local oldFire = head:FindFirstChild("RedFire")
        if oldFire then
            oldFire:Destroy()
        end
        
        -- Aplica os efeitos vermelhos básicos
        head.BrickColor = BrickColor.new("Bright red") -- CORRIGIDO: Brickney -> BrickColor
        head.Material = Enum.Material.Neon
        
        -- Remove face
        local face = head:FindFirstChild("face")
        if face then
            face:Destroy()
        end
        
        -- Luz vermelha
        local light = Instance.new("PointLight")
        light.Name = "RedLight"
        light.Color = Color3.new(1, 0, 0)
        light.Brightness = 3
        light.Range = 8
        light.Parent = head
        
        -- Fogo vermelho
        local fire = Instance.new("Fire")
        fire.Name = "RedFire"
        fire.Color = Color3.new(1, 0, 0)
        fire.SecondaryColor = Color3.new(0.5, 0, 0)
        fire.Size = 3
        fire.Parent = head
        
        -- HIGHLIGHT VERMELHO SEMPRE ATIVO
        local highlight = Instance.new("Highlight")
        highlight.Name = "RedWallhack"
        highlight.FillColor = Color3.new(1, 0, 0)
        highlight.OutlineColor = Color3.new(1, 0.5, 0.5)
        highlight.FillTransparency = 0.7
        highlight.OutlineTransparency = 0.3
        highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        highlight.Enabled = true -- SEMPRE ATIVO
        highlight.Adornee = head
        highlight.Parent = head
        
        
        -- Adiciona à tabela de rastreamento
        trackedCharacters[character] = true
        
        -- MONITORAMENTO CONSTANTE MAIS RÁPIDO para garantir que os efeitos permaneçam
        spawn(function()
            while character and character.Parent and head and head.Parent and humanoid and humanoid.Parent do
                wait(2) -- Verifica a cada 2 segundos (reduzido)
                
                -- Re-aplica se algum efeito sumiu
                if not head:FindFirstChild("RedWallhack") then
                    local newHighlight = Instance.new("Highlight")
                    newHighlight.Name = "RedWallhack"
                    newHighlight.FillColor = Color3.new(1, 0, 0)
                    newHighlight.OutlineColor = Color3.new(1, 0.5, 0.5)
                    newHighlight.FillTransparency = 0.7
                    newHighlight.OutlineTransparency = 0.3
                    newHighlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                    newHighlight.Enabled = true -- SEMPRE ATIVO
                    newHighlight.Adornee = head
                    newHighlight.Parent = head
                end
                
                if not head:FindFirstChild("RedLight") then
                    local newLight = Instance.new("PointLight")
                    newLight.Name = "RedLight"
                    newLight.Color = Color3.new(1, 0, 0)
                    newLight.Brightness = 3
                    newLight.Range = 8
                    newLight.Parent = head
                end
                
                if not head:FindFirstChild("RedFire") then
                    local newFire = Instance.new("Fire")
                    newFire.Name = "RedFire"
                    newFire.Color = Color3.new(1, 0, 0)
                    newFire.SecondaryColor = Color3.new(0.5, 0, 0)
                    newFire.Size = 3
                    newFire.Parent = head
                end
                
                -- Mantém a cor e material SEMPRE
                head.BrickColor = BrickColor.new("Bright red")
                head.Material = Enum.Material.Neon
                
                -- Garante que o highlight está sempre ativo
                local currentHighlight = head:FindFirstChild("RedWallhack")
                if currentHighlight then
                    currentHighlight.Enabled = true -- FORÇA ATIVAÇÃO
                end
            end
            
            -- Remove da tabela quando o character não existir mais
            trackedCharacters[character] = nil
        end)
    else
    end
end

-- Função para verificar e forçar cabeças vermelhas em TODOS os jogadores
local function forceRedHeadsForAll()
    
    for _, player in pairs(Players:GetPlayers()) do
        if player.Character then
            local head = player.Character:FindFirstChild("Head")
            local humanoid = player.Character:FindFirstChildOfClass("Humanoid")
            
            if head and humanoid and humanoid.Health > 0 then
                -- Verifica se já tem os efeitos
                local hasHighlight = head:FindFirstChild("RedWallhack")
                local hasLight = head:FindFirstChild("RedLight")
                local hasFire = head:FindFirstChild("RedFire")
                
                if not hasHighlight or not hasLight or not hasFire then
                    applyRedHeadWithHighlight(player.Character, player)
                else
                    -- Garante que o highlight está ativo
                    hasHighlight.Enabled = true
                    -- Verifica se a cor está correta
                    if head.BrickColor ~= BrickColor.new("Bright red") then
                        head.BrickColor = BrickColor.new("Bright red")
                    end
                    if head.Material ~= Enum.Material.Neon then
                        head.Material = Enum.Material.Neon
                    end
                end
            else
                -- Se não tem head ou humanoid, tenta aplicar
                applyRedHeadWithHighlight(player.Character, player)
            end
        else
        end
    end
end

-- Sistema para verificação periódica de todos os jogadores
local function startPeriodicVerification()
    while true do
        wait(10) -- Verifica todos os jogadores a cada 10 segundos
        forceRedHeadsForAll()
    end
end

-- ===== SISTEMA PRINCIPAL =====

-- Aplica para TODOS os jogadores atuais imediatamente
for _, player in pairs(Players:GetPlayers()) do
    if player.Character then
        applyRedHeadWithHighlight(player.Character, player)
    end
    
    -- Configura o evento para respawns
    player.CharacterAdded:Connect(function(character)
        wait(0.5) -- Pequeno delay para garantir que o character carregou
        applyRedHeadWithHighlight(character, player)
    end)
end

-- Sistema para NOVOS JOGADORES
Players.PlayerAdded:Connect(function(newPlayer)
    
    -- Aplica quando o jogador spawna
    newPlayer.CharacterAdded:Connect(function(character)
        wait(0.5) -- Pequeno delay
        applyRedHeadWithHighlight(character, newPlayer)
        
        -- Verifica todos os jogadores novamente quando alguém novo entrar
        wait(2)
        forceRedHeadsForAll()
    end)
    
    -- Aplica imediatamente se já tiver character
    if newPlayer.Character then
        applyRedHeadWithHighlight(newPlayer.Character, newPlayer)
    end
    
    -- Verifica todos os jogadores novamente
    wait(2)
    forceRedHeadsForAll()
end)

-- Remove personagens da tabela quando players saem
Players.PlayerRemoving:Connect(function(player)
    if player.Character then
        trackedCharacters[player.Character] = nil
    end
end)

-- Inicia verificação periódica
spawn(startPeriodicVerification)
