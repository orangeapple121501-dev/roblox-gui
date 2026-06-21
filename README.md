# roblox-gui
很有科技感

代码：

-- ==============================================================================
-- 极致科技感系统面板 GUI (千亿级发布会质感 / 全息漂浮 / 动态流光)
-- ==============================================================================

local CoreGui = game:GetService("CoreGui")
local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local Player = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- 清理旧的 GUI
local guiName = "Aegis_System_Interface"
if CoreGui:FindFirstChild(guiName) then CoreGui[guiName]:Destroy() end
if workspace:FindFirstChild("Aegis_Holo_Part") then workspace.Aegis_Holo_Part:Destroy() end

-- ==========================================
-- 1. 创建主界面 (高级磨砂玻璃与流光质感)
-- ==========================================
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = guiName
ScreenGui.ResetOnSpawn = false
ScreenGui.IgnoreGuiInset = true
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
pcall(function() ScreenGui.Parent = CoreGui end)
if not ScreenGui.Parent then ScreenGui.Parent = Player:WaitForChild("PlayerGui") end

local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 600, 0, 380)
MainFrame.Position = UDim2.new(0.5, -300, 0.5, -190)
MainFrame.BackgroundColor3 = Color3.fromRGB(5, 7, 12) -- 极深邃的星空黑
MainFrame.BorderSizePixel = 0
MainFrame.Parent = ScreenGui
MainFrame.ClipsDescendants = true
MainFrame.Visible = false

local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0, 10)
MainCorner.Parent = MainFrame

-- 背景流光渐变
local MainGradient = Instance.new("UIGradient")
MainGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(8, 12, 20)),
    ColorSequenceKeypoint.new(0.5, Color3.fromRGB(15, 20, 35)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(8, 12, 20))
})
MainGradient.Rotation = 45
MainGradient.Parent = MainFrame

-- 呼吸光环描边
local MainStroke = Instance.new("UIStroke")
MainStroke.Color = Color3.fromRGB(0, 200, 255)
MainStroke.Thickness = 1.5
MainStroke.Transparency = 0.2
MainStroke.Parent = MainFrame

-- 动态扫描线 (Scanline)
local Scanline = Instance.new("Frame")
Scanline.Size = UDim2.new(1, 0, 0, 2)
Scanline.BackgroundColor3 = Color3.fromRGB(0, 255, 255)
Scanline.BackgroundTransparency = 0.8
Scanline.BorderSizePixel = 0
Scanline.Parent = MainFrame

-- ==========================================
-- 2. 假加载界面 (发布会级别加载动效)
-- ==========================================
local LoadingFrame = Instance.new("Frame")
LoadingFrame.Size = UDim2.new(0, 450, 0, 180)
LoadingFrame.Position = UDim2.new(0.5, -225, 0.5, -90)
LoadingFrame.BackgroundColor3 = Color3.fromRGB(5, 7, 10)
LoadingFrame.Parent = ScreenGui

Instance.new("UICorner", LoadingFrame).CornerRadius = UDim.new(0, 8)
local LoadStroke = Instance.new("UIStroke", LoadingFrame)
LoadStroke.Color = Color3.fromRGB(0, 150, 255)
LoadStroke.Thickness = 1

local LoadTitle = Instance.new("TextLabel")
LoadTitle.Size = UDim2.new(1, 0, 0, 40)
LoadTitle.Position = UDim2.new(0, 0, 0.1, 0)
LoadTitle.BackgroundTransparency = 1
LoadTitle.Text = "N E X U S   O S   //   v2.0"
LoadTitle.Font = Enum.Font.GothamMedium
LoadTitle.TextColor3 = Color3.fromRGB(200, 220, 255)
LoadTitle.TextSize = 18
LoadTitle.Parent = LoadingFrame

local LoadText = Instance.new("TextLabel")
LoadText.Size = UDim2.new(1, 0, 0, 30)
LoadText.Position = UDim2.new(0, 0, 0.35, 0)
LoadText.BackgroundTransparency = 1
LoadText.Text = "ESTABLISHING NEURAL LINK..."
LoadText.Font = Enum.Font.Code
LoadText.TextColor3 = Color3.fromRGB(0, 255, 255)
LoadText.TextSize = 14
LoadText.Parent = LoadingFrame

