-- ============================================
-- 🔫 MM2 SCRIPT ULTIMATE (ОДНА СТРАНИЦА)
-- by: rascovs | @aermc
-- ============================================

local P=game:GetService("Players")
local R=game:GetService("RunService")
local U=game:GetService("UserInputService")
local W=game:GetService("Workspace")
local LP=P.LocalPlayer
local SG=Instance.new("ScreenGui")
SG.Parent=LP:WaitForChild("PlayerGui")
SG.ResetOnSpawn=false

-- КОНФИГ
local C={Auto=false,ESP=false,ESPGun=false,Delay=0.3,Smooth=0.3,Wall=true,Box="Both",Names=true,Health=true}
local LS=0,MO=false,EO={},GEO={},Murder=nil,Sheriff=nil,Gun=nil

-- ===== КНОПКИ =====
local MB=Instance.new("TextButton")
MB.Size=UDim2.new(0,50,0,50)
MB.Position=UDim2.new(0,10,0,10)
MB.BackgroundColor3=Color3.fromRGB(10,10,10)
MB.Text="⚙"
MB.TextColor3=Color3.fromRGB(220,220,220)
MB.TextSize=26
MB.Font=Enum.Font.GothamBold
MB.BorderSizePixel=2
MB.BorderColor3=Color3.fromRGB(50,50,50)
MB.Parent=SG
local MC=Instance.new("UICorner")
MC.CornerRadius=UDim.new(1,0)
MC.Parent=MB

local SB=Instance.new("TextButton")
SB.Size=UDim2.new(0,65,0,65)
SB.Position=UDim2.new(0.5,-32,0.78,0)
SB.BackgroundColor3=Color3.fromRGB(10,10,10)
SB.Text="🔫"
SB.TextColor3=Color3.fromRGB(255,255,255)
SB.TextSize=28
SB.Font=Enum.Font.GothamBold
SB.BorderSizePixel=3
SB.BorderColor3=Color3.fromRGB(60,60,60)
SB.Visible=false
SB.Active=true
SB.Draggable=true
SB.Parent=SG
local SC=Instance.new("UICorner")
SC.CornerRadius=UDim.new(1,0)
SC.Parent=SB
local SW=Instance.new("Frame")
SW.Size=UDim2.new(0.9,0,0.9,0)
SW.Position=UDim2.new(0.05,0,0.05,0)
SW.BackgroundColor3=Color3.fromRGB(255,255,255)
SW.BackgroundTransparency=0.15
SW.BorderSizePixel=0
SW.ZIndex=0
SW.Parent=SB
local SWC=Instance.new("UICorner")
SWC.CornerRadius=UDim.new(1,0)
SWC.Parent=SW

local GB=Instance.new("TextButton")
GB.Size=UDim2.new(0,65,0,65)
GB.Position=UDim2.new(0.5,-32,0.88,0)
GB.BackgroundColor3=Color3.fromRGB(10,10,10)
GB.Text="📦"
GB.TextColor3=Color3.fromRGB(255,200,50)
GB.TextSize=24
GB.Font=Enum.Font.GothamBold
GB.BorderSizePixel=3
GB.BorderColor3=Color3.fromRGB(200,150,50)
GB.Visible=false
GB.Active=true
GB.Draggable=true
GB.Parent=SG
local GC=Instance.new("UICorner")
GC.CornerRadius=UDim.new(1,0)
GC.Parent=GB
local GW=Instance.new("Frame")
GW.Size=UDim2.new(0.9,0,0.9,0)
GW.Position=UDim2.new(0.05,0,0.05,0)
GW.BackgroundColor3=Color3.fromRGB(255,200,50)
GW.BackgroundTransparency=0.15
GW.BorderSizePixel=0
GW.ZIndex=0
GW.Parent=GB
local GWC=Instance.new("UICorner")
GWC.CornerRadius=UDim.new(1,0)
GWC.Parent=GW

