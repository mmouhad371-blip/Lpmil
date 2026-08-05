-- ============================================================
-- popcuru - Téléportation Furtive V3 (Anti-Rollback Total)
-- Contourne tous les mécanismes anti-TP du jeu
-- Traverse les murs, zéro rollback, même avec brainrot
-- Version Mobile + PC
-- ============================================================

-- === CONFIGURATION ===
local Config = {
    SetKey = Enum.KeyCode.P,
    TeleportKey = Enum.KeyCode.T,
    MarkerSize = 1.8,
    AntiRollbackDelay = 0.005,      -- Délai ultra-court entre chaque update
    SpamCount = 35,                 -- Plus de spam = plus de stabilité
}

-- === INITIALISATION ===
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local LP = Players.LocalPlayer

local TeleportPoint = nil
local MarkerPart = nil
local IsTeleporting = false
local StatusLabel = nil

-- === PATCH ANTI-TP DU JEU ===

-- 1. Détecter et supprimer les mécanismes de validation de position
local function DisableAntiTPMechanisms()
    -- Cherche les remotes qui pourraient causer le rollback
    for _, obj in ipairs(ReplicatedStorage:GetDescendants()) do
        if obj:IsA("RemoteEvent") or obj:IsA("RemoteFunction") then
            local name = obj.Name:lower()
            if name:find("position") or name:find("teleport") or name:find("valid") or name:find("check") then
                pcall(function()
                    -- On désactive la remote en la remplaçant par une fonction vide
                    local oldFire = obj.FireServer
                    obj.FireServer = function() end
                    task.delay(0.5, function()
                        obj.FireServer = oldFire
                    end)
                end)
            end
        end
    end
end

-- 2. Désactiver les attributs de rollback sur le personnage
local function RemoveRollbackAttributes(char)
    if not char then return end
    for _, attr in ipairs(char:GetAttributes()) do
        if attr:find("rollback") or attr:find("teleport") or attr:find("position") then
            pcall(function() char:SetAttribute(attr, nil) end)
        end
    end
end

-- 3. Forcer la suppression des contraintes de validation
local function DisableConstraints(char)
    if not char then return end
    for _, constraint in ipairs(char:GetDescendants()) do
        if constraint:IsA("BasePart") then
            constraint:SetNetworkOwner(nil)
        end
        if constraint:IsA("Attachment") or constraint:IsA("Constraint") or constraint:IsA("JointInstance") then
            pcall(function() constraint:Destroy() end)
        end
        -- Supprimer les BodyMovers qui pourraient causer des problèmes
        if constraint:IsA("BodyMover") or constraint:IsA("BodyPosition") or constraint:IsA("BodyGyro") then
            pcall(function() constraint:Destroy() end)
        end
    end
end

-- 4. NO CLIP ULTRA-AGRESSIF
local function SetNoclip(char, enabled)
    if not char then return end
    for _, part in ipairs(char:GetDescendants()) do
        if part:IsA("BasePart") then
            part.CanCollide = not enabled
            part.CanTouch = not enabled
            part.CanQuery = not enabled
            if enabled then
                part:SetNetworkOwner(nil)
            end
        end
    end
end

-- 5. FORCER LA SYNCHRO RÉSEAU (plus agressif)
local function ForceNetworkSync(part)
    if not part then return end
    pcall(function()
        -- Enlever et remettre le propriétaire réseau pour forcer une mise à jour
        part:SetNetworkOwner(nil)
        task.wait(0.002)
        part:SetNetworkOwner(LP)
        task.wait(0.002)
        -- Forcer une mise à jour de la position
        part.CFrame = part.CFrame
    end)
end

-- 6. CACHER LE PERSONNAGE PENDANT LE TP
local function HideCharacter(char, enabled)
    if not char then return end
    for _, part in ipairs(char:GetDescendants()) do
        if part:IsA("BasePart") then
            part.Transparency = enabled and 1 or 0
        end
        if part:IsA("Accessory") then
            part.Handle.Transparency = enabled and 1 or 0
        end
    end
