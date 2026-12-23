local Players = game:GetService("Players")
local HttpService = game:GetService("HttpService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local UserInputService = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")

local LocalPlayer = Players.LocalPlayer or Players.PlayerAdded:Wait()

-- Dừng ngay mọi vòng lặp bản script cũ đang chạy ngầm trên cùng tài khoản
local env = (type(getgenv) == "function" and getgenv()) or _G
local SESSION_ID = tostring(os.time()) .. "_" .. tostring(math.floor(os.clock() * 1000)) .. "_" .. tostring(math.random(100000, 999999))
env.__TRACKSTAT_SESSION_ID = SESSION_ID

local function isSessionActive()
	return env.__TRACKSTAT_SESSION_ID == SESSION_ID
end

local startTime = os.time()
local FIREBASE_URL = "https://blox-status-default-rtdb.asia-southeast1.firebasedatabase.app"
local SEND_INTERVAL = 60

local EXACT_FRUITS = {
	["rocket"] = { name = "Rocket", rarity = 0 },
	["spin"] = { name = "Spin", rarity = 0 },
	["blade"] = { name = "Blade", rarity = 0 },
	["chop"] = { name = "Chop", rarity = 0 },
	["spring"] = { name = "Spring", rarity = 0 },
	["bomb"] = { name = "Bomb", rarity = 0 },
	["smoke"] = { name = "Smoke", rarity = 0 },
	["spike"] = { name = "Spike", rarity = 0 },
	["flame"] = { name = "Flame", rarity = 1 },
	["eagle"] = { name = "Eagle", rarity = 1 },
	["falcon"] = { name = "Falcon", rarity = 1 },
	["ice"] = { name = "Ice", rarity = 1 },
	["sand"] = { name = "Sand", rarity = 1 },
	["dark"] = { name = "Dark", rarity = 1 },
	["diamond"] = { name = "Diamond", rarity = 1 },
	["light"] = { name = "Light", rarity = 2 },
	["rubber"] = { name = "Rubber", rarity = 2 },
	["ghost"] = { name = "Ghost", rarity = 2 },
	["barrier"] = { name = "Barrier", rarity = 2 },
	["magma"] = { name = "Magma", rarity = 2 },
	["quake"] = { name = "Quake", rarity = 3 },
	["buddha"] = { name = "Buddha", rarity = 3 },
	["love"] = { name = "Love", rarity = 3 },
	["spider"] = { name = "Spider", rarity = 3 },
	["sound"] = { name = "Sound", rarity = 3 },
	["phoenix"] = { name = "Phoenix", rarity = 3 },
	["portal"] = { name = "Portal", rarity = 3 },
	["rumble"] = { name = "Rumble", rarity = 3 },
	["lightning"] = { name = "Lightning", rarity = 3 },
	["pain"] = { name = "Pain", rarity = 3 },
	["blizzard"] = { name = "Blizzard", rarity = 3 },
	["creation"] = { name = "Creation", rarity = 3 },
	["gravity"] = { name = "Gravity", rarity = 4 },
	["mammoth"] = { name = "Mammoth", rarity = 4 },
	["t-rex"] = { name = "T-Rex", rarity = 4 },
	["trex"] = { name = "T-Rex", rarity = 4 },
	["dough"] = { name = "Dough", rarity = 4 },
	["shadow"] = { name = "Shadow", rarity = 4 },
	["venom"] = { name = "Venom", rarity = 4 },
	["control"] = { name = "Control", rarity = 4 },
	["gas"] = { name = "Gas", rarity = 4 },
	["spirit"] = { name = "Spirit", rarity = 4 },
	["leopard"] = { name = "Leopard", rarity = 4 },
	["tiger"] = { name = "Tiger", rarity = 4 },
	["yeti"] = { name = "Yeti", rarity = 4 },
	["kitsune"] = { name = "Kitsune", rarity = 4 },
	["dragon"] = { name = "Dragon", rarity = 4 },
	["dragon (east)"] = { name = "Dragon (East)", rarity = 4 },
	["dragon (west)"] = { name = "Dragon (West)", rarity = 4 },
	["east dragon"] = { name = "Dragon (East)", rarity = 4 },
	["west dragon"] = { name = "Dragon (West)", rarity = 4 }
}

local RACE_ALIAS = {
	mink = "Rabbit",
	rabbit = "Rabbit",
	fishman = "Shark",
	shark = "Shark",
	skypiea = "Angel",
	angel = "Angel",
	human = "Human",
	cyborg = "Cyborg",
	ghoul = "Ghoul",
	draco = "Draco"
}

local BASE_RACES = {
	Human = true,
	Shark = true,
	Angel = true,
	Rabbit = true
}

local V3_ABILITY_BY_RACE = {
	Human = "Last Resort",
	Shark = "Water Body",
	Angel = "Heavenly Blood",
	Rabbit = "Agility",
	Cyborg = "Energy Core",
	Ghoul = "Heightened Senses",
	Draco = "Primordial Reign"
}

local VALID_INV_TYPES = {
	["blox fruit"] = true,
	["bloxfruit"] = true,
	["fruit"] = true,
	["material"] = true,
	["wear"] = true,
	["accessory"] = true,
	["sword"] = true,
	["gun"] = true
}

local function getHttpRequest()
	if type(request) == "function" then return request end
	if type(http_request) == "function" then return http_request end
	if type(syn) == "table" and type(syn.request) == "function" then return syn.request end
	if type(http) == "table" and type(http.request) == "function" then return http.request end
	return nil
end

local httpReq = getHttpRequest()
local cachedAvatarUrl = ""
local CommF = nil
local notepadStatusDbg = "not_init"

local function formatNumber(n)
	local num = math.floor(tonumber(n) or 0)
	local s = tostring(num)
	local formatted = s:reverse():gsub("(%d%d%d)", "%1,"):reverse()
	if formatted:sub(1, 1) == "," then
		formatted = formatted:sub(2)
	end
	return formatted
end

local function getDataValue(statName)
	local val = nil
	pcall(function()
		local data = LocalPlayer:FindFirstChild("Data")
		if data and data:FindFirstChild(statName) then
			val = data[statName].Value
		end
	end)
	return val
end

local function normalizeRace(rawRace)
	local s = tostring(rawRace or "")
	if s == "" then return "-" end
	return RACE_ALIAS[string.lower(s)] or s
end

local function getCommF()
	if CommF and CommF.Parent then
		return CommF
	end
	pcall(function()
		local r = ReplicatedStorage:FindFirstChild("Remotes")
		if r then
			CommF = r:FindFirstChild("CommF_")
		end
	end)
	return CommF
end

local function invokeRemoteWithTimeout(remoteObj, timeoutSec, a1, a2, a3, a4)
	if not remoteObj then return nil, false, "no_remote" end

	local finished = false
	local okRes = false
	local result = nil

	task.spawn(function()
		local ok, res = pcall(function()
			if a4 ~= nil then
				return remoteObj:InvokeServer(a1, a2, a3, a4)
			elseif a3 ~= nil then
				return remoteObj:InvokeServer(a1, a2, a3)
			elseif a2 ~= nil then
				return remoteObj:InvokeServer(a1, a2)
			elseif a1 ~= nil then
				return remoteObj:InvokeServer(a1)
			else
				return remoteObj:InvokeServer()
			end
		end)
		okRes = ok
		result = res
		finished = true
	end)

	local elapsed = 0
	local limit = timeoutSec or 5
	while not finished and elapsed < limit do
		task.wait(0.1)
		elapsed = elapsed + 0.1
	end

	if not finished then
		return nil, false, "timeout"
	end
	if okRes and result ~= nil then
		return result, true, "ok"
	end
	return nil, false, okRes and "nil" or tostring(result)
end

local function safeInvoke(a1, a2, a3, a4)
	local cf = getCommF()
	if not cf then return nil, false, "no_commf" end
	local lastErr = "nil"
	for attempt = 1, 2 do
		local res, ok, err = invokeRemoteWithTimeout(cf, 5, a1, a2, a3, a4)
		if ok then
			return res, true, "ok"
		end
		lastErr = err
		if attempt < 2 then
			task.wait(0.5)
		end
	end
	return nil, false, lastErr
