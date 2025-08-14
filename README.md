LK7 SCRIPTS



-- 🌑 LK7 HUB - SQUID DO CÉU
-- Key permanente: passe LK7 livre
-- Keys temporárias: LK7 COMUNITTY / XRRSSRG7av

-- CONFIGURAÇÃO DE KEYS
local keyPermanente = "passe LK7 livre"
local keysTemporarias = {"LK7 COMUNITTY", "XRRSSRG7av"}
local linkGetKey = "https://linkvertise.com/seu_link_aqui" -- COLOQUE SEU LINKVERTISE

-- UI
local ScreenGui = Instance.new("ScreenGui")
local Frame = Instance.new("Frame")
local Title = Instance.new("TextLabel")
local KeyBox = Instance.new("TextBox")
local CheckButton = Instance.new("TextButton")
local GetKeyButton = Instance.new("TextButton")
local KeyPermaBox = Instance.new("TextBox")

ScreenGui.Parent = game.CoreGui

Frame.Size = UDim2.new(0, 300, 0, 220)
Frame.Position = UDim2.new(0.5, -150, 0.5, -110)
Frame.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
Frame.BorderSizePixel = 0
Frame.Parent = ScreenGui

Title.Text = "🔑 LK7 HUB - Login"
Title.Size = UDim2.new(1, 0, 0, 40)
Title.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.Font = Enum.Font.SourceSansBold
Title.TextSize = 20
Title.Parent = Frame

KeyBox.PlaceholderText = "Digite sua Key..."
KeyBox.Size = UDim2.new(1, -20, 0, 30)
KeyBox.Position = UDim2.new(0, 10, 0, 50)
KeyBox.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
KeyBox.TextColor3 = Color3.fromRGB(255, 255, 255)
KeyBox.Parent = Frame

CheckButton.Text = "✅ Check Key"
CheckButton.Size = UDim2.new(1, -20, 0, 30)
CheckButton.Position = UDim2.new(0, 10, 0, 90)
CheckButton.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
CheckButton.TextColor3 = Color3.fromRGB(255, 255, 255)
CheckButton.Parent = Frame

GetKeyButton.Text = "🌐 Get Key"
GetKeyButton.Size = UDim2.new(1, -20, 0, 30)
GetKeyButton.Position = UDim2.new(0, 10, 0, 130)
GetKeyButton.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
GetKeyButton.TextColor3 = Color3.fromRGB(255, 255, 255)
GetKeyButton.Parent = Frame

KeyPermaBox.PlaceholderText = "Digite a Key permanente..."
KeyPermaBox.Size = UDim2.new(1, -20, 0, 30)
KeyPermaBox.Position = UDim2.new(0, 10, 0, 180)
KeyPermaBox.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
KeyPermaBox.TextColor3 = Color3.fromRGB(255, 255, 255)
KeyPermaBox.Parent = Frame

-- FUNÇÃO DE LOGIN
local function abrirMenu()
    Frame:Destroy()
    -- MENU PRINCIPAL
    local menu = Instance.new("ScreenGui", game.CoreGui)
    local mainFrame = Instance.new("Frame", menu)
    mainFrame.Size = UDim2.new(0, 300, 0, 300)
    mainFrame.Position = UDim2.new(0, 10, 0, 10)
    mainFrame.BackgroundColor3 = Color3.fromRGB(0, 0, 0)

    local title = Instance.new("TextLabel", mainFrame)
    title.Text = "🎯 LK7 HUB - SQUID DO CÉU"
    title.Size = UDim2.new(1, 0, 0, 40)
    title.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    title.TextColor3 = Color3.fromRGB(255, 255, 255)
    title.Font = Enum.Font.SourceSansBold
    title.TextSize = 20

    -- BOTÕES DE FUNÇÕES
    local function criarBotao(nome, func, posY)
        local btn = Instance.new("TextButton", mainFrame)
        btn.Text = nome
        btn.Size = UDim2.new(1, -20, 0, 30)
        btn.Position = UDim2.new(0, 10, 0, posY)
        btn.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
        btn.TextColor3 = Color3.fromRGB(255, 255, 255)
        btn.MouseButton1Click:Connect(func)
    end

    criarBotao("⚡ Speed Hack", function()
        game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = 100
    end, 50)

    criarBotao("🛡 Godmode", function()
        local char = game.Players.LocalPlayer.Character
        char:FindFirstChildOfClass("Humanoid").Name = "GodHumanoid"
    end, 90)

    criarBotao("🚀 Fly", function()
        loadstring(game:HttpGet("https://pastebin.com/raw/YOURFLYSCRIPT"))()
    end, 130)

    criarBotao("🏆 Auto Win", function()
        for _,v in pairs(workspace:GetChildren()) do
            if v:IsA("Part") and v.Name:lower():find("finish") then
                game.Players.LocalPlayer.Character:MoveTo(v.Position)
            end
        end
    end, 170)
end

CheckButton.MouseButton1Click:Connect(function()
    local key = KeyBox.Text
    for _,k in pairs(keysTemporarias) do
        if key == k or key == keyPermanente then
            abrirMenu()
            return
        end
    end
    if KeyPermaBox.Text == keyPermanente then
        abrirMenu()
        return
    end
    game.StarterGui:SetCore("SendNotification", {
        Title = "❌ Erro",
        Text = "Key inválida!"
    })
end)

GetKeyButton.MouseButton1Click:Connect(function()
    setclipboard(linkGetKey)
    game.StarterGui:SetCore("SendNotification", {
        Title = "🔗 Link Copiado",
        Text = "Cole no navegador para pegar a Key!"
    })
end)
