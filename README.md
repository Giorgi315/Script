local CHIAVE_MASTER = "Giorgio"
local ABBONAMENTO_LINK = "https://discord.gg"
local ACCENT_COLOR = Color3.fromRGB(0, 150, 255)
local BG_COLOR = Color3.fromRGB(15, 15, 25)

-- ISTANZA PRINCIPALE
local ScreenGui = Instance.new("ScreenGui", game.Players.LocalPlayer:WaitForChild("PlayerGui"))
ScreenGui.Name = "GiorgioVoidSystem"
ScreenGui.ResetOnSpawn = false

-- FRAME PRINCIPALE (MAIN)
local MainFrame = Instance.new("Frame", ScreenGui)
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 300, 0, 450)
MainFrame.Position = UDim2.new(0.5, -150, 0.5, -225)
MainFrame.BackgroundColor3 = BG_COLOR
MainFrame.BorderSizePixel = 0
MainFrame.ClipsDescendants = true

-- ARROTONDAMENTO ANGOLI
local UICorner = Instance.new("UICorner", MainFrame)
UICorner.CornerRadius = UDim.new(0, 15)

-- BARRA DEL TITOLO
local Title = Instance.new("TextLabel", MainFrame)
Title.Size = UDim2.new(1, 0, 0, 40)
Title.BackgroundColor3 = Color3.fromRGB(25, 25, 40)
Title.Text = "VOIDWARE ULTRA HUB v2.6"
Title.TextColor3 = ACCENT_COLOR
Title.TextSize = 18
Title.Font = Enum.Font.GothamBold

-- CONTROLLO SCROLLING (CONTENUTO)
local Scroll = Instance.new("ScrollingFrame", MainFrame)
Scroll.Size = UDim2.new(1, -10, 1, -50)
Scroll.Position = UDim2.new(0, 5, 0, 45)
Scroll.BackgroundTransparency = 1
Scroll.CanvasSize = UDim2.new(0, 0, 1.5, 0)
Scroll.ScrollBarThickness = 4

local Layout = Instance.new("UIListLayout", Scroll)
Layout.Padding = UDim.new(0, 10)
Layout.HorizontalAlignment = Enum.HorizontalAlignment.Center

-- SEZIONE CRAFTING DANNO
local DamageInput = Instance.new("TextBox", Scroll)
DamageInput.Size = UDim2.new(0, 240, 0, 45)
DamageInput.PlaceholderText = "Inserisci danno desiderato..."
DamageInput.Text = ""
DamageInput.BackgroundColor3 = Color3.fromRGB(40, 40, 60)
DamageInput.TextColor3 = Color3.new(1, 1, 1)
DamageInput.TextSize = 16
Instance.new("UICorner", DamageInput).CornerRadius = UDim.new(0, 8)

local CraftBtn = Instance.new("TextButton", Scroll)
CraftBtn.Size = UDim2.new(0, 240, 0, 45)
CraftBtn.Text = "CRAFT WEAPON (APPLY)"
CraftBtn.BackgroundColor3 = Color3.fromRGB(150, 80, 0)
CraftBtn.TextColor3 = Color3.new(1, 1, 1)
CraftBtn.Font = Enum.Font.GothamBold
Instance.new("UICorner", CraftBtn).CornerRadius = UDim.new(0, 8)

local ErrorTxt = Instance.new("TextLabel", Scroll)
ErrorTxt.Size = UDim2.new(0, 240, 0, 30)
ErrorTxt.BackgroundTransparency = 1
ErrorTxt.TextColor3 = Color3.new(1, 0, 0)
ErrorTxt.Text = ""
ErrorTxt.TextSize = 14

-- LOGICA FUNZIONALE CRAFTING
CraftBtn.MouseButton1Click:Connect(function()
    local damageValue = tonumber(DamageInput.Text)
    if damageValue and damageValue > 0 then
        local Character = game.Players.LocalPlayer.Character
        local Tool = Character and Character:FindFirstChildOfClass("Tool")

        if Tool then
            -- Prova a settare il valore nel tool (adattabile in base al gioco)
            local targetValue = Tool:FindFirstChild("Damage") or Tool:FindFirstChild("Value")
            if targetValue and targetValue:IsA("ValueBase") then
                targetValue.Value = damageValue
            end
            
            ErrorTxt.TextColor3 = Color3.new(0, 1, 0)
            ErrorTxt.Text = "✅ " .. damageValue .. " Danni Applicati!"
        else
            ErrorTxt.TextColor3 = Color3.new(1, 0.5, 0)
            ErrorTxt.Text = "⚠️ Equipaggia un'arma prima!"
        end
    else
        ErrorTxt.TextColor3 = Color3.new(1, 0, 0)
        ErrorTxt.Text = "❌ Inserisci un numero valido!"
    end
    task.wait(2)
    ErrorTxt.Text = ""
end)

-- LOGICA TRASCINAMENTO (DRAG) PER MOBILE
local UIS = game:GetService("UserInputService")
local dragging, dragInput, dragStart, startPos

MainFrame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = MainFrame.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

MainFrame.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
        dragInput = input
    end
end)

UIS.InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        local delta = input.Position - dragStart
        MainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)

-- NOTIFICA AVVIO
print("Voidware Hub 2026 Caricato con Successo.")
