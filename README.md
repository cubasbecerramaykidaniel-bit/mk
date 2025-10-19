local player = game.Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local hrp = character:WaitForChild("HumanoidRootPart")
local savedPosition = nil

local ScreenGui = Instance.new("ScreenGui", game.CoreGui)
ScreenGui.Name = "MK_Z_HUB"

local Frame = Instance.new("Frame", ScreenGui)
Frame.Size = UDim2.new(0, 250, 0, 150)
Frame.Position = UDim2.new(0.05, 0, 0.3, 0)
Frame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
Frame.BorderSizePixel = 0
Frame.Active = true
Frame.Draggable = true

local Title = Instance.new("TextLabel", Frame)
Title.Size = UDim2.new(1, 0, 0, 35)
Title.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
Title.Text = "🌌 MK_Z | TP HUB"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 16

local TP1 = Instance.new("TextButton", Frame)
TP1.Size = UDim2.new(1, -20, 0, 40)
TP1.Position = UDim2.new(0, 10, 0, 50)
TP1.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
TP1.TextColor3 = Color3.fromRGB(255, 255, 255)
TP1.Text = "🛰️ TP1"
TP1.Font = Enum.Font.GothamBold
TP1.TextSize = 14
TP1.AutoButtonColor = true
TP1.MouseButton1Click:Connect(function()
	savedPosition = hrp.Position
	TP1.Text = "📍 Guardado!"
	task.wait(1)
	TP1.Text = "🛰️ TP1"
end)

local TP2 = Instance.new("TextButton", Frame)
TP2.Size = UDim2.new(1, -20, 0, 40)
TP2.Position = UDim2.new(0, 10, 0, 100)
TP2.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
TP2.TextColor3 = Color3.fromRGB(255, 255, 255)
TP2.Text = "⚡ TP2"
TP2.Font = Enum.Font.GothamBold
TP2.TextSize = 14
TP2.AutoButtonColor = true
TP2.MouseButton1Click:Connect(function()
	if savedPosition then
		hrp.CFrame = CFrame.new(savedPosition)
		TP2.Text = "✅ Teletransportado!"
		task.wait(
