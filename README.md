--[[
=========================================================================================
    ██╗   ██╗██╗    ██╗  ██╗████████╗████████╗██████╗ 
    ██║   ██║██║    ██║  ██║██╔═════╝██╔═════╝██╔══██╗
    ██║   ██║██║    ███████║██████╗  ██████╗  ██████╔╝
    ╚██╗ ██╔╝██║    ██╔══██║██╔═══╝  ██╔═══╝  ██╔═══╝ 
     ╚████╔╝ ██║    ██║  ██║████████╗████████╗██║     
      ╚═══╝  ╚═╝    ╚═╝  ╚═╝╚═══════╝╚═══════╝╚═╝     

    PROJECT: VI HOEP - TACTICAL CIRCULAR RADAR (P-KEY & SCREEN FIX)
    STYLE: Double-Border Radar with Keyboard Binding & Smart Positioning
=========================================================================================
]]

local Workspace = game:GetService("Workspace")
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local CoreGui = game:GetService("CoreGui")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer
local Camera = Workspace.CurrentCamera
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

-----------------------------------------------------------------------------------------
-- [1] CONFIGURATION DICTIONARY
-----------------------------------------------------------------------------------------
local RADAR_CONFIG = {
    Map = {
        Size = 230,
        MaxRadius = 260, 
        Transparency = 0.25,
        BackgroundColor = Color3.fromRGB(10, 12, 15),
        PositionOffset = UDim2.new(1, -260, 1, -260), -- أسفل يمين الشاشة
    },
    Border = {
        OuterThickness = 5,
        InnerThickness = 2,
    },
    Compass = {
        PrimaryColor = Color3.fromRGB(240, 240, 240),
        SecondaryColor = Color3.fromRGB(150, 150, 150),
        NorthColor = Color3.fromRGB(255, 50, 50),
        Font = Enum.Font.GothamBlack,
        FontSize = 13
    }
}

local COLOR_THEMES = {
    {Name = "أزرق", Color = Color3.fromRGB(0, 210, 255)},
    {Name = "أحمر", Color = Color3.fromRGB(255, 50, 50)},
    {Name = "أخضر", Color = Color3.fromRGB(50, 255, 100)},
    {Name = "بنفسجي", Color = Color3.fromRGB(180, 50, 255)},
    {Name = "رينبو", Color = "Rainbow"}
}
local currentThemeIndex = 1
local isRainbowMode = false
local currentThemeColor = COLOR_THEMES[1].Color

-----------------------------------------------------------------------------------------
-- [2] CLEAN UP PREVIOUS GUI
-----------------------------------------------------------------------------------------
local GUI_NAME = "VI_HOEP_TACTICAL_RADAR"
if PlayerGui:FindFirstChild(GUI_NAME) then PlayerGui:FindFirstChild(GUI_NAME):Destroy() end
if CoreGui:FindFirstChild(GUI_NAME) then CoreGui:FindFirstChild(GUI_NAME):Destroy() end

local MainGui = Instance.new("ScreenGui")
MainGui.Name = GUI_NAME
MainGui.ResetOnSpawn = false
MainGui.IgnoreGuiInset = true
MainGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

local coreSuccess, _ = pcall(function() MainGui.Parent = CoreGui end)
if not coreSuccess then MainGui.Parent = PlayerGui end

-----------------------------------------------------------------------------------------
-- [3] UI CONSTRUCTION
-----------------------------------------------------------------------------------------
-- خريطة الرادار الدائرية الرئيسية
local MapContainer = Instance.new("Frame")
MapContainer.Name = "MapContainer"
MapContainer.Size = UDim2.new(0, RADAR_CONFIG.Map.Size, 0, RADAR_CONFIG.Map.Size)
MapContainer.Position = RADAR_CONFIG.Map.PositionOffset
MapContainer.BackgroundColor3 = RADAR_CONFIG.Map.BackgroundColor
MapContainer.BackgroundTransparency = RADAR_CONFIG.Map.Transparency
MapContainer.BorderSizePixel = 0
MapContainer.ZIndex = 5
MapContainer.Parent = MainGui

local MapCorner = Instance.new("UICorner")
MapCorner.CornerRadius = UDim.new(1, 0)
MapCorner.Parent = MapContainer