local PctText = Instance.new("TextLabel")
PctText.Size = UDim2.new(1, 0, 0, 30)
PctText.Position = UDim2.new(0, 0, 0.55, 0)
PctText.BackgroundTransparency = 1
PctText.Text = "0%"
PctText.Font = Enum.Font.GothamBold
PctText.TextColor3 = Color3.fromRGB(255, 255, 255)
PctText.TextSize = 24
PctText.Parent = LoadingFrame

local ProgressBarBG = Instance.new("Frame")
ProgressBarBG.Size = UDim2.new(0.8, 0, 0, 4)
ProgressBarBG.Position = UDim2.new(0.1, 0, 0.8, 0)
ProgressBarBG.BackgroundColor3 = Color3.fromRGB(15, 20, 30)
ProgressBarBG.BorderSizePixel = 0
ProgressBarBG.Parent = LoadingFrame
Instance.new("UICorner", ProgressBarBG).CornerRadius = UDim.new(1, 0)

local ProgressBar = Instance.new("Frame")
ProgressBar.Size = UDim2.new(0, 0, 1, 0)
ProgressBar.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
ProgressBar.BorderSizePixel = 0
ProgressBar.Parent = ProgressBarBG
Instance.new("UICorner", ProgressBar).CornerRadius = UDim.new(1, 0)

local ProgGradient = Instance.new("UIGradient")
ProgGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(0, 100, 255)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(0, 255, 255))
})
ProgGradient.Parent = ProgressBar

-- ==========================================
-- 3. 内部结构 (极简排版, 遥测数据)
-- ==========================================
local Sidebar = Instance.new("Frame")
Sidebar.Size = UDim2.new(0, 140, 1, 0)
Sidebar.BackgroundColor3 = Color3.fromRGB(8, 10, 15)
Sidebar.BackgroundTransparency = 0.5
Sidebar.BorderSizePixel = 0
Sidebar.Parent = MainFrame

local ContentArea = Instance.new("Frame")
ContentArea.Size = UDim2.new(1, -140, 1, -50)
ContentArea.Position = UDim2.new(0, 140, 0, 50)
ContentArea.BackgroundTransparency = 1
ContentArea.Parent = MainFrame

local Topbar = Instance.new("Frame")
Topbar.Size = UDim2.new(1, -140, 0, 50)
Topbar.Position = UDim2.new(0, 140, 0, 0)
Topbar.BackgroundTransparency = 1
Topbar.Parent = MainFrame

-- 高级 FPS 遥测显示
local FpsLabel = Instance.new("TextLabel")
FpsLabel.Size = UDim2.new(0, 150, 1, 0)
FpsLabel.Position = UDim2.new(0, 20, 0, 0)
FpsLabel.BackgroundTransparency = 1
FpsLabel.Text = "TELEMETRY // 60 HZ"
FpsLabel.Font = Enum.Font.GothamMedium
FpsLabel.TextColor3 = Color3.fromRGB(0, 255, 255)
FpsLabel.TextSize = 12
FpsLabel.TextXAlignment = Enum.TextXAlignment.Left
FpsLabel.Parent = Topbar

local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 40, 0, 40)
CloseBtn.Position = UDim2.new(1, -50, 0, 5)
CloseBtn.BackgroundTransparency = 1
CloseBtn.Text = "✖"
CloseBtn.Font = Enum.Font.Gotham
CloseBtn.TextColor3 = Color3.fromRGB(150, 160, 180)
CloseBtn.TextSize = 16
CloseBtn.Parent = Topbar

CloseBtn.MouseEnter:Connect(function() TweenService:Create(CloseBtn, TweenInfo.new(0.2), {TextColor3 = Color3.fromRGB(255, 50, 50)}):Play() end)
CloseBtn.MouseLeave:Connect(function() TweenService:Create(CloseBtn, TweenInfo.new(0.2), {TextColor3 = Color3.fromRGB(150, 160, 180)}):Play() end)

-- 生成 6 个功能节点
local pages = {}
local buttons = {}

