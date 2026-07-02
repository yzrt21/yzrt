--[[
    yzrt Control Panel - Roblox Lua Script
    - Toggle Key: Right Shift (오른쪽 쉬프트)
    - Features: Speed Hack, Jump Hack, Infinite Jump, Noclip, Fly Mode (Stabilized Physics, No Jitter), ESP Highlights, Fullbright, Teleport, Rejoin, Respawn, Discord Link
    - Styling: Semi-Transparent Dark Theme, Linear Gradients, Rounded Corners, Separator Lines, Active Hover Tweens
    - Layout: Adjusted size (530x365) and Sidebar width (140) for perfect proportions
]]

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local TeleportService = game:GetService("TeleportService")
local LocalPlayer = Players.LocalPlayer

-- 기존 UI가 있다면 중복 생성 방지를 위해 삭제
local CoreGui = game:GetService("CoreGui")
local TargetParent = LocalPlayer:WaitForChild("PlayerGui")

local function cleanExistingUI(parent)
    local existing = parent:FindFirstChild("AntigravityPremiumUI")
    if existing then
        existing:Destroy()
    end
end

pcall(cleanExistingUI, CoreGui)
pcall(cleanExistingUI, TargetParent)

-- ScreenGui Setup
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "AntigravityPremiumUI"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

-- Parent to CoreGui if running in an exploit environment, otherwise fallback to PlayerGui
local success, err = pcall(function()
    ScreenGui.Parent = CoreGui
end)
if not success then
    ScreenGui.Parent = TargetParent
end

-- Main Frame (Slightly larger: 530x365)
local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 530, 0, 365)
MainFrame.Position = UDim2.new(0.5, -265, 0.5, -182)
MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
MainFrame.BackgroundTransparency = 0.25 -- Semi-transparent
MainFrame.BorderSizePixel = 0
MainFrame.ClipsDescendants = true
MainFrame.Parent = ScreenGui

-- UICorner for premium rounded edges
local Corner = Instance.new("UICorner")
Corner.CornerRadius = UDim.new(0, 16)
Corner.Parent = MainFrame

-- UIGradient for premium dark black gradient effect
local Gradient = Instance.new("UIGradient")
Gradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(10, 10, 10)),
    ColorSequenceKeypoint.new(0.5, Color3.fromRGB(24, 24, 24)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(38, 38, 38))
})
Gradient.Rotation = 45 -- Diagonal gradient
Gradient.Parent = MainFrame

-- UIStroke for a sharp, sleek border outline
local Stroke = Instance.new("UIStroke")
Stroke.Thickness = 1.5
Stroke.Color = Color3.fromRGB(60, 60, 60)
Stroke.Transparency = 0.3
Stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
Stroke.Parent = MainFrame

-- Drag Title Bar (Allows moving the GUI)
local TitleBar = Instance.new("Frame")
TitleBar.Name = "TitleBar"
TitleBar.Size = UDim2.new(1, 0, 0, 45)
TitleBar.BackgroundTransparency = 1
TitleBar.Parent = MainFrame

-- Title Text ("yzrt")
local TitleText = Instance.new("TextLabel")
TitleText.Name = "TitleText"
TitleText.Size = UDim2.new(1, -20, 1, 0)
TitleText.Position = UDim2.new(0, 20, 0, 0)
TitleText.BackgroundTransparency = 1
TitleText.Text = "yzrt"
TitleText.TextColor3 = Color3.fromRGB(245, 245, 245)
TitleText.Font = Enum.Font.GothamBold
TitleText.TextSize = 18
TitleText.TextXAlignment = Enum.TextXAlignment.Left
TitleText.Parent = TitleBar

-- Separator line below title bar
local Separator = Instance.new("Frame")
Separator.Name = "Separator"
Separator.Size = UDim2.new(1, -40, 0, 1)
Separator.Position = UDim2.new(0, 20, 1, 0)
Separator.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
Separator.BackgroundTransparency = 0.6
Separator.BorderSizePixel = 0
Separator.Parent = TitleBar

