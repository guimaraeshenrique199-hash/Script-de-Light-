-- 💡 By henrique 🔦
-- LIGHT GUI COMPLETO
-- LocalScript
-- Coloque em: StarterPlayer > StarterPlayerScripts

local Players = game:GetService("Players")
local Lighting = game:GetService("Lighting")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local antiga = playerGui:FindFirstChild("LightGui")
if antiga then
	antiga:Destroy()
end

-- SALVAR CONFIGURAÇÕES ORIGINAIS
local original = {
	Brightness = Lighting.Brightness,
	Ambient = Lighting.Ambient,
	OutdoorAmbient = Lighting.OutdoorAmbient,
	GlobalShadows = Lighting.GlobalShadows,
	FogStart = Lighting.FogStart,
	FogEnd = Lighting.FogEnd,
	FogColor = Lighting.FogColor,
	ClockTime = Lighting.ClockTime,
	ExposureCompensation = Lighting.ExposureCompensation
}

-- ESTADOS
local lightOn = false
local configuracoesAbertas = false

-- Apenas UMA das 3 opções de cima pode ficar ativa
local modoAtual = nil

-- Opções independentes
local lanternaNormal = false
local lanternaDesativada = false

local luzesOriginais = {}

-- GUI
local gui = Instance.new("ScreenGui")
gui.Name = "LightGui"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = false
gui.Parent = playerGui

-- FRAME PRINCIPAL
local frame = Instance.new("Frame")
frame.Name = "LightFrame"
frame.Parent = gui

frame.Size = UDim2.new(0, 230, 0, 62)
frame.Position = UDim2.new(0, 15, 0.5, -31)

frame.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
frame.BorderSizePixel = 0
frame.Active = true
frame.ClipsDescendants = true -- NÃO deixa botão sair para fora

local frameCorner = Instance.new("UICorner")
frameCorner.CornerRadius = UDim.new(0, 10)
frameCorner.Parent = frame

local frameStroke = Instance.new("UIStroke")
frameStroke.Parent = frame
frameStroke.Thickness = 6
frameStroke.Color = Color3.fromRGB(85, 85, 85)
frameStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

-- BOTÃO PRINCIPAL
local button = Instance.new("TextButton")
button.Name = "LightButton"
button.Parent = frame

button.Size = UDim2.new(1, -56, 1, -8)
button.Position = UDim2.new(0, 4, 0, 4)

button.Text = "🔦 OFF Light"
button.TextSize = 16
button.Font = Enum.Font.Gotham
button.TextColor3 = Color3.fromRGB(255, 255, 255)

button.BackgroundColor3 = Color3.fromRGB(220, 0, 0)
button.BorderSizePixel = 0
button.AutoButtonColor = false
button.Active = true

local buttonCorner = Instance.new("UICorner")
buttonCorner.CornerRadius = UDim.new(0, 8)
buttonCorner.Parent = button

-- ENGRENAGEM
local settingsButton = Instance.new("TextButton")
settingsButton.Name = "SettingsButton"
settingsButton.Parent = frame

settingsButton.Size = UDim2.new(0, 48, 1, -8)
settingsButton.Position = UDim2.new(1, -52, 0, 4)

settingsButton.Text = "⚙"
settingsButton.TextSize = 26
settingsButton.Font = Enum.Font.GothamBold
settingsButton.TextColor3 = Color3.fromRGB(255, 255, 255)

settingsButton.BackgroundColor3 = Color3.fromRGB(70, 70, 70)
settingsButton.BorderSizePixel = 0
settingsButton.AutoButtonColor = false

local settingsCorner = Instance.new("UICorner")
settingsCorner.CornerRadius = UDim.new(0, 8)
settingsCorner.Parent = settingsButton

-- PAINEL DE CONFIGURAÇÕES
local settingsFrame = Instance.new("Frame")
settingsFrame.Name = "SettingsFrame"
settingsFrame.Parent = gui

-- AUMENTADO UM POUQUINHO
settingsFrame.Size = UDim2.new(0, 275, 0, 330)