for i = 1, 6 do
    -- 页面设计
    local page = Instance.new("Frame")
    page.Size = UDim2.new(1, -40, 1, -40)
    page.Position = UDim2.new(0, 20, 0, 20)
    page.BackgroundTransparency = 1
    page.Visible = (i == 1)
    page.Parent = ContentArea
    pages[i] = page

    local decTitle = Instance.new("TextLabel")
    decTitle.Size = UDim2.new(1, 0, 0, 30)
    decTitle.BackgroundTransparency = 1
    decTitle.Text = string.format("MODULE // %02d", i)
    decTitle.Font = Enum.Font.GothamBold
    decTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
    decTitle.TextSize = 18
    decTitle.TextXAlignment = Enum.TextXAlignment.Left
    decTitle.Parent = page

    local decDesc = Instance.new("TextLabel")
    decDesc.Size = UDim2.new(1, 0, 0, 20)
    decDesc.Position = UDim2.new(0, 0, 0, 35)
    decDesc.BackgroundTransparency = 1
    decDesc.Text = "Awaiting synaptic input... ready for override."
    decDesc.Font = Enum.Font.Gotham
    decDesc.TextColor3 = Color3.fromRGB(100, 120, 150)
    decDesc.TextSize = 12
    decDesc.TextXAlignment = Enum.TextXAlignment.Left
    decDesc.Parent = page

    -- 侧边栏按钮设计
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 0, 45)
    btn.Position = UDim2.new(0, 0, 0, (i-1)*50 + 20)
    btn.BackgroundTransparency = (i == 1) and 0.8 or 1
    btn.BackgroundColor3 = Color3.fromRGB(0, 150, 255)
    btn.Text = "   NODE_0" .. i
    btn.Font = Enum.Font.GothamMedium
    btn.TextColor3 = (i == 1) and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(100, 120, 140)
    btn.TextSize = 12
    btn.TextXAlignment = Enum.TextXAlignment.Left
    btn.BorderSizePixel = 0
    btn.Parent = Sidebar
    buttons[i] = btn

    -- 按钮点击切换逻辑 (加入平滑过渡动效)
    btn.MouseButton1Click:Connect(function()
        for j = 1, 6 do
            local isSelected = (j == i)
            pages[j].Visible = isSelected
            
            if isSelected then
                -- 页面进入动效
                pages[j].Position = UDim2.new(0, 20, 0, 30)
                pages[j].GroupTransparency = 1
                TweenService:Create(pages[j], TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = UDim2.new(0, 20, 0, 20), GroupTransparency = 0}):Play()
            end

            TweenService:Create(buttons[j], TweenInfo.new(0.3), {
                BackgroundTransparency = isSelected and 0.8 or 1,
                TextColor3 = isSelected and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(100, 120, 140)
            }):Play()
        end
    end)
end

-- ==========================================
-- 4. 极致平滑的拖拽逻辑 (Spring-like dampening)
-- ==========================================
local dragging, dragStart, startPos
MainFrame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = MainFrame.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then dragging = false end
        end)
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        local delta = input.Position - dragStart
        -- 使用 Tween 实现阻尼拖拽感
        TweenService:Create(MainFrame, TweenInfo.new(0.1, Enum.EasingStyle.Sine), {
            Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        }):Play()
    end
end)

-- ==========================================
-- 5. 左侧脑机全息投影 (高级空间 UI)
-- ==========================================
local isHologramActive = false

local HoloPart = Instance.new("Part")
HoloPart.Name = "Aegis_Holo_Part"
HoloPart.Size = Vector3.new(3.5, 2.2, 0.05)
HoloPart.Transparency = 1
HoloPart.CanCollide = false
HoloPart.Anchored = true
HoloPart.Parent = workspace

local SurfaceGui = Instance.new("SurfaceGui")
SurfaceGui.Face = Enum.NormalId.Back
SurfaceGui.AlwaysOnTop = true
SurfaceGui.LightInfluence = 0
SurfaceGui.PixelsPerStud = 100
SurfaceGui.Parent = HoloPart

-- 全息屏幕背景
local HoloFrame = Instance.new("Frame")
HoloFrame.Size = UDim2.new(1, 0, 1, 0)
HoloFrame.BackgroundColor3 = Color3.fromRGB(2, 4, 8)
HoloFrame.BackgroundTransparency = 0.4
HoloFrame.ClipsDescendants = true
HoloFrame.Parent = SurfaceGui

