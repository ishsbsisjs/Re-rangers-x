local player = game.Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()

-- Traits
local mainTrait = "No Trait"
local subTrait = "No Trait"

-- Zona de reroll
local traitRerollZone = workspace:FindFirstChild("TraitRerollZone")

if not traitRerollZone then
    warn("TraitRerollZone não encontrada.")
end

local function isInTraitRerollZone()
    if not traitRerollZone then
        return false
    end

   if not character or not character:FindFirstChild("HumanoidRootPart") then
        return false
    end

  local hrp = character.HumanoidRootPart.Position
    local pos = traitRerollZone.Position
    local size = traitRerollZone.Size

   return
        hrp.X >= pos.X - size.X/2 and
        hrp.X <= pos.X + size.X/2 and
        hrp.Y >= pos.Y - size.Y/2 and
        hrp.Y <= pos.Y + size.Y/2 and
        hrp.Z >= pos.Z - size.Z/2 and
        hrp.Z <= pos.Z + size.Z/2
end

local pitySoberano = 0
local pityDuplicado = 0
local pityFortuna = 0

local maxPitySoberano = 1250
local maxPityDuplicado = 820
local maxPityFortuna = 500

local function rerollSubTrait()

   if not isInTraitRerollZone() then
        return nil, "Você precisa estar na área de Trait Reroll."
    end

  pitySoberano += 1
    pityDuplicado += 1
    pityFortuna += 1

  if pitySoberano >= maxPitySoberano then
        pitySoberano = 0
        subTrait = "Soberano"
        return subTrait, "Soberano (Pity)"
    end
    if pityDuplicado >= maxPityDuplicado then
        pityDuplicado = 0
        subTrait = "Duplicado"
        return subTrait, "Duplicado (Pity)"
    end

   if pityFortuna >= maxPityFortuna then
        pityFortuna = 0
        subTrait = "Fortuna"
        return subTrait, "Fortuna (Pity)"
    end
    local roll = math.random(1,1000)
    if roll <= 15 then
        pitySoberano = 0
        subTrait = "Soberano"
   elseif roll <= 40 then
        pityDuplicado = 0
        subTrait = "Duplicado"

   elseif roll <= 80 then
        pityFortuna = 0
        subTrait = "Fortuna"

  else
        subTrait = "Nenhum"
    end

   return subTrait
end