--------------------------------------------------------------------------------
-- LAYOUT SETUP (Left Sidebar, Right Pages)
--------------------------------------------------------------------------------

-- Sidebar Frame (Left Column - Reduced width to 140)
local Sidebar = Instance.new("Frame")
Sidebar.Name = "Sidebar"
Sidebar.Size = UDim2.new(0, 140, 0, 220)
Sidebar.Position = UDim2.new(0, 20, 0, 55)
Sidebar.BackgroundTransparency = 1
Sidebar.Parent = MainFrame

local SidebarLayout = Instance.new("UIListLayout")
SidebarLayout.Padding = UDim.new(0, 6)
SidebarLayout.SortOrder = Enum.SortOrder.LayoutOrder
SidebarLayout.Parent = Sidebar

-- Separator Line above Player Info Section
local BottomSeparator = Instance.new("Frame")
BottomSeparator.Name = "BottomSeparator"
BottomSeparator.Size = UDim2.new(1, -40, 0, 1)
BottomSeparator.Position = UDim2.new(0, 20, 1, -85)
BottomSeparator.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
BottomSeparator.BackgroundTransparency = 0.6
BottomSeparator.BorderSizePixel = 0
BottomSeparator.Parent = MainFrame

-- Player Info Card (Bottom-Left - Resized to fit 140 width sidebar)
local PlayerInfoCard = Instance.new("Frame")
PlayerInfoCard.Name = "PlayerInfoCard"
PlayerInfoCard.Size = UDim2.new(0, 140, 0, 55)
PlayerInfoCard.Position = UDim2.new(0, 20, 1, -73)
PlayerInfoCard.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
PlayerInfoCard.BackgroundTransparency = 0.4
PlayerInfoCard.BorderSizePixel = 0
PlayerInfoCard.Parent = MainFrame

local CardCorner = Instance.new("UICorner")
CardCorner.CornerRadius = UDim.new(0, 8)
CardCorner.Parent = PlayerInfoCard

local CardGradient = Instance.new("UIGradient")
CardGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(15, 15, 15)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(35, 35, 35))
})
CardGradient.Rotation = 90
CardGradient.Parent = PlayerInfoCard

local CardStroke = Instance.new("UIStroke")
CardStroke.Thickness = 1
CardStroke.Color = Color3.fromRGB(100, 100, 100)
CardStroke.Transparency = 0.6
CardStroke.Parent = PlayerInfoCard

-- Avatar Image (Scaled down slightly for 140 card width)
local AvatarImage = Instance.new("ImageLabel")
AvatarImage.Name = "AvatarImage"
AvatarImage.Size = UDim2.new(0, 32, 0, 32)
AvatarImage.Position = UDim2.new(0, 8, 0.5, -16)
AvatarImage.BackgroundTransparency = 1
AvatarImage.Image = "rbxassetid://0"
AvatarImage.Parent = PlayerInfoCard

local AvatarCorner = Instance.new("UICorner")
AvatarCorner.CornerRadius = UDim.new(0.5, 0)
AvatarCorner.Parent = AvatarImage

spawn(function()
    pcall(function()
        local userId = LocalPlayer.UserId
        local thumbnailType = Enum.ThumbnailType.HeadShot
        local thumbnailSize = Enum.ThumbnailSize.Size100x100
        local content, isReady = Players:GetUserThumbnailAsync(userId, thumbnailType, thumbnailSize)
        if isReady then
            AvatarImage.Image = content
        end
    end)
end)

-- Names (Scaled text to fit 140 card width)
local DisplayNameLabel = Instance.new("TextLabel")
DisplayNameLabel.Name = "DisplayNameLabel"
DisplayNameLabel.Size = UDim2.new(1, -48, 0, 16)
DisplayNameLabel.Position = UDim2.new(0, 46, 0.5, -16)
DisplayNameLabel.BackgroundTransparency = 1
DisplayNameLabel.Text = LocalPlayer.DisplayName
DisplayNameLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
DisplayNameLabel.Font = Enum.Font.GothamBold
DisplayNameLabel.TextSize = 11
DisplayNameLabel.TextXAlignment = Enum.TextXAlignment.Left
DisplayNameLabel.Parent = PlayerInfoCard