end

local function sendRawHttp(url, method, rawBody)
	if not httpReq then return false, nil end
	local ok, res = pcall(function()
		local opts = {
			Url = url,
			Method = method,
			Headers = { ["Content-Type"] = "application/json" }
		}
		if rawBody ~= nil then
			opts.Body = rawBody
		end
		return httpReq(opts)
	end)
	if not ok or not res then
		return false, nil
	end
	local code = tonumber(res.StatusCode or res.status_code or 200) or 200
	return (code >= 200 and code < 300), (res.Body or res.body)
end

local function patchJson(url, bodyTable)
	return sendRawHttp(url, "PATCH", HttpService:JSONEncode(bodyTable))
end

local function fetchAccountNoteFromFirebase()
	local myId = tostring(LocalPlayer.UserId)
	local url = string.format("%s/accounts/%s/note.json", FIREBASE_URL, myId)
	local ok, body = sendRawHttp(url, "GET", nil)
	if not ok or type(body) ~= "string" or body == "" or body == "null" then
		return ""
	end
	local decOk, val = pcall(function()
		return HttpService:JSONDecode(body)
	end)
	if decOk and type(val) == "string" then
		return val
	end
	return ""
end

local function saveAccountNoteToFirebase(noteText)
	local myId = tostring(LocalPlayer.UserId)
	local url = string.format("%s/accounts/%s.json", FIREBASE_URL, myId)
	return patchJson(url, { note = tostring(noteText or "") })
end

-- Đọc bảng tộc V3/V4 hiện có trên Firebase (xử lý được cả dạng mảng cũ ["Human"] lẫn object {"Human":true})
local function fetchExistingRaceSet(nodeUrl)
	local set = {}
	local ok, body = sendRawHttp(nodeUrl, "GET", nil)
	if not ok or type(body) ~= "string" or body == "" or body == "null" then
		return set
	end
	local decOk, decoded = pcall(function()
		return HttpService:JSONDecode(body)
	end)
	if not decOk or type(decoded) ~= "table" then
		return set
	end
	for k, v in pairs(decoded) do
		if type(v) == "string" and v ~= "" then
			local norm = normalizeRace(v)
			if norm ~= "-" then set[norm] = true end
		elseif type(k) == "string" and v == true then
			local norm = normalizeRace(k)
			if norm ~= "-" then set[norm] = true end
		end
	end
	return set
end

-- Cập nhật nhánh raceV3 / raceV4 chỉ dùng PATCH lên /accounts/{id}.json (xóa sạch cả dữ liệu dạng mảng cũ, không cần DELETE/PUT)
local function syncRaceNode(baseUrl, fieldName, currentRace, unlocked)
	if currentRace == "-" then return end
	local set = fetchExistingRaceSet(string.format("%s/%s.json", baseUrl, fieldName))
	if unlocked then
		set[currentRace] = true
	else
		set[currentRace] = nil
	end

	local hasAny = next(set) ~= nil
	if hasAny then
		patchJson(baseUrl .. ".json", { [fieldName] = set })
	else
		sendRawHttp(baseUrl .. ".json", "PATCH", string.format('{"%s":null}', fieldName))
	end
end

-- =========================================================================
-- NOTEPAD UI RIÊNG CHO TỪNG ACC (Hiện ngay lập tức, tương thích PC & Redfinger)
-- =========================================================================
local notepadRefs = nil
local pushStatusRef = nil

local function destroyOldNotepads()
	local places = {}
	pcall(function()
		local pg = LocalPlayer:FindFirstChild("PlayerGui")
		if pg then table.insert(places, pg) end
	end)
	if type(gethui) == "function" then
		pcall(function()
			local hui = gethui()
			if hui then table.insert(places, hui) end
		end)
	end
	pcall(function() table.insert(places, CoreGui) end)
	for _, parent in ipairs(places) do
		pcall(function()
			local old = parent:FindFirstChild("TrackStatNotepadGui")
			if old then old:Destroy() end
		end)
	end
end

-- Gắn ScreenGui an toàn từng cấp: ưu tiên PlayerGui (mở bàn phím mobile/Redfinger ổn định nhất) -> gethui -> CoreGui
local function mountScreenGui(sg)
	local pg = LocalPlayer:FindFirstChild("PlayerGui") or LocalPlayer:WaitForChild("PlayerGui", 10)
	if pg then
		local ok = pcall(function()
			sg.Parent = pg
		end)
		if ok and sg.Parent == pg then
			return "PlayerGui"
		end
	end

	if type(gethui) == "function" then
		local okH, hui = pcall(gethui)
		if okH and hui then
			local ok = pcall(function()
				sg.Parent = hui
			end)
			if ok and sg.Parent == hui then
				return "gethui"
			end
		end
	end

	local okC = pcall(function()
		sg.Parent = CoreGui
	end)
	if okC and sg.Parent == CoreGui then
		return "CoreGui"
	end

	return "mount_failed"
end

local function updateNotepadLiveInfo(levelVal, raceText, tierText, leverBool)
	if not notepadRefs then return end
	pcall(function()
		if notepadRefs.levelLabel then
			notepadRefs.levelLabel.Text = "Lv. " .. formatNumber(levelVal)
		end
		if notepadRefs.miniBtn then
			notepadRefs.miniBtn.Text = string.format("Note | %s • Lv.%s", LocalPlayer.Name, formatNumber(levelVal))
		end
		if notepadRefs.metaLabel and raceText then
			local leverTxt = leverBool and "Da gat" or "Chua gat"
			notepadRefs.metaLabel.Text = string.format("Race: %s (%s) • Gat can: %s", tostring(raceText), tostring(tierText or "V1"), leverTxt)
		end
	end)
end