settingsFrame.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
settingsFrame.BorderSizePixel = 0
settingsFrame.Visible = false
settingsFrame.Active = true
settingsFrame.ClipsDescendants = true

local settingsFrameCorner = Instance.new("UICorner")
settingsFrameCorner.CornerRadius = UDim.new(0, 12)
settingsFrameCorner.Parent = settingsFrame

local settingsStroke = Instance.new("UIStroke")
settingsStroke.Parent = settingsFrame
settingsStroke.Thickness = 6
settingsStroke.Color = Color3.fromRGB(85, 85, 85)
settingsStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

-- TÍTULO
local titulo = Instance.new("TextLabel")
titulo.Parent = settingsFrame

titulo.Size = UDim2.new(1, -12, 0, 36)
titulo.Position = UDim2.new(0, 6, 0, 2)

titulo.BackgroundTransparency = 1
titulo.Text = "⚙ CONFIGURAÇÕES"
titulo.TextSize = 16
titulo.Font = Enum.Font.GothamBold
titulo.TextColor3 = Color3.fromRGB(255, 255, 255)

-- ÁREA DE ROLAGEM
local scroll = Instance.new("ScrollingFrame")
scroll.Name = "OptionsScroll"
scroll.Parent = settingsFrame

scroll.Size = UDim2.new(1, -12, 1, -92)
scroll.Position = UDim2.new(0, 6, 0, 40)

scroll.BackgroundTransparency = 1
scroll.BorderSizePixel = 0

scroll.ScrollBarThickness = 6
scroll.ScrollingDirection = Enum.ScrollingDirection.Y
scroll.ElasticBehavior = Enum.ElasticBehavior.WhenScrollable

-- IMPORTANTE: REMOVE O ESPAÇO VAZIO
scroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
scroll.CanvasSize = UDim2.new(0, 0, 0, 0)

-- LISTA
local lista = Instance.new("UIListLayout")
lista.Parent = scroll

lista.Padding = UDim.new(0, 8)
lista.SortOrder = Enum.SortOrder.LayoutOrder

-- ESPAÇO PEQUENO EM CIMA
local padding = Instance.new("UIPadding")
padding.Parent = scroll
padding.PaddingTop = UDim.new(0, 2)
padding.PaddingBottom = UDim.new(0, 2)

-- CRIAR OPÇÃO
local function criarOpcao(nome, descricao)
	local container = Instance.new("Frame")
	container.Parent = scroll

	container.Size = UDim2.new(1, -8, 0, 60)
	container.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
	container.BorderSizePixel = 0

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 8)
	corner.Parent = container

	local nomeLabel = Instance.new("TextLabel")
	nomeLabel.Parent = container

	nomeLabel.Size = UDim2.new(1, -75, 0, 25)
	nomeLabel.Position = UDim2.new(0, 8, 0, 3)

	nomeLabel.BackgroundTransparency = 1
	nomeLabel.Text = nome
	nomeLabel.TextSize = 12
	nomeLabel.Font = Enum.Font.GothamBold
	nomeLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
	nomeLabel.TextXAlignment = Enum.TextXAlignment.Left

	local descricaoLabel = Instance.new("TextLabel")
	descricaoLabel.Parent = container

	descricaoLabel.Size = UDim2.new(1, -75, 0, 27)
	descricaoLabel.Position = UDim2.new(0, 8, 0, 29)

	descricaoLabel.BackgroundTransparency = 1
	descricaoLabel.Text = descricao
	descricaoLabel.TextSize = 9
	descricaoLabel.Font = Enum.Font.Gotham
	descricaoLabel.TextColor3 = Color3.fromRGB(190, 190, 190)
	descricaoLabel.TextWrapped = true
	descricaoLabel.TextXAlignment = Enum.TextXAlignment.Left

	local toggle = Instance.new("TextButton")
	toggle.Parent = container

	toggle.Size = UDim2.new(0, 58, 0, 36)
	toggle.Position = UDim2.new(1, -65, 0.5, -18)

	toggle.Text = "OFF"
	toggle.TextSize = 11
	toggle.Font = Enum.Font.GothamBold
	toggle.TextColor3 = Color3.fromRGB(255, 255, 255)

	toggle.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
	toggle.BorderSizePixel = 0
	toggle.AutoButtonColor = false

	local toggleCorner = Instance.new("UICorner")
	toggleCorner.CornerRadius = UDim.new(0, 7)
	toggleCorner.Parent = toggle

	return toggle