local HoloCorner = Instance.new("UICorner")
HoloCorner.CornerRadius = UDim.new(0, 15)
HoloCorner.Parent = HoloFrame

local HoloStroke = Instance.new("UIStroke")
HoloStroke.Color = Color3.fromRGB(0, 200, 255)
HoloStroke.Thickness = 2
HoloStroke.Transparency = 0.3
HoloStroke.Parent = HoloFrame

local HoloGradient = Instance.new("UIGradient")
HoloGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(0, 255, 255)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(0, 100, 255))
})
HoloGradient.Parent = HoloStroke

local HoloStatus = Instance.new("TextLabel")
HoloStatus.Size = UDim2.new(1, -40, 0, 40)
HoloStatus.Position = UDim2.new(0, 20, 0, 20)
HoloStatus.BackgroundTransparency = 1
HoloStatus.Text = "BCI LINK ACTIVE"
HoloStatus.Font = Enum.Font.GothamBold
HoloStatus.TextColor3 = Color3.fromRGB(0, 255, 255)
HoloStatus.TextSize = 24
HoloStatus.TextXAlignment = Enum.TextXAlignment.Left
HoloStatus.Parent = HoloFrame

local HoloFps = Instance.new("TextLabel")
HoloFps.Size = UDim2.new(1, -40, 0, 30)
HoloFps.Position = UDim2.new(0, 20, 0.5, -15)
HoloFps.BackgroundTransparency = 1
HoloFps.Text = "SYNC: -- HZ"
HoloFps.Font = Enum.Font.Code
HoloFps.TextColor3 = Color3.fromRGB(255, 255, 255)
HoloFps.TextSize = 40
HoloFps.TextXAlignment = Enum.TextXAlignment.Left
HoloFps.Parent = HoloFrame

local HoloHint = Instance.new("TextLabel")
HoloHint.Size = UDim2.new(1, -40, 0, 20)
HoloHint.Position = UDim2.new(0, 20, 1, -40)
HoloHint.BackgroundTransparency = 1
HoloHint.Text = "[ TAP TO RESTORE UI ]"
HoloHint.Font = Enum.Font.Gotham
HoloHint.TextColor3 = Color3.fromRGB(150, 150, 150)
HoloHint.TextSize = 14
HoloHint.TextXAlignment = Enum.TextXAlignment.Left
HoloHint.Parent = HoloFrame

local HoloButton = Instance.new("TextButton")
HoloButton.Size = UDim2.new(1, 0, 1, 0)
HoloButton.BackgroundTransparency = 1
HoloButton.Text = ""
HoloButton.Parent = HoloFrame

-- UI 开启与闭合逻辑
CloseBtn.MouseButton1Click:Connect(function()
    TweenService:Create(MainFrame, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.In), {Size = UDim2.new(0, 0, 0, 5), BackgroundTransparency = 1}):Play()
    task.wait(0.3)
    MainFrame.Visible = false
    isHologramActive = true
end)

HoloButton.MouseButton1Click:Connect(function()
    isHologramActive = false
    HoloPart.CFrame = CFrame.new(0, 10000, 0)
    MainFrame.Visible = true
    TweenService:Create(MainFrame, TweenInfo.new(0.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Size = UDim2.new(0, 600, 0, 380), BackgroundTransparency = 0}):Play()
end)

-- ==========================================
-- 6. 核心视觉渲染循环 (动态光效与跟踪)
-- ==========================================
local lastHoloCFrame = Camera.CFrame
local scanlineY = 0