-- ===== МЕНЮ (ОДНА СТРАНИЦА) =====
local MF=Instance.new("Frame")
MF.Size=UDim2.new(0,380,0,480)
MF.Position=UDim2.new(0.5,-190,0.5,-240)
MF.BackgroundColor3=Color3.fromRGB(8,8,8)
MF.BackgroundTransparency=0.05
MF.BorderSizePixel=2
MF.BorderColor3=Color3.fromRGB(40,40,40)
MF.ClipsDescendants=true
MF.Visible=false
MF.Parent=SG
local MFc=Instance.new("UICorner")
MFc.CornerRadius=UDim.new(0,18)
MFc.Parent=MF

-- ЗАГОЛОВОК
local T=Instance.new("Frame")
T.Size=UDim2.new(1,0,0,70)
T.Position=UDim2.new(0,0,0,0)
T.BackgroundColor3=Color3.fromRGB(15,15,15)
T.BorderSizePixel=0
T.Parent=MF
local TC=Instance.new("UICorner")
TC.CornerRadius=UDim.new(0,18)
TC.Parent=T

local TT=Instance.new("TextLabel")
TT.Size=UDim2.new(1,-20,0,30)
TT.Position=UDim2.new(0,10,0,8)
TT.BackgroundTransparency=1
TT.Text="🔫 MM2 SCRIPT"
TT.TextColor3=Color3.fromRGB(220,220,220)
TT.TextSize=20
TT.Font=Enum.Font.GothamBold
TT.TextXAlignment=Enum.TextXAlignment.Center
TT.Parent=T

local AT=Instance.new("TextLabel")
AT.Size=UDim2.new(1,-20,0,18)
AT.Position=UDim2.new(0,10,0,40)
AT.BackgroundTransparency=1
AT.Text="by: rascovs | @aermc"
AT.TextColor3=Color3.fromRGB(120,120,120)
AT.TextSize=10
AT.Font=Enum.Font.Gotham
AT.TextXAlignment=Enum.TextXAlignment.Center
AT.Parent=T

local CB=Instance.new("TextButton")
CB.Size=UDim2.new(0,30,0,30)
CB.Position=UDim2.new(1,-38,0,6)
CB.BackgroundColor3=Color3.fromRGB(25,25,25)
CB.Text="✕"
CB.TextColor3=Color3.fromRGB(180,180,180)
CB.TextSize=14
CB.Font=Enum.Font.GothamBold
CB.BorderSizePixel=1
CB.BorderColor3=Color3.fromRGB(60,60,60)
CB.Parent=T
local CBC=Instance.new("UICorner")
CBC.CornerRadius=UDim.new(0,8)
CBC.Parent=CB

-- ===== СКРОЛЛ ПАНЕЛЬ =====
local SP=Instance.new("ScrollingFrame")
SP.Size=UDim2.new(1,-20,1,-85)
SP.Position=UDim2.new(0,10,0,80)
SP.BackgroundTransparency=1
SP.BorderSizePixel=0
SP.CanvasSize=UDim2.new(0,0,0,0)
SP.ScrollBarThickness=3
SP.ScrollBarImageColor3=Color3.fromRGB(200,50,50)
SP.Parent=MF

