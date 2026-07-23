local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera
local mouse = LocalPlayer:GetMouse()

----------------------------------------------------
-- CONFIG
----------------------------------------------------

local AimEnabled = true
local HoldingRightMouse = false
local MaxFOV = 200 -- pixels da tela

----------------------------------------------------
-- MENU
----------------------------------------------------

local gui = Instance.new("ScreenGui")
gui.Name = "AimMenu"
gui.ResetOnSpawn = false
gui.Parent = LocalPlayer:WaitForChild("PlayerGui")

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0,180,0,50)
frame.Position = UDim2.new(0,350,0,-52)
frame.BackgroundColor3 = Color3.fromRGB(35,35,35)
frame.BorderSizePixel = 0
frame.Parent = gui

local corner = Instance.new("UICorner")
corner.Parent = frame

local drag = Instance.new("UIDragDetector")
drag.Parent = frame

local button = Instance.new("TextButton")
button.Size = UDim2.fromScale(1,1)
button.BackgroundColor3 = Color3.fromRGB(70,170,70)
button.TextColor3 = Color3.new(1,1,1)
button.Font = Enum.Font.GothamBold
button.TextSize = 18
button.Text = "Aimbot: On"
button.Parent = frame

local corner2 = Instance.new("UICorner")
corner2.Parent = button

-- Função para ligar/desligar o Aimbot (usada no botão e na tecla LeftAlt)
local function ToggleAimbot()
	AimEnabled = not AimEnabled

	if AimEnabled then
		button.Text = "Aimbot: On"
		button.BackgroundColor3 = Color3.fromRGB(70,170,70)
	else
		button.Text = "Aimbot: Off"
		button.BackgroundColor3 = Color3.fromRGB(170,70,70)
	end
end

button.MouseButton1Click:Connect(ToggleAimbot)

----------------------------------------------------
-- CÍRCULO DO CURSOR
----------------------------------------------------

local IndicatorActive = false

local Circle = Instance.new("Frame")
Circle.Name = "CursorCircle"
Circle.Size = UDim2.fromOffset(MaxFOV, MaxFOV) 
Circle.AnchorPoint = Vector2.new(0.5,0.5)
Circle.BackgroundTransparency = 1
Circle.Parent = gui

local Stroke = Instance.new("UIStroke")
Stroke.Thickness = 3
Stroke.Color = Color3.fromRGB(255,0,0)
Stroke.Parent = Circle

local Corner = Instance.new("UICorner")
Corner.CornerRadius = UDim.new(1,0)
Corner.Parent = Circle

----------------------------------------------------
-- INPUT (MOUSE E TECLADO)
----------------------------------------------------

UserInputService.InputBegan:Connect(function(input, processed)
	if processed then return end

	-- Botão direito do mouse
	if input.UserInputType == Enum.UserInputType.MouseButton2 then
		HoldingRightMouse = true
		IndicatorActive = true
	end

	-- Tecla G para ligar/desligar
	if input.KeyCode == Enum.KeyCode.LeftAlt then
		ToggleAimbot()
	end
end)

UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton2 then
		HoldingRightMouse = false
		IndicatorActive = false
	end
end)

----------------------------------------------------
-- PROCURA ALVO
----------------------------------------------------

local function GetClosestTarget()
	local MousePos = UserInputService:GetMouseLocation()
	local ClosestPlayer = nil
	local ClosestDistance = MaxFOV

	for _,Player in ipairs(Players:GetPlayers()) do
		if Player ~= LocalPlayer
			and Player.Character
			and Player.Character:FindFirstChild("Humanoid")
			and Player.Character.Humanoid.Health > 0
			and Player.Character:FindFirstChild("Head") then

			local ScreenPos, Visible = Camera:WorldToViewportPoint(Player.Character.Head.Position)

			if Visible then
				local Distance = (Vector2.new(ScreenPos.X,ScreenPos.Y) - MousePos).Magnitude

				if Distance < ClosestDistance then
					ClosestDistance = Distance
					ClosestPlayer = Player
				end
			end
		end
	end

	return ClosestPlayer
end

----------------------------------------------------
-- RENDER (AIM ASSIST & CÍRCULO)
----------------------------------------------------

RunService.RenderStepped:Connect(function()
	-- Atualiza o Círculo visual
	Circle.Visible = AimEnabled
	
	if not AimEnabled then
		return
	end

	local mousePos = UserInputService:GetMouseLocation()
	Circle.Position = UDim2.fromOffset(mousePos.X, mousePos.Y - 36)

	if IndicatorActive then
		Stroke.Color = Color3.fromRGB(0,255,0)
	else
		Stroke.Color = Color3.fromRGB(255,0,0)
	end

	-- Executa o Aimbot se estiver segurando o botão direito
	if not HoldingRightMouse then
		return
	end

	local Target = GetClosestTarget()

	if Target and Target.Character and Target.Character:FindFirstChild("Head") then
		Camera.CFrame = CFrame.lookAt(
			Camera.CFrame.Position,
			Target.Character.Head.Position
		)
	end
end)
