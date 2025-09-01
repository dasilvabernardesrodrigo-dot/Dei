-- Criando a ScreenGui
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "NoclipUI"
screenGui.ResetOnSpawn = false
screenGui.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")

-- Criando o Frame (painel principal)
local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 200, 0, 100)
frame.Position = UDim2.new(0.3, 0, 0.3, 0)
frame.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
frame.BorderSizePixel = 0
frame.Active = true
frame.Draggable = true
frame.Parent = screenGui

-- Barra superior (para o botão minimizar)
local topBar = Instance.new("Frame")
topBar.Size = UDim2.new(1, 0, 0, 25)
topBar.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
topBar.BorderSizePixel = 0
topBar.Parent = frame

-- Botão minimizar
local minimizeButton = Instance.new("TextButton")
minimizeButton.Size = UDim2.new(0, 25, 1, 0)
minimizeButton.Position = UDim2.new(1, -25, 0, 0)
minimizeButton.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
minimizeButton.Text = "-"
minimizeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
minimizeButton.Font = Enum.Font.GothamBold
minimizeButton.TextSize = 18
minimizeButton.Parent = topBar

-- Conteúdo (aqui ficam os botões principais)
local contentFrame = Instance.new("Frame")
contentFrame.Size = UDim2.new(1, 0, 1, -25)
contentFrame.Position = UDim2.new(0, 0, 0, 25)
contentFrame.BackgroundTransparency = 1
contentFrame.Parent = frame

-- Botão noclip
local button = Instance.new("TextButton")
button.Size = UDim2.new(0.8, 0, 0.5, 0)
button.Position = UDim2.new(0.1, 0, 0.25, 0)
button.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
button.TextColor3 = Color3.fromRGB(255, 255, 255)
button.Font = Enum.Font.GothamBold
button.TextSize = 18
button.Text = "Noclip: OFF"
button.Parent = contentFrame

-- Variáveis
local noclip = false
local minimized = false
local RunService = game:GetService("RunService")
local player = game.Players.LocalPlayer

-- Função noclip
local function setNoclip(state)
	noclip = state
	if noclip then
		button.Text = "Noclip: ON"
	else
		button.Text = "Noclip: OFF"
	end
end

-- Loop noclip
RunService.Stepped:Connect(function()
	if noclip and player.Character then
		for _, part in pairs(player.Character:GetDescendants()) do
			if part:IsA("BasePart") and part.CanCollide == true then
				part.CanCollide = false
			end
		end
	end
end)

-- Clique no botão noclip
button.MouseButton1Click:Connect(function()
	setNoclip(not noclip)
end)

-- Clique para minimizar/ampliar
minimizeButton.MouseButton1Click:Connect(function()
	if minimized then
		-- expandir
		contentFrame.Visible = true
		frame.Size = UDim2.new(0, 200, 0, 100)
		minimizeButton.Text = "-"
	else
		-- minimizar
		contentFrame.Visible = false
		frame.Size = UDim2.new(0, 200, 0, 25)
		minimizeButton.Text = "+"
	end
	minimized = not minimized
end)
