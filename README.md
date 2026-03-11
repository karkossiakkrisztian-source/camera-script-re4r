script.Enabled = false

local player = game.Players.LocalPlayer
local camera = workspace.CurrentCamera

local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

repeat task.wait() until player.Character

local character = player.Character
local humanoid = character:WaitForChild("Humanoid")
local root = character:WaitForChild("HumanoidRootPart")

camera.CameraType = Enum.CameraType.Scriptable

--------------------------------------------------
-- CAMERA SETTINGS
--------------------------------------------------

local distance = 4.5
local height = 2
local shoulderOffset = 2

local sensitivity = 0.12

local xRotation = 0
local yRotation = 0

local rotateThreshold = 40
local rotateSpeed = 4

local freeLook = false

--------------------------------------------------
-- RUN SETTINGS
--------------------------------------------------

local walkSpeed = 7
local runSpeed = 14

local acceleration = 6
local deceleration = 8

local currentSpeed = walkSpeed
local running = false

-- camera zoom while running
local normalDistance = 4.5
local runDistance = 6
local currentDistance = normalDistance
local zoomSpeed = 4

--------------------------------------------------

local bobTime = 0
local idleTime = 0

local bobSpeed = 8
local bobAmount = 0.12

local idleDriftAmount = 0.05
local idleDriftSpeed = 1.2

--------------------------------------------------

UIS.MouseBehavior = Enum.MouseBehavior.LockCenter
UIS.MouseIconEnabled = false

--------------------------------------------------
-- MOUSE LOOK
--------------------------------------------------

UIS.InputChanged:Connect(function(input)

	if input.UserInputType == Enum.UserInputType.MouseMovement then

		yRotation -= input.Delta.X * sensitivity
		xRotation -= input.Delta.Y * sensitivity

		xRotation = math.clamp(xRotation,-40,20)

	end

end)

--------------------------------------------------
-- INPUT BEGAN
--------------------------------------------------

UIS.InputBegan:Connect(function(input,gp)

	if gp then return end

	if input.KeyCode == Enum.KeyCode.LeftControl then
		freeLook = true
	end

	if input.KeyCode == Enum.KeyCode.LeftShift then
		running = true
	end

	if input.KeyCode == Enum.KeyCode.S then

		local cam = workspace.CurrentCamera

		local backward = -cam.CFrame.LookVector
		backward = Vector3.new(backward.X,0,backward.Z)

		if backward.Magnitude > 0 then
			humanoid:Move(backward.Unit,false)
		end

	end

end)

--------------------------------------------------
-- INPUT ENDED
--------------------------------------------------

UIS.InputEnded:Connect(function(input)

	if input.KeyCode == Enum.KeyCode.LeftControl then
		freeLook = false
	end

	if input.KeyCode == Enum.KeyCode.LeftShift then
		running = false
	end

end)

--------------------------------------------------
-- MAIN LOOP
--------------------------------------------------

RunService.RenderStepped:Connect(function(dt)

	if not character or not root then return end

	--------------------------------------------------
	-- RUNNING SYSTEM
	--------------------------------------------------

	local targetSpeed = walkSpeed
	local targetDistance = normalDistance

	if running and humanoid.MoveDirection.Magnitude > 0 then
		targetSpeed = runSpeed
		targetDistance = runDistance
	end

	currentSpeed = currentSpeed + (targetSpeed - currentSpeed) * math.clamp(dt * acceleration,0,1)
	humanoid.WalkSpeed = currentSpeed

	currentDistance = currentDistance + (targetDistance - currentDistance) * math.clamp(dt * zoomSpeed,0,1)
	distance = currentDistance

	--------------------------------------------------
	-- MOVEMENT CHECK
	--------------------------------------------------

	if humanoid.MoveDirection.Magnitude > 0 then
		bobTime += dt * bobSpeed
		idleTime = 0
	else
		bobTime = 0
		idleTime += dt
	end

	local bobOffset = math.sin(bobTime) * bobAmount

	local idleDriftX = math.sin(idleTime * idleDriftSpeed) * idleDriftAmount
	local idleDriftY = math.cos(idleTime * idleDriftSpeed) * idleDriftAmount

	--------------------------------------------------

	local yaw = CFrame.Angles(0,math.rad(yRotation),0)
	local pitch = CFrame.Angles(math.rad(xRotation),0,0)

	local shoulder = Vector3.new(
		shoulderOffset,
		height + bobOffset + idleDriftY,
		idleDriftX
	)

	local back = Vector3.new(0,0,distance)

	local cameraOffset = yaw:VectorToWorldSpace(shoulder + back)
	local cameraPosition = root.Position + cameraOffset

	local lookPoint = root.Position + yaw.LookVector * 12 + Vector3.new(0,height,0)

	local targetCamera = CFrame.new(cameraPosition,lookPoint) * pitch

	camera.CFrame = camera.CFrame:Lerp(targetCamera,0.15)

	--------------------------------------------------

	if not freeLook then

		local camLook = yaw.LookVector

		local target = CFrame.new(root.Position, root.Position + camLook)

		root.CFrame = root.CFrame:Lerp(target,dt * rotateSpeed)

	end

end)