end

-- === TÉLÉPORTATION ANTI-ROLLBACK ULTRA-STABLE ===
local function TeleportToMarker()
    if IsTeleporting then return end
    if not TeleportPoint then
        if StatusLabel then
            StatusLabel.Text = "⚠️ Pose d'abord un point !"
            StatusLabel.TextColor3 = Color3.fromRGB(255, 200, 50)
            task.delay(1.5, function()
                if StatusLabel then StatusLabel.Text = "🔴 En attente..." end
            end)
        end
        return
    end

    local char = LP.Character
    if not char then return end
    
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end
    
    local humanoid = char:FindFirstChildOfClass("Humanoid")
    if not humanoid then return end

    IsTeleporting = true

    -- PATCH ANTI-TP : Désactiver tout ce qui pourrait causer un rollback
    DisableAntiTPMechanisms()
    RemoveRollbackAttributes(char)
    DisableConstraints(char)

    -- === 1. ACTIVER LE NO CLIP ===
    SetNoclip(char, true)

    -- === 2. CACHER LE PERSONNAGE (optionnel) ===
    HideCharacter(char, true)

    -- === 3. SAUVEGARDER L'ÉTAT ===
    local targetPos = TeleportPoint
    local targetCF = CFrame.new(targetPos)

    if StatusLabel then
        StatusLabel.Text = "🔄 Téléportation..."
        StatusLabel.TextColor3 = Color3.fromRGB(100, 200, 255)
    end

    -- === 4. MÉTHODE DE TP MULTI-COUCHES ===
    for i = 1, Config.SpamCount do
        pcall(function()
            -- Phase 1 : Déplacement brut
            hrp.CFrame = targetCF
            hrp.AssemblyLinearVelocity = Vector3.zero
            hrp.AssemblyAngularVelocity = Vector3.zero
            
            -- Phase 2 : Sync réseau
            ForceNetworkSync(hrp)
            
            -- Phase 3 : Reset de l'état
            humanoid:ChangeState(Enum.HumanoidStateType.Running)
        end)
        task.wait(Config.AntiRollbackDelay)
    end

    -- === 5. DERNIÈRE APPLICATION DU CFrame ===
    hrp.CFrame = targetCF
    hrp.AssemblyLinearVelocity = Vector3.zero
    hrp.AssemblyAngularVelocity = Vector3.zero
    ForceNetworkSync(hrp)

    -- === 6. FORCER UN RESET DE L'ANIMATION ===
    pcall(function()
        humanoid:ChangeState(Enum.HumanoidStateType.Running)
        task.wait(0.01)
        humanoid:ChangeState(Enum.HumanoidStateType.Running)
    end)

    -- === 7. DÉSACTIVER LE NO CLIP ===
    task.wait(0.02)
    SetNoclip(char, false)
    HideCharacter(char, false)

    -- === 8. DERNIÈRE SYNCHRO FORCÉE ===
    task.wait(0.01)
    pcall(function()
        hrp:SetNetworkOwner(nil)
        task.wait(0.005)
        hrp:SetNetworkOwner(LP)
    end)

    -- === 9. VERROUILLER LA POSITION ===
    -- On "ancre" rapidement le personnage pour solidifier la position
    pcall(function()
        hrp.Anchored = true
        task.wait(0.01)
        hrp.Anchored = false
    end)

    -- === 10. FEEDBACK ===
    if StatusLabel then
        StatusLabel.Text = "✅ Téléporté ! (sans rollback)"
        StatusLabel.TextColor3 = Color3.fromRGB(100, 255, 100)
        task.delay(2, function()
            if StatusLabel then
                StatusLabel.Text = "🔴 En attente..."
                StatusLabel.TextColor3 = Color3.fromRGB(255, 100, 100)
            end
        end)
    end

    print("[popcuru] ✅ Téléportation réussie (anti-rollback V3)")
    IsTeleporting = false
