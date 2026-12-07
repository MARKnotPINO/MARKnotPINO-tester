--[[
    MARKnotPINO tester
    Taruh sebagai LocalScript di StarterPlayer > StarterPlayerScripts
    Untuk dites di map milik sendiri (Roblox Studio / Play Test).
]]

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local Lighting = game:GetService("Lighting")
local Workspace = game:GetService("Workspace")

local LP = Players.LocalPlayer
local alive = true

------------------------------------------------------------------
-- STATE
------------------------------------------------------------------
local State = {
	Fly = false, FlySpeed = 50, FlyMax = 200,
	WalkFling = false,
	EspTeam = false, EspEnemy = false, EspItem = false, EspNpc = false,
	LoopSpeed = false, Speed = 50,
	LoopJump = false, Jump = 100,
	FastInteract = false, AutoInteract = false,
	Potato = false,
	Noclip = false,
	FixCam = false,
	View = false, ViewName = "",
}

local function getChar() return LP.Character end
local function getHum()
	local c = LP.Character
	return c and c:FindFirstChildOfClass("Humanoid")
end
local function getRoot()
	local c = LP.Character
	return c and c:FindFirstChild("HumanoidRootPart")
end

------------------------------------------------------------------
-- INDEX BENDA (prompt, clickdetector, humanoid) supaya ESP ringan
------------------------------------------------------------------
local Prompts, Clicks, Humans = {}, {}, {}
local origHold = setmetatable({}, { __mode = "k" })

local function applyFast(p)
	if origHold[p] == nil then origHold[p] = p.HoldDuration end
	p.HoldDuration = 0
end

local function index(d)
	if d:IsA("ProximityPrompt") then
		Prompts[d] = true
		if State.FastInteract then applyFast(d) end
	elseif d:IsA("ClickDetector") then
		Clicks[d] = true
	elseif d:IsA("Humanoid") then
		Humans[d] = true
	end
end

Workspace.DescendantAdded:Connect(index)
Workspace.DescendantRemoving:Connect(function(d)
	Prompts[d] = nil
	Clicks[d] = nil
	Humans[d] = nil
end)
task.spawn(function()
	local n = 0
	for _, d in ipairs(Workspace:GetDescendants()) do
		index(d)
		n += 1
		if n % 1000 == 0 then task.wait() end
	end
end)

------------------------------------------------------------------
-- FLY
------------------------------------------------------------------
local flyBV, flyConn
local flyUp, flyDown = false, false

local function stopFly()
	if flyConn then flyConn:Disconnect() flyConn = nil end
	if flyBV then flyBV:Destroy() flyBV = nil end
	local h = getHum()
	if h then h.PlatformStand = false end
end

local function startFly()
	stopFly()
	local root, hum = getRoot(), getHum()
	if not (root and hum) then return end
	flyBV = Instance.new("BodyVelocity")
	flyBV.MaxForce = Vector3.new(1e9, 1e9, 1e9)
	flyBV.Velocity = Vector3.zero
	flyBV.Parent = root
	hum.PlatformStand = true
	flyConn = RunService.RenderStepped:Connect(function()
		local cam = Workspace.CurrentCamera
		local h = getHum()
		if not (flyBV and flyBV.Parent and cam and h) then return end
		local speed = math.clamp(State.FlySpeed, 1, State.FlyMax)
		local lv = cam.CFrame:VectorToObjectSpace(h.MoveDirection)
		local dir = cam.CFrame.RightVector * lv.X + cam.CFrame.LookVector * (-lv.Z)
		if flyUp then dir += Vector3.yAxis end
		if flyDown then dir -= Vector3.yAxis end
		if dir.Magnitude > 0 then
			flyBV.Velocity = dir.Unit * speed
		else
			flyBV.Velocity = Vector3.zero
		end
	end)
end

UIS.InputBegan:Connect(function(i, gp)
	if gp then return end
	if i.KeyCode == Enum.KeyCode.Space or i.KeyCode == Enum.KeyCode.E then flyUp = true end
	if i.KeyCode == Enum.KeyCode.LeftControl or i.KeyCode == Enum.KeyCode.Q then flyDown = true end
end)
UIS.InputEnded:Connect(function(i)
	if i.KeyCode == Enum.KeyCode.Space or i.KeyCode == Enum.KeyCode.E then flyUp = false end
	if i.KeyCode == Enum.KeyCode.LeftControl or i.KeyCode == Enum.KeyCode.Q then flyDown = false end
end)