-- ===== UI ФУНКЦИИ =====
local function CT(y,txt,ico,cb)
 local f=Instance.new("Frame")
 f.Size=UDim2.new(0,340,0,38)
 f.Position=UDim2.new(0.5,-170,0,y)
 f.BackgroundColor3=Color3.fromRGB(15,15,15)
 f.BackgroundTransparency=0.5
 f.BorderSizePixel=2
 f.BorderColor3=Color3.fromRGB(40,40,40)
 f.Parent=SP
 local fc=Instance.new("UICorner")
 fc.CornerRadius=UDim.new(0,8)
 fc.Parent=f
 local l=Instance.new("TextLabel")
 l.Size=UDim2.new(0,230,1,0)
 l.Position=UDim2.new(0,10,0,0)
 l.BackgroundTransparency=1
 l.Text=ico.." "..txt
 l.TextColor3=Color3.fromRGB(220,220,220)
 l.TextSize=13
 l.Font=Enum.Font.Gotham
 l.TextXAlignment=Enum.TextXAlignment.Left
 l.Parent=f
 local tog=Instance.new("Frame")
 tog.Size=UDim2.new(0,38,0,20)
 tog.Position=UDim2.new(1,-46,0.5,-10)
 tog.BackgroundColor3=Color3.fromRGB(40,40,40)
 tog.BorderSizePixel=2
 tog.BorderColor3=Color3.fromRGB(60,60,60)
 tog.Parent=f
 local togC=Instance.new("UICorner")
 togC.CornerRadius=UDim.new(0,10)
 togC.Parent=tog
 local ind=Instance.new("Frame")
 ind.Size=UDim2.new(0,12,0,12)
 ind.Position=UDim2.new(0,3,0.5,-6)
 ind.BackgroundColor3=Color3.fromRGB(200,200,200)
 ind.BorderSizePixel=0
 ind.Parent=tog
 local indC=Instance.new("UICorner")
 indC.CornerRadius=UDim.new(1,0)
 indC.Parent=ind
 local en=false
 f.MouseButton1Click:Connect(function()
  en=not en; cb(en)
  ind.Position=en and UDim2.new(0,23,0.5,-6) or UDim2.new(0,3,0.5,-6)
  tog.BackgroundColor3=en and Color3.fromRGB(0,180,50) or Color3.fromRGB(40,40,40)
  tog.BorderColor3=en and Color3.fromRGB(0,255,50) or Color3.fromRGB(60,60,60)
 end)
 return f
end

local function CS(y,txt,mn,mx,def,cb)
 local f=Instance.new("Frame")
 f.Size=UDim2.new(0,340,0,55)
 f.Position=UDim2.new(0.5,-170,0,y)
 f.BackgroundColor3=Color3.fromRGB(15,15,15)
 f.BackgroundTransparency=0.5
 f.BorderSizePixel=2
 f.BorderColor3=Color3.fromRGB(40,40,40)
 f.Parent=SP
 local fc=Instance.new("UICorner")
 fc.CornerRadius=UDim.new(0,8)
 fc.Parent=f
 local l=Instance.new("TextLabel")
 l.Size=UDim2.new(0,180,0,18)
 l.Position=UDim2.new(0,10,0,4)
 l.BackgroundTransparency=1
 l.Text=txt
 l.TextColor3=Color3.fromRGB(220,220,220)
 l.TextSize=12
 l.Font=Enum.Font.Gotham
 l.TextXAlignment=Enum.TextXAlignment.Left
 l.Parent=f
 local vl=Instance.new("TextLabel")
 vl.Size=UDim2.new(0,50,0,18)
 vl.Position=UDim2.new(1,-60,0,4)
 vl.BackgroundTransparency=1
 vl.Text=tostring(def)
 vl.TextColor3=Color3.fromRGB(200,50,50)
 vl.TextSize=14
 vl.Font=Enum.Font.GothamBold
 vl.TextXAlignment=Enum.TextXAlignment.Right
 vl.Parent=f
 local sf=Instance.new("Frame")
 sf.Size=UDim2.new(0,300,0,18)
 sf.Position=UDim2.new(0,10,0,28)
 sf.BackgroundColor3=Color3.fromRGB(30,30,30)
 sf.BorderSizePixel=0
 sf.Parent=f
 local sfc=Instance.new("UICorner")
 sfc.CornerRadius=UDim.new(0,9)
 sfc.Parent=sf
 local fill=Instance.new("Frame")
 fill.Size=UDim2.new((def-mn)/(mx-mn),0,1,0)
 fill.Position=UDim2.new(0,0,0,0)
 fill.BackgroundColor3=Color3.fromRGB(200,50,50)
 fill.BorderSizePixel=0
 fill.Parent=sf
 local fc2=Instance.new("UICorner")
 fc2.CornerRadius=UDim.new(0,9)
 fc2.Parent=fill
 local val=def
 local mnb=Instance.new("TextButton")
 mnb.Size=UDim2.new(0,28,0,18)
 mnb.Position=UDim2.new(0,0,0,0)
 mnb.BackgroundColor3=Color3.fromRGB(40,40,40)
 mnb.Text="−"
 mnb.TextColor3=Color3.fromRGB(220,220,220)
 mnb.TextSize=16
 mnb.Font=Enum.Font.GothamBold
 mnb.BorderSizePixel=0
 mnb.Parent=sf
 local mnbc=Instance.new("UICorner")
 mnbc.CornerRadius=UDim.new(0,5)
 mnbc.Parent=mnb
 local plb=Instance.new("TextButton")
 plb.Size=UDim2.new(0,28,0,18)
 plb.Position=UDim2.new(1,-28,0,0)
 plb.BackgroundColor3=Color3.fromRGB(40,40,40)
 plb.Text="+"
 plb.TextColor3=Color3.fromRGB(220,220,220)
 plb.TextSize=16
 plb.Font=Enum.Font.GothamBold
 plb.BorderSizePixel=0
 plb.Parent=sf
 local plbc=Instance.new("UICorner")
 plbc.CornerRadius=UDim.new(0,5)
 plbc.Parent=plb
 local function uv(nv)
  val=math.clamp(nv,mn,mx)
  local pct=(val-mn)/(mx-mn)
  fill.Size=UDim2.new(pct,0,1,0)
  local d=string.format("%.2f",val)
  if val%1==0 then d=tostring(math.floor(val))end
  vl.Text=d; cb(val)
 end
 mnb.MouseButton1Click:Connect(function() uv(val-0.1)end)
 plb.MouseButton1Click:Connect(function() uv(val+0.1)end)
 return f