local UsernameLabel = Instance.new("TextLabel")
UsernameLabel.Name = "UsernameLabel"
UsernameLabel.Size = UDim2.new(1, -48, 0, 14)
UsernameLabel.Position = UDim2.new(0, 46, 0.5, 0)
UsernameLabel.BackgroundTransparency = 1
UsernameLabel.Text = "@" .. LocalPlayer.Name
UsernameLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
UsernameLabel.Font = Enum.Font.Gotham
UsernameLabel.TextSize = 9
UsernameLabel.TextXAlignment = Enum.TextXAlignment.Left
UsernameLabel.Parent = PlayerInfoCard

-- Right Page Container (Shifted and expanded: X = 180, Width = 330)
local PageContainer = Instance.new("Frame")
PageContainer.Name = "PageContainer"
PageContainer.Size = UDim2.new(0, 330, 0, 290)
PageContainer.Position = UDim2.new(0, 180, 0, 55)
PageContainer.BackgroundTransparency = 1
PageContainer.Parent = MainFrame

--------------------------------------------------------------------------------
-- PAGE HANDLING (Tab Switching)
--------------------------------------------------------------------------------

local pages = {}
local activePage = nil
local activeTabButton = nil

local function createPage(name)
    local page = Instance.new("ScrollingFrame")
    page.Name = name .. "Page"
    page.Size = UDim2.new(1, 0, 1, 0)
    page.BackgroundTransparency = 1
    page.BorderSizePixel = 0
    page.ScrollBarThickness = 4
    page.ScrollBarImageColor3 = Color3.fromRGB(80, 80, 80)
    page.CanvasSize = UDim2.new(0, 0, 0, 0) -- Adjusted by list layout
    page.Visible = false
    page.Parent = PageContainer

    local listLayout = Instance.new("UIListLayout")
    listLayout.Padding = UDim.new(0, 8)
    listLayout.SortOrder = Enum.SortOrder.LayoutOrder
    listLayout.Parent = page
    
    listLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
        page.CanvasSize = UDim2.new(0, 0, 0, listLayout.AbsoluteContentSize.Y + 10)
    end)

    pages[name] = page
    return page
end

local function switchTab(name, button)
    if activePage then
        activePage.Visible = false
    end
    if activeTabButton then
        -- Reset previous tab style
        TweenService:Create(activeTabButton, TweenInfo.new(0.2), {
            BackgroundColor3 = Color3.fromRGB(30, 30, 30),
            BackgroundTransparency = 0.5
        }):Play()
        activeTabButton.UIStroke.Color = Color3.fromRGB(60, 60, 60)
        activeTabButton.UIStroke.Transparency = 0.6
    end

    activePage = pages[name]
    activeTabButton = button
    
    if activePage then
        activePage.Visible = true
    end
    -- Highlight active tab button
    TweenService:Create(button, TweenInfo.new(0.2), {
        BackgroundColor3 = Color3.fromRGB(90, 80, 220), -- Accent Glowing Indigo
        BackgroundTransparency = 0.2
    }):Play()
    button.UIStroke.Color = Color3.fromRGB(150, 140, 255)
    button.UIStroke.Transparency = 0.2
end

