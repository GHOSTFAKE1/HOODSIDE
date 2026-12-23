# HOODSIDE
HOODSIDE 

-- XAVIULIX HUB 6SEVEN
-- Para tu propio juego de Roblox

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local camera = workspace.CurrentCamera

local gui = Instance.new("ScreenGui")
gui.Name = "XaviulixHub"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local blue = Color3.fromRGB(0, 110, 255)
local dark = Color3.fromRGB(8, 10, 18)

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 540, 0, 440)
frame.Position = UDim2.new(0.5, -270, 0.5, -220)
frame.BackgroundColor3 = dark
frame.BorderSizePixel = 0
frame.Parent = gui

Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 14)

local stroke = Instance.new("UIStroke")
stroke.Color = blue
stroke.Thickness = 2
stroke.Parent = frame

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -60, 0, 65)
title.Position = UDim2.new(0, 15, 0, 5)
title.BackgroundTransparency = 1
title.Text = "♛ XAVIULIX HUB 6SEVEN"
title.TextColor3 = Color3.fromRGB(30, 145, 255)
title.TextSize = 27
title.Font = Enum.Font.GothamBlack
title.Parent = frame

local close = Instance.new("TextButton")
close.Size = UDim2.new(0, 38, 0, 38)
close.Position = UDim2.new(1, -48, 0, 15)
close.Text = "X"
close.TextColor3 = Color3.new(1,1,1)
close.BackgroundColor3 = Color3.fromRGB(35, 40, 55)
close.Parent = frame

close.MouseButton1Click:Connect(function()
    frame.Visible = false
end)

local sidebar = Instance.new("Frame")
sidebar.Size = UDim2.new(0, 145, 1, -85)
sidebar.Position = UDim2.new(0, 10, 0, 75)
sidebar.BackgroundColor3 = Color3.fromRGB(12, 16, 28)
sidebar.Parent = frame

Instance.new("UICorner", sidebar).CornerRadius = UDim.new(0, 10)

local content = Instance.new("ScrollingFrame")
content.Size = UDim2.new(1, -175, 1, -85)
content.Position = UDim2.new(0, 165, 0, 75)
content.BackgroundColor3 = Color3.fromRGB(12, 16, 28)
content.BorderSizePixel = 0
content.ScrollBarThickness = 4
content.ScrollBarImageColor3 = blue
content.CanvasSize = UDim2.new(0, 0, 0, 500)
content.Parent = frame

Instance.new("UICorner", content).CornerRadius = UDim.new(0, 10)

local layout = Instance.new("UIListLayout")
layout.Padding = UDim.new(0, 7)
layout.Parent = content

local padding = Instance.new("UIPadding")
padding.PaddingTop = UDim.new(0, 10)
padding.PaddingLeft = UDim.new(0, 10)
padding.PaddingRight = UDim.new(0, 10)
padding.Parent = content

local humanoid

local function getHumanoid()
    local character = player.Character
    return character and character:FindFirstChildOfClass("Humanoid")
end

local states = {
    Speed = false,
    Jump = false,
    Stamina = false,
    ESP = false,
    Aimbot = false,
    Hitbox = false,
    AutoFarm = false,
    AutoShoot = false
}

local function makeToggle(name, description, callback)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -5, 0, 53)
    button.BackgroundColor3 = Color3.fromRGB(20, 25, 40)
    button.Text = ""
    button.Parent = content

    Instance.new("UICorner", button).CornerRadius = UDim.new(0, 8)

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0.7, 0, 0.5, 0)
    label.Position = UDim2.new(0, 10, 0, 2)
    label.BackgroundTransparency = 1
    label.Text = name
    label.TextColor3 = Color3.new(1,1,1)
    label.TextSize = 15
    label.Font = Enum.Font.GothamBold
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = button

    local desc = Instance.new("TextLabel")
    desc.Size = UDim2.new(0.8, 0, 0.4, 0)
    desc.Position = UDim2.new(0, 10, 0.5, 0)
    desc.BackgroundTransparency = 1
    desc.Text = description
    desc.TextColor3 = Color3.fromRGB(150,160,180)
    desc.TextSize = 10
    desc.TextXAlignment = Enum.TextXAlignment.Left
    desc.Parent = button

    local toggle = Instance.new("TextLabel")
    toggle.Size = UDim2.new(0, 48, 0, 25)
    toggle.Position = UDim2.new(1, -60, 0.5, -12)
    toggle.BackgroundColor3 = Color3.fromRGB(55,60,75)
    toggle.Text = "OFF"
    toggle.TextColor3 = Color3.new(1,1,1)
    toggle.TextSize = 10
    toggle.Font = Enum.Font.GothamBold
    toggle.Parent = button

    Instance.new("UICorner", toggle).CornerRadius = UDim.new(1,0)

    button.MouseButton1Click:Connect(function()
        states[name] = not states[name]

        toggle.Text = states[name] and "ON" or "OFF"
        toggle.BackgroundColor3 = states[name]
            and blue or Color3.fromRGB(55,60,75)

        callback(states[name])
    end)