RunService.RenderStepped:Connect(function(deltaTime)
    local t = tick()
    
    -- 1. 扫描线动画
    if MainFrame.Visible then
        scanlineY = (scanlineY + deltaTime * 100) % MainFrame.AbsoluteSize.Y
        Scanline.Position = UDim2.new(0, 0, 0, scanlineY)
        -- 呼吸主边框
        MainStroke.Transparency = 0.2 + math.sin(t * 2) * 0.2
    end

    -- 2. 遥测级 FPS 计算
    local fps = math.floor(1 / deltaTime)
    local fpsText = string.format("TELEMETRY // %03d HZ", fps)
    FpsLabel.Text = fpsText
    
    -- FPS 渐变颜色逻辑
    local fpsColor
    if fps >= 55 then fpsColor = Color3.fromRGB(0, 255, 255)
    elseif fps >= 30 then fpsColor = Color3.fromRGB(255, 200, 0)
    else fpsColor = Color3.fromRGB(255, 50, 50) end
    
    FpsLabel.TextColor3 = fpsColor

    -- 3. 全息面板高级姿态解算
    if isHologramActive then
        HoloFps.Text = string.format("SYNC: %03d HZ", fps)
        HoloFps.TextColor3 = fpsColor
        HoloStroke.Color = fpsColor
        
        -- 加入 XYZ 三轴呼吸式微动与倾斜，模拟真实空间投影
        local bobY = math.sin(t * 1.2) * 0.1
        local bobX = math.cos(t * 0.8) * 0.05
        local tiltZ = math.sin(t * 0.5) * 0.02
        local tiltY = math.cos(t * 0.7) * 0.03
        
        -- 始终定位在玩家左方视野
        local targetCFrame = Camera.CFrame 
            * CFrame.new(-3.5 + bobX, 0.5 + bobY, -5) 
            * CFrame.Angles(0, tiltY + 0.2, tiltZ)
        
        -- 使用 Lerp 制造脑机接口视角的延迟跟随感
        lastHoloCFrame = lastHoloCFrame:Lerp(targetCFrame, 0.08)
        HoloPart.CFrame = lastHoloCFrame
        
        -- 全息面板呼吸光效
        HoloStroke.Transparency = 0.1 + math.abs(math.sin(t * 3)) * 0.4
    else
        HoloPart.CFrame = CFrame.new(0, 10000, 0)
    end
end)

-- ==========================================
-- 7. 启动矩阵 (假加载 -> 炫酷展开)
-- ==========================================
local function BootSequence()
    -- 数字跳动与进度条
    local loadTime = 3
    local loadTween = TweenService:Create(ProgressBar, TweenInfo.new(loadTime, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Size = UDim2.new(1, 0, 1, 0)})
    loadTween:Play()
    
    task.spawn(function()
        local startTick = tick()
        while tick() - startTick < loadTime do
            local percent = math.clamp((tick() - startTick) / loadTime, 0, 1)
            PctText.Text = math.floor(percent * 100) .. "%"
            
            -- 文字随机闪烁模拟解码
            if math.random() > 0.8 then
                LoadText.Text = "DECRYPTING KERNEL..."
            else
                LoadText.Text = "ESTABLISHING NEURAL LINK..."
            end
            task.wait(0.05)
        end
        PctText.Text = "100%"
        LoadText.Text = "ACCESS GRANTED"
        LoadText.TextColor3 = Color3.fromRGB(0, 255, 100)
    end)

    loadTween.Completed:Wait()
    task.wait(0.3)
    
    -- 丝滑退场
    local fadeOutInfo = TweenInfo.new(0.4, Enum.EasingStyle.Sine)
    TweenService:Create(LoadingFrame, fadeOutInfo, {BackgroundTransparency = 1}):Play()
    TweenService:Create(LoadStroke, fadeOutInfo, {Transparency = 1}):Play()
    for _, obj in pairs(LoadingFrame:GetDescendants()) do
        if obj:IsA("TextLabel") then
            TweenService:Create(obj, fadeOutInfo, {TextTransparency = 1}):Play()
        elseif obj:IsA("Frame") then
            TweenService:Create(obj, fadeOutInfo, {BackgroundTransparency = 1}):Play()
        end
    end
    
    task.wait(0.4)
    LoadingFrame:Destroy()
    
    -- 主界面科技感展开 (线变面)
    MainFrame.Size = UDim2.new(0, 10, 0, 2)
    MainFrame.Visible = true
    
    local expandX = TweenService:Create(MainFrame, TweenInfo.new(0.3, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {Size = UDim2.new(0, 600, 0, 2)})
    expandX:Play()
    expandX.Completed:Wait()
    
    local expandY = TweenService:Create(MainFrame, TweenInfo.new(0.5, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Size = UDim2.new(0, 600, 0, 380)})
    expandY:Play()
end

BootSequence()