end

local function CBtn(y,txt,ico,col,cb)
 local b=Instance.new("TextButton")
 b.Size=UDim2.new(0,340,0,36)
 b.Position=UDim2.new(0.5,-170,0,y)
 b.BackgroundColor3=Color3.fromRGB(15,15,15)
 b.Text=ico.." "..txt
 b.TextColor3=Color3.fromRGB(220,220,220)
 b.TextSize=13
 b.Font=Enum.Font.GothamBold
 b.BorderSizePixel=2
 b.BorderColor3=col or Color3.fromRGB(50,50,50)
 b.Parent=SP
 local bc=Instance.new("UICorner")
 bc.CornerRadius=UDim.new(0,8)
 bc.Parent=b
 b.MouseButton1Click:Connect(cb)
 return b
end

local function LBL(y,txt,col)
 local l=Instance.new("TextLabel")
 l.Size=UDim2.new(0,340,0,22)
 l.Position=UDim2.new(0.5,-170,0,y)
 l.BackgroundTransparency=1
 l.Text=txt
 l.TextColor3=col or Color3.fromRGB(150,150,150)
 l.TextSize=12
 l.Font=Enum.Font.GothamBold
 l.TextXAlignment=Enum.TextXAlignment.Center
 l.Parent=SP
 return l
end

