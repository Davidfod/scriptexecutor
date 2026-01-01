local player = game.Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local mouse = player:GetMouse()

-- 1. INTERFACE PRINCIPAL
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "CyberScript_V4_Final"
screenGui.ResetOnSpawn = false
screenGui.Parent = playerGui

local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 550, 0, 420)
mainFrame.Position = UDim2.new(0.5, -275, 0.5, -210)
mainFrame.BackgroundColor3 = Color3.fromRGB(5, 5, 5)
mainFrame.BorderSizePixel = 0
mainFrame.Active = true
mainFrame.Draggable = true 
mainFrame.Parent = screenGui
Instance.new("UICorner", mainFrame).CornerRadius = UDim.new(0, 6)

-- BOTÃO PARA REABRIR (MINIMIZADO COM ÍCONE DE PLANETA)
local openBtn = Instance.new("ImageButton")
openBtn.Size = UDim2.new(0, 60, 0, 60) -- Aumentei um pouco para o planeta aparecer bem
openBtn.Position = UDim2.new(0, 20, 0, 20)
openBtn.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
openBtn.BackgroundTransparency = 0.2
openBtn.Image = "rbxassetid://11980372901" -- ID de um ícone de Planeta/Saturno
openBtn.ImageColor3 = Color3.fromRGB(0, 170, 255) -- Cor azul espacial para o planeta
openBtn.Visible = false
openBtn.Active = true
openBtn.Draggable = true
openBtn.Parent = screenGui
Instance.new("UICorner", openBtn).CornerRadius = UDim.new(1, 0)

-- Efeito de brilho suave no planeta
local uiStroke = Instance.new("UIStroke")
uiStroke.Color = Color3.fromRGB(0, 170, 255)
uiStroke.Thickness = 2
uiStroke.Transparency = 0.5
uiStroke.Parent = openBtn

-- 2. JANELA DE SCRIPTS/HUBS (LADO ESQUERDO)
local hubsFrame = Instance.new("Frame")
hubsFrame.Size = UDim2.new(0, 180, 0, 200)
hubsFrame.Position = UDim2.new(0, -190, 0, 0)
hubsFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
hubsFrame.Visible = false
hubsFrame.Parent = mainFrame
Instance.new("UICorner", hubsFrame).CornerRadius = UDim.new(0, 6)

local function createHubBtn(name, pos, color, scriptText)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -20, 0, 35); btn.Position = pos; btn.BackgroundColor3 = color or Color3.fromRGB(30, 30, 30)
    btn.Text = name; btn.TextColor3 = Color3.fromRGB(255, 255, 255); btn.Font = Enum.Font.GothamBold; btn.TextSize = 11; btn.Parent = hubsFrame
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 4)
    btn.MouseButton1Click:Connect(function()
        pcall(function() loadstring(scriptText)() end)
    end)
    return btn
end

createHubBtn("Sex Hub", UDim2.new(0, 10, 0, 10), Color3.fromRGB(150, 0, 150), [[loadstring(game:HttpGet("https://pastebin.com/raw/FWwdST5Y"))()]])
createHubBtn("KSX Hub", UDim2.new(0, 10, 0, 55), Color3.fromRGB(0, 100, 200), [[loadstring(game:HttpGet('https://raw.githubusercontent.com/ksx1s/ksx-s/refs/heads/main/Panel'))()]])
createHubBtn("Dex Hub", UDim2.new(0, 10, 0, 100), Color3.fromRGB(50, 150, 50), [[loadstring(game:HttpGet("https://raw.githubusercontent.com/luastate/dex-v5/refs/heads/main/DarkDEX-V5"))()]])
local closeHubs = createHubBtn("Fechar Scripts", UDim2.new(0, 10, 0, 155), Color3.fromRGB(50, 50, 50), "")

-- 3. JANELA DE CONFIGURAÇÕES (LADO DIREITO)
local configFrame = Instance.new("Frame")
configFrame.Size = UDim2.new(0, 180, 0, 200)
configFrame.Position = UDim2.new(1, 10, 0, 0)
configFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
configFrame.Visible = false
configFrame.Parent = mainFrame
Instance.new("UICorner", configFrame).CornerRadius = UDim.new(0, 6)

local function createCfgBtn(name, pos, color)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -20, 0, 35); btn.Position = pos; btn.BackgroundColor3 = color or Color3.fromRGB(35, 35, 35)
    btn.Text = name; btn.TextColor3 = Color3.fromRGB(255, 255, 255); btn.Font = Enum.Font.Gotham; btn.TextSize = 11; btn.Parent = configFrame
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 4)
    return btn