end

-- 5 OPÇÕES
local neblinaToggle = criarOpcao(
	"🌫 Neblina",
	"Jogo claro, mas mantém a neblina."
)

local semNeblinaToggle = criarOpcao(
	"☀ Sem Neblina",
	"Jogo claro sem aparecer neblina."
)

local escuroToggle = criarOpcao(
	"🌙 Escuro",
	"Jogo escuro com neblina clara."
)

local luzLanternaToggle = criarOpcao(
	"🔦 Luz Lanterna",
	"Deixa as luzes do mapa normais."
)

local luzDesativadaToggle = criarOpcao(
	"🔦❌ Luz Lanterna Desativada",
	"Desativa as luzes do mapa."
)

-- ASSINATURA
local assinatura = Instance.new("TextLabel")
assinatura.Parent = settingsFrame

assinatura.Size = UDim2.new(1, -12, 0, 20)
assinatura.Position = UDim2.new(0, 6, 1, -48)

assinatura.BackgroundTransparency = 1
assinatura.Text = "💡 By henrique 🔦"
assinatura.TextSize = 11
assinatura.Font = Enum.Font.Gotham
assinatura.TextColor3 = Color3.fromRGB(210, 210, 210)

-- RESET
local resetButton = Instance.new("TextButton")
resetButton.Parent = settingsFrame

resetButton.Size = UDim2.new(1, -12, 0, 27)
resetButton.Position = UDim2.new(0, 6, 1, -30)

resetButton.Text = "🔄 RESETAR CONFIGURAÇÕES"
resetButton.TextSize = 10
resetButton.Font = Enum.Font.GothamBold
resetButton.TextColor3 = Color3.fromRGB(255, 255, 255)

resetButton.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
resetButton.BorderSizePixel = 0
resetButton.AutoButtonColor = false

local resetCorner = Instance.new("UICorner")
resetCorner.CornerRadius = UDim.new(0, 7)
resetCorner.Parent = resetButton

-- ATUALIZAR TOGGLES
local function atualizarToggle(toggle, ativo)
	if ativo then
		toggle.Text = "ON"
		toggle.BackgroundColor3 = Color3.fromRGB(0, 190, 0)
	else
		toggle.Text = "OFF"
		toggle.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
	end
end

local function atualizarToggles()
	atualizarToggle(neblinaToggle, modoAtual == "Neblina")
	atualizarToggle(semNeblinaToggle, modoAtual == "SemNeblina")
	atualizarToggle(escuroToggle, modoAtual == "Escuro")

	atualizarToggle(luzLanternaToggle, lanternaNormal)
	atualizarToggle(luzDesativadaToggle, lanternaDesativada)
end

-- RESTAURAR ORIGINAL
local function restaurarOriginal()
	Lighting.Brightness = original.Brightness
	Lighting.Ambient = original.Ambient
	Lighting.OutdoorAmbient = original.OutdoorAmbient
	Lighting.GlobalShadows = original.GlobalShadows
	Lighting.FogStart = original.FogStart
	Lighting.FogEnd = original.FogEnd
	Lighting.FogColor = original.FogColor
	Lighting.ClockTime = original.ClockTime
	Lighting.ExposureCompensation = original.ExposureCompensation
end