-- الإطار الخارجي المتدرج
local OuterStroke = Instance.new("UIStroke")
OuterStroke.Thickness = RADAR_CONFIG.Border.OuterThickness
OuterStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
OuterStroke.Parent = MapContainer

local OuterGradient = Instance.new("UIGradient")
OuterGradient.Rotation = 45
OuterGradient.Parent = OuterStroke

-- الحاوية الداخلية (لقص الزوائد)
local MapClip = Instance.new("Frame")
MapClip.Name = "MapClip"
MapClip.Size = UDim2.new(1, -4, 1, -4)
MapClip.Position = UDim2.new(0, 2, 0, 2)
MapClip.BackgroundTransparency = 1
MapClip.ClipsDescendants = true
MapClip.ZIndex = 6
MapClip.Parent = MapContainer

local ClipCorner = Instance.new("UICorner")
ClipCorner.CornerRadius = UDim.new(1, 0)
ClipCorner.Parent = MapClip

local InnerStroke = Instance.new("UIStroke")
InnerStroke.Thickness = RADAR_CONFIG.Border.InnerThickness
InnerStroke.Transparency = 0.4
InnerStroke.Parent = MapClip

local coloredElements = {
    Backgrounds = {},
    Strokes = {InnerStroke},
    Texts = {}
}

-- الدوائر التكتيكية المزدوجة المتداخلة
for i = 1, 3 do
    local RadarRing = Instance.new("Frame")
    RadarRing.Name = "RadarRing_" .. i
    local scale = i * 0.25
    RadarRing.Size = UDim2.new(scale, 0, scale, 0)
    RadarRing.Position = UDim2.new(0.5, 0, 0.5, 0)
    RadarRing.AnchorPoint = Vector2.new(0.5, 0.5)
    RadarRing.BackgroundTransparency = 1
    RadarRing.ZIndex = 7
    RadarRing.Parent = MapClip

    local RingStroke = Instance.new("UIStroke")
    RingStroke.Thickness = 1
    RingStroke.Transparency = 0.75
    RingStroke.Parent = RadarRing

    local RingCorner = Instance.new("UICorner")
    RingCorner.CornerRadius = UDim.new(1, 0)
    RingCorner.Parent = RadarRing
    
    table.insert(coloredElements.Strokes, RingStroke)
end

-- خطوط التقاطع المتقاطعة
local VerticalLine = Instance.new("Frame")
VerticalLine.Size = UDim2.new(0, 1, 1, 0)
VerticalLine.Position = UDim2.new(0.5, 0, 0, 0)
VerticalLine.BackgroundTransparency = 0.8
VerticalLine.BorderSizePixel = 0
VerticalLine.ZIndex = 7
VerticalLine.Parent = MapClip
table.insert(coloredElements.Backgrounds, VerticalLine)

local HorizontalLine = Instance.new("Frame")
HorizontalLine.Size = UDim2.new(1, 0, 0, 1)
HorizontalLine.Position = UDim2.new(0, 0, 0.5, 0)
HorizontalLine.BackgroundTransparency = 0.8
HorizontalLine.BorderSizePixel = 0
HorizontalLine.ZIndex = 7
HorizontalLine.Parent = MapClip
table.insert(coloredElements.Backgrounds, HorizontalLine)

-- سهم اللاعب الأبيض الحاد والثابت
local CenterPlayerFrame = Instance.new("Frame")
CenterPlayerFrame.Size = UDim2.new(0, 22, 0, 22)
CenterPlayerFrame.Position = UDim2.new(0.5, 0, 0.5, 0)
CenterPlayerFrame.AnchorPoint = Vector2.new(0.5, 0.5)
CenterPlayerFrame.BackgroundTransparency = 1
CenterPlayerFrame.ZIndex = 12
CenterPlayerFrame.Parent = MapContainer

local ArrowLabel = Instance.new("TextLabel")
ArrowLabel.Size = UDim2.new(1, 0, 1, 0)
ArrowLabel.BackgroundTransparency = 1
ArrowLabel.Text = "▲"
ArrowLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
ArrowLabel.TextSize = 16
ArrowLabel.Font = Enum.Font.GothamBlack
ArrowLabel.ZIndex = 12
ArrowLabel.Parent = CenterPlayerFrame