end

local bBoost = createCfgBtn("FPS Boost (Leve)", UDim2.new(0, 10, 0, 10), Color3.fromRGB(0, 80, 0))
local bClean = createCfgBtn("Limpar Texturas", UDim2.new(0, 10, 0, 55))
local bUltra = createCfgBtn("Gráficos Ultra", UDim2.new(0, 10, 0, 100), Color3.fromRGB(80, 0, 0))
local closeCfg = createCfgBtn("Fechar Config", UDim2.new(0, 10, 0, 155), Color3.fromRGB(50, 50, 50))

-- 4. TOP BAR (CONTROLES)
local topBar = Instance.new("Frame")
topBar.Size = UDim2.new(1, 0, 0, 35); topBar.BackgroundColor3 = Color3.fromRGB(15, 15, 15); topBar.Parent = mainFrame
local title = Instance.new("TextLabel")
title.Size = UDim2.new(0, 200, 1, 0); title.Position = UDim2.new(0, 15, 0, 0); title.BackgroundTransparency = 1; title.Text = "CyberScript Editor v4"; title.TextColor3 = Color3.fromRGB(255,255,255); title.Font = Enum.Font.GothamBold; title.TextXAlignment = Enum.TextXAlignment.Left; title.Parent = topBar
local btnExit = Instance.new("TextButton")
btnExit.Size = UDim2.new(0, 35, 1, 0); btnExit.Position = UDim2.new(1, -35, 0, 0); btnExit.Text = "✕"; btnExit.TextColor3 = Color3.fromRGB(255, 50, 50); btnExit.BackgroundTransparency = 1; btnExit.TextSize = 18; btnExit.Parent = topBar
local btnHide = Instance.new("TextButton")
btnHide.Size = UDim2.new(0, 35, 1, 0); btnHide.Position = UDim2.new(1, -70, 0, 0); btnHide.Text = "—"; btnHide.TextColor3 = Color3.fromRGB(255, 255, 255); btnHide.BackgroundTransparency = 1; btnHide.TextSize = 18; btnHide.Parent = topBar

-- 5. CONTEÚDO CENTRAL
local content = Instance.new("ScrollingFrame")
content.Size = UDim2.new(1, -40, 1, -100); content.Position = UDim2.new(0, 40, 0, 45); content.BackgroundTransparency = 1; content.BorderSizePixel = 0; content.CanvasSize = UDim2.new(0, 0, 1.8, 0); content.Parent = mainFrame

local function createBtn(name, pos, color)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, 120, 0, 25); btn.Position = pos; btn.BackgroundColor3 = color or Color3.fromRGB(30, 30, 30); btn.Text = name; btn.TextColor3 = Color3.fromRGB(200, 200, 200); btn.Font = Enum.Font.Gotham; btn.TextSize = 12; btn.Parent = content
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 4)
    return btn
end

local bFly = createBtn("Ativar Fly", UDim2.new(0, 0, 0, 10))
local bTP = createBtn("Click TP: OFF", UDim2.new(0, 130, 0, 10))
local bVoid = createBtn("Anti-Void: OFF", UDim2.new(0, 0, 0, 45))
local bCrash = createBtn("Crash (2x)", UDim2.new(0, 130, 0, 45), Color3.fromRGB(80, 0, 0))
local btnSetSpeed = createBtn("Set Speed", UDim2.new(0, 0, 0, 90), Color3.fromRGB(0, 100, 0))
local inSpeed = Instance.new("TextBox")
inSpeed.Size = UDim2.new(0, 120, 0, 25); inSpeed.Position = UDim2.new(0, 130, 0, 90); inSpeed.BackgroundColor3 = Color3.fromRGB(255,255,255); inSpeed.TextColor3 = Color3.fromRGB(0,0,0); inSpeed.PlaceholderText = "Speed..."; inSpeed.Parent = content; Instance.new("UICorner", inSpeed).CornerRadius = UDim.new(0, 4)
local btnSetJump = createBtn("Set Jump", UDim2.new(0, 0, 0, 125), Color3.fromRGB(0, 100, 150))
local inJump = Instance.new("TextBox")
inJump.Size = UDim2.new(0, 120, 0, 25); inJump.Position = UDim2.new(0, 130, 0, 125); inJump.BackgroundColor3 = Color3.fromRGB(255,255,255); inJump.TextColor3 = Color3.fromRGB(0,0,0); inJump.PlaceholderText = "Jump..."; inJump.Parent = content; Instance.new("UICorner", inJump).CornerRadius = UDim.new(0, 4)
local boxScript = Instance.new("TextBox")
boxScript.Size = UDim2.new(0, 450, 0, 100); boxScript.Position = UDim2.new(0, 0, 0, 170); boxScript.BackgroundColor3 = Color3.fromRGB(15, 15, 15); boxScript.TextColor3 = Color3.fromRGB(255, 255, 255); boxScript.PlaceholderText = "-- Cole seu loadstring aqui..."; boxScript.MultiLine = true; boxScript.Parent = content
local btnExec = createBtn("Executar Script", UDim2.new(0, 0, 0, 280), Color3.fromRGB(0, 120, 255))
btnExec.Size = UDim2.new(0, 450, 0, 30)