local function createTabButton(name, layoutOrder)
    local btn = Instance.new("TextButton")
    btn.Name = name .. "TabBtn"
    btn.Size = UDim2.new(1, 0, 0, 32) -- Reduced height to 32
    btn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    btn.BackgroundTransparency = 0.5
    btn.BorderSizePixel = 0
    btn.Text = name
    btn.TextColor3 = Color3.fromRGB(245, 245, 245)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 12 -- Reduced text size to 12
    btn.LayoutOrder = layoutOrder
    btn.Parent = Sidebar

    local btnCorner = Instance.new("UICorner")
    btnCorner.CornerRadius = UDim.new(0, 8)
    btnCorner.Parent = btn

    local btnStroke = Instance.new("UIStroke")
    btnStroke.Thickness = 1
    btnStroke.Color = Color3.fromRGB(60, 60, 60)
    btnStroke.Transparency = 0.6
    btnStroke.Parent = btn

    -- Hover effect
    btn.MouseEnter:Connect(function()
        if activeTabButton ~= btn then
            TweenService:Create(btn, TweenInfo.new(0.15), {
                BackgroundTransparency = 0.3,
                BackgroundColor3 = Color3.fromRGB(45, 45, 45)
            }):Play()
        end
    end)
    btn.MouseLeave:Connect(function()
        if activeTabButton ~= btn then
            TweenService:Create(btn, TweenInfo.new(0.15), {
                BackgroundTransparency = 0.5,
                BackgroundColor3 = Color3.fromRGB(30, 30, 30)
            }):Play()
        end
    end)

    btn.MouseButton1Click:Connect(function()
        switchTab(name, btn)
    end)

    return btn
end

-- Create Pages
local selfPage = createPage("Self")
local visualsPage = createPage("Visuals")
local utilityPage = createPage("Utility")

-- Create Tab Buttons
local selfBtn = createTabButton("Self", 1)
local visualsBtn = createTabButton("Visuals", 2)
local utilityBtn = createTabButton("Utility", 3)

-- Switch to default page (Self)
switchTab("Self", selfBtn)

--------------------------------------------------------------------------------
-- UI CONTROLS BUILDERS
--------------------------------------------------------------------------------

local function addSectionHeader(parent, title)
    local header = Instance.new("TextLabel")
    header.Size = UDim2.new(1, 0, 0, 18)
    header.BackgroundTransparency = 1
    header.Text = title:upper()
    header.TextColor3 = Color3.fromRGB(130, 130, 130)
    header.Font = Enum.Font.GothamBold
    header.TextSize = 10
    header.TextXAlignment = Enum.TextXAlignment.Left
    header.Parent = parent
end

local function addToggle(parent, labelText, defaultVal, callback)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, -10, 0, 32)
    frame.BackgroundTransparency = 1
    frame.Parent = parent

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0.7, 0, 1, 0)
    label.BackgroundTransparency = 1
    label.Text = labelText
    label.TextColor3 = Color3.fromRGB(220, 220, 220)
    label.Font = Enum.Font.Gotham
    label.TextSize = 12
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = frame

    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, 42, 0, 20)
    btn.Position = UDim2.new(1, -45, 0.5, -10)
    btn.BorderSizePixel = 0
    btn.Text = ""
    btn.Parent = frame

    local btnCorner = Instance.new("UICorner")
    btnCorner.CornerRadius = UDim.new(0.5, 0)
    btnCorner.Parent = btn

    local knob = Instance.new("Frame")
    knob.Size = UDim2.new(0, 16, 0, 16)
    knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    knob.BorderSizePixel = 0
    knob.Parent = btn

    local knobCorner = Instance.new("UICorner")
    knobCorner.CornerRadius = UDim.new(0.5, 0)
    knobCorner.Parent = knob

    local state = defaultVal
    local function updateVisuals(instant)
        local targetColor = state and Color3.fromRGB(90, 80, 220) or Color3.fromRGB(45, 45, 45)
        local targetPos = state and UDim2.new(1, -18, 0.5, -8) or UDim2.new(0, 2, 0.5, -8)
        
        if instant then
            btn.BackgroundColor3 = targetColor
            knob.Position = targetPos
        else
            TweenService:Create(btn, TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {BackgroundColor3 = targetColor}):Play()
            TweenService:Create(knob, TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {Position = targetPos}):Play()
        end
    end
    updateVisuals(true)

    btn.MouseButton1Click:Connect(function()
        state = not state
        updateVisuals(false)
        callback(state)
    end)