-- ===== ЗАПОЛНЕНИЕ =====
local y=5
LBL(y,"=== ОСНОВНЫЕ НАСТРОЙКИ ===",Color3.fromRGB(200,50,50))
y=y+28
local tAS=CT(y,"Авто-стрельба","🔫",function(v)C.Auto=v;SB.Visible=v;GB.Visible=v end)
y=y+44
local tESP=CT(y,"ESP (Wallhack)","👁️",function(v)C.ESP=v;if v then createESP()else removeESP()end end)
y=y+44
local tWall=CT(y,"WallCheck","🧱",function(v)C.Wall=v end)
y=y+44
LBL(y,"=== НАСТРОЙКИ СТРЕЛЬБЫ ===",Color3.fromRGB(200,50,50))
y=y+28
local sDelay=CS(y,"Задержка",0.05,1,0.3,function(v)C.Delay=v end)
y=y+60
local sSmooth=CS(y,"Плавность",0.1,1,0.3,function(v)C.Smooth=v end)
y=y+60
LBL(y,"=== НАСТРОЙКИ ESP ===",Color3.fromRGB(200,50,50))
y=y+28
local b3D=CBtn(y,"3D Box","📦",Color3.fromRGB(200,50,50),function()C.Box="3D";if C.ESP then createESP()end end)
y=y+42
local b2D=CBtn(y,"2D Box","📐",Color3.fromRGB(0,150,255),function()C.Box="2D";if C.ESP then createESP()end end)
y=y+42
local bBoth=CBtn(y,"3D+2D Box","📦📐",Color3.fromRGB(0,200,50),function()C.Box="Both";if C.ESP then createESP()end end)
y=y+42
local tNames=CT(y,"Имена","📛",function(v)C.Names=v;if C.ESP then createESP()end end)
y=y+44
local tHealth=CT(y,"Здоровье","❤️",function(v)C.Health=v;if C.ESP then createESP()end end)
y=y+44
local tGunESP=CT(y,"ESP Gun","🔫",function(v)C.ESPGun=v;if v then createGunESP()else removeGunESP()end end)
y=y+44
LBL(y,"=== ИНФОРМАЦИЯ ===",Color3.fromRGB(200,50,50))
y=y+28
local IT=Instance.new("TextLabel")
IT.Size=UDim2.new(0,340,0,90)
IT.Position=UDim2.new(0.5,-170,0,y)
IT.BackgroundColor3=Color3.fromRGB(15,15,15)
IT.BackgroundTransparency=0.5
IT.BorderSizePixel=2
IT.BorderColor3=Color3.fromRGB(40,40,40)
IT.Text="👤 Murder: Не найден\n⭐ Sheriff: Не найден\n🟢 Innocent: 0\n🔫 Gun: Не найден\n🎯 Авто: Выкл | 👁️ ESP: Выкл"
IT.TextColor3=Color3.fromRGB(200,200,200)
IT.TextSize=12
IT.Font=Enum.Font.Gotham
IT.TextXAlignment=Enum.TextXAlignment.Left
IT.TextYAlignment=Enum.TextYAlignment.Top
IT.LineHeight=1.4
IT.Parent=SP
local ITC=Instance.new("UICorner")
ITC.CornerRadius=UDim.new(0,8)
ITC.Parent=IT
y=y+96

SP.CanvasSize=UDim2.new(0,0,0,y+10)

-- ===== ЛОГИКА =====
function getRole(p)
 if p==LP or not p.Character then return"Innocent"end
 for _,t in ipairs(p.Character:GetChildren())do if t:IsA("Tool")then
  local n=t.Name:lower()
  if n:match("knife")or n:match("dagger")or n:match("blade")or n:match("sword")or n:match("murder")or n:match("candy")or n:match("cleaver")then return"Murder"end
  if n:match("gun")or n:match("pistol")or n:match("revolver")or n:match("sheriff")then return"Sheriff"end
 end end return"Innocent"
end

function removeESP()
 for _,o in ipairs(EO)do pcall(function()o:Destroy()end)end; EO={}
end