-- 6. FOOTER (RODAPÉ)
local footer = Instance.new("Frame")
footer.Size = UDim2.new(1, 0, 0, 30); footer.Position = UDim2.new(0, 0, 1, -30); footer.BackgroundColor3 = Color3.fromRGB(15, 15, 15); footer.Parent = mainFrame
local btnOpenConfig = Instance.new("TextButton")
btnOpenConfig.Size = UDim2.new(0, 35, 1, 0); btnOpenConfig.Position = UDim2.new(0, 10, 0, 0); btnOpenConfig.BackgroundTransparency = 1; btnOpenConfig.Text = "⚙️"; btnOpenConfig.TextSize = 18; btnOpenConfig.Parent = footer
local btnOpenHubs = Instance.new("TextButton")
btnOpenHubs.Size = UDim2.new(0, 100, 0, 20); btnOpenHubs.Position = UDim2.new(0, 50, 0, 5); btnOpenHubs.BackgroundColor3 = Color3.fromRGB(70, 70, 70); btnOpenHubs.Text = "Scripts"; btnOpenHubs.TextColor3 = Color3.fromRGB(255, 255, 255); btnOpenHubs.Font = Enum.Font.GothamBold; btnOpenHubs.TextSize = 10; btnOpenHubs.Parent = footer; Instance.new("UICorner", btnOpenHubs).CornerRadius = UDim.new(0, 4)
local btnDiscord = Instance.new("TextButton")
btnDiscord.Size = UDim2.new(0, 100, 0, 20); btnDiscord.Position = UDim2.new(0, 160, 0, 5); btnDiscord.BackgroundColor3 = Color3.fromRGB(88, 101, 242); btnDiscord.Text = "Join Discord"; btnDiscord.TextColor3 = Color3.fromRGB(255, 255, 255); btnDiscord.Font = Enum.Font.GothamBold; btnDiscord.TextSize = 10; btnDiscord.Parent = footer; Instance.new("UICorner", btnDiscord).CornerRadius = UDim.new(0, 4)

-- 7. LÓGICAS FUNCIONAIS

btnDiscord.MouseButton1Click:Connect(function()
    if setclipboard then setclipboard("https://discord.gg/Q9atHEBs") btnDiscord.Text = "COPIADO!" task.wait(1.5) btnDiscord.Text = "Join Discord" end
end)

btnOpenHubs.MouseButton1Click:Connect(function() hubsFrame.Visible = not hubsFrame.Visible end)
closeHubs.MouseButton1Click:Connect(function() hubsFrame.Visible = false end)
btnOpenConfig.MouseButton1Click:Connect(function() configFrame.Visible = not configFrame.Visible end)
closeCfg.MouseButton1Click:Connect(function() configFrame.Visible = false end)
btnExit.MouseButton1Click:Connect(function() screenGui:Destroy() end)
btnHide.MouseButton1Click:Connect(function() mainFrame.Visible = false openBtn.Visible = true end)
openBtn.MouseButton1Click:Connect(function() mainFrame.Visible = true openBtn.Visible = false end)

btnSetSpeed.MouseButton1Click:Connect(function() if tonumber(inSpeed.Text) then player.Character.Humanoid.WalkSpeed = tonumber(inSpeed.Text) end end)
btnSetJump.MouseButton1Click:Connect(function() if tonumber(inJump.Text) then player.Character.Humanoid.JumpPower = tonumber(inJump.Text) player.Character.Humanoid.UseJumpPower = true end end)
btnExec.MouseButton1Click:Connect(function() if boxScript.Text ~= "" then pcall(function() loadstring(boxScript.Text)() end) end end)
bBoost.MouseButton1Click:Connect(function() game.Lighting.GlobalShadows = false for _, v in pairs(game:GetDescendants()) do if v:IsA("Part") or v:IsA("MeshPart") then v.Material = Enum.Material.Plastic v.Reflectance = 0 end end end)
bClean.MouseButton1Click:Connect(function() for _, v in pairs(game:GetDescendants()) do if v:IsA("Decal") or v:IsA("Texture") then v:Destroy() end end end)
bUltra.MouseButton1Click:Connect(function() game.Lighting.GlobalShadows = true for _, v in pairs(game:GetDescendants()) do if v:IsA("Part") or v:IsA("MeshPart") then v.Material = Enum.Material.Slate end end end)

