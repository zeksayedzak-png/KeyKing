-- إنشاء الواجهة الأساسية
local ScreenGui = Instance.new("ScreenGui")
local MainFrame = Instance.new("Frame")
local TitleLabel = Instance.new("TextLabel")
local AllCopyBtn = Instance.new("TextButton")
local UrlInput = Instance.new("TextBox")
local StartBtn = Instance.new("TextButton")
local StatusLabel = Instance.new("TextLabel")
local UICorner = Instance.new("UICorner") -- لجعل الحواف دائرية واحترافية

-- إعدادات الواجهة
ScreenGui.Parent = game.CoreGui
ScreenGui.Name = "SmartExtractor"

MainFrame.Name = "MainFrame"
MainFrame.Parent = ScreenGui
MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15) -- أسود ملكي
MainFrame.Position = UDim2.new(0.3, 0, 0.3, 0)
MainFrame.Size = UDim2.new(0, 300, 0, 200) -- حجم مناسب للموبايل
MainFrame.Active = true
MainFrame.Draggable = true -- قابل للسحب بالإصبع

UICorner.CornerRadius = UDim.new(0, 10)
UICorner.Parent = MainFrame

-- العنوان (Script Extract) جهة اليسار فوق
TitleLabel.Name = "Title"
TitleLabel.Parent = MainFrame
TitleLabel.BackgroundTransparency = 1
TitleLabel.Position = UDim2.new(0.05, 0, 0.05, 0)
TitleLabel.Size = UDim2.new(0, 150, 0, 30)
TitleLabel.Font = Enum.Font.SourceSansBold
TitleLabel.Text = "Script Extract"
TitleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
TitleLabel.TextSize = 20
TitleLabel.TextXAlignment = Enum.TextXAlignment.Left

-- زر AllCopy جهة اليمين فوق
AllCopyBtn.Name = "AllCopyBtn"
AllCopyBtn.Parent = MainFrame
AllCopyBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
AllCopyBtn.Position = UDim2.new(0.65, 0, 0.05, 0)
AllCopyBtn.Size = UDim2.new(0, 90, 0, 30)
AllCopyBtn.Font = Enum.Font.SourceSansBold
AllCopyBtn.Text = "All Copy"
AllCopyBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
AllCopyBtn.TextSize = 14
local btnCorner = Instance.new("UICorner", AllCopyBtn)

-- خانة وضع الرابط (TextBox)
UrlInput.Name = "UrlInput"
UrlInput.Parent = MainFrame
UrlInput.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
UrlInput.Position = UDim2.new(0.1, 0, 0.3, 0)
UrlInput.Size = UDim2.new(0, 240, 0, 40)
UrlInput.Font = Enum.Font.SourceSans
UrlInput.PlaceholderText = "Paste Script URL Here..."
UrlInput.Text = ""
UrlInput.TextColor3 = Color3.fromRGB(255, 255, 255)
UrlInput.TextSize = 14
local inputCorner = Instance.new("UICorner", UrlInput)

-- زر البدء (Start Extract)
StartBtn.Name = "StartBtn"
StartBtn.Parent = MainFrame
StartBtn.BackgroundColor3 = Color3.fromRGB(0, 120, 215) -- لون أزرق للبدء
StartBtn.Position = UDim2.new(0.25, 0, 0.55, 0)
StartBtn.Size = UDim2.new(0, 150, 0, 35)
StartBtn.Font = Enum.Font.SourceSansBold
StartBtn.Text = "Extract & Run"
StartBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
StartBtn.TextSize = 18
local startCorner = Instance.new("UICorner", StartBtn)

-- نص الحالة
StatusLabel.Name = "Status"
StatusLabel.Parent = MainFrame
StatusLabel.BackgroundTransparency = 1
StatusLabel.Position = UDim2.new(0.05, 0, 0.8, 0)
StatusLabel.Size = UDim2.new(0, 270, 0, 30)
StatusLabel.Font = Enum.Font.SourceSansItalic
StatusLabel.Text = "Ready to Extract"
StatusLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
StatusLabel.TextSize = 14

-----------------------------------------------------------
-- البرمجة (Logic)
-----------------------------------------------------------

local extractedCode = "" -- المتغير الذي سيحفظ الكود المستخلص

-- وظيفة زر AllCopy
AllCopyBtn.MouseButton1Click:Connect(function()
    if extractedCode ~= "" then
        setclipboard(extractedCode) -- نسخ الكود للحافظة
        StatusLabel.Text = "✅ Code copied to clipboard!"
        StatusLabel.TextColor3 = Color3.fromRGB(0, 255, 0)
    else
        StatusLabel.Text = "❌ No code found yet!"
        StatusLabel.TextColor3 = Color3.fromRGB(255, 0, 0)
    end
end)

-- وظيفة زر البدء
StartBtn.MouseButton1Click:Connect(function()
    local url = UrlInput.Text
    
    if url == "" or not string.find(url, "http") then
        StatusLabel.Text = "⚠️ Please enter a valid URL!"
        StatusLabel.TextColor3 = Color3.fromRGB(255, 165, 0)
        return
    end

    StatusLabel.Text = "⏳ Fetching source code..."
    StatusLabel.TextColor3 = Color3.fromRGB(255, 255, 255)

    -- محاولة جلب الكود من الرابط
    local success, content = pcall(function()
        return game:HttpGet(url)
    end)

    if success then
        extractedCode = content -- حفظ الكود المستخلص
        StatusLabel.Text = "✅ Success! Executing in 7s..."
        StatusLabel.TextColor3 = Color3.fromRGB(0, 255, 0)
        
        -- انتظار 7 ثواني كما طلبت
        task.wait(7)
        
        StatusLabel.Text = "🚀 Executing now!"
        
        -- تشغيل الكود المستخلص
        local runSuccess, err = pcall(function()
            loadstring(extractedCode)()
        end)
        
        if not runSuccess then
            StatusLabel.Text = "❌ Error running script: " .. tostring(err)
            StatusLabel.TextColor3 = Color3.fromRGB(255, 0, 0)
        end
    else
        StatusLabel.Text = "❌ Failed to fetch! Check link."
        StatusLabel.TextColor3 = Color3.fromRGB(255, 0, 0)
    end
end)