local ArrowShadow = Instance.new("UIStroke")
ArrowShadow.Thickness = 1.5
ArrowShadow.Color = Color3.fromRGB(0, 0, 0)
ArrowShadow.Parent = ArrowLabel

-- نظام الاتجاهات والبوصلة
local CompassContainer = Instance.new("Frame")
CompassContainer.Size = UDim2.new(1, 0, 1, 0)
CompassContainer.BackgroundTransparency = 1
CompassContainer.ZIndex = 8
CompassContainer.Parent = MapClip

local compassDirections = {
    { text = "N",  angle = 0 }, { text = "NE", angle = math.pi/4 },
    { text = "E",  angle = math.pi/2 }, { text = "SE", angle = 3*math.pi/4 },
    { text = "S",  angle = math.pi }, { text = "SW", angle = -3*math.pi/4 },
    { text = "W",  angle = -math.pi/2 }, { text = "NW", angle = -math.pi/4 }
}

local activeCompassLabels = {}

for _, dir in ipairs(compassDirections) do
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0, 22, 0, 22)
    label.AnchorPoint = Vector2.new(0.5, 0.5)
    label.BackgroundTransparency = 1
    label.Text = dir.text
    
    if dir.text == "N" then
        label.TextColor3 = RADAR_CONFIG.Compass.NorthColor
        label.Font = Enum.Font.GothamBlack
        label.TextSize = RADAR_CONFIG.Compass.FontSize + 2
    else
        local isSub = string.len(dir.text) == 2
        label.TextColor3 = isSub and RADAR_CONFIG.Compass.SecondaryColor or RADAR_CONFIG.Compass.PrimaryColor
        label.Font = RADAR_CONFIG.Compass.Font
        label.TextSize = isSub and (RADAR_CONFIG.Compass.FontSize - 2) or RADAR_CONFIG.Compass.FontSize
    end
    
    local TextStroke = Instance.new("UIStroke")
    TextStroke.Thickness = 1.5
    TextStroke.Color = Color3.fromRGB(0, 0, 0)
    TextStroke.Parent = label
    
    label.ZIndex = 9
    label.Parent = CompassContainer
    table.insert(activeCompassLabels, {guiElement = label, radialAngle = dir.angle})
end

-----------------------------------------------------------------------------------------
-- [4] FIXED SETTINGS MENU & BUTTON (SMART POSITIONING ON THE LEFT)
-----------------------------------------------------------------------------------------
-- زر الإعدادات التفاعلي 
local SettingsButton = Instance.new("TextButton")
SettingsButton.Name = "ProceduralSettingsButton"
SettingsButton.Size = UDim2.new(0, 32, 0, 32)
SettingsButton.Position = UDim2.new(1, 12, 1, -32) -- مكان ثابت بجانب الدائرة
SettingsButton.BackgroundColor3 = Color3.fromRGB(20, 24, 30)
SettingsButton.BackgroundTransparency = 0.1
SettingsButton.Text = "⚙"
SettingsButton.TextColor3 = Color3.fromRGB(255, 255, 255)
SettingsButton.Font = Enum.Font.GothamBold
SettingsButton.TextSize = 18
SettingsButton.AutoButtonColor = false
SettingsButton.ZIndex = 20
SettingsButton.Parent = MapContainer

local SettCorner = Instance.new("UICorner")
SettCorner.CornerRadius = UDim.new(1, 0)
SettCorner.Parent = SettingsButton

local SettStroke = Instance.new("UIStroke")
SettStroke.Thickness = 2
SettStroke.Parent = SettingsButton
table.insert(coloredElements.Strokes, SettStroke)