end

local function addTextInput(parent, labelText, defaultVal, callback)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, -10, 0, 32)
    frame.BackgroundTransparency = 1
    frame.Parent = parent

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0.6, 0, 1, 0)
    label.BackgroundTransparency = 1
    label.Text = labelText
    label.TextColor3 = Color3.fromRGB(220, 220, 220)
    label.Font = Enum.Font.Gotham
    label.TextSize = 12
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = frame

    local box = Instance.new("TextBox")
    box.Size = UDim2.new(0, 80, 0, 22)
    box.Position = UDim2.new(1, -85, 0.5, -11)
    box.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    box.BorderSizePixel = 0
    box.Text = tostring(defaultVal)
    box.TextColor3 = Color3.fromRGB(255, 255, 255)
    box.Font = Enum.Font.GothamBold
    box.TextSize = 11
    box.ClearTextOnFocus = false
    box.Parent = frame

    local boxCorner = Instance.new("UICorner")
    boxCorner.CornerRadius = UDim.new(0, 4)
    boxCorner.Parent = box

    local boxStroke = Instance.new("UIStroke")
    boxStroke.Thickness = 1
    boxStroke.Color = Color3.fromRGB(60, 60, 60)
    boxStroke.Transparency = 0.5
    boxStroke.Parent = box

    box.FocusLost:Connect(function(enterPressed)
        callback(box.Text)
    end)
end

local function addButton(parent, buttonText, callback)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -10, 0, 32)
    btn.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
    btn.BorderSizePixel = 0
    btn.Text = buttonText
    btn.TextColor3 = Color3.fromRGB(240, 240, 240)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 12
    btn.Parent = parent

    local btnCorner = Instance.new("UICorner")
    btnCorner.CornerRadius = UDim.new(0, 6)
    btnCorner.Parent = btn

    local btnStroke = Instance.new("UIStroke")
    btnStroke.Thickness = 1
    btnStroke.Color = Color3.fromRGB(65, 65, 65)
    btnStroke.Transparency = 0.5
    btnStroke.Parent = btn

    btn.MouseEnter:Connect(function()
        TweenService:Create(btn, TweenInfo.new(0.15), {
            BackgroundColor3 = Color3.fromRGB(50, 50, 50),
            TextColor3 = Color3.fromRGB(255, 255, 255)
        }):Play()
    end)
    btn.MouseLeave:Connect(function()
        TweenService:Create(btn, TweenInfo.new(0.15), {
            BackgroundColor3 = Color3.fromRGB(35, 35, 35),
            TextColor3 = Color3.fromRGB(240, 240, 240)
        }):Play()
    end)

    btn.MouseButton1Click:Connect(function()
        callback(btn)
    end)
    return btn
end

--------------------------------------------------------------------------------
-- CHEAT LOGIC IMPLEMENTATIONS
--------------------------------------------------------------------------------

local customSpeed = 16
local customJump = 50
local infJumpEnabled = false
local noclipEnabled = false
local flyEnabled = false
local espEnabled = false
local fullbrightEnabled = false

local originalAmbient = Lighting.Ambient
local originalOutdoorAmbient = Lighting.OutdoorAmbient
local originalBrightness = Lighting.Brightness
local originalClockTime = Lighting.ClockTime

-- Apply WalkSpeed / JumpPower persistently
local function applyHumanoidSettings(character)
    local humanoid = character:WaitForChild("Humanoid", 5)
    if humanoid then
        humanoid.WalkSpeed = customSpeed
        humanoid.UseJumpPower = true
        humanoid.JumpPower = customJump

        humanoid:GetPropertyChangedSignal("WalkSpeed"):Connect(function()
            if humanoid.WalkSpeed ~= customSpeed then
                humanoid.WalkSpeed = customSpeed
            end
        end)
        humanoid:GetPropertyChangedSignal("JumpPower"):Connect(function()
            if humanoid.JumpPower ~= customJump then
                humanoid.JumpPower = customJump
            end
        end)
    end
end

