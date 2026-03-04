local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "ULTRA HUB V41 - FULL RESTORE",
   LoadingTitle = "Nexus Core - System Recovery",
   LoadingSubtitle = "Restoring all functions...",
   ConfigurationSaving = { Enabled = false },
   Discord = { Enabled = false },
   KeySystem = false 
})

-- Global States
_G.SlapAll = false
_G.SlapAura = false
_G.AntiVoid = false
_G.BringMode = false
_G.SpinMode = false
_G.VelocityEnabled = false
_G.ClickFlingTarget = nil
_G.Selected = nil

local currentDir = {-2.557, 0.000, -3.075}
local pInputText = "100"

-- Persistent Slap Function
local function DoSlap(target, powerOverride)
    if not target or not target.Character then return end
    local lp = game.Players.LocalPlayer
    local char = lp.Character
    if not char then return end

    local tool = char:FindFirstChild("Slap") or char:FindFirstChild("Normal Slap") or char:FindFirstChildOfClass("Tool")
    local ev = tool and (tool:FindFirstChild("Event") or (tool:FindFirstChild("Events") and tool.Events:FindFirstChild("Slap")))
    
    if ev then
        local p = powerOverride or tonumber(pInputText) or 100
        local dir = {currentDir[1], currentDir[2], currentDir[3]}
        
        if _G.BringMode then
            local diff = (char.HumanoidRootPart.Position - target.Character.HumanoidRootPart.Position).Unit
            dir = {diff.X * 100, diff.Y * 100, diff.Z * 100}
        elseif _G.SpinMode then
            local rot = tick() * 25
            dir = {math.sin(rot) * 100, 0, math.cos(rot) * 100}
        end
        
        ev:FireServer("slash", target.Character, vector.create(dir[1]*(p/10), dir[2]*(p/10), dir[3]*(p/10)))
    end
end

-- COMBAT TAB (8932043908)
local TabAttack = Window:CreateTab("COMBAT", 8932043908) 

TabAttack:CreateInput({
   Name = "Power Multiplier",
   PlaceholderText = "100",
   Callback = function(Text) pInputText = Text end,
})

TabAttack:CreateButton({
   Name = "Get [CLICK FLING] Tool",
   Callback = function()
      local tool = Instance.new("Tool")
      tool.Name = "CLICK FLING"
      tool.RequiresHandle = false
      tool.Parent = game.Players.LocalPlayer.Backpack
      tool.Activated:Connect(function()
         local mouse = game.Players.LocalPlayer:GetMouse()
         local target = mouse.Target
         if target and target.Parent:FindFirstChild("Humanoid") then
            local plr = game.Players:GetPlayerFromCharacter(target.Parent)
            if plr and plr ~= game.Players.LocalPlayer then
                _G.ClickFlingTarget = (_G.ClickFlingTarget == plr) and nil or plr
                if _G.ClickFlingTarget then
                    local h = Instance.new("Highlight", target.Parent)
                    h.Name = "FlingHighlight"
                    h.FillColor = Color3.fromRGB(255, 0, 0)
                elseif target.Parent:FindFirstChild("FlingHighlight") then
                    target.Parent.FlingHighlight:Destroy()
                end
            end
         end
      end)
   end,
})

TabAttack:CreateSection("Directions")
TabAttack:CreateButton({ Name = "Forward", Callback = function() currentDir = {0, 0, -100} end })
TabAttack:CreateButton({ Name = "Upward", Callback = function() currentDir = {0, 100, 0} end })
TabAttack:CreateButton({ Name = "Downward", Callback = function() currentDir = {0, -100, 0} end })
TabAttack:CreateButton({ Name = "Left", Callback = function() currentDir = {-100, 0, 0} end })
TabAttack:CreateButton({ Name = "Right", Callback = function() currentDir = {100, 0, 0} end })

-- PLAYER TAB (8932049774)
local TabPlayer = Window:CreateTab("PLAYER", 8932049774)

TabPlayer:CreateToggle({
   Name = "Mass Slap (All Server)",
   CurrentValue = false,
   Callback = function(v) _G.SlapAll = v end,
})

TabPlayer:CreateToggle({
   Name = "Slap Aura (Nearby)",
   CurrentValue = false,
   Callback = function(v) _G.SlapAura = v end,
})

TabPlayer:CreateToggle({
   Name = "Bring Mode (Pull)",
   CurrentValue = false,
   Callback = function(v) _G.BringMode = v end,
})

TabPlayer:CreateToggle({
   Name = "Spin Mode (Chaos)",
   CurrentValue = false,
   Callback = function(v) _G.SpinMode = v end,
})

TabPlayer:CreateToggle({
   Name = "Void Protection",
   CurrentValue = false,
   Callback = function(v) _G.AntiVoid = v end,
})

TabPlayer:CreateToggle({
   Name = "Speed Boost",
   CurrentValue = false,
   Callback = function(v) 
      _G.VelocityEnabled = v
      if game.Players.LocalPlayer.Character then 
         game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = v and 60 or 16 
      end 
   end,
})

-- TARGETS TAB (10318883757)
local TabTarget = Window:CreateTab("TARGETS", 10318883757)

TabTarget:CreateToggle({
   Name = "Auto-Slap Selected",
   CurrentValue = false,
   Callback = function(v) _G.AutoSlapSelected = v end,
})

local TargetDropdown = TabTarget:CreateDropdown({
   Name = "Select Target Player",
   Options = {"None"},
   CurrentOption = {"None"},
   Callback = function(Option)
      _G.Selected = game.Players:FindFirstChild(Option[1])
   end,
})

-- Dynamic Refresh
task.spawn(function()
   while task.wait(3) do
      local plrs = {"None"}
      for _, v in pairs(game.Players:GetPlayers()) do
         if v ~= game.Players.LocalPlayer then table.insert(plrs, v.Name) end
      end
      TargetDropdown:Refresh(plrs)
   end
end)

-- MAIN LOOP
task.spawn(function()
    while task.wait(0.01) do
        local lp = game.Players.LocalPlayer
        local char = lp.Character
        if not char or not char:FindFirstChild("HumanoidRootPart") then continue end
        
        -- 1. CLICK FLING (10M Power Loop)
        if _G.ClickFlingTarget and _G.ClickFlingTarget.Character then
           DoSlap(_G.ClickFlingTarget, 10000000)
        end

        -- 2. ALL SERVER
        if _G.SlapAll then 
            for _, p in pairs(game.Players:GetPlayers()) do if p ~= lp then DoSlap(p) end end
        end

        -- 3. SELECTED TARGET
        if _G.AutoSlapSelected and _G.Selected then
            DoSlap(_G.Selected)
        end
        
        -- 4. AURA
        if _G.SlapAura then
            for _, p in pairs(game.Players:GetPlayers()) do
                if p ~= lp and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                    if (char.HumanoidRootPart.Position - p.Character.HumanoidRootPart.Position).Magnitude < 20 then
                        DoSlap(p)
                    end
                end
            end
        end

        -- 5. ANTI-VOID
        local av = workspace:FindFirstChild("AVP") or Instance.new("Part", workspace)
        if av.Name ~= "AVP" then av.Name = "AVP"; av.Size = Vector3.new(2048,1,2048); av.Transparency = 1; av.Anchored = true end
        av.Position = Vector3.new(char.HumanoidRootPart.Position.X, -15, char.HumanoidRootPart.Position.Z)
        av.CanCollide = _G.AntiVoid or false
    end
end)

Rayfield:Notify({
   Title = "System Restored",
   Content = "All functions are now visible and active.",
   Duration = 5,
   Image = 8932043908,
})