------------------------------------------------------------------
-- WALKFLING
------------------------------------------------------------------
task.spawn(function()
	local mv = 0.1
	while alive do
		RunService.Heartbeat:Wait()
		if State.WalkFling then
			local root = getRoot()
			if root then
				local vel = root.AssemblyLinearVelocity
				root.AssemblyLinearVelocity = vel * 1e4 + Vector3.new(0, 1e4, 0)
				RunService.RenderStepped:Wait()
				if root.Parent then root.AssemblyLinearVelocity = vel end
				RunService.Stepped:Wait()
				if root.Parent then root.AssemblyLinearVelocity = vel + Vector3.new(0, mv, 0) end
				mv = -mv
			end
		end
	end
end)

------------------------------------------------------------------
-- ESP
------------------------------------------------------------------
local tracked = {}
local COLORS = {
	team = Color3.fromRGB(0, 255, 120),
	enemy = Color3.fromRGB(255, 60, 60),
	item = Color3.fromRGB(255, 220, 0),
	npc = Color3.fromRGB(0, 200, 255),
}

local function partOf(inst)
	if inst:IsA("BasePart") then return inst end
	if inst:IsA("Model") then
		return inst:FindFirstChild("Head") or inst.PrimaryPart or inst:FindFirstChildWhichIsA("BasePart", true)
	end
	return nil
end

local function untrack(inst)
	local t = tracked[inst]
	if t then
		if t.hl then t.hl:Destroy() end
		if t.bb then t.bb:Destroy() end
		tracked[inst] = nil
	end
end

local function track(inst, color, text)
	local t = tracked[inst]
	if t and not (t.hl and t.hl.Parent) then
		untrack(inst)
		t = nil
	end
	if not t then
		local part = partOf(inst)
		if not part then return end
		local hl = Instance.new("Highlight")
		hl.Name = "MKP_ESP"
		hl.Adornee = inst
		hl.FillTransparency = 0.65
		hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
		hl.Parent = inst
		local bb = Instance.new("BillboardGui")
		bb.Name = "MKP_ESP"
		bb.Adornee = part
		bb.AlwaysOnTop = true
		bb.Size = UDim2.fromOffset(160, 20)
		bb.StudsOffset = Vector3.new(0, 2.5, 0)
		bb.Parent = part
		local tl = Instance.new("TextLabel")
		tl.BackgroundTransparency = 1
		tl.Size = UDim2.fromScale(1, 1)
		tl.Font = Enum.Font.GothamBold
		tl.TextSize = 13
		tl.TextStrokeTransparency = 0
		tl.Parent = bb
		t = { hl = hl, bb = bb, tl = tl }
		tracked[inst] = t
	end
	t.hl.FillColor = color
	t.hl.OutlineColor = color
	t.tl.TextColor3 = color
	t.tl.Text = text
end

local function clearEsp()
	for inst in pairs(tracked) do untrack(inst) end
end

task.spawn(function()
	while alive do
		task.wait(0.4)
		local anyOn = State.EspTeam or State.EspEnemy or State.EspItem or State.EspNpc
		if not anyOn then
			if next(tracked) then clearEsp() end
		else
			local want = {}
			local root = getRoot()
			local function dist(inst)
				local p = partOf(inst)
				if root and p then return math.floor((root.Position - p.Position).Magnitude) end
				return 0
			end

			if State.EspTeam or State.EspEnemy then
				for _, p in ipairs(Players:GetPlayers()) do
					if p ~= LP and p.Character then
						local same = LP.Team ~= nil and p.Team == LP.Team
						if same and State.EspTeam then
							want[p.Character] = { COLORS.team, p.DisplayName .. " [" .. dist(p.Character) .. "m]" }
						elseif (not same) and State.EspEnemy then
							want[p.Character] = { COLORS.enemy, p.DisplayName .. " [" .. dist(p.Character) .. "m]" }
						end
					end
				end
			end

			if State.EspNpc then
				for h in pairs(Humans) do
					local m = h.Parent
					if m and m:IsA("Model") and not Players:GetPlayerFromCharacter(m) then
						want[m] = { COLORS.npc, "NPC: " .. m.Name .. " [" .. dist(m) .. "m]" }
					end
				end
			end

			if State.EspItem then
				local function addItem(obj, name)
					if obj:IsA("Attachment") then obj = obj.Parent end
					if not obj or want[obj] then return end
					if Players:GetPlayerFromCharacter(obj:FindFirstAncestorOfClass("Model")) then return end
					if partOf(obj) then
						want[obj] = { COLORS.item, name .. " [" .. dist(obj) .. "m]" }
					end
				end
				for p in pairs(Prompts) do
					if p.Parent and p.Enabled then
						local nm = (p.ObjectText ~= "" and p.ObjectText) or (p.ActionText ~= "" and p.ActionText) or p.Parent.Name
						addItem(p.Parent, nm)
					end
				end
				for c in pairs(Clicks) do
					if c.Parent then addItem(c.Parent, c.Parent.Name) end
				end
			end

			for inst in pairs(tracked) do
				if not want[inst] then untrack(inst) end
			end
			for inst, w in pairs(want) do
				track(inst, w[1], w[2])
			end
		end
	end
end)