-- Fly Stepped Connection
local flySpeed = 50
local flyConnection = nil
local flyBodyVelocity = nil
local flyBodyGyro = nil

local function stopFly()
    if flyConnection then flyConnection:Disconnect() flyConnection = nil end
    if flyBodyVelocity then flyBodyVelocity:Destroy() flyBodyVelocity = nil end
    if flyBodyGyro then flyBodyGyro:Destroy() flyBodyGyro = nil end
    
    local char = LocalPlayer.Character
    local humanoid = char and char:FindFirstChildOfClass("Humanoid")
    
    if humanoid then
        humanoid.PlatformStand = false
        humanoid:ChangeState(Enum.HumanoidStateType.Running) -- Force character back to running state
    end
end

local function startFly()
    stopFly() -- Clean up first
    
    local char = LocalPlayer.Character
    local hrp = char and char:WaitForChild("HumanoidRootPart", 5)
    local humanoid = char and char:FindFirstChildOfClass("Humanoid")
    
    if not hrp or not humanoid or not flyEnabled then return end
    
    humanoid.PlatformStand = true
    humanoid:ChangeState(Enum.HumanoidStateType.Physics)
    
    flyBodyVelocity = Instance.new("BodyVelocity")
    flyBodyVelocity.MaxForce = Vector3.new(9e9, 9e9, 9e9)
    flyBodyVelocity.Velocity = Vector3.new(0, 0, 0)
    flyBodyVelocity.Parent = hrp

    flyBodyGyro = Instance.new("BodyGyro")
    flyBodyGyro.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
    flyBodyGyro.CFrame = hrp.CFrame
    flyBodyGyro.P = 90000 -- Make turning extremely responsive
    flyBodyGyro.Parent = hrp
    
    local Camera = workspace.CurrentCamera
    
    flyConnection = RunService.RenderStepped:Connect(function()
        if char and hrp and flyBodyVelocity and flyBodyGyro and flyEnabled then
            -- Force platform stand and physics state every frame to override Roblox's auto-reset physics
            humanoid.PlatformStand = true
            humanoid:ChangeState(Enum.HumanoidStateType.Physics)
            
            local lookVector = Camera.CFrame.LookVector
            local rightVector = Camera.CFrame.RightVector
            
            -- Direction calculation based on WASD keys
            local moveVector = Vector3.new(0, 0, 0)
            if UserInputService:IsKeyDown(Enum.KeyCode.W) then moveVector = moveVector + Vector3.new(0, 0, -1) end
            if UserInputService:IsKeyDown(Enum.KeyCode.S) then moveVector = moveVector + Vector3.new(0, 0, 1) end
            if UserInputService:IsKeyDown(Enum.KeyCode.A) then moveVector = moveVector + Vector3.new(-1, 0, 0) end
            if UserInputService:IsKeyDown(Enum.KeyCode.D) then moveVector = moveVector + Vector3.new(1, 0, 0) end
            
            -- Space to fly up, LeftShift to fly down
            local verticalSpeed = 0
            if UserInputService:IsKeyDown(Enum.KeyCode.Space) then verticalSpeed = 1 end
            if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then verticalSpeed = -1 end
            
            -- Keep character upright and align their rotation with the camera horizontally
            local horizontalLook = Vector3.new(lookVector.X, 0, lookVector.Z)
            if horizontalLook.Magnitude > 0.1 then
                flyBodyGyro.CFrame = CFrame.new(Vector3.new(0, 0, 0), horizontalLook.Unit)
            end
            
            local finalVelocity = Vector3.new(0, 0, 0)
            if moveVector.Magnitude > 0 then
                -- Translate direction relative to camera looking vector
                local forwardDir = Camera.CFrame:VectorToWorldSpace(moveVector).Unit
                finalVelocity = forwardDir * flySpeed
            end
            
            -- Add vertical speed component
            finalVelocity = finalVelocity + (Vector3.new(0, 1, 0) * verticalSpeed * flySpeed)
            
            -- Apply velocity smoothly
            flyBodyVelocity.Velocity = finalVelocity
        else
            stopFly()
        end
    end)