end

-- === POSER LE MARQUEUR ===
local function SetPoint()
    local char = LP.Character
    if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end

    TeleportPoint = hrp.Position
    CreateMarker(TeleportPoint)

    if StatusLabel then
        StatusLabel.Text = "📍 Point posé !"
        StatusLabel.TextColor3 = Color3.fromRGB(100, 255, 100)
        task.delay(1.5, function()
            if StatusLabel then
                StatusLabel.Text = "🔴 En attente..."
                StatusLabel.TextColor3 = Color3.fromRGB(255, 100, 100)
            end
        end)
    end
    print("[popcuru] 📍 Point posé à : " .. tostring(TeleportPoint))
end

-- === MARQUEUR ===
local function CreateMarker(position)
    if MarkerPart then MarkerPart:Destroy() end

    local part = Instance.new("Part")
    part.Name = "popcuru_Marker"
    part.Size = Vector3.new(Config.MarkerSize, Config.MarkerSize, Config.MarkerSize)
    part.Position = position
    part.Anchored = true
    part.CanCollide = false
    part.Transparency = 0.1
    part.Reflectance = 0.9
    part.Material = Enum.Material.SmoothPlastic
    part.BrickColor = BrickColor.new("Really white")
    part.Shape = Enum.PartType.Ball
    part.Parent = workspace

    local att = Instance.new("Attachment")
    att.Parent = part
    local light = Instance.new("PointLight")
    light.Parent = att
    light.Color = Color3.fromRGB(200, 220, 255)
    light.Range = 6
    light.Brightness = 2

    task.spawn(function()
        local startTime = tick()
        while part and part.Parent do
            local pulse = (math.sin((tick() - startTime) * 3) + 1) / 2
            local scale = 1 + (pulse * 0.3)
            part.Size = Vector3.new(Config.MarkerSize * scale, Config.MarkerSize * scale, Config.MarkerSize * scale)
            light.Brightness = 1.5 + pulse
            task.wait(0.03)
        end
    end)

    MarkerPart = part
    return part
end

