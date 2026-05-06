local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "☁️ SKYWARS | Hitbox God V11",
   LoadingTitle = "Estabilizando Highligts...",
   LoadingSubtitle = "Fix de Cor Ativado",
   ConfigurationSaving = { Enabled = false }
})

-- // Variáveis de Controle // --
local Flags = {
    SpeedValue = 0,
    HitboxSize = 2,
    ESPEnabled = false,
    AimbotEnabled = false
}

local Player = game.Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- // Interface // --

local CombatTab = Window:CreateTab("Combate", 4483362458)
CombatTab:CreateSlider({
   Name = "Alcance da Hitbox",
   Range = {2, 30},
   Increment = 1,
   CurrentValue = 2,
   Callback = function(Value) Flags.HitboxSize = Value end,
})
CombatTab:CreateToggle({
   Name = "Aimbot Assist",
   CurrentValue = false,
   Callback = function(Value) Flags.AimbotEnabled = Value end,
})

local VisualTab = Window:CreateTab("Visual", 4483362458)
VisualTab:CreateToggle({
   Name = "ESP Vermelho Total (Sem Piscar)",
   CurrentValue = false,
   Callback = function(Value)
       Flags.ESPEnabled = Value
       if not Value then
           for _, v in pairs(game.Players:GetPlayers()) do
               if v.Character and v.Character:FindFirstChild("FixedESP") then
                   v.Character.FixedESP:Destroy()
               end
           end
       end
   end,
})

local MoveTab = Window:CreateTab("Movimento", 4483362458)
MoveTab:CreateSlider({
   Name = "Velocidade Boost",
   Range = {0, 50},
   Increment = 1,
   CurrentValue = 0,
   Callback = function(Value) Flags.SpeedValue = Value end,
})

-- // FUNÇÃO MESTRE DE ESP (ESTÁVEL) // --
local function ApplyStableESP(character)
    local h = character:FindFirstChild("FixedESP")
    if not h then
        h = Instance.new("Highlight")
        h.Name = "FixedESP"
        h.Parent = character
    end
    
    -- Trava as propriedades para evitar o efeito de piscar
    h.FillColor = Color3.fromRGB(255, 0, 0)
    h.OutlineColor = Color3.fromRGB(255, 255, 255)
    h.FillTransparency = 0.2 -- Bem sólido
    h.OutlineTransparency = 0
    h.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    h.Enabled = true
end

-- // LOOP PRINCIPAL // --
task.spawn(function()
    while task.wait(0.1) do
        for _, p in pairs(game.Players:GetPlayers()) do
            if p ~= Player and p.Character then
                local char = p.Character
                
                -- Gerenciar ESP
                if Flags.ESPEnabled then
                    ApplyStableESP(char)
                elseif char:FindFirstChild("FixedESP") then
                    char.FixedESP.Enabled = false
                end
                
                -- Gerenciar Hitbox
                local root = char:FindFirstChild("HumanoidRootPart")
                if root then
                    if Flags.HitboxSize > 2 then
                        root.Size = Vector3.new(Flags.HitboxSize, Flags.HitboxSize, Flags.HitboxSize)
                        root.Transparency = 0.7
                        root.Shape = Enum.PartType.Ball
                        root.CanCollide = false
                    else
                        root.Size = Vector3.new(2, 2, 1)
                        root.Transparency = 1
                        root.Shape = Enum.PartType.Block
                    end
                end
            end
        end
    end
end)

-- // LOOP DE MOVIMENTO E AIMBOT // --
task.spawn(function()
    while task.wait() do
        if Flags.AimbotEnabled then
            local target = nil
            local dist = math.huge
            for _, p in pairs(game.Players:GetPlayers()) do
                if p ~= Player and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                    local pos, onScreen = Camera:WorldToViewportPoint(p.Character.HumanoidRootPart.Position)
                    if onScreen then
                        local mag = (Vector2.new(pos.X, pos.Y) - Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2)).Magnitude
                        if mag < dist then dist = mag target = p end
                    end
                end
            end
            if target then
                Camera.CFrame = CFrame.new(Camera.CFrame.Position, target.Character.HumanoidRootPart.Position)
            end
        end

        local char = Player.Character
        local root = char and char:FindFirstChild("HumanoidRootPart")
        local hum = char and char:FindFirstChild("Humanoid")
        if root and hum and hum.MoveDirection.Magnitude > 0 then
            root.CFrame = root.CFrame + (hum.MoveDirection * (Flags.SpeedValue / 18))
        end
    end
end)

local MenuTab = Window:CreateTab("Menu", 4483362458)
MenuTab:CreateButton({Name = "Fechar Hub", Callback = function() Rayfield:Destroy() end})