end

local function toggleFly(state)
    flyEnabled = state
    if flyEnabled then
        startFly()
    else
        stopFly()
    end
end

-- Re-setup on death/spawn
LocalPlayer.CharacterAdded:Connect(function(char)
    applyHumanoidSettings(char)
    if flyEnabled then
        -- Wait for character components to load before starting fly
        task.spawn(function()
            startFly()
        end)
    end
end)

if LocalPlayer.Character then
    applyHumanoidSettings(LocalPlayer.Character)
end

-- Inf Jump
UserInputService.JumpRequest:Connect(function()
    if infJumpEnabled and LocalPlayer.Character then
        local humanoid = LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
        end
    end
end)

-- Noclip Stepped Connection
RunService.Stepped:Connect(function()
    if noclipEnabled and LocalPlayer.Character then
        for _, part in ipairs(LocalPlayer.Character:GetDescendants()) do
            if part:IsA("BasePart") and part.CanCollide then
                part.CanCollide = false
            end
        end
    end
end)

-- ESP Highlight tables
local espHighlights = {}

local function addESP(player)
    if player == LocalPlayer then return end

    local function onCharacterAdded(char)
        if not espEnabled then return end
        if espHighlights[player] then
            pcall(function() espHighlights[player]:Destroy() end)
        end

        local highlight = Instance.new("Highlight")
        highlight.Name = "ESPHighlight"
        highlight.Adornee = char
        highlight.FillColor = Color3.fromRGB(90, 80, 220) -- Indigo Accent
        highlight.FillTransparency = 0.4
        highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
        highlight.OutlineTransparency = 0.1
        highlight.Parent = char

        espHighlights[player] = highlight
    end

    player.CharacterAdded:Connect(onCharacterAdded)
    if player.Character then
        onCharacterAdded(player.Character)
    end
end

local function removeESP(player)
    if espHighlights[player] then
        pcall(function() espHighlights[player]:Destroy() end)
        espHighlights[player] = nil
    end
end

local function toggleESP(state)
    espEnabled = state
    if espEnabled then
        for _, p in ipairs(Players:GetPlayers()) do
            addESP(p)
        end
    else
        for _, p in ipairs(Players:GetPlayers()) do
            removeESP(p)
        end
    end
end

Players.PlayerAdded:Connect(addESP)
Players.PlayerRemoving:Connect(removeESP)

-- Fullbright
local function toggleFullbright(state)
    fullbrightEnabled = state
    if fullbrightEnabled then
        Lighting.Ambient = Color3.fromRGB(255, 255, 255)
        Lighting.OutdoorAmbient = Color3.fromRGB(255, 255, 255)
        Lighting.Brightness = 3
        Lighting.ClockTime = 14
    else
        Lighting.Ambient = originalAmbient
        Lighting.OutdoorAmbient = originalOutdoorAmbient
        Lighting.Brightness = originalBrightness
        Lighting.ClockTime = originalClockTime
    end
end