function createESP()
 removeESP()
 if not C.ESP then return end
 for _,p in ipairs(P:GetPlayers())do if p~=LP and p.Character then
  local ch=p.Character; local role=getRole(p)
  local col=role=="Murder"and Color3.fromRGB(255,0,0)or role=="Sheriff"and Color3.fromRGB(0,100,255)or Color3.fromRGB(0,255,50)
  if C.Box=="3D"or C.Box=="Both"then
   for _,pn in ipairs({"Head","UpperTorso","LowerTorso","LeftArm","RightArm","LeftLeg","RightLeg"})do
    local pt=ch:FindFirstChild(pn)
    if pt then
     local e=Instance.new("BoxHandleAdornment")
     e.Size=pt.Size; e.Adornee=pt; e.Color3=col; e.Transparency=0.15; e.ZIndex=0; e.AlwaysOnTop=true; e.Parent=ch; table.insert(EO,e)
    end
   end
  end
  if C.Box=="2D"or C.Box=="Both"then
   local t=ch:FindFirstChild("UpperTorso")or ch:FindFirstChild("Torso")
   if t then
    local b=Instance.new("BoxHandleAdornment")
    b.Size=Vector3.new(2.5,3.5,1.5); b.Adornee=t; b.Color3=col; b.Transparency=0.5; b.ZIndex=0; b.AlwaysOnTop=true; b.Parent=ch; table.insert(EO,b)
   end
  end
  if C.Names then
   local head=ch:FindFirstChild("Head")
   local nt=Instance.new("BillboardGui")
   nt.Size=UDim2.new(0,150,0,40); nt.Adornee=head or ch; nt.AlwaysOnTop=true; nt.Parent=ch
   local nl=Instance.new("TextLabel")
   nl.Size=UDim2.new(1,0,0.6,0); nl.Position=UDim2.new(0,0,0,0); nl.BackgroundTransparency=1
   local ico=role=="Murder"and"🔪"or role=="Sheriff"and"⭐"or"🟢"
   nl.Text=ico.." "..p.Name; nl.TextColor3=col; nl.TextSize=13; nl.Font=Enum.Font.GothamBold; nl.TextStrokeColor3=Color3.fromRGB(0,0,0); nl.TextStrokeTransparency=0.2; nl.Parent=nt; table.insert(EO,nt)
   if C.Health then
    local hl=Instance.new("TextLabel")
    hl.Size=UDim2.new(1,0,0.4,0); hl.Position=UDim2.new(0,0,0.6,0); hl.BackgroundTransparency=1
    local hum=ch:FindFirstChild("Humanoid"); local hp=hum and math.floor(hum.Health)or 100
    hl.Text="❤️ "..hp; hl.TextColor3=Color3.fromRGB(255,50,50); hl.TextSize=11; hl.Font=Enum.Font.Gotham; hl.TextStrokeColor3=Color3.fromRGB(0,0,0); hl.TextStrokeTransparency=0.2; hl.Parent=nt; table.insert(EO,hl)
   end
  end
  if role=="Murder"then Murder=p end
  if role=="Sheriff"then Sheriff=p end
 end end
end

function removeGunESP()
 for _,o in ipairs(GEO)do pcall(function()o:Destroy()end)end; GEO={}
end

function findGun()
 for _,o in ipairs(W:GetDescendants())do if o:IsA("Tool")then
  local n=o.Name:lower()
  if n:match("gun")or n:match("pistol")or n:match("revolver")or n:match("sheriff")then
   local held=false
   for _,p in ipairs(P:GetPlayers())do if p.Character and o:IsDescendantOf(p.Character)then held=true; break end end
   if not held then Gun=o; return o end
  end
 end end Gun=nil; return nil
end

function createGunESP()
 removeGunESP()
 if not C.ESPGun then return end
 local g=findGun()
 if not g then return end
 local glow=Instance.new("SelectionBox")
 glow.Adornee=g; glow.Color3=Color3.fromRGB(255,200,50); glow.Transparency=0.3; glow.LineThickness=0.1; glow.Parent=g; table.insert(GEO,glow)
 local b=Instance.new("BillboardGui")
 b.Size=UDim2.new(0,100,0,30); b.Adornee=g; b.AlwaysOnTop=true; b.Parent=g
 local l=Instance.new("TextLabel")
 l.Size=UDim2.new(1,0,1,0); l.BackgroundTransparency=1; l.Text="🔫 ПИСТОЛЕТ"; l.TextColor3=Color3.fromRGB(255,200,50); l.TextSize=12; l.Font=Enum.Font.GothamBold; l.TextStrokeColor3=Color3.fromRGB(0,0,0); l.TextStrokeTransparency=0.3; l.Parent=b; table.insert(GEO,b)
 local o=Instance.new("BoxHandleAdornment")
 o.Size=g.Size or Vector3.new(2,2,2); o.Adornee=g; o.Color3=Color3.fromRGB(255,200,50); o.Transparency=0.2; o.ZIndex=0; o.AlwaysOnTop=true; o.Parent=g; table.insert(GEO,o)
end

function grabGun()
 local g=findGun()
 if not g then return false,"Пистолет не найден!"end
 local ch=LP.Character
 if not ch then return false,"Нет персонажа!"end
 local rp=ch:FindFirstChild("HumanoidRootPart")
 if rp then rp.CFrame=CFrame.new(g.Position+Vector3.new(0,2,0)); task.wait(0.1)end
 for _,t in ipairs(W:GetDescendants())do if t:IsA("Tool")and not t:IsDescendantOf(ch)then
  local n=t.Name:lower()
  if(n:match("gun")or n:match("pistol")or n:match("revolver")or n:match("sheriff"))and t:IsA("BasePart")and(t.Position-ch.HumanoidRootPart.Position).Magnitude<10 then
   pcall(function()t.Parent=ch end)
   Gun=nil; removeGunESP(); return true,"Пистолет подобран!"
  end
 end end
 return false,"Не удалось подобрать!"