local function createAccountNotepad()
	destroyOldNotepads()

	local sg = Instance.new("ScreenGui")
	sg.Name = "TrackStatNotepadGui"
	sg.ResetOnSpawn = false
	sg.IgnoreGuiInset = true
	sg.DisplayOrder = 999999
	sg.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

	local mountedWhere = mountScreenGui(sg)
	notepadStatusDbg = mountedWhere
	if mountedWhere == "mount_failed" then
		pcall(function() sg:Destroy() end)
		return
	end

	local main = Instance.new("Frame")
	main.Name = "MainFrame"
	main.Size = UDim2.new(0, 285, 0, 232)
	main.Position = UDim2.new(0, 14, 0, 68)
	main.BackgroundColor3 = Color3.fromRGB(16, 19, 27)
	main.BorderSizePixel = 0
	main.Active = true
	main.Parent = sg

	local mainCorner = Instance.new("UICorner")
	mainCorner.CornerRadius = UDim.new(0, 12)
	mainCorner.Parent = main

	local mainStroke = Instance.new("UIStroke")
	mainStroke.Color = Color3.fromRGB(59, 130, 246)
	mainStroke.Thickness = 1.4
	mainStroke.Parent = main

	-- Header kéo thả
	local header = Instance.new("Frame")
	header.Name = "Header"
	header.Size = UDim2.new(1, 0, 0, 32)
	header.BackgroundColor3 = Color3.fromRGB(22, 26, 38)
	header.BorderSizePixel = 0
	header.Parent = main

	local headerCorner = Instance.new("UICorner")
	headerCorner.CornerRadius = UDim.new(0, 12)
	headerCorner.Parent = header

	local headerMask = Instance.new("Frame")
	headerMask.Size = UDim2.new(1, 0, 0, 10)
	headerMask.Position = UDim2.new(0, 0, 1, -10)
	headerMask.BackgroundColor3 = Color3.fromRGB(22, 26, 38)
	headerMask.BorderSizePixel = 0
	headerMask.Parent = header

	local titleLbl = Instance.new("TextLabel")
	titleLbl.Size = UDim2.new(1, -72, 1, 0)
	titleLbl.Position = UDim2.new(0, 10, 0, 0)
	titleLbl.BackgroundTransparency = 1
	titleLbl.Text = "TrackStat Notepad"
	titleLbl.TextColor3 = Color3.fromRGB(243, 244, 246)
	titleLbl.Font = Enum.Font.GothamBold
	titleLbl.TextSize = 13
	titleLbl.TextXAlignment = Enum.TextXAlignment.Left
	titleLbl.Parent = header

	local minBtn = Instance.new("TextButton")
	minBtn.Size = UDim2.new(0, 26, 0, 22)
	minBtn.Position = UDim2.new(1, -58, 0.5, -11)
	minBtn.BackgroundColor3 = Color3.fromRGB(34, 42, 62)
	minBtn.Text = "-"
	minBtn.TextColor3 = Color3.fromRGB(203, 213, 225)
	minBtn.Font = Enum.Font.GothamBold
	minBtn.TextSize = 14
	minBtn.BorderSizePixel = 0
	minBtn.Parent = header
	local minCorner = Instance.new("UICorner")
	minCorner.CornerRadius = UDim.new(0, 6)
	minCorner.Parent = minBtn

	local closeBtn = Instance.new("TextButton")
	closeBtn.Size = UDim2.new(0, 26, 0, 22)
	closeBtn.Position = UDim2.new(1, -28, 0.5, -11)
	closeBtn.BackgroundColor3 = Color3.fromRGB(70, 28, 34)
	closeBtn.Text = "X"
	closeBtn.TextColor3 = Color3.fromRGB(252, 165, 165)
	closeBtn.Font = Enum.Font.GothamBold
	closeBtn.TextSize = 12
	closeBtn.BorderSizePixel = 0
	closeBtn.Parent = header
	local closeCorner = Instance.new("UICorner")
	closeCorner.CornerRadius = UDim.new(0, 6)
	closeCorner.Parent = closeBtn

	-- Thanh nhỏ khi thu gọn
	local miniBtn = Instance.new("TextButton")
	miniBtn.Name = "MiniToggle"
	miniBtn.Size = UDim2.new(0, 210, 0, 32)
	miniBtn.Position = UDim2.new(0, 14, 0, 68)
	miniBtn.BackgroundColor3 = Color3.fromRGB(16, 19, 27)
	miniBtn.Text = string.format("Note | %s • Lv.%s", LocalPlayer.Name, formatNumber(getDataValue("Level") or 0))
	miniBtn.TextColor3 = Color3.fromRGB(226, 232, 240)
	miniBtn.Font = Enum.Font.GothamBold
	miniBtn.TextSize = 12
	miniBtn.TextTruncate = Enum.TextTruncate.AtEnd
	miniBtn.BorderSizePixel = 0
	miniBtn.Visible = false
	miniBtn.Parent = sg
	local miniCorner = Instance.new("UICorner")
	miniCorner.CornerRadius = UDim.new(0, 10)
	miniCorner.Parent = miniBtn
	local miniStroke = Instance.new("UIStroke")
	miniStroke.Color = Color3.fromRGB(59, 130, 246)
	miniStroke.Thickness = 1.2
	miniStroke.Parent = miniBtn

	-- Thông tin riêng của acc: Username + Level + Race/Gạt cần
	local infoCard = Instance.new("Frame")
	infoCard.Size = UDim2.new(1, -18, 0, 48)
	infoCard.Position = UDim2.new(0, 9, 0, 39)
	infoCard.BackgroundColor3 = Color3.fromRGB(22, 26, 37)
	infoCard.BorderSizePixel = 0
	infoCard.Parent = main
	local infoCorner = Instance.new("UICorner")
	infoCorner.CornerRadius = UDim.new(0, 8)
	infoCorner.Parent = infoCard

	local userLbl = Instance.new("TextLabel")
	userLbl.Size = UDim2.new(1, -96, 0, 22)
	userLbl.Position = UDim2.new(0, 9, 0, 4)
	userLbl.BackgroundTransparency = 1
	userLbl.Text = LocalPlayer.Name
	userLbl.TextColor3 = Color3.fromRGB(248, 250, 252)
	userLbl.Font = Enum.Font.GothamBold
	userLbl.TextSize = 13
	userLbl.TextXAlignment = Enum.TextXAlignment.Left
	userLbl.TextTruncate = Enum.TextTruncate.AtEnd
	userLbl.Parent = infoCard

	local lvBadge = Instance.new("TextLabel")
	lvBadge.Size = UDim2.new(0, 82, 0, 20)
	lvBadge.Position = UDim2.new(1, -88, 0, 5)
	lvBadge.BackgroundColor3 = Color3.fromRGB(24, 48, 86)
	lvBadge.Text = "Lv. " .. formatNumber(getDataValue("Level") or 0)
	lvBadge.TextColor3 = Color3.fromRGB(96, 165, 250)
	lvBadge.Font = Enum.Font.GothamBold
	lvBadge.TextSize = 11
	lvBadge.BorderSizePixel = 0
	lvBadge.Parent = infoCard
	local lvCorner = Instance.new("UICorner")
	lvCorner.CornerRadius = UDim.new(0, 6)
	lvCorner.Parent = lvBadge

	local metaLbl = Instance.new("TextLabel")
	metaLbl.Size = UDim2.new(1, -18, 0, 17)
	metaLbl.Position = UDim2.new(0, 9, 0, 27)
	metaLbl.BackgroundTransparency = 1
	metaLbl.Text = string.format("ID: %s • Dang tai stat...", tostring(LocalPlayer.UserId))
	metaLbl.TextColor3 = Color3.fromRGB(148, 163, 184)
	metaLbl.Font = Enum.Font.Gotham
	metaLbl.TextSize = 11
	metaLbl.TextXAlignment = Enum.TextXAlignment.Left
	metaLbl.TextTruncate = Enum.TextTruncate.AtEnd
	metaLbl.Parent = infoCard

	-- Ô nhập Note
	local noteBox = Instance.new("TextBox")
	noteBox.Name = "NoteInput"
	noteBox.Size = UDim2.new(1, -18, 0, 96)
	noteBox.Position = UDim2.new(0, 9, 0, 94)
	noteBox.BackgroundColor3 = Color3.fromRGB(12, 15, 22)
	noteBox.BorderSizePixel = 0
	noteBox.Text = ""
	noteBox.PlaceholderText = "Ghi note cho acc nay..."
	noteBox.PlaceholderColor3 = Color3.fromRGB(100, 116, 139)
	noteBox.TextColor3 = Color3.fromRGB(241, 245, 249)
	noteBox.Font = Enum.Font.Gotham
	noteBox.TextSize = 13
	noteBox.MultiLine = true
	noteBox.TextWrapped = true
	noteBox.ClearTextOnFocus = false
	noteBox.TextXAlignment = Enum.TextXAlignment.Left
	noteBox.TextYAlignment = Enum.TextYAlignment.Top
	noteBox.Parent = main
	local boxCorner = Instance.new("UICorner")
	boxCorner.CornerRadius = UDim.new(0, 8)
	boxCorner.Parent = noteBox

	local boxStroke = Instance.new("UIStroke")
	boxStroke.Color = Color3.fromRGB(39, 48, 70)
	boxStroke.Thickness = 1
	boxStroke.Parent = noteBox

	local boxPad = Instance.new("UIPadding")
	boxPad.PaddingTop = UDim.new(0, 7)
	boxPad.PaddingBottom = UDim.new(0, 7)
	boxPad.PaddingLeft = UDim.new(0, 8)
	boxPad.PaddingRight = UDim.new(0, 8)
	boxPad.Parent = noteBox

	-- Hàng nút dưới cùng
	local statusLbl = Instance.new("TextLabel")
	statusLbl.Size = UDim2.new(1, -156, 0, 26)
	statusLbl.Position = UDim2.new(0, 10, 1, -33)
	statusLbl.BackgroundTransparency = 1
	statusLbl.Text = "Dang tai note..."
	statusLbl.TextColor3 = Color3.fromRGB(148, 163, 184)
	statusLbl.Font = Enum.Font.Gotham
	statusLbl.TextSize = 11
	statusLbl.TextXAlignment = Enum.TextXAlignment.Left
	statusLbl.TextTruncate = Enum.TextTruncate.AtEnd
	statusLbl.Parent = main

	local syncBtn = Instance.new("TextButton")
	syncBtn.Size = UDim2.new(0, 58, 0, 26)
	syncBtn.Position = UDim2.new(1, -142, 1, -33)
	syncBtn.BackgroundColor3 = Color3.fromRGB(26, 36, 56)
	syncBtn.Text = "Sync"
	syncBtn.TextColor3 = Color3.fromRGB(147, 197, 253)
	syncBtn.Font = Enum.Font.GothamBold
	syncBtn.TextSize = 12
	syncBtn.BorderSizePixel = 0
	syncBtn.Parent = main
	local syncCorner = Instance.new("UICorner")
	syncCorner.CornerRadius = UDim.new(0, 7)
	syncCorner.Parent = syncBtn

	local saveBtn = Instance.new("TextButton")
	saveBtn.Size = UDim2.new(0, 72, 0, 26)
	saveBtn.Position = UDim2.new(1, -78, 1, -33)
	saveBtn.BackgroundColor3 = Color3.fromRGB(37, 99, 235)
	saveBtn.Text = "Luu Note"
	saveBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
	saveBtn.Font = Enum.Font.GothamBold
	saveBtn.TextSize = 12
	saveBtn.BorderSizePixel = 0
	saveBtn.Parent = main
	local saveCorner = Instance.new("UICorner")
	saveCorner.CornerRadius = UDim.new(0, 7)
	saveCorner.Parent = saveBtn

	local lastSavedNote = ""
	local userHasTyped = false

	local function setStatus(msg, color)
		statusLbl.Text = msg
		statusLbl.TextColor3 = color or Color3.fromRGB(148, 163, 184)
	end

	local function doSaveNote()
		local txt = tostring(noteBox.Text or "")
		saveBtn.Text = "..."
		setStatus("Dang luu...", Color3.fromRGB(147, 197, 253))
		task.spawn(function()
			local ok = saveAccountNoteToFirebase(txt)
			if not sg.Parent then return end
			saveBtn.Text = "Luu Note"
			if ok then
				lastSavedNote = txt
				setStatus("Da luu len web", Color3.fromRGB(52, 211, 153))
			else
				setStatus("Loi luu Firebase!", Color3.fromRGB(248, 113, 113))
			end
		end)
	end

	saveBtn.MouseButton1Click:Connect(doSaveNote)

	noteBox.Focused:Connect(function()
		userHasTyped = true
		boxStroke.Color = Color3.fromRGB(59, 130, 246)
	end)

	noteBox.FocusLost:Connect(function()
		boxStroke.Color = Color3.fromRGB(39, 48, 70)
		if tostring(noteBox.Text or "") ~= lastSavedNote then
			doSaveNote()
		end
	end)

	syncBtn.MouseButton1Click:Connect(function()
		syncBtn.Text = "..."
		setStatus("Dang dong bo...", Color3.fromRGB(147, 197, 253))
		task.spawn(function()
			if type(pushStatusRef) == "function" then
				pcall(pushStatusRef)
			end
			local latestNote = fetchAccountNoteFromFirebase()
			if not sg.Parent then return end
			if not noteBox:IsFocused() and tostring(noteBox.Text or "") == lastSavedNote then
				noteBox.Text = latestNote
				lastSavedNote = latestNote
			end
			syncBtn.Text = "Sync"
			setStatus("Da dong bo", Color3.fromRGB(52, 211, 153))
		end)
	end)

	minBtn.MouseButton1Click:Connect(function()
		main.Visible = false
		miniBtn.Visible = true
	end)

	closeBtn.MouseButton1Click:Connect(function()
		main.Visible = false
		miniBtn.Visible = true
	end)

	miniBtn.MouseButton1Click:Connect(function()
		miniBtn.Visible = false
		main.Visible = true
	end)

	-- Kéo thả khung (PC & cảm ứng Mobile)
	local dragging = false
	local dragInput = nil
	local dragStart = nil
	local startPos = nil

	header.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			dragStart = input.Position
			startPos = main.Position
			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					dragging = false
				end
			end)
		end
	end)

	header.InputChanged:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
			dragInput = input
		end
	end)

	local dragConn = UserInputService.InputChanged:Connect(function(input)
		if not sg.Parent or not isSessionActive() then
			return
		end
		if dragging and input == dragInput and dragStart and startPos then
			local delta = input.Position - dragStart
			main.Position = UDim2.new(
				startPos.X.Scale,
				startPos.X.Offset + delta.X,
				startPos.Y.Scale,
				startPos.Y.Offset + delta.Y
			)
		end
	end)

	sg.Destroying:Connect(function()
		pcall(function() dragConn:Disconnect() end)
	end)

	-- Theo dõi Level live
	task.spawn(function()
		local data = LocalPlayer:WaitForChild("Data", 30)
		local lvObj = data and data:WaitForChild("Level", 15)
		if lvObj and sg.Parent and isSessionActive() then
			updateNotepadLiveInfo(lvObj.Value, nil, nil, nil)
			lvObj.Changed:Connect(function(newVal)
				if not sg.Parent or not isSessionActive() then return end
				updateNotepadLiveInfo(newVal, nil, nil, nil)
			end)
		end
	end)

	notepadRefs = {
		gui = sg,
		levelLabel = lvBadge,
		metaLabel = metaLbl,
		miniBtn = miniBtn,
		noteBox = noteBox,
		statusLabel = statusLbl
	}

	task.spawn(function()
		local existingNote = fetchAccountNoteFromFirebase()
		if not sg.Parent or not isSessionActive() then return end
		if not userHasTyped then
			noteBox.Text = existingNote
			lastSavedNote = existingNote
		end
		setStatus(existingNote ~= "" and "Da tai note cu" or "San sang ghi note", Color3.fromRGB(148, 163, 184))
	end)