-- Teleport to Random Player
local function teleportToRandom()
    local otherPlayers = {}
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
            table.insert(otherPlayers, p)
        end
    end
    if #otherPlayers > 0 then
        local randomPlayer = otherPlayers[math.random(1, #otherPlayers)]
        local hrp = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
        local targetHrp = randomPlayer.Character:FindFirstChild("HumanoidRootPart")
        if hrp and targetHrp then
            hrp.CFrame = targetHrp.CFrame * CFrame.new(0, 0, 3)
        end
    end
end

-- Rejoin
local function rejoinServer()
    TeleportService:Teleport(game.PlaceId, LocalPlayer)
end

-- Respawn
local function respawnPlayer()
    if LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid") then
        LocalPlayer.Character:FindFirstChildOfClass("Humanoid").Health = 0
    end
end

--------------------------------------------------------------------------------
-- POPULATE PAGES WITH CONTROLS
--------------------------------------------------------------------------------

-- Page 1: Self
addSectionHeader(selfPage, "Movement Hacks")

addTextInput(selfPage, "WalkSpeed", customSpeed, function(val)
    local n = tonumber(val)
    if n then
        customSpeed = n
        if LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid") then
            LocalPlayer.Character:FindFirstChildOfClass("Humanoid").WalkSpeed = n
        end
    end
end)

addTextInput(selfPage, "JumpPower", customJump, function(val)
    local n = tonumber(val)
    if n then
        customJump = n
        if LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid") then
            local hum = LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
            hum.UseJumpPower = true
            hum.JumpPower = n
        end
    end
end)

addToggle(selfPage, "Infinite Jump", infJumpEnabled, function(state)
    infJumpEnabled = state
end)

addToggle(selfPage, "Noclip", noclipEnabled, function(state)
    noclipEnabled = state
end)

addToggle(selfPage, "Fly Mode", flyEnabled, function(state)
    toggleFly(state)
end)

-- Page 2: Visuals
addSectionHeader(visualsPage, "Render Hacks")

addToggle(visualsPage, "ESP (Player Highlight)", espEnabled, function(state)
    toggleESP(state)
end)

addToggle(visualsPage, "Fullbright", fullbrightEnabled, function(state)
    toggleFullbright(state)
end)

-- Page 3: Utility
addSectionHeader(utilityPage, "Quick Actions")

addButton(utilityPage, "Teleport to Random Player", function()
    teleportToRandom()
end)

addButton(utilityPage, "Respawn Character", function()
    respawnPlayer()
end)

addButton(utilityPage, "Rejoin Server", function()
    rejoinServer()
end)

addButton(utilityPage, "discord 서버", function(btn)
    local discordLink = "https://discord.gg/Zh4Q2pt8R"
    local copied = false
    pcall(function()
        if setclipboard then
            setclipboard(discordLink)
            copied = true
        elseif toclipboard then
            toclipboard(discordLink)
            copied = true
        end
    end)
    
    if copied then
        btn.Text = "클립보드 복사 완료!"
        task.wait(2)
        btn.Text = "discord 서버"
    else
        btn.Text = "복사 실패 (콘솔 출력됨)"
        print("Discord Link: " .. discordLink)
        task.wait(2)
        btn.Text = "discord 서버"
    end
end)

--------------------------------------------------------------------------------
-- TOGGLE & DRAG LISTENERS
--------------------------------------------------------------------------------

-- Smooth GUI Dragging logic
local dragging, dragInput, dragStart, startPos

local function updateDrag(input)
    local delta = input.Position - dragStart
    local targetPos = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    TweenService:Create(MainFrame, TweenInfo.new(0.12, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {Position = targetPos}):Play()
end

TitleBar.InputBegan:Connect(function(input)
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

TitleBar.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
        dragInput = input
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        updateDrag(input)
    end
end)

-- Smooth Toggle Animation
local isOpen = true
local isTweening = false

local function toggleUI()
    if isTweening then return end
    isTweening = true
    
    if isOpen then
        local tween = TweenService:Create(MainFrame, TweenInfo.new(0.25, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
            Size = UDim2.new(0, 0, 0, 0),
            Position = UDim2.new(0.5, 0, 0.5, 0),
            BackgroundTransparency = 1
        })
        tween:Play()
        tween.Completed:Connect(function()
            MainFrame.Visible = false
            isOpen = false
            isTweening = false
        end)
    else
        MainFrame.Visible = true
        local tween = TweenService:Create(MainFrame, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
            Size = UDim2.new(0, 530, 0, 365),
            Position = UDim2.new(0.5, -265, 0.5, -182),
            BackgroundTransparency = 0.25
        })
        tween:Play()
        tween.Completed:Connect(function()
            isOpen = true
            isTweening = false
        end)
    end
end

UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if not gameProcessed and input.KeyCode == Enum.KeyCode.RightShift then
        toggleUI()
    end
end)