-- Lógica de Fly
local voando, vooCon, controles, velVoo = false, nil, {W=false,A=false,S=false,D=false,Space=false,Shift=false}, 50
bFly.MouseButton1Click:Connect(function()
    local char = player.Character or player.CharacterAdded:Wait()
    local root = char:WaitForChild("HumanoidRootPart")
    voando = not voando
    if voando then
        bFly.Text = "Fly: ON" bFly.TextColor3 = Color3.fromRGB(0,255,0) char.Humanoid.PlatformStand = true
        local bg = Instance.new("BodyGyro", root) bg.MaxTorque = Vector3.new(4e5,4e5,4e5) bg.P = 1e5 bg.CFrame = root.CFrame
        local bv = Instance.new("BodyVelocity", root) bv.MaxForce = Vector3.new(1e5,1e5,1e5) bv.Velocity = Vector3.zero
        local bIn = UserInputService.InputBegan:Connect(function(i,g) if not g and controles[i.KeyCode.Name] ~= nil then controles[i.KeyCode.Name] = true end end)
        local eIn = UserInputService.InputEnded:Connect(function(i) if controles[i.KeyCode.Name] ~= nil then controles[i.KeyCode.Name] = false end end)
        vooCon = RunService.Heartbeat:Connect(function()
            local cam = workspace.CurrentCamera local move = Vector3.zero
            if controles.W then move += cam.CFrame.LookVector end if controles.S then move -= cam.CFrame.LookVector end
            if controles.A then move -= cam.CFrame.RightVector end if controles.D then move += cam.CFrame.RightVector end
            if controles.Space then move += Vector3.new(0,1,0) end if controles.Shift then move -= Vector3.new(0,1,0) end
            bv.Velocity = move.Unit * velVoo if move.Magnitude == 0 then bv.Velocity = Vector3.zero end bg.CFrame = cam.CFrame
        end)
    else
        bFly.Text = "Ativar Fly" bFly.TextColor3 = Color3.fromRGB(200,200,200) if vooCon then vooCon:Disconnect() end
        char.Humanoid.PlatformStand = false for _,v in pairs(root:GetChildren()) do if v:IsA("BodyGyro") or v:IsA("BodyVelocity") then v:Destroy() end end
    end
end)

-- Lógica de Click TP
local tpAtivo, tpCon = false, nil
bTP.MouseButton1Click:Connect(function()
    tpAtivo = not tpAtivo
    if tpAtivo then
        bTP.Text = "TP: ON" bTP.TextColor3 = Color3.fromRGB(0,255,0)
        tpCon = mouse.Button1Down:Connect(function() if tpAtivo and mouse.Target and player.Character then player.Character.HumanoidRootPart.CFrame = CFrame.new(mouse.Hit.p + Vector3.new(0,3,0)) end end)
    else
        bTP.Text = "Click TP: OFF" bTP.TextColor3 = Color3.fromRGB(200,200,200) if tpCon then tpCon:Disconnect() end
    end
end)

-- Lógica de Anti-Void
local avAtivo, avCon, tpando, ultPos = false, nil, false, nil
bVoid.MouseButton1Click:Connect(function()
    avAtivo = not avAtivo
    if avAtivo then
        bVoid.Text = "AV: ON" bVoid.TextColor3 = Color3.fromRGB(0,255,0)
        avCon = RunService.Heartbeat:Connect(function()
            local hrp = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
            if hrp and not tpando then
                if player.Character.Humanoid.FloorMaterial ~= Enum.Material.Air then ultPos = hrp.CFrame end
                if hrp.Position.Y < -50 then
                    tpando = true hrp.Anchored = true if ultPos then hrp.CFrame = ultPos + Vector3.new(0,3,0) end
                    task.wait(1.5) hrp.Anchored = false tpando = false
                end
            end
        end)
    else
        bVoid.Text = "Anti-Void: OFF" bVoid.TextColor3 = Color3.fromRGB(200,200,200) if avCon then avCon:Disconnect() end
    end
end)