-- APLICAR MODO
local function aplicarModo()
	if not lightOn then
		return
	end

	if modoAtual == "Neblina" then
		Lighting.Brightness = 5
		Lighting.Ambient = Color3.fromRGB(255, 255, 255)
		Lighting.OutdoorAmbient = Color3.fromRGB(255, 255, 255)
		Lighting.GlobalShadows = false

		Lighting.FogStart = original.FogStart
		Lighting.FogEnd = original.FogEnd
		Lighting.FogColor = original.FogColor

	elseif modoAtual == "Escuro" then
		Lighting.Brightness = 1
		Lighting.Ambient = Color3.fromRGB(40, 40, 40)
		Lighting.OutdoorAmbient = Color3.fromRGB(40, 40, 40)
		Lighting.GlobalShadows = true

		Lighting.FogStart = 20
		Lighting.FogEnd = 500
		Lighting.FogColor = Color3.fromRGB(220, 220, 220)

	else
		-- SEM NEBLINA / MODO PADRÃO CLARO
		Lighting.Brightness = 5
		Lighting.Ambient = Color3.fromRGB(255, 255, 255)
		Lighting.OutdoorAmbient = Color3.fromRGB(255, 255, 255)
		Lighting.GlobalShadows = false

		Lighting.FogStart = 1000000
		Lighting.FogEnd = 1000000
		Lighting.FogColor = Color3.fromRGB(255, 255, 255)
	end
end

-- LUZES DO MAPA
local function desligarLuzesMapa()
	for _, objeto in ipairs(workspace:GetDescendants()) do
		if objeto:IsA("PointLight")
			or objeto:IsA("SpotLight")
			or objeto:IsA("SurfaceLight") then

			if luzesOriginais[objeto] == nil then
				luzesOriginais[objeto] = objeto.Enabled
			end

			objeto.Enabled = false
		end
	end
end

local function restaurarLuzesMapa()
	for luz, estado in pairs(luzesOriginais) do
		if luz and luz.Parent then
			luz.Enabled = estado
		end
	end

	luzesOriginais = {}
end

local function aplicarLuzes()
	if not lightOn then
		return
	end

	if lanternaDesativada then
		desligarLuzesMapa()
	elseif lanternaNormal then
		restaurarLuzesMapa()
	end
end

-- LIGAR
local function ligar()
	lightOn = true

	button.Text = "💡 ON Light"
	button.BackgroundColor3 = Color3.fromRGB(255, 220, 0)
	button.TextColor3 = Color3.fromRGB(0, 0, 0)

	aplicarModo()
	aplicarLuzes()
end

-- DESLIGAR
local function desligar()
	lightOn = false

	restaurarOriginal()
	restaurarLuzesMapa()

	button.Text = "🔦 OFF Light"
	button.BackgroundColor3 = Color3.fromRGB(220, 0, 0)
	button.TextColor3 = Color3.fromRGB(255, 255, 255)
end

-- COMEÇA DESLIGADO
desligar()
atualizarToggles()

-- ESCOLHER MODO DAS 3 OPÇÕES DE CIMA
local function escolherModo(nomeModo)
	if modoAtual == nomeModo then
		modoAtual = nil
	else
		modoAtual = nomeModo
	end

	atualizarToggles()

	if lightOn then
		aplicarModo()
	end
end

neblinaToggle.MouseButton1Click:Connect(function()
	escolherModo("Neblina")
end)

semNeblinaToggle.MouseButton1Click:Connect(function()
	escolherModo("SemNeblina")
end)

escuroToggle.MouseButton1Click:Connect(function()
	escolherModo("Escuro")
end)

-- OPÇÕES INDEPENDENTES
luzLanternaToggle.MouseButton1Click:Connect(function()
	lanternaNormal = not lanternaNormal
	atualizarToggles()

	if lightOn then
		aplicarLuzes()
	end
end)

luzDesativadaToggle.MouseButton1Click:Connect(function()
	lanternaDesativada = not lanternaDesativada
	atualizarToggles()

	if lightOn then
		aplicarLuzes()
	end
end)

-- RESET
resetButton.MouseButton1Click:Connect(function()
	modoAtual = nil
	lanternaNormal = false
	lanternaDesativada = false

	desligar()
	atualizarToggles()
end)