end

local function makeTab(name)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -10, 0, 42)
    button.Position = UDim2.new(0, 5, 0, 0)
    button.BackgroundColor3 = Color3.fromRGB(18, 24, 40)
    button.Text = name
    button.TextColor3 = Color3.new(1,1,1)
    button.TextSize = 13
    button.Font = Enum.Font.GothamBold
    button.Parent = sidebar

    return button
end

local tabLayout = Instance.new("UIListLayout")
tabLayout.Padding = UDim.new(0, 7)
tabLayout.Parent = sidebar

local function getNPCs()
    return workspace:FindFirstChild("TrainingNPCs")
end

local function nearestNPC()
    local folder = getNPCs()
    local character = player.Character
    local root = character and character:FindFirstChild("HumanoidRootPart")

    if not folder or not root then return nil end

    local nearest, distance = nil, math.huge

    for _, npc in ipairs(folder:GetChildren()) do
        local part = npc:FindFirstChild("HumanoidRootPart")
        local hum = npc:FindFirstChildOfClass("Humanoid")

        if part and hum and hum.Health > 0 then
            local d = (part.Position - root.Position).Magnitude
            if d < distance then
                distance = d
                nearest = part
            end
        end
    end

    return nearest
end

local function refreshCharacter()
    humanoid = getHumanoid()
end

player.CharacterAdded:Connect(function()
    task.wait(1)
    refreshCharacter()
end)

refreshCharacter()

-- SPEED
makeToggle("Speed", "Velocidad personalizada", function(on)
    local h = getHumanoid()
    if h then
        h.WalkSpeed = on and 28 or 16
    end
end)

-- JUMP
makeToggle("Jump", "Salto personalizado", function(on)
    local h = getHumanoid()
    if h then
        h.UseJumpPower = true
        h.JumpPower = on and 75 or 50
    end
end)

-- STAMINA
makeToggle("Stamina", "Resistencia de práctica", function(on)
    player:SetAttribute("InfiniteStamina", on)
end)

-- AIMBOT NPC
makeToggle("Aimbot", "Seguimiento de NPC de práctica", function(on)
    states.Aimbot = on
end)

-- HITBOX NPC
makeToggle("Hitbox", "Visualización ampliada de NPC", function(on)
    local folder = getNPCs()
    if not folder then return end

    for _, npc in ipairs(folder:GetChildren()) do
        local root = npc:FindFirstChild("HumanoidRootPart")
        if root then
            root.Transparency = on and 0.4 or 1
            root.Color = blue
        end
    end
end)

-- ESP NPC
makeToggle("ESP", "Resaltar NPC de entrenamiento", function(on)
    local folder = getNPCs()
    if not folder then return end

    for _, npc in ipairs(folder:GetChildren()) do
        if npc:IsA("Model") then
            local highlight = npc:FindFirstChild("XaviulixESP")

            if on and not highlight then
                highlight = Instance.new("Highlight")
                highlight.Name = "XaviulixESP"
                highlight.FillColor = blue
                highlight.OutlineColor = Color3.new(1,1,1)
                highlight.Parent = npc
            elseif not on and highlight then
                highlight:Destroy()
            end
        end
    end
end)

-- AUTO FARM
makeToggle("AutoFarm", "Buscar monedas cercanas", function(on)
    player:SetAttribute("AutoFarmPractice", on)
end)

-- AUTO SHOOT
makeToggle("AutoShoot", "Práctica de disparo contra NPC", function(on)
    player:SetAttribute("AutoShootPractice", on)
end)

-- Aimbot: cámara hacia NPC de entrenamiento
RunService.RenderStepped:Connect(function()
    if states.Aimbot then
        local target = nearestNPC()
        if target then
            camera.CFrame = CFrame.lookAt(
                camera.CFrame.Position,
                target.Position
            )
        end
    end
end)

-- Tabs
for _, tabName in ipairs({
    "MAIN", "AIMBOT", "HITBOX",
    "VISUALS", "CHARACTER", "SPEED",
    "JUMP", "AUTO FARM", "MISC"
}) do
    local tab = makeTab(tabName)

    tab.MouseButton1Click:Connect(function()
        title.Text = "XAVIULIX HUB | " .. tabName
    end)
end

-- Mover menú
local dragging, dragStart, startPos

title.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = frame.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
    or input.UserInputType == Enum.UserInputType.Touch) then
        local delta = input.Position - dragStart
        frame.Position = UDim2.new(
            startPos.X.Scale,
            startPos.X.Offset + delta.X,
            startPos.Y.Scale,
            startPos.Y.Offset + delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

print("XAVIULIX HUB 6SEVEN cargado")

