repeat task.wait() until game:IsLoaded()

--// KEY SYSTEM
local correctKey = "executorkeysystemforyou"

-- GUI nhập key
local gui = Instance.new("ScreenGui", game.CoreGui)
local frame = Instance.new("Frame", gui)
local box = Instance.new("TextBox", frame)
local btn = Instance.new("TextButton", frame)
local title = Instance.new("TextLabel", frame)

frame.Size = UDim2.new(0,300,0,180)
frame.Position = UDim2.new(0.5,-150,0.5,-90)
frame.BackgroundColor3 = Color3.fromRGB(20,20,20)

title.Size = UDim2.new(1,0,0,40)
title.Text = "Trạng đẹp trai 😎"
title.TextColor3 = Color3.new(1,1,1)
title.BackgroundTransparency = 1

box.Size = UDim2.new(0,250,0,40)
box.Position = UDim2.new(0.5,-125,0.3,0)
box.PlaceholderText = "Nhập key..."

btn.Size = UDim2.new(0,200,0,40)
btn.Position = UDim2.new(0.5,-100,0.65,0)
btn.Text = "Xác nhận"

--// MAIN MENU
local function main()
    gui:Destroy()

    local farming = false
    local bringMob = false

    local sg = Instance.new("ScreenGui", game.CoreGui)
    local f = Instance