-- قائمة الإعدادات (تم وضعها مباشرة داخل الماين جيو وتم إزاحتها لليسار لضمان عدم التداخل)
local SettingsMenu = Instance.new("Frame")
SettingsMenu.Name = "SettingsMenu"
SettingsMenu.Size = UDim2.new(0, 170, 0, 220)
-- التموضع الذكي: شاشة العرض - مسافة الرادار - عرض القائمة - مسافة فارغة تفصل بينهما (تفتح لليسار كاملاً)
SettingsMenu.Position = UDim2.new(1, -450, 1, -250) 
SettingsMenu.BackgroundColor3 = Color3.fromRGB(12, 14, 18)
SettingsMenu.BackgroundTransparency = 0.1
SettingsMenu.Visible = false
SettingsMenu.ZIndex = 25
SettingsMenu.Parent = MainGui

local MenuCorner = Instance.new("UICorner")
MenuCorner.CornerRadius = UDim.new(0, 10)
MenuCorner.Parent = SettingsMenu

local MenuStroke = Instance.new("UIStroke")
MenuStroke.Thickness = 2
MenuStroke.Color = Color3.fromRGB(45, 50, 60)
MenuStroke.Parent = SettingsMenu

local MenuTitle = Instance.new("TextLabel")
MenuTitle.Size = UDim2.new(1, 0, 0, 35)
MenuTitle.BackgroundTransparency = 1
MenuTitle.Text = "إعدادات الرادار [P]"
MenuTitle.Font = Enum.Font.GothamBlack
MenuTitle.TextSize = 13
MenuTitle.ZIndex = 26
MenuTitle.Parent = SettingsMenu
table.insert(coloredElements.Texts, MenuTitle)

local MenuLayout = Instance.new("UIListLayout")
MenuLayout.Padding = UDim.new(0, 8)
MenuLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
MenuLayout.SortOrder = Enum.SortOrder.LayoutOrder
MenuLayout.Parent = SettingsMenu
MenuTitle.LayoutOrder = 1

-- بناء صفوف أزرار التحكم
local function BuildControlRow(order, titleText, onIncrease, onDecrease)
    local RowFrame = Instance.new("Frame")
    RowFrame.Size = UDim2.new(0.9, 0, 0, 32)
    RowFrame.BackgroundTransparency = 1
    RowFrame.LayoutOrder = order
    RowFrame.ZIndex = 26
    RowFrame.Parent = SettingsMenu

    local Label = Instance.new("TextLabel")
    Label.Size = UDim2.new(0.4, 0, 1, 0)
    Label.BackgroundTransparency = 1
    Label.Text = titleText
    Label.TextColor3 = Color3.fromRGB(200, 205, 210)
    Label.Font = Enum.Font.GothamBold
    Label.TextSize = 11
    Label.TextXAlignment = Enum.TextXAlignment.Left
    Label.ZIndex = 26
    Label.Parent = RowFrame

    local DecBtn = Instance.new("TextButton")
    DecBtn.Size = UDim2.new(0.25, 0, 0.85, 0)
    DecBtn.Position = UDim2.new(0.45, 0, 0.075, 0)
    DecBtn.BackgroundColor3 = Color3.fromRGB(30, 35, 45)
    DecBtn.Text = "-"
    DecBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    DecBtn.Font = Enum.Font.GothamBlack
    DecBtn.TextSize = 14
    DecBtn.ZIndex = 27
    DecBtn.Parent = RowFrame
    Instance.new("UICorner", DecBtn).CornerRadius = UDim.new(0, 5)

    local IncBtn = Instance.new("TextButton")
    IncBtn.Size = UDim2.new(0.25, 0, 0.85, 0)
    IncBtn.Position = UDim2.new(0.73, 0, 0.075, 0)
    IncBtn.BackgroundColor3 = Color3.fromRGB(30, 35, 45)
    IncBtn.Text = "+"
    IncBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    IncBtn.Font = Enum.Font.GothamBlack
    IncBtn.TextSize = 14
    IncBtn.ZIndex = 27
    IncBtn.Parent = RowFrame
    Instance.new("UICorner", IncBtn).CornerRadius = UDim.new(0, 5)

    DecBtn.MouseButton1Click:Connect(onDecrease)
    IncBtn.MouseButton1Click:Connect(onIncrease)
end