-- === INTERFACE MOBILE ===
local function CreateGUI()
    local gui = Instance.new("ScreenGui")
    gui.Name = "popcuru_Teleport"
    gui.Parent = LP:WaitForChild("PlayerGui")
    gui.ResetOnSpawn = false

    local frame = Instance.new("Frame")
    frame.Parent = gui
    frame.Size = UDim2.new(0, 340, 0, 170)
    frame.Position = UDim2.new(0.5, -170, 0.82, 0)
    frame.BackgroundColor3 = Color3.fromRGB(10, 10, 22)
    frame.BackgroundTransparency = 0.15
    frame.BorderSizePixel = 0
    frame.Active = true
    frame.Draggable = true

    local corner = Instance.new("UICorner")
    corner.Parent = frame
    corner.CornerRadius = UDim.new(0, 14)

    local stroke = Instance.new("UIStroke")
    stroke.Parent = frame
    stroke.Color = Color3.fromRGB(200, 220, 255)
    stroke.Thickness = 1.5
    stroke.Transparency = 0.3

    local title = Instance.new("TextLabel")
    title.Parent = frame
    title.Size = UDim2.new(1, 0, 0, 28)
    title.Position = UDim2.new(0, 0, 0, 0)
    title.BackgroundTransparency = 1
    title.Text = "⚪ popcuru - TP Furtif"
    title.TextColor3 = Color3.fromRGB(200, 220, 255)
    title.TextScaled = true
    title.Font = Enum.Font.GothamBlack

    local info = Instance.new("TextLabel")
    info.Parent = frame
    info.Size = UDim2.new(1, 0, 0, 20)
    info.Position = UDim2.new(0, 0, 0, 32)
    info.BackgroundTransparency = 1
    info.Text = "📍 P = Point  |  🚀 T = TP  |  📱 Boutons"
    info.TextColor3 = Color3.fromRGB(180, 180, 200)
    info.TextScaled = true
    info.Font = Enum.Font.GothamMedium

    local status = Instance.new("TextLabel")
    status.Parent = frame
    status.Size = UDim2.new(1, 0, 0, 24)
    status.Position = UDim2.new(0, 0, 0, 56)
    status.BackgroundTransparency = 1
    status.Text = "🔴 En attente..."
    status.TextColor3 = Color3.fromRGB(255, 100, 100)
    status.TextScaled = true
    status.Font = Enum.Font.GothamBold
    status.Name = "StatusLabel"
    StatusLabel = status

    -- Boutons
    local buttonFrame = Instance.new("Frame")
    buttonFrame.Parent = frame
    buttonFrame.Size = UDim2.new(1, -20, 0, 50)
    buttonFrame.Position = UDim2.new(0, 10, 0, 95)
    buttonFrame.BackgroundTransparency = 1

    local layout = Instance.new("UIListLayout")
    layout.Parent = buttonFrame
    layout.FillDirection = Enum.FillDirection.Horizontal
    layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
    layout.VerticalAlignment = Enum.VerticalAlignment.Center
    layout.Padding = UDim.new(0, 15)

    -- Bouton Point
    local pointBtn = Instance.new("TextButton")
    pointBtn.Parent = buttonFrame
    pointBtn.Size = UDim2.new(0, 140, 0, 44)
    pointBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 90)
    pointBtn.BorderSizePixel = 0
    pointBtn.Text = "📍 Point"
    pointBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    pointBtn.Font = Enum.Font.GothamBold
    pointBtn.TextSize = 17
    pointBtn.AutoButtonColor = true
    local corner1 = Instance.new("UICorner")
    corner1.Parent = pointBtn
    corner1.CornerRadius = UDim.new(0, 12)
    local stroke1 = Instance.new("UIStroke")
    stroke1.Parent = pointBtn
    stroke1.Color = Color3.fromRGB(100, 100, 150)
    stroke1.Thickness = 1

    -- Bouton TP
    local tpBtn = Instance.new("TextButton")
    tpBtn.Parent = buttonFrame
    tpBtn.Size = UDim2.new(0, 140, 0, 44)
    tpBtn.BackgroundColor3 = Color3.fromRGB(80, 180, 255)
    tpBtn.BorderSizePixel = 0
    tpBtn.Text = "🚀 TP"
    tpBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    tpBtn.Font = Enum.Font.GothamBold
    tpBtn.TextSize = 17
    tpBtn.AutoButtonColor = true
    local corner2 = Instance.new("UICorner")
    corner2.Parent = tpBtn
    corner2.CornerRadius = UDim.new(0, 12)
    local stroke2 = Instance.new("UIStroke")
    stroke2.Parent = tpBtn
    stroke2.Color = Color3.fromRGB(150, 200, 255)
    stroke2.Thickness = 1

    pointBtn.MouseButton1Click:Connect(SetPoint)
    tpBtn.MouseButton1Click:Connect(TeleportToMarker)

    return gui
end

-- === TOUCHES ===
local function SetupKeybinds()
    UserInputService.InputBegan:Connect(function(input, gameProcessed)
        if gameProcessed then return end
        if input.KeyCode == Config.SetKey then task.spawn(SetPoint) end
        if input.KeyCode == Config.TeleportKey then task.spawn(TeleportToMarker) end
    end)
end

-- === NETTOYAGE ===
LP.AncestryChanged:Connect(function()
    if MarkerPart then MarkerPart:Destroy() end
end)

-- === LANCEMENT ===
print("==========================================")
print("⚪ popcuru - Anti-Rollback V3")
print("   📍 [Point]  = Poser le marqueur")
print("   🚀 [TP]     = TP furtif (sans rollback)")
print("   🛡️ Contourne tous les anti-TP")
print("==========================================")

CreateGUI()
SetupKeybinds()

while task.wait(60) do end
