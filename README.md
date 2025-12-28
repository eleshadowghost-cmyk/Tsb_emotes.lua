# Tsb_emotes.lua
Emotes para tsb
-- TSB / UNIVERSAL EMOTES SCRIPT
-- Funciona en Delta iOS
-- Visible: TU personaje (otros te ven)

local player = game.Players.LocalPlayer
local char = player.Character or player.CharacterAdded:Wait()
local humanoid = char:WaitForChild("Humanoid")

-- LIMPIAR EMOTE ANTERIOR
local currentAnim

local function playEmote(animationId)
    if currentAnim then
        currentAnim:Stop()
        currentAnim:Destroy()
    end

    local anim = Instance.new("Animation")
    anim.AnimationId = "rbxassetid://" .. animationId

    currentAnim = humanoid:LoadAnimation(anim)
    currentAnim.Looped = true
    currentAnim:Play()
end

-- EMOTES (puedes cambiar los IDs)
local emotes = {
    dance1 = 507771019, -- Dance
    dance2 = 507776043, -- Dance 2
    cheer  = 507770677, -- Cheer
    wave   = 507770239, -- Wave
}

-- CONTROLES (MÓVIL = SALTO)
local UIS = game:GetService("UserInputService")
local tapCount = 0

UIS.JumpRequest:Connect(function()
    tapCount += 1
    if tapCount == 2 then
        playEmote(emotes.dance1)
        tapCount = 0
    end
    task.delay(0.5, function()
        tapCount = 0
    end)
end)

-- PARAR EMOTE AL MOVERSE
humanoid.Running:Connect(function(speed)
    if speed > 1 and currentAnim then
        currentAnim:Stop()
    end
end)