-- تفعيل التحكم بالحجم وتحديث إزاحة القائمة الذكية تلقائياً
BuildControlRow(2, "الحجم", 
    function()
        RADAR_CONFIG.Map.Size = math.clamp(RADAR_CONFIG.Map.Size + 20, 160, 400)
        TweenService:Create(MapContainer, TweenInfo.new(0.2), {
            Size = UDim2.new(0, RADAR_CONFIG.Map.Size, 0, RADAR_CONFIG.Map.Size),
            Position = UDim2.new(1, -RADAR_CONFIG.Map.Size - 30, 1, -RADAR_CONFIG.Map.Size - 30)
        }):Play()
        SettingsMenu.Position = UDim2.new(1, -RADAR_CONFIG.Map.Size - 220, 1, -250)
    end,
    function()
        RADAR_CONFIG.Map.Size = math.clamp(RADAR_CONFIG.Map.Size - 20, 160, 400)
        TweenService:Create(MapContainer, TweenInfo.new(0.2), {
            Size = UDim2.new(0, RADAR_CONFIG.Map.Size, 0, RADAR_CONFIG.Map.Size),
            Position = UDim2.new(1, -RADAR_CONFIG.Map.Size - 30, 1, -RADAR_CONFIG.Map.Size - 30)
        }):Play()
        SettingsMenu.Position = UDim2.new(1, -RADAR_CONFIG.Map.Size - 220, 1, -250)
    end
)

BuildControlRow(3, "الشفافية",
    function()
        RADAR_CONFIG.Map.Transparency = math.clamp(RADAR_CONFIG.Map.Transparency - 0.1, 0, 0.9)
        MapContainer.BackgroundTransparency = RADAR_CONFIG.Map.Transparency
    end,
    function()
        RADAR_CONFIG.Map.Transparency = math.clamp(RADAR_CONFIG.Map.Transparency + 0.1, 0, 0.9)
        MapContainer.BackgroundTransparency = RADAR_CONFIG.Map.Transparency
    end
)

-- صف الألوان التكتيكية والرينبو
local ColorContainer = Instance.new("Frame")
ColorContainer.Size = UDim2.new(0.9, 0, 0, 32)
ColorContainer.BackgroundTransparency = 1
ColorContainer.LayoutOrder = 4
ColorContainer.ZIndex = 26
ColorContainer.Parent = SettingsMenu

local ColorLabel = Instance.new("TextLabel")
ColorLabel.Size = UDim2.new(0.4, 0, 1, 0)
ColorLabel.BackgroundTransparency = 1
ColorLabel.Text = "النظام اللوني"
ColorLabel.TextColor3 = Color3.fromRGB(200, 205, 210)
ColorLabel.Font = Enum.Font.GothamBold
ColorLabel.TextSize = 11
ColorLabel.TextXAlignment = Enum.TextXAlignment.Left
ColorLabel.ZIndex = 26
ColorLabel.Parent = ColorContainer

local ColorChangeBtn = Instance.new("TextButton")
ColorChangeBtn.Size = UDim2.new(0.53, 0, 0.85, 0)
ColorChangeBtn.Position = UDim2.new(0.45, 0, 0.075, 0)
ColorChangeBtn.BackgroundColor3 = Color3.fromRGB(30, 35, 45)
ColorChangeBtn.Text = COLOR_THEMES[currentThemeIndex].Name
ColorChangeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
ColorChangeBtn.Font = Enum.Font.GothamBold
ColorChangeBtn.TextSize = 11
ColorChangeBtn.ZIndex = 27
ColorChangeBtn.Parent = ColorContainer
Instance.new("UICorner", ColorChangeBtn).CornerRadius = UDim.new(0, 5)

local function ApplyColorToUI(colorObj)
    for _, bg in ipairs(coloredElements.Backgrounds) do bg.BackgroundColor3 = colorObj end
    for _, stroke in ipairs(coloredElements.Strokes) do stroke.Color = colorObj end
    for _, txt in ipairs(coloredElements.Texts) do txt.TextColor3 = colorObj end
    
    OuterGradient.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.fromRGB(20, 25, 30)),
        ColorSequenceKeypoint.new(0.5, colorObj),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(10, 12, 15))
    })
end