end

-- Mở Notepad NGAY LẬP TỨC trước khi chờ Remotes/Inventory
task.spawn(function()
	local ok, err = pcall(createAccountNotepad)
	if not ok then
		notepadStatusDbg = "err:" .. tostring(err)
	end
end)

-- Chờ Data và Remotes để bắt đầu đồng bộ stat
LocalPlayer:WaitForChild("Data", 30)
local Remotes = ReplicatedStorage:WaitForChild("Remotes", 20)
CommF = Remotes and Remotes:WaitForChild("CommF_", 15)

local function unwrapRepeatedName(rawName)
	local s = tostring(rawName or "")
	s = s:gsub("^%s+", ""):gsub("%s+$", "")
	if s == "" then return "" end
	local len = #s
	if len >= 5 and len % 2 == 1 then
		local mid = math.floor(len / 2) + 1
		if s:sub(mid, mid) == "-" then
			local left = s:sub(1, mid - 1)
			local right = s:sub(mid + 1)
			if string.lower(left) == string.lower(right) then
				return left
			end
		end
	end
	return s
end

local function matchExactFruit(rawText)
	local s = tostring(rawText or "")
	s = s:gsub("<[^>]+>", "")
	s = s:gsub("^%s+", ""):gsub("%s+$", "")
	if s == "" or #s > 48 then return nil, nil end

	local inlineCount = nil
	local stripped, cnt = s:match("^(.-)%s*%(?[xX](%d+)%)?$")
	if stripped and cnt then
		s = stripped:gsub("%s+$", "")
		inlineCount = tonumber(cnt)
	end

	s = s:gsub("^[Aa]wakened%s+", "")
	s = s:gsub("%s*%(?[Aa]wakened%)?$", "")
	s = unwrapRepeatedName(s)

	local noSuffix = s:gsub("%s+[Bb]lox%s+[Ff]ruit$", ""):gsub("%s+[Ff]ruit$", "")
	noSuffix = noSuffix:gsub("^%s+", ""):gsub("%s+$", "")

	local entry = EXACT_FRUITS[string.lower(noSuffix)]
	if entry then
		return entry, inlineCount
	end
	return nil, nil
end