end

function findMurder()
 for _,p in ipairs(P:GetPlayers())do if p~=LP and getRole(p)=="Murder"then Murder=p; return p end end
 Murder=nil; return nil
end

function countInnocents()
 local c=0
 for _,p in ipairs(P:GetPlayers())do if p~=LP and getRole(p)=="Innocent"then c=c+1 end end
 return c
end

function updateInfo()
 local m=findMurder(); local s=Sheriff; local ic=countInnocents(); local g=findGun()
 IT.Text="👤 Murder: "..(m and m.Name or"Не найден").."\n⭐ Sheriff: "..(s and s.Name or"Не найден").."\n🟢 Innocent: "..ic.."\n🔫 Gun: "..(g and"Найден"or"Не найден").."\n🎯 Авто: "..(C.Auto and"Вкл"or"Выкл").." | 👁️ ESP: "..(C.ESP and"Вкл"or"Выкл").." | ⚡ "..string.format("%.2f",C.Delay).."с"
end

function hasGun()
 local ch=LP.Character
 if not ch then return false end
 for _,t in ipairs(ch:GetChildren())do if t:IsA("Tool")then
  local n=t.Name:lower()
  if n:match("gun")or n:match("pistol")or n:match("revolver")or n:match("sheriff")then return true end
 end end return false
end

function isVisible(pos)
 if not C.Wall then return true end
 local ch=LP.Character
 if not ch then return false end
 local cam=W.CurrentCamera
 if not cam then return false end
 local p=RaycastParams.new()
 p.FilterType=Enum.RaycastFilterType.Blacklist
 p.FilterDescendantsInstances={ch}
 p.IgnoreWater=true
 return W:Raycast(cam.CFrame.Position,(pos-cam.CFrame.Position).Unit*500,p)~=nil
end

function shootMurder()
 if not LP or not LP.Character then return false,"Нет персонажа"end
 if not hasGun() then return false,"Нет оружия!"end
 local m=findMurder()
 if not m then return false,"Убийца не найден!"end
 local t=m.Character
 if not t then return false,"Нет цели"end
 local h=t:FindFirstChild("Humanoid")
 if not h or h.Health<=0 then return false,"Убийца мертв!"end
 local torso=t:FindFirstChild("UpperTorso")or t:FindFirstChild("Torso")
 if not torso then return false,"Нет торса"end
 local pos=torso.Position+Vector3.new(0,0.3,0)
 if not isVisible(pos)then return false,"Цель не видна"end
 local cam=W.CurrentCamera
 if cam then cam.CFrame=CFrame.lookAt(cam.CFrame.Position,pos)end
 task.wait(0.05)
 local tool=LP.Character:FindFirstChildOfClass("Tool")
 if tool then
  local suc=pcall(function()
   if tool:FindFirstChild("Handle")and tool.Handle:FindFirstChild("Fire")then tool.Handle.Fire:FireServer()
   elseif tool:FindFirstChild("RemoteEvent")then tool.RemoteEvent:FireServer()
   elseif tool:FindFirstChild("RemoteFunction")then tool.RemoteFunction:InvokeServer()
   elseif tool:FindFirstChild("Shoot")then tool.Shoot:FireServer()
   else tool:Activate(); task.wait(0.05); tool:Deactivate()end
  end)
  if suc then return true,"Попадание!"end
 end
 return false,"Ошибка выстрела"
end

function autoLoop()
 if not C.Auto then return end
 if tick()-LS<C.Delay then return end
 local s,_=shootMurder()
 if s then
  LS=tick()
  SB.Size=UDim2.new(0,55,0,55); SW.BackgroundTransparency=0.3; task.wait(0.05)
  SB.Size=UDim2.new(0,65,0,65); SW.BackgroundTransparency=0.15
 end
end