ColorChangeBtn.MouseButton1Click:Connect(function()
    currentThemeIndex = currentThemeIndex + 1
    if currentThemeIndex > #COLOR_THEMES then currentThemeIndex = 1 end
    
    local selectedTheme = COLOR_THEMES[currentThemeIndex]
    ColorChangeBtn.Text = selectedTheme.Name
    
    if selectedTheme.Color == "Rainbow" then
        isRainbowMode = true
    else
        isRainbowMode = false
        currentThemeColor = selectedTheme.Color
        ApplyColorToUI(currentThemeColor)
    end
end)

-- زر الإغلاق النهائي
local KillContainer = Instance.new("Frame")
KillContainer.Size = UDim2.new(0.9, 0, 0, 35)
KillContainer.BackgroundTransparency = 1
KillContainer.LayoutOrder = 5
KillContainer.ZIndex = 26
KillContainer.Parent = SettingsMenu

local KillLabel = Instance.new("TextLabel")
KillLabel.Size = UDim2.new(0.6, 0, 1, 0)
KillLabel.BackgroundTransparency = 1
KillLabel.Text = "تعطيل الرادار"
KillLabel.TextColor3 = Color3.fromRGB(255, 75, 75)
KillLabel.Font = Enum.Font.GothamBold
KillLabel.TextSize = 11
KillLabel.TextXAlignment = Enum.TextXAlignment.Left
KillLabel.ZIndex = 26
KillLabel.Parent = KillContainer

local KillButtonAction = Instance.new("TextButton")
KillButtonAction.Size = UDim2.new(0.35, 0, 0.8, 0)
KillButtonAction.Position = UDim2.new(0.65, 0, 0.1, 0)
KillButtonAction.BackgroundColor3 = Color3.fromRGB(80, 20, 20)
KillButtonAction.Text = "❌"
KillButtonAction.TextColor3 = Color3.fromRGB(255, 255, 255)
KillButtonAction.Font = Enum.Font.GothamBold
KillButtonAction.TextSize = 10
KillButtonAction.ZIndex = 27
KillButtonAction.Parent = KillContainer
Instance.new("UICorner", KillButtonAction).CornerRadius = UDim.new(0, 5)

-- ربط حدث الماوس والنقر الفعلي للزر
SettingsButton.MouseButton1Click:Connect(function()
    SettingsMenu.Visible = not SettingsMenu.Visible
end)

SettingsButton.MouseEnter:Connect(function()
    if isRainbowMode then return end
    TweenService:Create(SettingsButton, TweenInfo.new(0.2), {BackgroundColor3 = currentThemeColor, TextColor3 = Color3.fromRGB(15,15,15)}):Play()
end)
SettingsButton.MouseLeave:Connect(function()
    TweenService:Create(SettingsButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(20, 24, 30), TextColor3 = Color3.fromRGB(255,255,255)}):Play()
end)

-----------------------------------------------------------------------------------------
-- [5] KEYBOARD BINDING MECHANISM (P KEY DETECTOR)
-----------------------------------------------------------------------------------------
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    -- نضمن أن اللاعب لا يكتب في الشات حالياً عند ضغط الزر
    if gameProcessed then return end 
    
    if input.KeyCode == Enum.KeyCode.P then
        SettingsMenu.Visible = not SettingsMenu.Visible
    end
end)

ApplyColorToUI(currentThemeColor)

-----------------------------------------------------------------------------------------
-- [6] RADAR TRACKING ENGINE
-----------------------------------------------------------------------------------------
local ActiveBlips = {}
local isScriptRunning = true

KillButtonAction.MouseButton1Click:Connect(function()
    isScriptRunning = false
    MainGui:Destroy()
end)

local function FetchCameraYaw()
    local lookVector = Camera.CFrame.LookVector
    return math.atan2(-lookVector.X, -lookVector.Z)
end

local function ConstructEnemyBlip(player)
    if player == LocalPlayer then return nil end
    local BlipFrame = Instance.new("Frame")
    BlipFrame.Size = UDim2.new(0, 9, 0, 9)
    BlipFrame.AnchorPoint = Vector2.new(0.5, 0.5)
    BlipFrame.BackgroundColor3 = Color3.fromRGB(255, 35, 35)
    BlipFrame.ZIndex = 10
    
    local BCorner = Instance.new("UICorner")
    BCorner.CornerRadius = UDim.new(1, 0)
    BCorner.Parent = BlipFrame
    
    local BStroke = Instance.new("UIStroke")
    BStroke.Thickness = 1.2
    BStroke.Color = Color3.fromRGB(0, 0, 0)
    BStroke.Parent = BlipFrame
    
    BlipFrame.Parent = MapClip
    return BlipFrame