local function listPlayerTools()
	local names = {}
	local seen = {}
	pcall(function()
		local containers = { LocalPlayer.Character, LocalPlayer:FindFirstChild("Backpack") }
		for _, container in ipairs(containers) do
			if container then
				for _, obj in ipairs(container:GetChildren()) do
					if obj:IsA("Tool") and not seen[obj.Name] then
						seen[obj.Name] = true
						table.insert(names, obj.Name)
					end
				end
			end
		end
	end)
	return names
end

local function hasExactTool(targetName)
	local lowTarget = string.lower(targetName)
	local found = false
	pcall(function()
		local containers = { LocalPlayer:FindFirstChild("Backpack"), LocalPlayer.Character }
		for _, container in ipairs(containers) do
			if container then
				for _, obj in ipairs(container:GetChildren()) do
					if obj:IsA("Tool") and string.lower(obj.Name) == lowTarget then
						found = true
						return
					end
				end
			end
		end
	end)
	return found
end

local function hasToolOrChild(targetName)
	local lowTarget = string.lower(targetName)
	local found = false
	pcall(function()
		local bp = LocalPlayer:FindFirstChild("Backpack")
		if bp then
			for _, obj in ipairs(bp:GetChildren()) do
				if string.find(string.lower(obj.Name), lowTarget, 1, true) then
					found = true
					return
				end
			end
		end
		local char = LocalPlayer.Character
		if char then
			for _, obj in ipairs(char:GetChildren()) do
				if string.find(string.lower(obj.Name), lowTarget, 1, true) then
					found = true
					return
				end
			end
		end
	end)
	return found
end

local function getEquippedFruitFromTools()
	local eatenByTip = ""
	local eatenByRepeated = ""
	pcall(function()
		local containers = { LocalPlayer.Character, LocalPlayer:FindFirstChild("Backpack") }
		for _, container in ipairs(containers) do
			if container then
				for _, obj in ipairs(container:GetChildren()) do
					if obj:IsA("Tool") then
						local tip = string.lower(tostring(obj.ToolTip or ""))
						local rawName = tostring(obj.Name or "")
						local isPhysicalFruit = string.find(string.lower(rawName), " fruit", 1, true) ~= nil
						local entry = matchExactFruit(rawName)

						if tip == "blox fruit" and not isPhysicalFruit then
							eatenByTip = entry and entry.name or unwrapRepeatedName(rawName)
							return
						end

						if eatenByRepeated == "" and not isPhysicalFruit and string.find(rawName, "-", 1, true) and entry then
							if string.lower(unwrapRepeatedName(rawName)) ~= string.lower(rawName) then
								eatenByRepeated = entry.name
							end
						end
					end
				end
			end
		end
	end)
	if eatenByTip ~= "" then return eatenByTip, "tool_tip" end
	if eatenByRepeated ~= "" then return eatenByRepeated, "tool_pair" end
	return "", "none"
end

local function fetchAvatarUrl(userId)
	if cachedAvatarUrl ~= "" or not httpReq then
		return cachedAvatarUrl
	end
	pcall(function()
		local res = httpReq({
			Url = string.format(
				"https://thumbnails.roblox.com/v1/users/avatar-headshot?userIds=%s&size=150x150&format=Png&isCircular=false",
				tostring(userId)
			),
			Method = "GET"
		})
		local body = res and (res.Body or res.body)
		if type(body) == "string" and body ~= "" then
			local decoded = HttpService:JSONDecode(body)
			if decoded and type(decoded.data) == "table" and decoded.data[1] and decoded.data[1].imageUrl then
				cachedAvatarUrl = tostring(decoded.data[1].imageUrl)
			end
		end
	end)
	return cachedAvatarUrl
end

local function checkGodhuman()
	if hasToolOrChild("Godhuman") then
		return true, "tool"
	end
	local res, ok = safeInvoke("BuyGodhuman", true)
	if res == 1 or res == "1" or res == true then
		return true, "remote"
	end
	return false, ok and tostring(res) or "nil"
end

local function parseCountFromText(txt)
	local s = tostring(txt or ""):gsub("<[^>]+>", ""):gsub("^%s+", ""):gsub("%s+$", "")
	local c = s:match("^[xX]?(%d+)$")
	if c then return tonumber(c) end
	local c2 = s:match("^[xX](%d+)%s*/")
	if c2 then return tonumber(c2) end
	return nil
end

local function scanInventoryGui(addFruitFn, checkSpecialFn)
	local hits = 0
	local rootsFound = {}
	local samples = {}
	local sampleSeen = {}

	local function pushSample(s)
		if #samples >= 6 then return end
		local clean = tostring(s or ""):gsub("%s+", " "):sub(1, 24)
		if clean ~= "" and not sampleSeen[clean] then
			sampleSeen[clean] = true
			table.insert(samples, clean)
		end
	end

	local function isTemplateOrHiddenTile(obj)
		local nLow = string.lower(tostring(obj.Name or ""))
		if string.find(nLow, "template", 1, true)
			or string.find(nLow, "example", 1, true)
			or string.find(nLow, "placeholder", 1, true)
			or string.find(nLow, "sample", 1, true) then
			return true
		end
		if obj:IsA("GuiObject") and obj.Visible == false then
			return true
		end
		return false
	end

	local function hasTemplateAncestor(obj, stopRoot)
		local cur = obj
		while cur and cur ~= stopRoot do
			local nLow = string.lower(tostring(cur.Name or ""))
			if string.find(nLow, "template", 1, true) or string.find(nLow, "example", 1, true) then
				return true
			end
			cur = cur.Parent
		end
		return false
	end

	local function inspectTile(tile, root)
		if isTemplateOrHiddenTile(tile) or hasTemplateAncestor(tile, root) then
			return
		end

		local tileTexts = {}
		local foundCount = nil
		local isShopTile = false
		local fruitMatch = nil
		local specialHit = false

		local function examineString(str)
			local s = tostring(str or ""):gsub("<[^>]+>", ""):gsub("^%s+", ""):gsub("%s+$", "")
			if s == "" or #s > 50 then return end
			local low = string.lower(s)

			if string.find(low, "robux", 1, true)
				or string.find(low, "buy", 1, true)
				or string.find(low, "gift", 1, true)
				or string.find(low, "permanent", 1, true)
				or string.find(low, "in stock", 1, true)
				or string.find(low, "out of stock", 1, true) then
				isShopTile = true
				return
			end

			local cnt = parseCountFromText(s)
			if cnt ~= nil then
				if foundCount == nil or cnt > foundCount then
					foundCount = cnt
				end
				return
			end

			local fEntry, inlineCnt = matchExactFruit(s)
			if fEntry then
				fruitMatch = fEntry
				if inlineCnt and (foundCount == nil or inlineCnt > foundCount) then
					foundCount = inlineCnt
				end
			end

			if checkSpecialFn(s) then
				specialHit = true
			end

			table.insert(tileTexts, s)
		end

		examineString(tile.Name)
		for _, desc in ipairs(tile:GetDescendants()) do
			if not isTemplateOrHiddenTile(desc) then
				if desc:IsA("TextLabel") or desc:IsA("TextButton") then
					examineString(desc.Text)
				end
				if desc.Name ~= "" and desc.Name ~= "TextLabel" and desc.Name ~= "Frame" and desc.Name ~= "ImageLabel" then
					examineString(desc.Name)
				end
			end
		end

		if isShopTile then return end
		if foundCount ~= nil and foundCount <= 0 then return end

		if fruitMatch then
			addFruitFn(fruitMatch.name, foundCount or 1, fruitMatch.rarity)
			hits = hits + 1
		elseif specialHit then
			hits = hits + 1
		elseif #tileTexts > 0 then
			pushSample(tileTexts[1])
		end
	end

	pcall(function()
		local pg = LocalPlayer:FindFirstChild("PlayerGui")
		if not pg then return end

		local targets = {}
		local targetSet = {}
		local function addTarget(obj)
			if targetSet[obj] then return end
			targetSet[obj] = true
			table.insert(targets, obj)
			if #rootsFound < 5 then
				table.insert(rootsFound, obj.Name)
			end
		end

		for _, sg in ipairs(pg:GetChildren()) do
			local lowSg = string.lower(sg.Name)
			if string.find(lowSg, "inventory", 1, true) then
				addTarget(sg)
			elseif sg.Name == "Main" then
				for _, child in ipairs(sg:GetChildren()) do
					local lowC = string.lower(child.Name)
					if string.find(lowC, "inventory", 1, true) then
						addTarget(child)
					end
				end
			end
		end

		for _, root in ipairs(targets) do
			local scannedTiles = false
			for _, desc in ipairs(root:GetDescendants()) do
				if desc:IsA("ScrollingFrame") then
					for _, child in ipairs(desc:GetChildren()) do
						if child:IsA("GuiObject") then
							scannedTiles = true
							inspectTile(child, root)
						end
					end
				end
			end

			if not scannedTiles then
				for _, desc in ipairs(root:GetDescendants()) do
					if not isTemplateOrHiddenTile(desc) and not hasTemplateAncestor(desc, root) then
						local str = (desc:IsA("TextLabel") or desc:IsA("TextButton")) and desc.Text or desc.Name
						local fEntry, inlineCnt = matchExactFruit(str)
						if fEntry then
							addFruitFn(fEntry.name, inlineCnt or 1, fEntry.rarity)
							hits = hits + 1
						elseif checkSpecialFn(str) then
							hits = hits + 1
						elseif desc:IsA("TextLabel") and str ~= "" and #str <= 24 then
							pushSample(str)
						end
					end
				end
			end
		end
	end)

	local rootTag = #rootsFound > 0 and table.concat(rootsFound, ",") or "none"
	local sampleTag = #samples > 0 and ("|" .. table.concat(samples, ",")) or ""
	return hits, string.format("%d(%s%s)", hits, rootTag, sampleTag)