-- ===== ОБРАБОТЧИКИ =====
SB.MouseButton1Click:Connect(function()
 if not C.Auto then IT.Text="❌ Включите авто-стрельбу!"; task.wait(1); updateInfo(); return end
 local s,m=shootMurder(); IT.Text=s and"✅ "..m or"❌ "..m; task.wait(1.5); updateInfo()
end)

GB.MouseButton1Click:Connect(function()
 local s,m=grabGun(); IT.Text=s and"✅ "..m or"❌ "..m
 GB.Size=UDim2.new(0,55,0,55); GW.BackgroundTransparency=0.3; task.wait(0.1)
 GB.Size=UDim2.new(0,65,0,65); GW.BackgroundTransparency=0.15
 task.wait(1.5); updateInfo(); if C.ESPGun then createGunESP()end
end)

-- ===== ПЕРЕТАСКИВАНИЕ =====
local function drag(b)
 local d=nil
 b.InputBegan:Connect(function(i)
  if i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseButton1 then
   d={sp=i.Position,so=Vector2.new(b.Position.X.Offset,b.Position.Y.Offset),ss=Vector2.new(b.Position.X.Scale,b.Position.Y.Scale),dr=true}
  end
 end)
 b.InputChanged:Connect(function(i)
  if d and d.dr and(i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseMovement)then
   local dl=i.Position-d.sp
   b.Position=UDim2.new(d.ss.X,d.so.X+dl.X,d.ss.Y,d.so.Y+dl.Y)
  end
 end)
 b.InputEnded:Connect(function(i)
  if i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseButton1 then d=nil end
 end)
end
drag(MB); drag(SB); drag(GB)

local md=nil
T.InputBegan:Connect(function(i)
 if i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseButton1 then
  md={sp=i.Position,so=Vector2.new(MF.Position.X.Offset,MF.Position.Y.Offset),ss=Vector2.new(MF.Position.X.Scale,MF.Position.Y.Scale),dr=true}
 end
end)
T.InputChanged:Connect(function(i)
 if md and md.dr and(i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseMovement)then
  local dl=i.Position-md.sp
  MF.Position=UDim2.new(md.ss.X,md.so.X+dl.X,md.ss.Y,md.so.Y+dl.Y)
 end
end)
T.InputEnded:Connect(function(i)
 if i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseButton1 then md=nil end
end)

-- ===== ОТКРЫТИЕ МЕНЮ =====
MB.MouseButton1Click:Connect(function()
 MO=not MO; MF.Visible=MO; MB.Visible=not MO
 if MO then updateInfo()end
end)
CB.MouseButton1Click:Connect(function()
 MF.Visible=false; MB.Visible=true; MO=false
end)

-- ===== ЛУПЫ =====
R.RenderStepped:Connect(function()if C.Auto then autoLoop()end end)

task.spawn(function()
 while true do
  if C.ESP then createESP()end
  if C.ESPGun then createGunESP()end
  if MO then updateInfo()end
  task.wait(2)
 end
end)

-- ===== ГОРЯЧИЕ КЛАВИШИ =====
U.InputBegan:Connect(function(i,gp)
 if gp then return end
 if i.KeyCode==Enum.KeyCode.F5 then MB.MouseButton1Click:Invoke()
 elseif i.KeyCode==Enum.KeyCode.F6 then tAS.MouseButton1Click:Invoke()
 elseif i.KeyCode==Enum.KeyCode.F7 then tESP.MouseButton1Click:Invoke()
 elseif i.KeyCode==Enum.KeyCode.F8 then SB.MouseButton1Click:Invoke()
 elseif i.KeyCode==Enum.KeyCode.F9 then GB.MouseButton1Click:Invoke()
 end
end)

-- ===== ЗАПУСК =====
print("========================================")
print("  🔫 MM2 SCRIPT")
print("  by: rascovs | @aermc")
print("========================================")
print("  ✅ ЗАГРУЖЕНО! Нажмите ⚙ или F5")
print("  F6 - Авто | F7 - ESP")
print("  F8 - Выстрел | F9 - Grab Gun")
print("========================================")
task.wait(1); updateInfo()