end

for _, p in pairs(Players:GetPlayers()) do
    if p ~= LocalPlayer then ActiveBlips[p] = ConstructEnemyBlip(p) end
end

Players.PlayerAdded:Connect(function(p)
    if p ~= LocalPlayer then ActiveBlips[p] = ConstructEnemyBlip(p) end
end)

Players.PlayerRemoving:Connect(function(p)
    if ActiveBlips[p] then ActiveBlips[p]:Destroy(); ActiveBlips[p] = nil end
end)

RunService.RenderStepped:Connect(function()
    if not isScriptRunning then return end
    
    -- نظام ألوان الرينبو الديناميكي المتغير
    if isRainbowMode then
        local hue = tick() % 4 / 4
        local rainbowColor = Color3.fromHSV(hue, 1, 1)
        ApplyColorToUI(rainbowColor)
        SettingsButton.TextColor3 = rainbowColor
    elseif not SettingsMenu.Visible and SettingsButton.TextColor3 ~= Color3.fromRGB(255, 255, 255) then
        SettingsButton.TextColor3 = Color3.fromRGB(255, 255, 255)
    end
    
    local character = LocalPlayer.Character
    local rootPart = character and character:FindFirstChild("HumanoidRootPart")
    
    if not rootPart then return end
    
    local myPosition = rootPart.Position
    local cameraYaw = FetchCameraYaw()
    
    -- تحديث التفاف سهم اللاعب الأبيض المركزي
    local characterLook = rootPart.CFrame.LookVector
    local characterYaw = math.atan2(-characterLook.X, -characterLook.Z)
    CenterPlayerFrame.Rotation = math.deg(characterYaw - cameraYaw)

    local usableRadiusUI = (RADAR_CONFIG.Map.Size / 2) - 12
    
    -- تحديث مواقع البوصلة
    for _, compassData in ipairs(activeCompassLabels) do
        local label = compassData.guiElement
        local currentAngle = compassData.radialAngle + cameraYaw
        
        local x = 0.5 + (math.sin(currentAngle) * (usableRadiusUI / RADAR_CONFIG.Map.Size))
        local y = 0.5 - (math.cos(currentAngle) * (usableRadiusUI / RADAR_CONFIG.Map.Size))
        
        label.Position = UDim2.new(x, 0, y, 0)
    end

    -- تحديث نقاط الأعداء واللاعبين داخل الدائرة
    for player, blipElement in pairs(ActiveBlips) do
        local enemyChar = player.Character
        local enemyRoot = enemyChar and enemyChar:FindFirstChild("HumanoidRootPart")
        
        if enemyRoot and enemyChar:FindFirstChild("Humanoid") and enemyChar.Humanoid.Health > 0 then
            local enemyPos = enemyRoot.Position
            local vectorDifference = enemyPos - myPosition
            
            local horizontalDistance = math.sqrt(vectorDifference.X^2 + vectorDifference.Z^2)
            
            if horizontalDistance <= RADAR_CONFIG.Map.MaxRadius then
                blipElement.Visible = true
                
                local angleToEnemy = math.atan2(-vectorDifference.X, -vectorDifference.Z)
                local targetRelativeAngle = angleToEnemy - cameraYaw
                
                local currentDistanceRatio = horizontalDistance / RADAR_CONFIG.Map.MaxRadius
                local activeUiDistance = currentDistanceRatio * usableRadiusUI
                
                local uiX = 0.5 + (math.sin(targetRelativeAngle) * (activeUiDistance / RADAR_CONFIG.Map.Size))
                local uiY = 0.5 - (math.cos(targetRelativeAngle) * (activeUiDistance / RADAR_CONFIG.Map.Size))
                
                blipElement.Position = UDim2.new(uiX, 0, uiY, 0)
            else
                blipElement.Visible = false
            end
        else
            blipElement.Visible = false
        end
    end
end)