end

local function scanClientMemory(addFruitFn, checkSpecialFn)
	if type(getgc) ~= "function" then
		return 0, "no_getgc"
	end

	local ok, gcList = pcall(getgc, true)
	if not ok or type(gcList) ~= "table" then
		return 0, "gc_err"
	end

	local totalGc = #gcList
	local tableCount = 0
	local arrHits = 0
	local dictHits = 0
	local maxScan = math.min(totalGc, 100000)

	for i = 1, maxScan do
		local tbl = gcList[i]
		if type(tbl) == "table" then
			tableCount = tableCount + 1

			local first = rawget(tbl, 1)
			if type(first) == "table" then
				local fName = rawget(first, "Name") or rawget(first, "name")
				local fType = rawget(first, "Type") or rawget(first, "type")
				if type(fName) == "string" and (fType == nil or (type(fType) == "string" and VALID_INV_TYPES[string.lower(fType)])) then
					local len = #tbl
					local isShop = (rawget(first, "Robux") ~= nil or rawget(first, "Cost") ~= nil or rawget(first, "Price") ~= nil or rawget(first, "OnSale") ~= nil)
					local hasOwnedMarker = (rawget(first, "Count") ~= nil or rawget(first, "count") ~= nil or rawget(first, "Equipped") ~= nil or rawget(first, "Mastery") ~= nil)
					if not isShop and hasOwnedMarker and len >= 1 and len <= 500 then
						local fruitEntries = 0
						local validEntries = 0
						for j = 1, len do
							local it = rawget(tbl, j)
							if type(it) == "table" then
								local n = rawget(it, "Name") or rawget(it, "name")
								if type(n) == "string" then
									local c = rawget(it, "Count") or rawget(it, "count")
									if c == nil or (type(c) == "number" and c > 0) then
										validEntries = validEntries + 1
										local t = tostring(rawget(it, "Type") or rawget(it, "type") or "")
										local lowT = string.lower(t)
										if lowT == "blox fruit" or lowT == "bloxfruit" or lowT == "fruit" or matchExactFruit(n) then
											fruitEntries = fruitEntries + 1
										end
									end
								end
							end
						end
						if validEntries >= 1 and fruitEntries <= 44 then
							for j = 1, len do
								local it = rawget(tbl, j)
								if type(it) == "table" then
									local n = rawget(it, "Name") or rawget(it, "name")
									local t = tostring(rawget(it, "Type") or rawget(it, "type") or "")
									local c = tonumber(rawget(it, "Count") or rawget(it, "count"))
									local r = tonumber(rawget(it, "Rarity") or rawget(it, "rarity")) or -1
									if type(n) == "string" and (c == nil or c > 0) then
										arrHits = arrHits + 1
										checkSpecialFn(n)
										local lowT = string.lower(t)
										local fEntry = matchExactFruit(n)
										if fEntry and (lowT == "" or lowT == "blox fruit" or lowT == "bloxfruit" or lowT == "fruit") then
											addFruitFn(fEntry.name, c or 1, r >= 0 and r or fEntry.rarity)
										end
									end
								end
							end
						end
					end
				end
			elseif first == nil then
				local matchedFruits = 0
				local matchedSpecials = 0
				local keyCount = 0
				local looksLikeShop = false
				local validValues = true

				for k, v in pairs(tbl) do
					keyCount = keyCount + 1
					if keyCount > 300 then
						validValues = false
						break
					end
					if type(k) ~= "string" then
						validValues = false
						break
					end
					if type(v) == "number" then
						if v < 0 or v > 99999 or v ~= math.floor(v) then
							validValues = false
							break
						end
						if v >= 1 then
							if matchExactFruit(k) then
								matchedFruits = matchedFruits + 1
							else
								local lk = string.lower(k)
								if string.find(lk, "cursed dual katana", 1, true)
									or string.find(lk, "mirror fractal", 1, true)
									or string.find(lk, "valkyrie helm", 1, true)
									or string.find(lk, "soul guitar", 1, true)
									or string.find(lk, "skull guitar", 1, true) then
									matchedSpecials = matchedSpecials + 1
								end
							end
						end
					elseif type(v) == "table" then
						if rawget(v, "Robux") ~= nil or rawget(v, "Price") ~= nil or rawget(v, "Cost") ~= nil or rawget(v, "OnSale") ~= nil then
							looksLikeShop = true
							break
						end
						local cnt = tonumber(rawget(v, "Count") or rawget(v, "count") or rawget(v, "Amount"))
						if cnt and cnt >= 1 and cnt <= 99999 then
							if matchExactFruit(k) then
								matchedFruits = matchedFruits + 1
							else
								local lk = string.lower(k)
								if string.find(lk, "cursed dual katana", 1, true)
									or string.find(lk, "mirror fractal", 1, true)
									or string.find(lk, "valkyrie helm", 1, true)
									or string.find(lk, "soul guitar", 1, true)
									or string.find(lk, "skull guitar", 1, true) then
									matchedSpecials = matchedSpecials + 1
								end
							end
						end
					end
				end

				if validValues and not looksLikeShop and matchedFruits <= 44 and (matchedFruits >= 1 or matchedSpecials >= 1) then
					for k, v in pairs(tbl) do
						local cnt = type(v) == "number" and v or (type(v) == "table" and tonumber(rawget(v, "Count") or rawget(v, "count") or rawget(v, "Amount")) or 0)
						if cnt >= 1 and cnt <= 99999 then
							dictHits = dictHits + 1
							checkSpecialFn(k)
							local fEntry = matchExactFruit(k)
							if fEntry then
								addFruitFn(fEntry.name, cnt, fEntry.rarity)
							end
						end
					end
				end
			end
		end
	end

	return arrHits + dictHits, string.format("n=%d(t=%d),arr=%d,dict=%d", totalGc, tableCount, arrHits, dictHits)
end