------------------------------------------------------------------
-- FAST INTERACT + AUTO INTERACT
------------------------------------------------------------------
local function setFast(on)
	State.FastInteract = on
	for p in pairs(Prompts) do
		if on then
			applyFast(p)
		elseif origHold[p] ~= nil then
			p.HoldDuration = origHold[p]
			origHold[p] = nil
		end
	end
end

local function promptPos(p)
	local o = p.Parent
	if not o then return nil end
	if o:IsA("Attachment") then return o.WorldPosition end
	if o:IsA("BasePart") then return o.Position end
	if o:IsA("Model") then return o:GetPivot().Position end
	return nil
end

local lastFire = setmetatable({}, { __mode = "k" })
task.spawn(function()
	while alive do
		task.wait(0.25)
		if State.FastInteract then
			for p in pairs(Prompts) do
				if p.HoldDuration ~= 0 then applyFast(p) end
			end
		end
		if State.AutoInteract then
			local root = getRoot()
			if root then
				for p in pairs(Prompts) do
					if p.Parent and p.Enabled then
						local pos = promptPos(p)
						if pos and (root.Position - pos).Magnitude <= p.MaxActivationDistance then
							if os.clock() - (lastFire[p] or 0) > 1 then
								lastFire[p] = os.clock()
								task.spawn(function()
									pcall(function()
										p:InputHoldBegin()
										task.wait(p.HoldDuration + 0.05)
										p:InputHoldEnd()
									end)
								end)
							end
						end
					end
				end
			end
		end
	end
end)

------------------------------------------------------------------
-- LOOP SPEED / JUMPPOWER
------------------------------------------------------------------
local origSpeed, origJump
RunService.Heartbeat:Connect(function()
	local h = getHum()
	if not h then return end
	if State.LoopSpeed then
		if not origSpeed then origSpeed = h.WalkSpeed end
		h.WalkSpeed = State.Speed
	end
	if State.LoopJump then
		if not origJump then origJump = h.JumpPower end
		h.UseJumpPower = true
		h.JumpPower = State.Jump
	end
end)

local function restoreSpeed()
	local h = getHum()
	if h and origSpeed then h.WalkSpeed = origSpeed end
	origSpeed = nil
end
local function restoreJump()
	local h = getHum()
	if h and origJump then h.JumpPower = origJump end
	origJump = nil
end

------------------------------------------------------------------
-- NOCLIP
------------------------------------------------------------------
RunService.Stepped:Connect(function()
	if State.Noclip then
		local c = getChar()
		if c then
			for _, p in ipairs(c:GetDescendants()) do
				if p:IsA("BasePart") then p.CanCollide = false end
			end
		end
	end
end)

------------------------------------------------------------------
-- FIXCAM (third person)
------------------------------------------------------------------
local camOrig
RunService.Heartbeat:Connect(function()
	if State.FixCam then
		if not camOrig then
			camOrig = {
				mode = LP.CameraMode,
				max = LP.CameraMaxZoomDistance,
				min = LP.CameraMinZoomDistance,
			}
		end
		LP.CameraMode = Enum.CameraMode.Classic
		LP.CameraMaxZoomDistance = math.max(128, camOrig.max)
		LP.CameraMinZoomDistance = 0.5
	end
end)
local function restoreCam()
	if camOrig then
		LP.CameraMode = camOrig.mode
		LP.CameraMaxZoomDistance = camOrig.max
		LP.CameraMinZoomDistance = camOrig.min
		camOrig = nil
	end
end