-- EFEITO DE AFUNDAR
-- Agora o botão NÃO sai para fora do GUI
local function adicionarEfeitoAfundar(botao)
	local tamanhoOriginal = botao.Size
	local posicaoOriginal = botao.Position

	botao.MouseButton1Down:Connect(function()
		TweenService:Create(
			botao,
			TweenInfo.new(0.07),
			{
				Size = UDim2.new(
					tamanhoOriginal.X.Scale,
					tamanhoOriginal.X.Offset - 4,
					tamanhoOriginal.Y.Scale,
					tamanhoOriginal.Y.Offset - 4
				),
				Position = UDim2.new(
					posicaoOriginal.X.Scale,
					posicaoOriginal.X.Offset + 2,
					posicaoOriginal.Y.Scale,
					posicaoOriginal.Y.Offset + 2
				)
			}
		):Play()
	end)

	botao.MouseButton1Up:Connect(function()
		TweenService:Create(
			botao,
			TweenInfo.new(0.1),
			{
				Size = tamanhoOriginal,
				Position = posicaoOriginal
			}
		):Play()
	end)

	botao.InputEnded:Connect(function()
		TweenService:Create(
			botao,
			TweenInfo.new(0.1),
			{
				Size = tamanhoOriginal,
				Position = posicaoOriginal
			}
		):Play()
	end)
end

local todosBotoes = {
	button,
	settingsButton,
	neblinaToggle,
	semNeblinaToggle,
	escuroToggle,
	luzLanternaToggle,
	luzDesativadaToggle,
	resetButton
}

for _, botao in ipairs(todosBotoes) do
	adicionarEfeitoAfundar(botao)
end

-- ABRIR CONFIGURAÇÕES
local function atualizarPosicaoConfiguracoes()
	local larguraPainel = 275
	local x = frame.Position.X.Offset + frame.AbsoluteSize.X + 10

	if x + larguraPainel > gui.AbsoluteSize.X then
		x = math.max(5, frame.Position.X.Offset - larguraPainel - 10)
	end

	settingsFrame.Position = UDim2.new(
		0,
		x,
		frame.Position.Y.Scale,
		frame.Position.Y.Offset
	)
end

settingsButton.MouseButton1Click:Connect(function()
	configuracoesAbertas = not configuracoesAbertas

	atualizarPosicaoConfiguracoes()
	settingsFrame.Visible = configuracoesAbertas
end)

-- ARRASTAR PELO BOTÃO PRINCIPAL
local segurando = false
local arrastando = false
local posicaoInicial = nil
local posicaoFrameInicial = nil

local DISTANCIA_ARRASTAR = 12

button.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch
		or input.UserInputType == Enum.UserInputType.MouseButton1 then

		segurando = true
		arrastando = false
		posicaoInicial = input.Position
		posicaoFrameInicial = frame.Position
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if not segurando then
		return
	end

	if input.UserInputType ~= Enum.UserInputType.Touch
		and input.UserInputType ~= Enum.UserInputType.MouseMovement then
		return
	end

	if not posicaoInicial then
		return
	end

	local delta = input.Position - posicaoInicial

	if math.abs(delta.X) > DISTANCIA_ARRASTAR
		or math.abs(delta.Y) > DISTANCIA_ARRASTAR then

		arrastando = true

		frame.Position = UDim2.new(
			posicaoFrameInicial.X.Scale,
			posicaoFrameInicial.X.Offset + delta.X,
			posicaoFrameInicial.Y.Scale,
			posicaoFrameInicial.Y.Offset + delta.Y
		)

		if configuracoesAbertas then
			atualizarPosicaoConfiguracoes()
		end
	end
end)

UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch
		or input.UserInputType == Enum.UserInputType.MouseButton1 then

		if segurando then
			segurando = false

			if not arrastando then
				if lightOn then
					desligar()
				else
					ligar()
				end
			end

			posicaoInicial = nil
			posicaoFrameInicial = nil
		end
	end
end)

-- MANTER CONFIGURAÇÕES ATIVAS
task.spawn(function()
	while gui.Parent do
		task.wait(1)

		if lightOn then
			aplicarModo()
			aplicarLuzes()
		end
	end
end)