local function parseInventory()
	local fruitMap = {}
	local hasCdk = hasToolOrChild("Cursed Dual Katana")
	local hasSoulGuitar = hasToolOrChild("Soul Guitar") or hasToolOrChild("Skull Guitar")
	local hasMirrorFractal = hasToolOrChild("Mirror Fractal")
	local hasValkyrieHelm = hasToolOrChild("Valkyrie Helm") or hasToolOrChild("Valkyrie")
	local equippedFruitFromInv = ""
	local remoteItemsSeen = 0
	local invStatus = "skip"
	local fInvStatus = "skip"
	local gcStatus = "skip"
	local guiHits = 0
	local guiStatus = "0"

	local function checkSpecialName(rawName)
		local low = string.lower(tostring(rawName or ""))
		if low == "" then return false end
		local matched = false
		if string.find(low, "cursed dual katana", 1, true) or string.find(low, "curseddualkatana", 1, true) or low == "cdk" then
			hasCdk = true
			matched = true
		end
		if string.find(low, "soul guitar", 1, true) or string.find(low, "skull guitar", 1, true) or string.find(low, "soulguitar", 1, true) then
			hasSoulGuitar = true
			matched = true
		end
		if string.find(low, "mirror fractal", 1, true) or string.find(low, "mirrorfractal", 1, true) then
			hasMirrorFractal = true
			matched = true
		end
		if string.find(low, "valkyrie helm", 1, true) or string.find(low, "valkyriehelm", 1, true) or low == "valkyrie" then
			hasValkyrieHelm = true
			matched = true
		end
		return matched
	end

	local function addFruit(rawName, count, rarity)
		local fEntry, inlineCnt = matchExactFruit(rawName)
		if not fEntry then return end
		local clean = fEntry.name
		local key = string.lower(clean)
		local c = tonumber(count) or inlineCnt or 1
		if c < 1 then c = 1 end
		local r = (tonumber(rarity) and tonumber(rarity) >= 0) and tonumber(rarity) or fEntry.rarity
		local isMyth = (r == 4)
		local isLeg = (r == 3)

		local existing = fruitMap[key]
		if not existing then
			fruitMap[key] = {
				name = clean,
				count = c,
				rarity = r,
				isMyth = isMyth,
				isLeg = isLeg
			}
		else
			if c > existing.count then existing.count = c end
			if r > existing.rarity then existing.rarity = r end
			existing.isMyth = existing.isMyth or isMyth
			existing.isLeg = (not existing.isMyth) and (existing.isLeg or isLeg)
		end
	end

	local function inspectEntry(key, val, fromFruitEndpoint, depth)
		depth = depth or 0
		if depth > 4 then return end

		if type(val) == "table" then
			local rawName = val.Name or val.name or val.DisplayName or val.ItemName or val.Fruit or val.fruit
			local name = tostring(rawName or (type(key) == "string" and key or ""))
			local itemType = string.lower(tostring(val.Type or val.type or val.Category or val.category or ""))
			local count = tonumber(val.Count or val.count or val.Amount or val.amount or val.Quantity or 1) or 1
			local rarity = tonumber(val.Rarity or val.rarity or -1) or -1

			if rawName == nil and val.Type == nil and val.type == nil and val.Count == nil then
				local keyLow = string.lower(tostring(key or ""))
				local subIsFruit = fromFruitEndpoint or string.find(keyLow, "fruit", 1, true) ~= nil
				for subK, subV in pairs(val) do
					inspectEntry(subK, subV, subIsFruit, depth + 1)
				end
				return
			end

			remoteItemsSeen = remoteItemsSeen + 1
			checkSpecialName(name)

			local isFruitEntry = fromFruitEndpoint or itemType == "blox fruit" or itemType == "bloxfruit" or itemType == "fruit"
			if isFruitEntry or itemType == "" then
				addFruit(name, count, rarity)
				if val.Equipped == true or val.equipped == true then
					local fEntry = matchExactFruit(name)
					if fEntry then
						equippedFruitFromInv = fEntry.name
					end
				end
			end
		elseif type(key) == "string" and (type(val) == "number" or val == true) then
			remoteItemsSeen = remoteItemsSeen + 1
			checkSpecialName(key)
			addFruit(key, type(val) == "number" and val or 1, -1)
		elseif type(val) == "string" and val ~= "" then
			remoteItemsSeen = remoteItemsSeen + 1
			checkSpecialName(val)
			addFruit(val, 1, -1)
		end
	end

	local inv, ok1, err1 = safeInvoke("getInventory")
	if not ok1 then
		inv, ok1, err1 = safeInvoke("GetInventory")
	end
	if ok1 and type(inv) == "table" then
		local n1 = 0
		for k, v in pairs(inv) do
			n1 = n1 + 1
			inspectEntry(k, v, false, 0)
		end
		invStatus = "ok(" .. tostring(n1) .. ")"
	else
		invStatus = "fail(" .. tostring(err1) .. ")"
	end

	task.wait(0.2)

	local fruitInv, ok2, err2 = safeInvoke("getInventoryFruits")
	if ok2 and type(fruitInv) == "table" then
		local n2 = 0
		for k, v in pairs(fruitInv) do
			n2 = n2 + 1
			inspectEntry(k, v, true, 0)
		end
		fInvStatus = "ok(" .. tostring(n2) .. ")"
	else
		fInvStatus = "fail(" .. tostring(err2) .. ")"
	end

	guiHits, guiStatus = scanInventoryGui(addFruit, checkSpecialName)

	local gcHits = 0
	if remoteItemsSeen == 0 then
		gcHits, gcStatus = scanClientMemory(addFruit, checkSpecialName)
	end

	pcall(function()
		local char = LocalPlayer.Character
		if char then
			for _, desc in ipairs(char:GetDescendants()) do
				checkSpecialName(desc.Name)
			end
		end
		local data = LocalPlayer:FindFirstChild("Data")
		if data then
			for _, desc in ipairs(data:GetDescendants()) do
				checkSpecialName(desc.Name)
				if desc:IsA("StringValue") then
					checkSpecialName(desc.Value)
				end
			end
		end
	end)

	local fruitsArr = {}
	local mythicalCount = 0
	local legendaryCount = 0
	for _, entry in pairs(fruitMap) do
		if entry.isMyth then
			mythicalCount = mythicalCount + entry.count
		elseif entry.isLeg then
			legendaryCount = legendaryCount + entry.count
		end
		table.insert(fruitsArr, entry)
	end

	table.sort(fruitsArr, function(a, b)
		if a.rarity ~= b.rarity then
			return a.rarity > b.rarity
		end
		return a.name < b.name
	end)

	local fruitsList = {}
	for _, f in ipairs(fruitsArr) do
		local label = f.count > 1 and string.format("%s x%d", f.name, f.count) or f.name
		table.insert(fruitsList, label)
	end

	local loaded = (remoteItemsSeen > 0) or (gcHits > 0) or (guiHits > 0)

	return {
		invLoaded = loaded,
		fruits = fruitsList,
		mythicalCount = mythicalCount,
		legendaryCount = legendaryCount,
		cdk = hasCdk,
		soulGuitar = hasSoulGuitar,
		mirrorFractal = hasMirrorFractal,
		valkyrieHelm = hasValkyrieHelm,
		equippedFruit = equippedFruitFromInv,
		debugText = string.format(
			"inv=%s | fInv=%s | gui=%s | gc=%s | fruits=%d",
			invStatus, fInvStatus, guiStatus, gcStatus, #fruitsList
		)
	}
end