------------------------------------------------------------------
-- VIEW PLAYER
------------------------------------------------------------------
local function findPlayer(name)
	name = string.lower(name or "")
	if name == "" then return nil end
	local partial
	for _, p in ipairs(Players:GetPlayers()) do
		local n, d = string.lower(p.Name), string.lower(p.DisplayName)
		if n == name or d == name then return p end
		if not partial and (string.sub(n, 1, #name) == name or string.sub(d, 1, #name) == name) then
			partial = p
		end
	end
	return partial
end

local function resetView()
	local cam = Workspace.CurrentCamera
	local h = getHum()
	if cam and h then cam.CameraSubject = h end
end

task.spawn(function()
	while alive do
		task.wait(0.3)
		if State.View then
			local t = findPlayer(State.ViewName)
			local cam = Workspace.CurrentCamera
			if t and t.Character and cam then
				local th = t.Character:FindFirstChildOfClass("Humanoid")
				if th and cam.CameraSubject ~= th then cam.CameraSubject = th end
			end
		end
	end
end)

------------------------------------------------------------------
-- MODE POTATO
------------------------------------------------------------------
local pot = { store = setmetatable({}, { __mode = "k" }), conn = nil, light = nil, quality = nil }

local function save(d, props)
	if pot.store[d] then return end
	local s = {}
	for _, p in ipairs(props) do s[p] = d[p] end
	pot.store[d] = s
end

local function potatoApply(d)
	if d:IsA("BasePart") then
		save(d, { "Material", "Reflectance", "CastShadow" })
		d.Material = Enum.Material.SmoothPlastic
		d.Reflectance = 0
		d.CastShadow = false
	elseif d:IsA("Decal") or d:IsA("Texture") then
		save(d, { "Transparency" })
		d.Transparency = 1
	elseif d:IsA("ParticleEmitter") or d:IsA("Trail") or d:IsA("Beam")
		or d:IsA("Smoke") or d:IsA("Fire") or d:IsA("Sparkles") or d:IsA("PostEffect") then
		save(d, { "Enabled" })
		d.Enabled = false
	end
end

local function setPotato(on)
	State.Potato = on
	if on then
		pot.light = { GlobalShadows = Lighting.GlobalShadows, FogEnd = Lighting.FogEnd }
		Lighting.GlobalShadows = false
		pcall(function()
			pot.quality = settings().Rendering.QualityLevel
			settings().Rendering.QualityLevel = Enum.QualityLevel.Level01
		end)
		local terrain = Workspace:FindFirstChildOfClass("Terrain")
		if terrain then
			save(terrain, { "WaterWaveSize", "WaterReflectance", "Decoration" })
			terrain.WaterWaveSize = 0
			terrain.WaterReflectance = 0
			pcall(function() terrain.Decoration = false end)
		end
		for _, d in ipairs(Lighting:GetDescendants()) do potatoApply(d) end
		task.spawn(function()
			local n = 0
			for _, d in ipairs(Workspace:GetDescendants()) do
				if not State.Potato then return end
				potatoApply(d)
				n += 1
				if n % 400 == 0 then task.wait() end -- dicicil supaya tidak lag
			end
		end)
		pot.conn = Workspace.DescendantAdded:Connect(function(d)
			if State.Potato then potatoApply(d) end
		end)
	else
		if pot.conn then pot.conn:Disconnect() pot.conn = nil end
		task.spawn(function()
			local n = 0
			for d, s in pairs(pot.store) do
				pcall(function()
					for p, v in pairs(s) do d[p] = v end
				end)
				pot.store[d] = nil
				n += 1
				if n % 400 == 0 then task.wait() end
			end
		end)
		if pot.light then
			Lighting.GlobalShadows = pot.light.GlobalShadows
			Lighting.FogEnd = pot.light.FogEnd
		end
		pcall(function()
			settings().Rendering.QualityLevel = pot.quality or Enum.QualityLevel.Automatic
		end)
	end
end

------------------------------------------------------------------
-- RESPAWN
------------------------------------------------------------------
LP.CharacterAdded:Connect(function()
	origSpeed, origJump = nil, nil
	task.wait(0.6)
	if State.Fly then startFly() end
	if State.View then resetView() end
end)

------------------------------------------------------------------
-- GUI
------------------------------------------------------------------
local old = LP:WaitForChild("PlayerGui"):FindFirstChild("MARKnotPINO")
if old then old:Destroy() end

local Theme = {
	bg = Color3.fromRGB(10, 10, 10),
	panel = Color3.fromRGB(24, 24, 24),
	off = Color3.fromRGB(55, 55, 55),
	text = Color3.fromRGB(240, 240, 240),
	accent = Color3.fromRGB(220, 40, 40),
}
local accentFns = {}
local function onAccent(fn)
	table.insert(accentFns, fn)
	fn()
end
local function setAccent(c)
	Theme.accent = c
	for _, fn in ipairs(accentFns) do fn() end
end

local gui = Instance.new("ScreenGui")
gui.Name = "MARKnotPINO"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.DisplayOrder = 999
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.Parent = LP:WaitForChild("PlayerGui")

local function corner(o, r)
	local c = Instance.new("UICorner")
	c.CornerRadius = UDim.new(0, r or 8)
	c.Parent = o
end

local function mkLabel(parent, text, size, bold)
	local l = Instance.new("TextLabel")
	l.BackgroundTransparency = 1
	l.Text = text
	l.TextColor3 = Theme.text
	l.Font = bold and Enum.Font.GothamBold or Enum.Font.Gotham
	l.TextSize = size or 13
	l.Parent = parent
	return l
end

-- Frame utama
local Main = Instance.new("Frame")
Main.Name = "Main"
Main.AnchorPoint = Vector2.new(0.5, 0.5)
Main.Position = UDim2.fromScale(0.5, 0.5)
Main.Size = UDim2.fromOffset(340, 360)
Main.BackgroundColor3 = Theme.bg
Main.BorderSizePixel = 0
Main.Visible = false
Main.Parent = gui
corner(Main, 12)
local mainStroke = Instance.new("UIStroke")
mainStroke.Thickness = 2
mainStroke.Parent = Main
onAccent(function() mainStroke.Color = Theme.accent end)
local scale = Instance.new("UIScale")
scale.Parent = Main

-- Title bar
local Title = Instance.new("Frame")
Title.Size = UDim2.new(1, 0, 0, 38)
Title.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
Title.BorderSizePixel = 0
Title.Parent = Main
corner(Title, 12)
local titleText = mkLabel(Title, "MARKnotPINO", 18, true)
titleText.Size = UDim2.new(1, -80, 1, 0)
titleText.Position = UDim2.fromOffset(12, 0)
titleText.TextXAlignment = Enum.TextXAlignment.Left
onAccent(function() titleText.TextColor3 = Theme.accent end)

local HideBtn = Instance.new("TextButton")
HideBtn.Size = UDim2.fromOffset(60, 26)
HideBtn.Position = UDim2.new(1, -68, 0, 6)
HideBtn.BackgroundColor3 = Theme.off
HideBtn.Text = "Hide"
HideBtn.TextColor3 = Theme.text
HideBtn.Font = Enum.Font.GothamBold
HideBtn.TextSize = 12
HideBtn.Parent = Title
corner(HideBtn, 6)

-- Tombol buka lagi (muncul saat GUI di-hide)
local Reopen = Instance.new("TextButton")
Reopen.Size = UDim2.fromOffset(44, 44)
Reopen.Position = UDim2.new(0, 8, 0.5, -22)
Reopen.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
Reopen.Text = "M"
Reopen.Font = Enum.Font.GothamBlack
Reopen.TextSize = 22
Reopen.Visible = false
Reopen.Parent = gui
corner(Reopen, 22)
local reStroke = Instance.new("UIStroke")
reStroke.Thickness = 2
reStroke.Parent = Reopen
onAccent(function()
	reStroke.Color = Theme.accent
	Reopen.TextColor3 = Theme.accent
end)

local function showGui(v)
	Main.Visible = v
	Reopen.Visible = not v
end
HideBtn.Activated:Connect(function() showGui(false) end)
Reopen.Activated:Connect(function() showGui(true) end)
UIS.InputBegan:Connect(function(i, gp)
	if not gp and i.KeyCode == Enum.KeyCode.RightShift then showGui(not Main.Visible) end
end)

-- Drag
do
	local dragging, dragStart, startPos
	Title.InputBegan:Connect(function(i)
		if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			dragStart = i.Position
			startPos = Main.Position
			i.Changed:Connect(function()
				if i.UserInputState == Enum.UserInputState.End then dragging = false end
			end)
		end
	end)
	UIS.InputChanged:Connect(function(i)
		if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
			local d = i.Position - dragStart
			Main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
		end
	end)
end

-- Tab bar
local TabBar = Instance.new("Frame")
TabBar.Position = UDim2.fromOffset(8, 44)
TabBar.Size = UDim2.new(1, -16, 0, 30)
TabBar.BackgroundTransparency = 1
TabBar.Parent = Main
local tabLayout = Instance.new("UIListLayout")
tabLayout.FillDirection = Enum.FillDirection.Horizontal
tabLayout.Padding = UDim.new(0, 6)
tabLayout.Parent = TabBar

local Content = Instance.new("Frame")
Content.Position = UDim2.fr