-- Nhận diện chặt V4 / V3 / Gạt cần (chống dương tính giả 100%):
-- 1) V4: chỉ true khi Level >= 1500 và thật sự có Tool "Awakening"
-- 2) Gạt cần: KHÔNG tin CheckTempleDoor một mình; chỉ true khi RaceV4Progress("Check") >= 4 (hoặc đã V4 tộc không phải Draco)
-- 3) V3: chỉ true khi đã V4, hoặc có đúng Tool skill V3, hoặc (có node Evolved + Alchemist == -2 cho tộc gốc + Wenlocktoad == -2)
-- 4) V2 và V1 đều quy về "V1"
local function detectRaceAndLever(levelNum)
	local currentRace = normalizeRace(getDataValue("Race"))
	if currentRace == "-" then
		return "-", "V1", false, false, false, "no_race"
	end

	local lv = tonumber(levelNum) or 0
	local hasV3 = false
	local hasV4 = false
	local pullLever = false
	local v3Reason = "none"
	local v4Reason = "none"
	local leverReason = "none"

	-- Kiểm tra node Evolved dưới Data.Race (V1 không có Evolved; V2/V3/V4 mới có)
	local hasEvolvedNode = false
	pcall(function()
		local raceObj = LocalPlayer:FindFirstChild("Data") and LocalPlayer.Data:FindFirstChild("Race")
		if raceObj and raceObj:FindFirstChild("Evolved") ~= nil then
			hasEvolvedNode = true
		end
	end)

	-- 1. V4: chỉ xác nhận khi Level >= 1500 và có đúng Tool "Awakening"
	if lv >= 1500 and hasExactTool("Awakening") then
		hasV4 = true
		v4Reason = "awakening_tool"
	else
		v4Reason = "no_awakening"
	end

	-- 2. Gạt cần Temple of Time: chỉ xác nhận bằng RaceV4Progress("Check") >= 4 hoặc đã V4 (không phải Draco)
	if lv >= 1500 then
		if hasV4 and currentRace ~= "Draco" then
			pullLever = true
			leverReason = "v4_" .. currentRace
		else
			task.wait(0.15)
			local progRes, progOk = safeInvoke("RaceV4Progress", "Check")
			task.wait(0.1)
			local doorRes = safeInvoke("CheckTempleDoor")

			if progOk and type(progRes) == "number" and progRes >= 4 then
				pullLever = true
				leverReason = string.format("prog=%s,door=%s", tostring(progRes), tostring(doorRes))
			else
				pullLever = false
				leverReason = string.format("prog=%s,door=%s", tostring(progRes), tostring(doorRes))
			end
		end
	else
		leverReason = "lv<1500"
	end

	-- 3. V3: bắt buộc phải vượt qua điều kiện V2 (hasEvolvedNode + Alchemist == -2 với tộc gốc) mới kiểm tra Wenlocktoad == -2
	if hasV4 then
		hasV3 = true
		v3Reason = "from_v4"
	elseif lv >= 1000 then
		local v3Skill = V3_ABILITY_BY_RACE[currentRace]
		if v3Skill and hasExactTool(v3Skill) then
			hasV3 = true
			v3Reason = "tool:" .. v3Skill
		elseif not hasEvolvedNode then
			hasV3 = false
			v3Reason = "v1(no_ev)"
		else
			local isV2Confirmed = true
			local alcRes = "skip"
			if BASE_RACES[currentRace] then
				task.wait(0.15)
				local aCheck, aOk = safeInvoke("Alchemist", "1")
				alcRes = tostring(aCheck)
				if not (aOk and (aCheck == -2 or aCheck == "-2")) then
					isV2Confirmed = false
				end
			end

			if isV2Confirmed then
				task.wait(0.15)
				local wCheck, wOk = safeInvoke("Wenlocktoad", "1")
				if wOk and (wCheck == -2 or wCheck == "-2") then
					hasV3 = true
					v3Reason = string.format("ev+alc=%s+w=-2", alcRes)
				else
					hasV3 = false
					v3Reason = string.format("v1(ev+alc=%s,w=%s)", alcRes, tostring(wCheck))
				end
			else
				hasV3 = false
				v3Reason = string.format("v1(ev_only,alc=%s)", alcRes)
			end
		end
	else
		v3Reason = "lv<1000"
	end

	local raceTier = hasV4 and "V4" or (hasV3 and "V3" or "V1")
	local raceDbg = string.format("tier=%s | v3=%s | v4=%s | lever=%s", raceTier, v3Reason, v4Reason, leverReason)
	return currentRace, raceTier, hasV3, hasV4, pullLever, raceDbg
end

local function pushStatus()
	if not httpReq or not isSessionActive() then return end
	local myId = tostring(LocalPlayer.UserId)
	local baseUrl = string.format("%s/accounts/%s", FIREBASE_URL, myId)

	local levelNum = tonumber(getDataValue("Level") or 0) or 0
	local invInfo = parseInventory()
	task.wait(0.15)
	local currentRace, raceTier, hasV3, hasV4, pullLever, raceDbg = detectRaceAndLever(levelNum)
	task.wait(0.15)
	local hasGodhuman, ghDbg = checkGodhuman()
	local avatarUrl = fetchAvatarUrl(LocalPlayer.UserId)

	-- Cập nhật trực tiếp lên Notepad trong game
	updateNotepadLiveInfo(levelNum, currentRace, raceTier, pullLever)

	local rawDfData = tostring(getDataValue("DevilFruit") or "")
	local dfSource = "none"
	local equippedFruit = ""

	if rawDfData ~= "" then
		local dfEntry = matchExactFruit(rawDfData)
		equippedFruit = dfEntry and dfEntry.name or unwrapRepeatedName(rawDfData)
		dfSource = "data:" .. rawDfData
	end

	if equippedFruit == "" then
		local toolFruit, toolSrc = getEquippedFruitFromTools()
		if toolFruit ~= "" then
			equippedFruit = toolFruit
			dfSource = toolSrc .. ":" .. toolFruit
		end
	end

	if equippedFruit == "" and invInfo.equippedFruit ~= "" then
		equippedFruit = invInfo.equippedFruit
		dfSource = "inv:" .. invInfo.equippedFruit
	end

	if equippedFruit == "" then
		equippedFruit = "-"
	end

	local bountyVal = 0
	pcall(function()
		local ls = LocalPlayer:FindFirstChild("leaderstats")
		local bh = ls and ls:FindFirstChild("Bounty/Honor")
		if bh then
			bountyVal = tonumber(bh.Value) or 0
		end
	end)

	local toolsList = listPlayerTools()
	local toolsDbg = #toolsList > 0 and table.concat(toolsList, ",") or "none"

	local fullDebug = string.format(
		"%s | df=%s | %s | gh=%s | ui=%s | tools=%s",
		invInfo.debugText, dfSource, raceDbg, tostring(ghDbg), tostring(notepadStatusDbg), toolsDbg
	)

	local payload = {
		userId = LocalPlayer.UserId,
		username = LocalPlayer.Name,
		level = levelNum,
		beli = tonumber(getDataValue("Beli") or 0) or 0,
		fragments = tonumber(getDataValue("Fragments") or 0) or 0,
		bounty = bountyVal,
		race = currentRace,
		raceTier = raceTier,
		devilFruit = equippedFruit,
		godhuman = hasGodhuman,
		pullLever = pullLever,
		invDebug = fullDebug,
		status = "Online",
		uptime = os.time() - startTime,
		lastSeen = os.time()
	}

	if avatarUrl ~= "" then
		payload.avatarUrl = avatarUrl
	end

	if invInfo.invLoaded then
		payload.fruits = invInfo.fruits
		payload.mythicalCount = invInfo.mythicalCount
		payload.legendaryCount = invInfo.legendaryCount
		payload.cdk = invInfo.cdk
		payload.soulGuitar = invInfo.soulGuitar
		payload.mirrorFractal = invInfo.mirrorFractal
		payload.valkyrieHelm = invInfo.valkyrieHelm
	else
		if invInfo.cdk then payload.cdk = true end
		if invInfo.soulGuitar then payload.soulGuitar = true end
		if invInfo.mirrorFractal then payload.mirrorFractal = true end
		if invInfo.valkyrieHelm then payload.valkyrieHelm = true end
	end

	patchJson(baseUrl .. ".json", payload)

	-- Đồng bộ và tự xóa sạch nhánh raceV3 / raceV4 cũ (kể cả dạng mảng cũ) bằng PATCH
	if currentRace ~= "-" then
		syncRaceNode(baseUrl, "raceV3", currentRace, hasV3)
		syncRaceNode(baseUrl, "raceV4", currentRace, hasV4)
	end
end

pushStatusRef = pushStatus

task.spawn(function()
	local waited = 0
	while isSessionActive() and (not LocalPlayer.Team or not LocalPlayer.Character) and waited < 20 do
		task.wait(1)
		waited = waited + 1
	end
	if not isSessionActive() then return end
	task.wait(2)
	pcall(pushStatus)
	task.wait(12)
	while isSessionActive() do
		pcall(pushStatus)
		task.wait(SEND_INTERVAL)
	end
end)
